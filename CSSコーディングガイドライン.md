## CSSコーディングガイドライン

### カラーコード
16進数で記述。省略できる場合は省略する。
英字は大文字で記述する。

```scss
// OK
background: #EFEFEF;

// OK
background: #333;
```

### フォントサイズ
基本的にremで指定する

### インデント
style内はインデントなしで始める

```
<style lang="scss" scoped>
// OK
.HogeButton {
  ...
}
</style>

<style lang="scss" scoped>
// NG
  .HogeButton {
    ...
  }
</style>
```

### マージン
基本的には上に指定する。

### zIndex
変数にしてすべてまとめる。

