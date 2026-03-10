# BriefAI — Vercel Deploy Guide

## フォルダ構成
```
briefai/
├── api/
│   └── analyze.js      ← バックエンド（APIキーはここで管理）
├── public/
│   └── index.html      ← フロントエンド
├── package.json
├── vercel.json
└── README.md
```

---

## デプロイ手順（5ステップ）

### Step 1 — GitHubにアップロード
1. https://github.com にアクセス → New repository
2. Repository name: `briefai`
3. Public or Private どちらでもOK
4. Create repository をクリック
5. 表示されたコマンドをターミナルで実行:
   ```bash
   git init
   git add .
   git commit -m "first commit"
   git remote add origin https://github.com/あなたのユーザー名/briefai.git
   git push -u origin main
   ```

### Step 2 — Vercelにサインアップ
1. https://vercel.com にアクセス
2. "Sign Up" → "Continue with GitHub" でGitHubと連携

### Step 3 — プロジェクトをインポート
1. Vercel Dashboard → "Add New Project"
2. GitHubの `briefai` リポジトリを選択
3. "Import" をクリック
4. **Framework Preset**: Other を選択
5. そのまま "Deploy" をクリック

### Step 4 — APIキーを設定（重要！）
1. デプロイ完了後、Project Settings → Environment Variables
2. 以下を追加:
   ```
   Name:  ANTHROPIC_API_KEY
   Value: sk-ant-api03-xxxxxxxxxx（あなたのAPIキー）
   ```
3. "Save" → "Redeploy" をクリック

### Step 5 — 完成！
- Vercelが `your-project.vercel.app` というURLをくれる
- そのURLにアクセスすれば動く
- APIキーはサーバー側にあるのでユーザーには見えない ✅

---

## APIキーの取得方法
1. https://console.anthropic.com にアクセス
2. ログイン → API Keys → Create Key
3. `sk-ant-api03-...` という文字列をコピー

---

## 料金の目安
- Vercel: 無料（月100GBまで）
- Anthropic API: 1回の分析 ≒ $0.01〜0.05
  - 月100回使っても $1〜5 程度

---

## SaaSとして売るなら
- ユーザー認証を追加（NextAuth.js など）
- 使用量制限を追加（1日10回まで、など）
- Stripeで課金実装
- 月額 RM49〜199 で販売可能
