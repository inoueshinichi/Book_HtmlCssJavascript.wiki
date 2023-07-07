# jQuery

## URL
+ https://jquery.com

## メリット
+ 記述か簡潔

## デメリット
+ 処理が重い

## 書式
+ `$(セレクタ-).メソッド(パラメータ)`
+ `$()`は`jQuery()`のショートカット
+ '$()'が使用できない場合, 'jQuery.noConflict()`を使用する

## セレクターの指定方式
+ `$('.class_name')` クラスセレクター
+ `$('div p')` 子孫セレクター
+ `$('p:last-child')` 疑似クラスセレクター
+ `$('#id')` idセレクター

### 該当するセレクタが複数ある場合, すべてのセレクタにjQuery操作が適用される!

## HTMLの内容を変更・取得する
```
$('#img_unit').html('ここに,画像リストが表示されます'); // 変更
alert($('#img_unit').html()); // 取得
```

## CSSの内容を設定する
```
$('#img_unit').css('margin-top', '100px'); // 設定(変更)
$('#img_unit').css('margin-top'); // 取得
```

## 同じHTML要素に対する操作はメソッドチェーンでメソッドを連結できる
```
$('#img_unit').html('ここに,画像リストが表示されます').css('margin-top', '100px');
```

## Ajax通信を行う `getJSON()`
```
$.getJSON('http://your.url:port/path/to', function(data) {
  alert('データを受信しました');
}
```
+ `$.getJSON(ファイルパス, 送信データ, コールバック);`
+ `$.getJSON(ファイルパス, コールバック);'

## 新しい要素を作る `$(要素)`
+ `$('<div class="photo"></div>')` : DOMの`document.createElement()`に相当

## 親要素に子要素を追加する `append()`
+ DOMの`dom_obj.appendChild()`に相当
```
$('親要素').append('子要素').append('子要素');
```

## 子要素を親要素に追加する `appendTo()`
```
$('子要素').appendTo('親要素');
```

## HTMLが読み込まれたら処理する `ready()`
```
$(document).ready(functon() {
  // 処理
});
```

## イベントを設定する `on`
```
$(セレクタ).on('イベント名', function() {
 // イベントで処理する内容
 $(this); // 複数セレクタを取得した場合, いずれかの要素のjQueryオブジェクト
 
 // e.g
 if ($(this).className == 'my_specific') {
   // 特定の要素に対するイベント処理
 }
});
```

```
$('.submenu h3').on('click', function() {
  // 処理
});
```

## 




