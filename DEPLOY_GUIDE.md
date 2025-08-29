# Netlifyデプロイ手順書

このガイドでは、カスタムカレンダー付き年齢計算アプリをNetlifyにデプロイする手順を説明します。

## 📋 事前準備

### 必要なアカウント
- Netlifyアカウント（無料）: https://www.netlify.com/
- GitHubアカウント（推奨、オプション）: https://github.com/

### 準備するファイル
- `netlify_deployment_package.zip` （このzipファイル）

## 🚀 デプロイ方法

### 方法1: ドラッグ&ドロップデプロイ（最も簡単）

1. **Netlifyにログイン**
   - https://app.netlify.com/ にアクセス
   - アカウントでログイン

2. **新しいサイトを作成**
   - ダッシュボードで「Add new site」をクリック
   - 「Deploy manually」を選択

3. **ファイルをアップロード**
   - zipファイルを解凍
   - 解凍したフォルダ内のすべてのファイルを選択
   - Netlifyのデプロイエリアにドラッグ&ドロップ

4. **デプロイ完了**
   - 自動的にビルドが開始されます
   - 数秒後にURLが生成されます（例: https://cheerful-app-123456.netlify.app）

### 方法2: GitHubリポジトリ経由（推奨）

1. **GitHubリポジトリ作成**
   ```bash
   # ローカルで実行
   git init
   git add .
   git commit -m "Initial commit: Age Calculator with Custom Calendar"
   git branch -M main
   git remote add origin https://github.com/yourusername/age-calculator-app.git
   git push -u origin main
   ```

2. **NetlifyでGitHub連携**
   - Netlifyダッシュボードで「Add new site」→「Import from Git」
   - GitHubを選択し、作成したリポジトリを選択

3. **ビルド設定**
   - Build command: （空白のまま）
   - Publish directory: `.`
   - 「Deploy site」をクリック

### 方法3: Netlify CLI使用

1. **Netlify CLIインストール**
   ```bash
   npm install -g netlify-cli
   ```

2. **ログインとデプロイ**
   ```bash
   netlify login
   cd netlify_package
   netlify deploy --prod --dir .
   ```

## ⚙️ デプロイ後の設定

### カスタムドメイン設定（オプション）
1. Netlifyダッシュボードで「Domain settings」
2. 「Add custom domain」で独自ドメインを設定
3. DNS設定でNetlifyを指すように変更

### HTTPS設定
- Netlifyは自動的にHTTPS証明書を提供
- 設定不要で安全な接続が利用可能

### 環境変数設定（必要に応じて）
1. サイト設定で「Environment variables」
2. 必要な変数を追加

## 🔧 トラブルシューティング

### よくある問題と解決方法

**問題**: サイトが表示されない
- **解決**: `index.html`がルートディレクトリにあることを確認

**問題**: 日本語が文字化けする
- **解決**: ファイルエンコーディングがUTF-8になっていることを確認

**問題**: ビルドエラーが発生
- **解決**: `netlify.toml`の設定を確認。静的サイトの場合はビルドコマンドは不要

**問題**: ページが404エラー
- **解決**: `netlify.toml`のリダイレクト設定を確認

### ログの確認方法
1. Netlifyダッシュボードで該当サイトを選択
2. 「Deploys」タブでビルドログを確認
3. エラーメッセージを確認して対処

## 📊 パフォーマンス最適化

### 推奨設定
- **CDN**: Netlifyの自動CDN配信を活用
- **圧縮**: 自動的にgzip圧縮が適用
- **キャッシュ**: 適切なキャッシュヘッダーが自動設定

### 監視とアナリティクス
- Netlify Analyticsで訪問状況を監視
- Core Web Vitalsのパフォーマンス測定

## 🔄 更新とメンテナンス

### ファイル更新時の手順
1. **手動デプロイの場合**: 新しいファイルを再度ドラッグ&ドロップ
2. **Git連携の場合**: GitHubにpushするだけで自動デプロイ

### バックアップ
- Netlifyは自動的にデプロイ履歴を保持
- 過去のバージョンへのロールバックが可能

## 📞 サポート

### 公式リソース
- Netlify Documentation: https://docs.netlify.com/
- Community Forum: https://community.netlify.com/
- Status Page: https://status.netlify.com/

### このアプリ固有の問題
技術的な問題がある場合は、以下の情報と共にお問い合わせください：
- ブラウザの種類とバージョン
- エラーメッセージ（あれば）
- 再現手順

---

**デプロイ成功おめでとうございます！🎉**

あなたのカスタムカレンダー付き年齢計算アプリが世界中からアクセス可能になりました。
