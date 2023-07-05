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

#### 均等な分割幅 `sm`
+ class="col-sm-6" : 12/6=2分割
+ class="col-sm-4" : 12/4=3分割

#### 不均等な分割幅 `md`
+ class="col-md-8" : 左側8列を使用
+ class="col-md-4" : 右側4列を使用

#### オフセットした分割幅 `col-md-offset-X`
+ class="col-md-8 col-md-offset-2" : 左から2列の余白(オフセット), 中央に8列分の幅, 右は余り(12-2-8=2列)



