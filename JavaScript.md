# JavaScriptの基本

## 参照方式
+ 埋め込み型 : htmlの中で`<script></script>`で埋め込む
+ 外部参照型 : htmlの`<head></head>`要素の中で`<script src="your/path/to/**.js"></script>`

## document
+ JavaScriptが埋め込まれているhtmlファイル文書を示す

html<br>
```
<script>
  // 文字列
  document.write("Hello world!");
</script>
```