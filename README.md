# Grow-up Math Web Release

## 公開するもの

`public/index.html` だけをWebサーバーやGitHub Pagesへアップロードします。このHTMLにはゲーム本体と画像が埋め込まれています。仮想ゲームパッドは無効です。

## ローカル確認

```powershell
cd public
python -m http.server 8000
```

ブラウザで `http://localhost:8000/` を開きます。

## 再生成

`grow-up-math` は最小構成のアプリソースです。そこで次を実行します。

```powershell
pyxel package . main.py
pyxel app2html grow-up-math.pyxapp
```

生成されたHTMLの `gamepad: "enabled"` を `gamepad: "disabled"` に変更し、`public/index.html` として配置します。
