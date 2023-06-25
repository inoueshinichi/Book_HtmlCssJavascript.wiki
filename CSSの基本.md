# スタイルシート
+ Webブラウザにフォントの見た目等UIに関する表現の指示を行うタグ
+ `<h1 style="font-size: 24pt;">入会申し込み</h1>'の`style`
+ HTMLのすべてのタグに付加できるglobal属性.

## グローバル属性
### 主要
| Name | Contents |
| :-- | :-- |
| id | idを指定する |
| class | クラスを指定する |
| hidden | 要素を隠す |
| title | リンク要素などでツールチップに表示する内容を指定する |
| style | スタイルシートを記述する |

### その他
| Name | Contents |
| :-- | :-- |
| tabindex | タブキーでフォーカスを移すときの順序を指定する |
| accesskey | キーボードショートカットを指定する |
| contentediable | ユーザーによる編集が可能かを指定する |
| contextmenu | 右クリックなどで表示されるコンテキストメニューのidを指定する |
| dir | テキストの方向を示す. 日本語や英語は左から右なので, ltr(left to right), アラビア語などは, rtl |
| draggable | ドラッグが可能かどうかを指定する |
| dropzone | どのような対象をドロップできるかを指定する |
| lang | 言語を指定する |
| spellcheck | スペルチェックを行うかを指定する |
| translate | 多言語に翻訳されるときに翻訳対象にするかを指定する |


## CSS (Cascading Style Sheets)
+ スタイルシート = CSS

### CSSの書式
+ `プロパティ: 値;`
+ `<h1 style="font-size: 24px; margin: 50px">入会申し込み</h1>` 上下左右に50pxの余白を作る.

