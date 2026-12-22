# zmk-config-roBa

分割キーボード roBa（右手にトラックボール）の [ZMK](https://zmk.dev/) 設定です。

- キー配列: [`config/roBa.keymap`](config/roBa.keymap)
- 各レイヤーの説明: [`CHEATSHEET.md`](CHEATSHEET.md)
- レイヤーの切り替えに合わせて配列を画面に出す Mac アプリ: [roba-hud](https://github.com/tktk7l9/roba-hud)

## キー配列の図

<img src="keymap-drawer/roBa.svg" alt="roBa の6レイヤー（BASE、SYMBOL、NUM、FUNC、MOUSE、SCROLL）のキー配列図">

`▽` は下のレイヤーのキーがそのまま効く場所、キーの下側の小さい文字は長押ししたときの動作です。

図は自動では更新されません。`config/roBa.keymap` を変えたら、Actions の「Draw Keymap」を手動で実行すると描き直されます。
独自のマクロやホールドタップの表示名は [`keymap_drawer.config.yaml`](keymap_drawer.config.yaml) で決めています。

## ファームウェア

push するたびに GitHub Actions がビルドします。実行結果の Artifacts から `firmware` を取り出して書き込みます。
