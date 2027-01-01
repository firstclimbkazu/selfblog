# Still On The Wall

個人ブログ「Still On The Wall」のリポジトリ。本番サイトは https://firstclimb.net 。
アプリ本体は `webapp/` にある。技術スタックと環境変数は `README.md` を参照する。

## 最初に読むもの

- 実装する前: `webapp/CLAUDE.md`(Git、コンポーネント設計、本番更新のルール)と `webapp/AGENTS.md`(Next.jsの注意点)
- 仕様を確認するとき: `requirements/blog-requirements.md` と `requirements/spec.md`
- 進み具合を確認するとき: `requirements/progress.md`

## ディレクトリ構成

```
blog/
├── .claude/
│   ├── agents/       # planner / generator / evaluator / figma-agent
│   └── commands/     # infra-agent / design-agent / figma-agent
├── docs/             # 設計図(design / infra)と画像
├── requirements/     # 要件、仕様、進捗、評価結果
├── webapp/           # Next.jsアプリ本体
│   ├── app/          # 公開ページと管理画面(app/admin)
│   ├── lib/          # 共通処理
│   ├── prisma/       # スキーマ、マイグレーション、シード
│   ├── __tests__/    # Jest
│   └── e2e/          # Playwright
└── docker-compose.yml
```

## 担当の使い分け

| 作業 | 担当 |
|---|---|
| 大きな新機能 | planner(仕様) → generator(実装) → evaluator(検証) |
| 不具合修正、小さな改善 | dev-agent(ユーザー設定の担当。なければ通常のセッションで対応) |
| Figmaのデザイン | figma-agent |
| 設計図の更新 | `/infra-agent` → `/design-agent` → `/figma-agent` の順 |

設計図は `.drawio` 形式で `docs/` に置く。`/design-agent` は、ユーザーが「設計に反映して」と指示したときに使う。

## よく使うコマンド

```bash
# 起動(リポジトリ直下で実行)
docker compose up

# マイグレーションとユニットテスト
docker compose exec webapp npx prisma migrate dev
docker compose exec webapp npm run test:unit

# 型チェック、lint、E2E(webapp/ で実行)
npx tsc --noEmit
npm run lint
npm run test:e2e
```

## 注意

- mainへの直接コミットとプッシュは禁止。必ずPRを作る
- mainへのマージは本番デプロイにつながる。マージはユーザーが判断する
- 本番DBへの操作は、ユーザーの了承を得てから行う(`webapp/scripts/` の `prod-*` と `supabase-exec*` を含む)
- `docker compose down -v` はローカルDBのデータを消すため、了承なしに実行しない
- `.env*` の中身を表示、コミットしない
