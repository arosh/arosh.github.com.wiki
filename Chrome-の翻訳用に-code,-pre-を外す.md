```
document.querySelectorAll('code:not(.hljs)').forEach(el => {
    // <code>タグの直前に中身のテキスト（または子要素）を挿入
    while (el.firstChild) {
        el.parentNode.insertBefore(el.firstChild, el);
    }
    // 空になった<code>タグを削除
    el.remove();
});
```

```
document.querySelectorAll('pre, code').forEach(el => {
    while (el.firstChild) {
        el.parentNode.insertBefore(el.firstChild, el);
    }
    el.remove();
});
```