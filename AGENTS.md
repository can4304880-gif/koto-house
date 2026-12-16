# AGENTS.md — koto house 開発ルール（全AIエージェント共通）

このファイルは koto house を編集するすべてのAIエージェント
（Claude Code / ChatGPT Codex / Google Antigravity / Jules など）が
作業前に必ず読むルールです。CLAUDE.md からもこのファイルを参照しています。

## プロジェクト概要
- サイト: https://koto-house.com （太宰府のギャラリー＆コンサートホール）
- リポジトリ: can4304880-gif/koto-house
- ホスティング: Cloudflare Pages
- デプロイ: main ブランチに push → GitHub Actions → Cloudflare Pages へ自動公開
- 構成: 静的サイト（HTML / CSS / 素のJavaScript。フレームワークなし）
- デザイン: 和モダン・wabi-sabi。余白重視、角丸なし

## 最重要の鉄則
1. 唯一の正はこのGitHubリポジトリ。これ以外の場所にあるコピー
   （ローカルの別フォルダ、過去のCodex作業フォルダ等）は絶対に編集しない。
   必ずこのリポジトリをクローン/連携し、その中だけで作業する。
2. 変更は push して初めて反映される。完了後は必ず
   git add → commit → push（またはPR作成）まで行う。
3. push後は GitHub Actions が緑（成功）になったことを確認する。
   反映確認はブラウザで Ctrl+Shift+R（スーパーリロード）。
4. ローカルフォルダで作業する場合は、編集を始める前に必ず
   git pull origin main で最新を取り込む。これを怠ると、クラウドのAIが
   入れた新しい変更を、古い内容で上書きしてしまう事故が起きる。

## 作業前後に必ずバックアップ
変更前に復元ポイントのタグを作成して push する：
    git tag backup-YYYYMMDD-pre-<作業名> -m "<作業名> 前バックアップ"
    git push origin backup-YYYYMMDD-pre-<作業名>
完了・push後にも post タグを同様に作る。
復元は: git checkout <タグ> -- . → commit → push

## キャッシュ対策（過去の事故多発ポイント・最重要）
- assets/js/main.js や assets/css/style.css を変更したら、
  それを読み込んでいる全HTMLの ?v=... を新しい値（当日日付など）に必ず更新する。
  例: main.js?v=20260527 → main.js?v=20261216
- 忘れると「直したのにブラウザが古いファイルを表示し続ける」事故になる。

## デザインを壊さないルール
- 色・フォント・間隔は既存のCSS変数を使う。新しい色やフォントを直書きしない。
  - アクセント: var(--color-accent)（#8b7355 系）
  - 和文: var(--font-jp)（Noto Serif JP）／欧文: var(--font-en)（Cormorant Garamond）
  - 角丸は原則なし（border-radius: 0）
- 文言は原文の表記（全角｜など）をそのまま保つ。

## コード上の注意（過去のバグ由来）
- モーダルを開く <a href="#...-modal"> には必ず e.preventDefault() を入れる
  （入れないとアンカージャンプでページが飛ぶ）。
- モーダル本文枠は <div>。<p> の中に <div>/<hr> を入れない（描画が壊れる）。
- 出演者プロフィールは main.js の PERFORMERS 配列で管理。
- フォームは Formspree。<form> の action URL は変更しない。
- 画像ファイル名は英数字・ハイフンのみ（日本語・スペース禁止）。

## 触らない / 注意するファイル
- pv.html, schedule.html … koto-house.com へのリダイレクト専用。壊さない。
- .github/ 配下 … デプロイ設定。理由なく変更しない。

## 主なファイル
- index.html … トップ（Schedule / Space / Access / Contact、各モーダル）
- guide.html … ご利用案内（空間構成の図面）
- past.html … 過去のイベント
- musichall.html / gallery.html / tea-room.html / privacy.html
- assets/js/main.js … ナビ・モーダル・フォーム送信・スケジュール描画
- assets/css/style.css … 全体スタイル（CSS変数は :root）
- assets/images/ … 画像

## 作業の進め方（推奨）
1. ローカルで作業する場合は git pull origin main で最新を取得する
2. backup-pre タグを作成・push
3. 変更を実装（上のルールを守る）
4. 変更したJS/CSSがあれば参照側の ?v= を更新
5. git add → commit（内容を明記）→ push（またはPR）
6. GitHub Actions が緑 → Ctrl+Shift+R で確認
7. backup-post タグを作成・push
