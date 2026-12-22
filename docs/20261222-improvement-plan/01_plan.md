Ran list all fm-dev skill files
Analyzed SKILL.md:L1-68
Analyzed SKILL.md:L1-69
Analyzed SKILL.md:L1-81
Analyzed SKILL.md:L1-87
Analyzed SKILL.md:L1-40
Analyzed SKILL.md:L1-80
Analyzed SKILL.md:L1-30
Analyzed SKILL.md:L1-30
Analyzed SKILL.md:L1-30
Analyzed SKILL.md:L1-30
Analyzed SKILL.md:L1-30

ご指定の 3 点を軸にした `fm-dev-*` スキル群の改善プランをまとめました。**「中断・サーバー再起動時でも `90_status.md` から迷わず再開できる耐障害性」と「Lv.1/Lv.2/Lv.3 の責任分離・独立レビュー品質」を一切落とさずに**、トークン消費・手戻り・事務ノイズだけを削減する構成です。

---

## 改善プラン概要（3 本柱）

| 柱 | 解決する課題 | 主な変更対象 | 期待効果 |
| :--- | :--- | :--- | :--- |
| **1. Lv.3 向け短い共通契約の切り出し** | Lv.3 全員が毎回 515 行（`workflow-contract.md` 237 行＋`document-roles.md` 278 行）の leader 向け規則まで読み込むオーバーヘッド | 新設 `references/lv3-contract.md`、Lv.3 9 スキル、`fm-dev-plan` / `fm-dev-implement` | Lv.3 の初期読込量を **約 80% 削減**（515 行 → 約 80 行＋必要節のみ）、立ち上がり高速化 |
| **2. `90_status.md` 更新タイミング調整（再開性 100% 維持）** | 同一ターン内の二重更新（`planned`→`in_progress`）、返却時の履歴書き写し二度手間、`reviewer` による進行欄タイミング差のノイズ指摘 | `document-roles.md`、`workflow-contract.md`、`fm-dev-plan`、`fm-dev-implement`、`fm-dev-reviewer` | 障害再開の安全性を一切落とさず更新負荷と `RV-007` 型ノイズを削減 |
| **3. `fm-dev-architect` の機械検索全数棚卸し必須化** | 移設・IF 変更時の `test/`・モック追従漏れによる `PT-02b` / `RV-002` 型の後出し手戻り | `fm-dev-architect/SKILL.md`（補助整合: `fm-dev-taskplanner/SKILL.md`） | 実装・レビュー前の段階で `lib/` と `test/` の影響全数を確定し差し戻しを削減 |

---

## 柱 1: Lv.3 向けの短い共通契約（`references/lv3-contract.md` 新設）

### 1.1 方針
- [workflow-contract.md](file:///C:/Users/rero2/.agents/skills/fm-dev-process/references/workflow-contract.md)（Lv.1/Lv.2 制御の正本）と [document-roles.md](file:///C:/Users/rero2/.agents/skills/fm-dev-process/references/document-roles.md)（全工程の文書形式）は leader 用の正本として維持する。
- 新たに **`C:\Users\rero2\.agents\skills\fm-dev-process\references\lv3-contract.md`（目標 70〜90 行）** を作成し、Lv.3 専門役が共通で守るべき事項だけを凝縮する。

### 1.2 `lv3-contract.md` に含める最小要素
1. **役割と禁止事項（5 行）**: ネスト委譲禁止（他サブエージェントを起動しない）、`90_status.md` を直接書き換えない（反映材料を返却報告に含める）、担当外の工程制御・自己承認をしない、原則日本語（識別子・コード除く）。
2. **根拠と検証規律（10 行）**: 要求・必須確認は合意・既存仕様に根拠を置く（合意にない数値目標を新設しない）、未実行・skip・起動だけでの成功扱い禁止、ID の一意性確認、証跡は行番号ではなく `ファイルパス:"検索文字列アンカー"` で示す。
3. **Evidence class 定義表（7 行）**: `E1` / `E2` / `E3` / `E4` / `EX` の 5 行表＋モック境界 1 行。
4. **指摘レベル定義表（5 行）**: `Critical` / `Must-fix` / `Suggest`（`Acceptance` と別欄）。
5. **共通返却テンプレと語彙（15 行）**: `対象版 / REQ・WP`・`成果・変更`（`Implementer state`: `todo / in_progress / implemented / blocked`）・`Evidence class / Evidence`・`指摘レベル`・`未実施・未解決事項`・`Acceptance`（判定担当のみ: `pass / fail / unverified / human-pending`）・`再計画案`。
6. **必要時のみ参照する詳細節ポインタ（10 行）**:
   - `fm-dev-develop` / `fm-dev-tester`: デバッグ内側ループ・help 発火条件・4 行証跡 → `workflow-contract.md`「デバッグの内側ループとhelp・フロー後退」
   - `fm-dev-acceptance`: 環境宣言の独立照合 → `document-roles.md`「環境宣言」
   - `fm-dev-cheatsheet`: cheatsheet 配置・再利用条件 → `document-roles.md`「cheatsheet」
   - 文書作成担当（`requirement` / `architect` / `taskplanner` / `reviewer`）: 該当文書の担当表だけ参照 → `document-roles.md`「Full の文書 / Light の文書」
7. **再開時の省力ルール（3 行）**: 同一会話の既存サブエージェントを再開（`send_message` 等）する場合、既に読込済みの `SKILL.md` と `lv3-contract.md` の再読は不要とし、差分指示のみ実行する。

### 1.3 各スキル側の参照差し替え
- **Lv.3 全 9 スキル**（`requirement`, `cheatsheet`, `architect`, `taskplanner`, `reviewer`, `develop`, `tester`, `acceptance`, `release`）の冒頭参照先を `[共通プロンプト](../fm-dev-process/references/workflow-contract.md)` から **`[Lv.3 共通契約](../fm-dev-process/references/lv3-contract.md)`** へ切り替え、役固有で必要な場合だけ `workflow-contract.md` / `document-roles.md` の該当節名を明示する。
- **[fm-dev-plan/SKILL.md](file:///C:/Users/rero2/.agents/skills/fm-dev-plan/SKILL.md)**（L64）および **[fm-dev-implement/SKILL.md](file:///C:/Users/rero2/.agents/skills/fm-dev-implement/SKILL.md)**（L55）の「子 agent へ渡す必須指示」を、「対象役の `SKILL.md` と `lv3-contract.md`（および必要時のみ `document-roles.md` / `workflow-contract.md` の該当節）を読むよう明示する。同一子 agent 再開時は再読不要」へ更新する。

---

## 柱 2: `90_status.md` の更新タイミング調整（中断再開性 100% 維持）

### 2.1 絶対に維持するチェックポイント（変更禁止）
- **起動直後**: 子 agent の起動結果（実行参照 ID）を得たら直ちに `in_progress` として `90_status.md` を保存する。
- **回収直後**: 子 agent の返却結果を取得し、保存された成果物を照合したら直ちに `done`（または `failed` / `blocked`）と成果参照を `90_status.md` へ保存してから次へ進む。
- **失敗・中断・判断待ち・再計画・工程返却**: 従来どおり必ず `90_status.md` を保存してから停止・返却する。

### 2.2 削減する無駄とノイズ（3 点）
1. **起動前の「依頼予定（`planned`）」書き込みを任意化（事実上 1 回化）**
   - 対象: [document-roles.md](file:///C:/Users/rero2/.agents/skills/fm-dev-process/references/document-roles.md) L123（必須の更新タイミング表「子agentへの依頼」）、[fm-dev-plan/SKILL.md](file:///C:/Users/rero2/.agents/skills/fm-dev-plan/SKILL.md) L66、[fm-dev-implement/SKILL.md](file:///C:/Users/rero2/.agents/skills/fm-dev-implement/SKILL.md) L54〜56・L64。
   - 改訂内容:
     - 起動前の「開始条件・担当重複の確認」は必須のまま維持する。
     - ただし **起動前の `planned` 仮書きは必須とせず、起動成功直後に「対象作業・対応 REQ/WP・担当役・実行参照・`in_progress`」を 1 回で記録してよい**（起動前に落ちた場合は前作業が `done` のため未着手として安全に再開でき、起動失敗時はその場で `failed` / 原因を記録する）。
     - **並列起動（例: `PT-06A` ∥ `PT-06B` や並列 WP）では、同時起動した全件の実行参照が出揃った直後に 1 回まとめて記録してよい**。
2. **作業追跡表の履歴兼用（工程返却時の書き写し廃止）**
   - 対象: [document-roles.md](file:///C:/Users/rero2/.agents/skills/fm-dev-process/references/document-roles.md) L223〜234。
   - 改訂内容:
     - 計画中・実装中の作業追跡表に最初から **`対象版`** 列（または `担当役 / 実行参照 / 対象版` 列）を含め、**工程返却時は完了行をそのまま「完了履歴」節へ移動するだけ**（表形式のまま保持可・複数行テキストへの書き直し不要）とする。
     - これにより、途中中断しても常に履歴同等の情報がディスク上に残り、返却時の転記ミス・手間もなくなる。
3. **`fm-dev-reviewer` の指摘対象から `90_status.md` の進行中ステータス欄を除外**
   - 対象: [fm-dev-reviewer/SKILL.md](file:///C:/Users/rero2/.agents/skills/fm-dev-reviewer/SKILL.md) L18〜33・L74。
   - 改訂内容:
     - `90_status.md` は対象版・モード・未決履歴の参照専用とし、**「進行中作業のステータス更新ラグ（レビュー実行中に leader が更新中の進行欄）」はレビュー指摘対象外**と明記する。

---

## 柱 3: `fm-dev-architect` の機械検索による全数棚卸し必須化

### 3.1 `fm-dev-architect/SKILL.md` への追記内容
- 対象: [fm-dev-architect/SKILL.md](file:///C:/Users/rero2/.agents/skills/fm-dev-architect/SKILL.md) `## 行うこと`（L26 付近または L31 の前）に以下を必須チェックとして追加する：
  > **削除・移動・改名・IF 変更を伴う設計では、変更・削除するシンボル（クラス・関数・メソッド・フィールド・ファイル・パッケージ名）に対し、実装側（`lib/`・`src/` 等）とテスト側（`test/`・モック・fixture 等）の双方を機械検索（`git grep` 等）で全数棚卸しし、影響するファイル・モック実装・既存テスト追従先を漏れなく根拠付きで列挙してください。推測や一部ファイルの目視だけで影響範囲を確定しないでください。**
- 併せて `## 返却と終了` の `Evidence class / Evidence` に「機械検索した対象シンボルとヒット全数（`lib/` / `test/` 別）」を添えるよう 1 行補足する。

### 3.2 `fm-dev-taskplanner` との役割分担の明確化（重複修正の防止）
- 対象: [fm-dev-architect/SKILL.md](file:///C:/Users/rero2/.agents/skills/fm-dev-architect/SKILL.md) L49、[fm-dev-taskplanner/SKILL.md](file:///C:/Users/rero2/.agents/skills/fm-dev-taskplanner/SKILL.md) L33。
- 改訂内容:
  - `architect`（`40`/`42`）: 機械検索に基づく **「変更・移設・追従が必要な全ファイル／モック／テストの棚卸し結果（何を変えるか）」** を網羅する。
  - `taskplanner`（`41`）: `40`/`42` の棚卸し結果を入力とし、**「どの WP がどのファイルを排他所有し、どの順（Wave/Gate）で閉じるか」** を割り当てる（テスト一覧の詳細な説明を 40/42 と二重管理せず、差分・追加発見があれば leader へ戻す）。

---

## 変更対象ファイル一覧（全 13 ファイル）

| 区分 | ファイルパス | 変更内容 |
| :--- | :--- | :--- |
| **新規** | `C:\Users\rero2\.agents\skills\fm-dev-process\references\lv3-contract.md` | Lv.3 専門役向けの短い共通契約（約 70〜90 行） |
| **更新（参照・正本）** | `C:\Users\rero2\.agents\skills\fm-dev-process\references\workflow-contract.md` | `lv3-contract.md` への案内、90 の起動直後 1 回記録・並列バッチ記録との整合 |
| **更新（参照・正本）** | `C:\Users\rero2\.agents\skills\fm-dev-process\references\document-roles.md` | 90 更新タイミング表（`planned` 仮書き任意化・起動直後 1 回記録）、作業追跡表の履歴そのまま移動方式 |
| **更新（Lv.2）** | `C:\Users\rero2\.agents\skills\fm-dev-plan\SKILL.md` | Lv.3 へ `lv3-contract.md` 指定（再開時再読不要）、90 更新タイミング整合 |
| **更新（Lv.2）** | `C:\Users\rero2\.agents\skills\fm-dev-implement\SKILL.md` | 同上（Lv.3 へ `lv3-contract.md`＋必要節指定、90 更新タイミング整合） |
| **更新（Lv.3・柱 3 主対象）** | `C:\Users\rero2\.agents\skills\fm-dev-architect\SKILL.md` | 冒頭参照を `lv3-contract.md` 化＋**`lib/`・`test/` 機械検索全数棚卸しの必須チェック追記** |
| **更新（Lv.3・柱 2 対象）** | `C:\Users\rero2\.agents\skills\fm-dev-reviewer\SKILL.md` | 冒頭参照を `lv3-contract.md` 化＋`90_status.md` 進行中ステータス欄を指摘対象外と明記 |
| **更新（Lv.3・柱 3 補助）** | `C:\Users\rero2\.agents\skills\fm-dev-taskplanner\SKILL.md` | 冒頭参照を `lv3-contract.md` 化＋`40/42` 棚卸し結果との役割分担明記 |
| **更新（Lv.3 残り 6 役）** | `fm-dev-{requirement,cheatsheet,develop,tester,acceptance,release}/SKILL.md` | 冒頭参照を `lv3-contract.md` 化（`develop`/`tester`/`acceptance`/`cheatsheet` には該当詳細節ポインタのみ併記） |

---

## 適用手順と確認方法

1. **Step 1（共通契約と 90 規則）**: `lv3-contract.md` を新規作成し、`workflow-contract.md`・`document-roles.md` を更新して、語彙（`Evidence class` / `指摘レベル` / `Acceptance` / `Implementer state` / 工程結果語彙）に一切の乖離がないことを照合する。
2. **Step 2（Lv.2 leader 2 スキル）**: `fm-dev-plan/SKILL.md`・`fm-dev-implement/SKILL.md` の依頼手順と 90 更新手順を更新する。
3. **Step 3（Lv.3 9 スキル）**: `fm-dev-architect`（機械検索必須化）・`fm-dev-reviewer`（90 進行欄除外）・`fm-dev-taskplanner`・他 6 スキルの冒頭参照と該当節を更新する。
4. **Step 4（整合確認）**:
   - 全 12 スキルから `lv3-contract.md` / `workflow-contract.md` / `document-roles.md` への相対リンクが実在することを確認。
   - `lv3-contract.md` が 90 行以内に収まっていること、および `workflow-contract.md` の語彙表と完全一致していることを確認。
   - 90 の再開性チェック（起動直後・回収直後・中断時の保存必須が欠落していないこと）を確認。
