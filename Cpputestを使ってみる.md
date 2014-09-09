### 環境

Ubuntu 14.04 (amd64), cpputest3.4

### 導入

```
sudo apt-get install -y cpputest
```

### HelloWorld

```cpp
// hello.cpp
#include <CppUTest/CommandLineTestRunner.h>

int add(int a, int b) {
  return a + b;
}

TEST_GROUP(addG) {
  void setup() { }
  void teardown() { }
};

TEST(addG, addTest) {
  CHECK_EQUAL(2, add(1, 1));
}

int main(int argc, char *argv[]) {
  return CommandLineTestRunner::RunAllTests(argc, argv);
}
```

```make
# Makefile
CXXFLAGS=-D_GLIBCXX_DEBUG -std=c++11 -Wall -Wextra -g
LDLIBS=-lCppUTest
```

* setup()とteardown()はTESTごとに呼び出される (CHECKごとではなく)。