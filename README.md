# 名古屋 粗大ごみ・ごみ分別ナビ — osoji.dokkoisho.com

プライベートリポジトリ。公開サイトは忍者ホームページ（osoji.dokkoisho.com）。

## 仕組み

- `index.html` がトップページ（単一ファイル、画像埋め込み済み）。
- `main` へ push すると、GitHub Actions が FTP で忍者に自動デプロイする。
- 以後はファイルを直して push するだけで公開される。

## 必要な Secrets（リポジトリ Settings → Secrets and variables → Actions）

- `FTP_SERVER`: ftp.homepage.shinobi.jp
- `FTP_USERNAME`: osoji.dokkoisho.com
- `FTP_PASSWORD`: FTP用パスワード（チャットや文書には書かない）

## 注意

- 忍者無料プランは3ヶ月以上更新がないとページ上部にも大きな広告が出る。2ヶ月に1回くらい更新すること。
- アフィリエイトは承認済みプログラムのみ。リンクは1文字も変えない。PR表記を入れる。
