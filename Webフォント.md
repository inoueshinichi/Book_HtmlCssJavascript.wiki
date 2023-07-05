# インターネット上からフォントデータを利用する方法

### 参考
+ Google Fonts https://fonts.google.com/

style.css
```
@import url('https://fonts.googleapis.com/css2?family=Roboto:ital@1&display=swap'); /* Roboto font */

header h1 {
  font-family: 'Roboto', cursive;
}
```
+ cursiveは, Webフォントが正常に読み込まれなかったときの代替フォント.
+ 代替フォントは, ユーザーの環境にあるフォントから選ばれる.

## フォントの種類

### 大別
+ 英数字・・・`serif`, `san-serif`
+ 日本語・・・`ゴシック体`, `明朝体`

