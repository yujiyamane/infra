# INFRA-01: Portfolio Infrastructure Master Plan

## Goal
1台のOracle Cloud Free VPSに全ポートフォリオダッシュボード + 開発環境を構築。年間コスト$13（ドメイン代のみ）。

---

## Architecture

```
yujiyamane.dev (Cloudflare DNS/CDN)
    │
    ▼
Oracle Cloud Free ARM (4 OCPU / 24GB RAM / 200GB)
    │
    ├── Coolify (管理画面、SSL自動、Git連携)
    │   ├── yujiyamane.dev             → ポートフォリオサイト
    │   ├── superset.yujiyamane.dev    → Superset (Case 4)
    │   ├── health.yujiyamane.dev      → Streamlit (Case 2)
    │   └── life.yujiyamane.dev        → Streamlit (Case 3)
    │
    ├── PostgreSQL 16 (共有DB)
    │   ├── superset_meta (Supersetメタデータ)
    │   └── healthcare_db (Case 2/4 データ)
    │
    ├── Redis (Superset cache + Celery broker)
    │
    └── Claude Code (SSH + tmux で開発)

ラップトップ → SSH / ブラウザ のみ
```

---

## Colour Palette (全サービス統一)

| Role | HEX | Usage |
|------|-----|-------|
| Primary | #002664 | Main KPIs, chart series 1 |
| Secondary | #146cfd | Chart series 2, emphasis |
| Teal | #2e808e | Chart series 3, categories |
| Baby Blue | #8ce0ff | Chart series 4, backgrounds |
| Soft Pink | #ffb8c1 | Accent, light warnings |
| Alert | #630019 | Threshold breaches |
| Neutral | #d1eeea | Gridlines, backgrounds |

---

## Phase 0: Account Setup (Manual)

```
□ Oracle Cloud Free アカウント作成
  - リージョン: ap-singapore-1 (シドニーから低遅延)
  - Shape: VM.Standard.A1.Flex
  - ARM Ampere A1: 4 OCPU / 24GB RAM / 200GB boot volume
  - OS: Ubuntu 24.04 aarch64
  - Public IP: Reserved (静的IP)

□ Cloudflare アカウント作成
  - yujiyamane.dev ドメイン購入 (~$13/yr)
  - DNS: A record → Oracle VPS Public IP
  - DNS: *.yujiyamane.dev → Oracle VPS Public IP (ワイルドカード)
  - SSL mode: Full (strict)

□ GitHub リポジトリ作成
  - yujiyamane/infra (インフラ設定一式)
```

---

## Phase 1: VPS + Coolify + Domain (基盤構築)

### Step 1: VPS Security Hardening
- SSH鍵認証のみ（パスワード無効化）
- UFWファイアウォール (22, 80, 443 のみ開放)
- fail2ban導入
- swap 4GB追加（ARM環境の安定性向上）
- unattended-upgrades有効化

### Step 2: Docker + Docker Compose
- ARM64ネイティブDocker CE
- docker compose v2

### Step 3: Coolify Install
```bash
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash
```
- 管理画面: https://coolify.yujiyamane.dev
- admin アカウント設定

### Step 4: Cloudflare DNS Verification
- A record: yujiyamane.dev → VPS IP
- A record: *.yujiyamane.dev → VPS IP
- Coolify側でLet's Encrypt自動SSL

### Step 5: Claude Code SSH接続
- SSH config追加（ラップトップ → VPS）
- tmux session作成（永続セッション）
- Claude Code Desktop → SSH環境追加

### TDD Checklist
```
tests/test_phase1_infra.sh
  ├── test_ssh_key_only           # パスワード認証が無効か
  ├── test_firewall_rules         # UFWルール確認
  ├── test_docker_running         # Docker daemon稼働
  ├── test_coolify_health         # Coolify管理画面応答
  ├── test_domain_resolves        # yujiyamane.dev DNS解決
  ├── test_wildcard_resolves      # *.yujiyamane.dev DNS解決
  ├── test_ssl_valid              # SSL証明書有効
  └── test_swap_enabled           # swap稼働確認
```

---

## Phase 2: PostgreSQL + Superset Deploy (Case 4)

### Step 6: PostgreSQL Deploy (via Coolify)
- PostgreSQL 16 ARM64
- DB: superset_meta, healthcare_db
- schema.sql投入

### Step 7: Data Generation + Load
- generate_data.py（200K+ ED records）
- CSVs → PostgreSQL

### Step 8: Superset Deploy (via Coolify)
- GitHub yujiyamane/superset-claude-health → Coolify接続
- docker-compose.yml認識
- 環境変数: DB接続、SECRET_KEY
- superset.yujiyamane.dev マッピング

### Step 9: Superset Initial Config
- admin ユーザー作成
- healthcare_db データソース登録
- カラーパレット適用

### Step 10: Dashboard Build (MCP or API)
- 12チャート作成（scripts/create_charts.py）
- ダッシュボードレイアウト構築
- Public Dashboard: PUBLIC_ROLE_LIKE = "Gamma"

### Step 11: RLS Setup
- RBAC: Admin, LHD_Manager, Ward_Nurse
- RLSルール: scripts/setup_rls.py
- テストユーザー作成

### Step 12: Dashboard Export
- JSON export → superset/dashboards/
- git commit + push

### TDD Checklist
```
tests/test_phase2_superset.py
  ├── test_postgres_connection        # DB接続
  ├── test_healthcare_db_tables       # 5テーブル存在
  ├── test_fact_table_row_count       # 200K+行
  ├── test_superset_health            # /health 200
  ├── test_superset_login             # admin認証成功
  ├── test_datasets_registered        # 5データセット
  ├── test_charts_created             # 12チャート
  ├── test_dashboard_exists           # ダッシュボード存在
  ├── test_public_access              # ログイン不要アクセス
  ├── test_rls_lhd_manager            # LHDフィルタ動作
  ├── test_rls_ward_nurse             # Wardフィルタ動作
  ├── test_colour_palette             # パレット適用確認
  └── test_dashboard_export_valid     # JSONエクスポート整合性
```

---

## Phase 3: Streamlit Deploy (Case 2 + 3)

### Step 13: Case 2 Deploy
- GitHub yujiyamane/streamlit-claude-health → Coolify
- health.yujiyamane.dev マッピング

### Step 14: Case 3 Deploy
- GitHub yujiyamane/lifeos-claude-dashboard → Coolify
- life.yujiyamane.dev マッピング

### Step 15: Verification
- 全ダッシュボード表示確認
- モバイルレスポンシブ確認

### TDD Checklist
```
tests/test_phase3_streamlit.sh
  ├── test_health_dashboard_200      # health.yujiyamane.dev 応答
  ├── test_life_dashboard_200        # life.yujiyamane.dev 応答
  ├── test_health_charts_render      # チャート描画確認
  └── test_life_charts_render        # チャート描画確認
```

---

## Phase 4: Portfolio Landing Page

### Step 16: Build Portfolio Site
- 静的HTML/CSS（Hugo or 手書き）
- 4つのCase紹介カード + リンク
- カラーパレット統一
- レスポンシブデザイン

### Step 17: Deploy
- GitHub yujiyamane/portfolio → Coolify
- yujiyamane.dev マッピング

### TDD Checklist
```
tests/test_phase4_portfolio.sh
  ├── test_portfolio_200             # yujiyamane.dev 応答
  ├── test_portfolio_links           # 4ダッシュボードリンク有効
  ├── test_portfolio_mobile          # モバイル表示
  └── test_portfolio_ssl             # SSL有効
```

---

## Phase 5: Operations + Monitoring + Docs

### Step 18: Health Checks
- Coolify: 各サービス自動再起動
- ディスク使用量アラート

### Step 19: Backup
- PostgreSQL日次 pg_dump → Oracle Object Storage
- Coolify設定バックアップ

### Step 20: Documentation
- infra リポジトリに全設定記録
- docs/architecture.md
- docs/runbook.md（障害対応手順）

### Step 21: Notion Update
- 98 SystemDev: Status → Done
- 各Phase完了日記録

---

## Resource Allocation (24GB RAM)

| Service | RAM |
|---------|-----|
| PostgreSQL | 4GB |
| Superset (web + worker + beat) | 4GB |
| Redis | 512MB |
| Streamlit x2 | 2GB |
| Coolify | 2GB |
| OS + Docker | 2GB |
| Claude Code (SSH時) | 2GB |
| Buffer | 7.5GB |
| **Total** | **24GB** |

---

## Cost

| Item | Annual |
|------|--------|
| Oracle Cloud Free | $0 |
| Cloudflare DNS/CDN | $0 |
| yujiyamane.dev domain | ~$13 |
| **Total** | **~$13/yr** |

---

## Related

| Item | Link |
|------|------|
| Case 4 Superset | yujiyamane/superset-claude-health |
| Case 2 Streamlit | yujiyamane/streamlit-claude-health |
| Case 3 Life OS | yujiyamane/lifeos-claude-dashboard |
| Notion SystemDev | DEV-XX Superset x Claude MCP Healthcare Dashboard |
