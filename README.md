# carefle-links

CAREFLE（キャリフレ）の公式リンクページ（lit.link風のミニLP）。
SNSプロフィール（Instagram・X等）からの流入を想定した、単一HTMLファイルの静的サイト。

セッションLP（`risakosaji-carefle-session-lp`）とは別ドメインで公開するために、
2026-08-28に別プロジェクトとして切り出した。

## ファイル構成

```
index.html          このページ本体（ビルド不要・外部フォントはGoogle Fontsのみ）
images/
  favicon.png              タブ用アイコン（キャリフレ本体と共通のクマ）
  logo-lockup.png          ヘッダーのロゴ（アイコン＋「キャリフレ」文字）
  hero-woman-moyakuma.png  ヒーロー：マグカップを持つ女性＋もやくま
  icon-sprout.png          サービスカードの双葉アイコン
  icon-chairs.png          セッションカードの椅子＋テーブルのイラスト
  icon-notebook.png        noteカードの本＋ペン＋花瓶のイラスト
  icon-headphones.png      Podcastカードのヘッドホンのイラスト
  ogp.jpg                  SNS共有時のプレビュー画像（暫定。専用画像に差し替え推奨）
```

## デプロイ手順（Vercel・新規プロジェクトとして）

1. このフォルダをGitHubの新しいリポジトリにpushする
   ```bash
   git remote add origin https://github.com/<あなたのアカウント>/carefle-links.git
   git branch -M main
   git push -u origin main
   ```
2. Vercelのダッシュボードで **Add New → Project** から、上記リポジトリをインポート
   （Framework Presetは自動で「Other」になり、ビルド設定は不要）
3. デプロイが終わると `carefle-links-xxxx.vercel.app` のようなURLが発行される
4. 独自ドメイン（例：`links.carefle.jp`）を使いたい場合は、
   プロジェクトの **Settings → Domains** で追加し、DNS側にVercelが指示する
   CNAME/Aレコードを設定する

## 公開前に直すこと

- `index.html` 内の `og:url` と `og:image` を、実際に公開したドメインの絶対URLに変更する
  （SNSのクローラーは相対パスを解決できないことがある）
- 必要であれば `images/ogp.jpg` をこのページ専用のOGP画像に差し替える
  （現状はセッションLPの循環図を流用した暫定画像）

## 元プロジェクトとの関係

このページは元々 `risakosaji-carefle-session-lp` リポジトリの `links.html` として
作られたもの（2026-08-28）。中身はその時点の最新版と同一。
今後は本リポジトリを正として更新し、元リポジトリ側の `links.html` は
（本番URLの切り替えが完了次第）削除する想定。
