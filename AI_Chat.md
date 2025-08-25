|     項目 \ サービス名      |                   ChatGPT                    |                    Microsoft Copilot                    |                GitHub Copilot                |                 Gemini（Google）                  |                  Claude                  |
| -------------------------- | -------------------------------------------- | ------------------------------------------------------- | -------------------------------------------- | ------------------------------------------------- | ---------------------------------------- |
| **性能**                   |                                              |                                                         |                                              |                                                   |                                          |
| 代表モデル                 | GPT-4.1/GPT-4o/GPT-5 Chat                    | GPT-4.1/o3/GPT-5（preview）                             | GPT-4.1/GPT-4o                               | Gemini 2.5 Pro/2.0 Flash                          | Claude Sonnet 4/Opus 4.1                 |
| トークン上限               | ~1M（GPT-4.1）,128K（GPT-4o）, 400K（GPT-5） | 128K~400K                                               | 64K                                          | ~1M                                               | ~1M                                      |
| レスポンスタイム（目安）   | 数秒〜十数秒（4oはリアルタイム向け）         | 数秒〜十数秒（アプリ連携で体感高速）                    | IDE最適化で低遅延（補完は即時〜数秒）        | 数秒〜十数秒（Deep Researchは数分かかる場合あり） | 数秒〜十数秒（長文・思考モードはやや増） |
| **機能**                   |                                              |                                                         |                                              |                                                   |                                          |
| マルチモーダル             | あり（画像・音声・動画入出力対応）           | あり（画像・ファイル・アプリ文脈）                      | なし                                         | あり（画像・音声・動画・ファイル）                | あり（画像・ファイル・Artifacts）        |
| Web検索                    | あり（ChatGPT Search ※Bing）                 | あり（Bingグラウディング）                              | なし                                         | あり（Deep Research）                             | あり（検索ツール）                       |
| メモリ                     | あり（明示的に記憶のON/OFF管理）             | 部分対応（組織データやCopilot GPTs/ナレッジで文脈維持） | なし（リポジトリによる文脈）                 | あり（Saved info）                                | あり（Projects）                         |
| カスタムインストラクション | あり                                         | あり（Copilot Studio/Copilot GPTsで定義）               | あり（個人/リポジトリ/組織の単位で設定可能） | あり（Gemsで役割・指示を保存）                    | あり（システム指示/プロジェクト設定）    |
| **料金**                   |                                              |                                                         |                                              |                                                   |                                          |
| Freeプラン                 | あり                                         | なし（M365に付随）                                      | あり                                         | あり                                              | あり                                     |
| 有料プラン                 | Plus $20, Team $30, Enterprise 相談          | Copilot Pro $20, M365 Copilot $30                       | Pro $10, Business $19, Enterprise $39        | Pro $19.99, Ultra $249.99                         | Pro $20, Team $25, Enterprise 相談       |
|                            |                                              |                                                         |                                              |                                                   |                                          |

※GitHub Copilotの初期のモデルはOpenAI Codex（GitHub上のOSSコードをもとに学習したコーディング特化GPT-3系モデル）だったためコーディングを強いAIサービスという評価だったが、現在では汎用モデルを利用している。
※マルチモーダルやWeb検索の機能がないため、GitHub Copilotは他に比べると最新情報調査や設計には不向き。

OpenAI（ChatGPT）
- Models（GPT-4o 128K / 4.1 mini ~1M）: https://platform.openai.com/docs/models
- ChatGPT のブラウジング: https://help.openai.com/en/articles/10365807
- ChatGPT のメモリ: https://help.openai.com/en/articles/8041120
- ChatGPT Plus/Team: https://help.openai.com/en/articles/13032457 / https://openai.com/chatgpt

Microsoft Copilot
- モデル/文脈長（128K〜400K）: https://learn.microsoft.com/en-us/ai-builder/prompt-modelsettings
- Web 検索の仕組み（Bing グラウンディング）: https://support.microsoft.com/en-us/topic/94c45d32-1a77-4f82-8e05-58dfb9afac48
- Copilot プライバシー/ウェブ検索の扱い: https://learn.microsoft.com/en-us/copilot/microsoft-365/manage-public-web-access
- 価格（Copilot Pro / M365 Copilot）: https://www.microsoft.com/en-us/copilot/microsoft-copilot-pro / https://www.microsoft.com/en-us/microsoft-365/copilot

GitHub Copilot
- 対応モデル一覧: https://docs.github.com/en/copilot/reference/ai-models/supported-models
- カスタムインストラクション: https://docs.github.com/en/copilot/configure/response-customization/add-personal-instructions
- 料金プラン: https://github.com/github-copilot/pricing

Google Gemini
- 長文コンテキスト（1.5/2.x 系）: https://ai.google.dev/gemini-api/docs/long-context
- Deep Research 概要: https://gemini.google/overview/deep-research/
- Saved info / Gems（メモリ・指示）: https://support.google.com/gemini/answer/13991498 / https://support.google.com/gemini/answer/15146780
- 価格（Google AI Pro/Ultra）: https://gemini.google/subscriptions/  および https://one.google.com/about/google-ai-plans/

Anthropic Claude
- モデルとコンテキスト（~1M）: https://docs.anthropic.com/claude/docs/claude-thinking#think-mode-limits
- 価格（Pro/Team/Enterprise）: https://www.anthropic.com/pricing
- Projects（メモリ）: https://support.anthropic.com/en/articles/10170968
