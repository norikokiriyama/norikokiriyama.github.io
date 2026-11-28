# ToDoリスト（保存つき）

リコがJavaScriptの練習で作ったToDoリストを、スクリーンショットから作り直して直した版です。

公開アドレス: https://norikokiriyama.github.io/

## 直したところ
- 4つしか入らなかった問題: リストの高さ制限をなくし、何件でも追加できるようにしました
- ボックスが切れる問題: `box-sizing: border-box` と flex の `min-width: 0` で、入力欄と「追加」ボタンが画面幅に収まるようにしました

保存はブラウザの localStorage を使っています（その端末・そのブラウザに保存されます）。
