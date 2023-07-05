# Bootstrap for Web Form
+ 人間中心設計による使用しやすいデザインを固めたCSSライブラリ

### 参考
+ Bootstrap https://getbootstrap.jp/docs/5.0/getting-started/introduction/

## Bootstrap
+ Twitter社が開発したCSSフレームワーク(デファクトスタンダード)
+ 自作CSSよりも先に読み込ませること
+ CDN(Contents Delivery Network) 専用の配信サーバを用意することで, CSSやJavaScriptなどをダウンロードさせることなく利用できる仕組み.

### 画面を中央に集める `Containers`
+ 幅を狭めて中央に寄せる効果がある.
+ http://getbootstrap.com/css/#overview-container
```
<div class="container">
  <header>
    <h1>ご利用アンケート</h1>
  </header>
</div>
```

### グリッドシステム
+ 画面を12個のColumn(列要素)に分割して, 利用したい幅の割合に応じてColumnを分け合う.
```
<div class="row">
  <div class="col-XX-X">
    ...
  </div>
  <div class="col-XX-X">
    ...
  </div>
</div>
```
