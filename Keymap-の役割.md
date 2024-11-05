ユーザーの設定スクリプトを読み取り、フックを行い、キー入力イベントを操作する、このプロジェクトのメインのクラス

実際にキーボードをフックするのは pyauto であり、そこに挟みたい処理を関数で渡している

Keymap.enableHookで登録されている以下の関数がそれぞれのイベントのエントリーポイントになっているようだ

1. _hook_onKeyDown
2. _hook_onKeyUp
3. _hook_onMouseDown
4. _hook_onMouseUp
5. _hook_onMouseWheel
6. _hook_onMouseHorizontalWheel

これらの関数はbool値を返す
何かしら処理を行い、本来のキーの出力が不要になった場合、True を返し、イベントを乗っ取る
何も行う処理がなかったなど、本来のキーをそのまま出力してほしい時は False を返す