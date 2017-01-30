```go
package main

import (
"bufio"
"fmt"
"os"
"strconv"
"strings"
)

type Io struct {
	reader    *bufio.Reader
	writer    *bufio.Writer
	tokens    []string
	nextToken int
}

func NewIo() *Io {
	return &Io{
		reader: bufio.NewReader(os.Stdin),
		writer: bufio.NewWriter(os.Stdout),
	}
}

func (io *Io) Flush() {
	err := io.writer.Flush()
	if err != nil {
		panic(err)
	}
}

func (io *Io) NextLine() string {
	var buffer []byte
	for {
		line, isPrefix, err := io.reader.ReadLine()
		if err != nil {
			panic(err)
		}
		buffer = append(buffer, line...)
		if !isPrefix {
			break
		}
	}
	return string(buffer)
}

func (io *Io) Next() string {
	for io.nextToken >= len(io.tokens) {
		line := io.NextLine()
		io.tokens = strings.Fields(line)
		io.nextToken = 0
	}
	r := io.tokens[io.nextToken]
	io.nextToken++
	return r
}

func (io *Io) NextInt() int {
	i, err := strconv.Atoi(io.Next())
	if err != nil {
		panic(err)
	}
	return i
}

func (io *Io) NextLong() int64 {
	i, err := strconv.ParseInt(io.Next(), 10, 64)
	if err != nil {
		panic(err)
	}
	return i
}

func (io *Io) NextDouble() float64 {
	i, err := strconv.ParseFloat(io.Next(), 64)
	if err != nil {
		panic(err)
	}
	return i
}

func (io *Io) PrintLn(a ...interface{}) {
	fmt.Fprintln(io.writer, a...)
}

func (io *Io) Printf(format string, a ...interface{}) {
	fmt.Fprintf(io.writer, format, a...)
}

func (io *Io) PrintIntLn(a []int) {
	b := []interface{}{}
	for _, x := range a {
		b = append(b, x)
	}
	io.PrintLn(b...)
}

func (io *Io) PrintStringLn(a []string) {
	b := []interface{}{}
	for _, x := range a {
		b = append(b, x)
	}
	io.PrintLn(b...)
}

func Log(name string, value interface{}) {
	fmt.Fprintf(os.Stderr, "%s=%+v\n", name, value)
}

type StringStack struct {
	container []string
}

func NewStringStack() *StringStack {
	return &StringStack{
		container: make([]string, 0),
	}
}

func (s *StringStack) Push(value string) {
	s.container = append(s.container, value)
}

func (s *StringStack) Pop() string {
	if s.Size() == 0 {
		panic("StringStack is empty")
	}
	x := s.container[len(s.container) - 1]
	s.container = s.container[:len(s.container) - 1]
	return x
}

func (s *StringStack) Size() int {
	return len(s.container)
}

type IntQueue struct {
	container []int
	head      int
	tail      int
}

func NewIntQueue() *IntQueue {
	return &IntQueue{
		container: make([]int, 0),
		head: 0,
		tail: 0,
	}
}

func (q *IntQueue) Push(value int) {
	q.container = append(q.container, value)
	q.tail++
}

func (q *IntQueue) Shift() int {
	if q.IsEmpty() {
		panic(fmt.Errorf("IntQueue is empty"))
	}
	ret := q.container[q.head]
	q.head++
	return ret
}

func (q *IntQueue) IsEmpty() bool {
	return q.head >= q.tail
}

type UnionFind struct {
	data []int
}

func NewUnionFind(n int) *UnionFind {
	data := make([]int, n)
	for i := 0; i < n; i++ {
		data[i] = -1
	}
	return &UnionFind{
		data,
	}
}

func (u *UnionFind) root(x int) int {
	if u.data[x] < 0 {
		return x
	} else {
		r := u.root(u.data[x])
		u.data[x] = r
		return r
	}
}

func (u *UnionFind) same(x, y int) bool {
	return u.root(x) == u.root(y)
}

func (u *UnionFind) size(x int) int {
	return -u.data[u.root(x)]
}

func (u *UnionFind) merge(x, y int) {
	x = u.root(x)
	y = u.root(y)
	if x != y {
		if u.size(x) < u.size(y) {
			x, y = y, x
		}
		u.data[x] += u.data[y]
		u.data[y] = x
	}
}

func intFill(a []int, value int) {
	for i := 0; i < len(a); i++ {
		a[i] = value
	}
}

func intMax(a, b int) int {
	if a > b {
		return a
	}
	return b
}

func intMin(a, b int) int {
	if a < b {
		return a
	}
	return b
}

func main() {
	io := NewIo()
	defer io.Flush()
	a := io.NextInt()
	b := io.NextInt()
	io.PrintLn(a + b)
}
```