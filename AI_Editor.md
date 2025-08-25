# AIエディタ比較表（2025年8月時点）

対象: **Devin, Claude（Claude Code/IDE拡張）, Windsurf, GitHub Copilot, Cursor, Gemini Code Assist**  
前提: **ソフトウェア開発におけるAIエディタ利用**

---

## 1) モデル／性能の比較

| 製品 | 既定/選択可能なモデル | モデル周りの特徴 | 対応IDE/環境 | 備考 |
|---|---|---|---|---|
| **Windsurf** | 自社 **SWE-1**（SWE-1 / SWE-1-mini）、BYOKで Claude 4 Sonnet/Opus などを選択可 | モデル切替・BYOK対応。Cascadeでタスク分解・実行。API課金モードあり | 専用IDE（Windsurf） | Web/Docs検索、Memories & Rules、Workflows、MCPなどをIDEに統合 |
| **Cursor** | GPT-4.1 / o3-pro / Gemini 2.5 Pro / Claude Sonnet 4 など、＋独自Tabモデル | 「Tab」補完は独自モデル。エージェントやバックグラウンド実行、Bugbot、PR Index（Ultra） | VS Code系フォークIDE（Cursor） | プランにより使用量上限と利用可能モデルが拡張 |
| **GitHub Copilot** | GPT-4.1、Claude Sonnet 3.5（Free範囲）、Pro+で Gemini 2.5 Pro など | プランで利用可能モデルが増える。On-deviceモデルも実験中 | VS Code、JetBrains、Neovim、GitHub.com | GitHub PR/レビューに深く統合 |
| **Claude（Claude Code/IDE拡張）** | Claude Sonnet系（最新のTeam/Pro契約に準拠） | VS Code/JetBrains用の拡張「Claude Code」で利用 | VS Code、JetBrains | Claudeのサブスクプランに依存 |
| **Gemini Code Assist** | Google Gemini系 | 大規模リポジトリや企業ナレッジとの統合が特徴 | VS Code、JetBrainsなど | GCP/Workspaceと連携可能 |
| **Devin** | 複合AI（内部で複数モデルを活用） | 内蔵ブラウザ・端末・エディタで自律実行 | 専用クラウド環境 | チケット→計画→テスト→PRまで自動化 |

---

## 2) 機能比較（ソフトウェア開発の基本）

| 製品 | コード補完 | チャット/エージェント | リポジトリ横断理解 | Web/Docs検索 | ターミナル/実行 | MCP/外部ツール | コミット/PR支援 | チーム管理・監査 |
|---|---|---|---|---|---|---|---|---|
| **Windsurf** | ◯ | ◯（Cascade） | ◯（Index） | **◯** | ◯ | **◯** | ◯（AI Commit, Previews） | ◯（Teams/Enterprise） |
| **Cursor** | **◯（Cursor Tab）** | ◯（Agent/Background & Bugbot） | ◯（PR Index *Ultra*） | － | 差分適用 | － | **◯** | **◯（SSO, Usage, Billing）** |
| **GitHub Copilot** | ◯ | ◯（Chat/Agent） | ◯（GitHub連携） | － | IDE依存 | － | **◯（PRレビュー等）** | ◯（Business/Enterprise） |
| **Claude Code/IDE** | ◯ | ◯ | ◯ | － | ◯ | － | ◯（テスト/説明/提案） | ◯（Team/Enterprise） |
| **Gemini Code Assist** | ◯ | ◯ | **◯（企業ナレッジ連携）** | （GCP連携） | － | ◯ | ◯ | **◯（Enterprise機能）** |
| **Devin** | ◯ | **◯（自律）** | **◯（長期計画・学習）** | **◯（内蔵ブラウザ）** | **◯** | ◯ | **◯（PR作成/レビュー）** | **◯（Slack/チケ管・並列）** |

---

## 3) 料金（個人／チーム）

| 製品 | 個人プラン | チーム/企業プラン | メモ |
|---|---|---|---|
| **Windsurf** | Free $0 / Pro $15/月 | Teams $30/月, Enterprise $60/月 | 公式に明記 |
| **Cursor** | Hobby 無料 / Pro $20/月 / Ultra $200/月 | Teams $40/ユーザー/月, Enterpriseカスタム | UltraでPR Index等 |
| **GitHub Copilot** | Free / Pro $10/月 / Pro+ $39/月 | Business $21/月, Enterprise $39/月 | Pro+でGemini 2.5 Pro利用可 |
| **Claude Code** | Claude Pro/Maxに準拠 | Team/Enterprise契約に準拠 | IDE拡張はClaudeプラン依存 |
| **Gemini Code Assist** | $22.80/月（年契） or $27/月（月契） | $45/月（年契） or $54/月（月契） | Standard / Enterprise |
| **Devin** | Core：$20〜従量 | Team：$500/月〜（従量/席課金非限定） | AIエンジニア基盤 |

---

## 使い分けポイント（まとめ）

- **IDE一体型総合力** → *Windsurf / Cursor*  
- **GitHub中心の開発フロー** → *GitHub Copilot*  
- **モデル品質で選ぶ** → *Claude Code*  
- **企業ナレッジ/GCP統合** → *Gemini Code Assist*  
- **自律エージェント型開発** → *Devin*（チケット→PRまで自動化）

---

## 出典
- Windsurf Pricing: https://windsurf.com/pricing  
- Windsurf Docs (Models, Features): https://docs.windsurf.com/windsurf/models  
- Cursor Pricing/Models: https://cursor.com/pricing  
- GitHub Copilot Plans: https://gh.io/copilot/plans/pricing  
- Claude IDE/Plans: https://www.anthropic.com/claude/ide / https://www.anthropic.com/pricing  
- Gemini Code Assist Pricing: https://cloud.google.com/products/code-assist/pricing  
- Devin Pricing: https://devin.ai/pricing / Overview: https://cognition.ai/blog/introducing-devin
