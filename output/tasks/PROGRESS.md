# 進捗引き継ぎノート — Tadcap MVP(TEAM_PJM フルライフサイクル)

> **再開手順(セッションリミット等で中断した場合)**: 新しいセッションで次を入力するだけでよい。
> `.claude/teams/TEAM_PJM.md docs/requirements.md 再開。output/tasks/PROGRESS.md の「次にやること」から続行`
> PJM は §2 のフェーズ表で最初の未完了行を探し、成果物ファイルが既にあれば**作り直さず検証から**再開する。
> 各ステップ完了のたびに本ファイルを更新する(フェーズ表の状態列 + §4 ログ)。行の削除は禁止。

## 1. 現在の状態

| 項目 | 内容 |
| ---- | ---- |
| 最終更新 | 2026-11-14(v1.2.1: セキュリティ・サプライチェーン見直し + 週次依存更新 CI。結果は §4 の最新ログ) |
| 入力 | `docs/requirements.md`(要求メモ・ドラフト) |
| 承認モード | 通常(各ゲートで人間承認を待つ) / 実装モード: 逐次 |
| ブランチ | `main`(origin = https://github.com/froggugugugu/tadcap、push 済み)。リリースはタグ `v<版>` の push(`release.yml`) |
| スモークテスト | `npm run build && npm run test:run && cargo test --manifest-path src-tauri/Cargo.toml && cargo clippy --manifest-path src-tauri/Cargo.toml -- -D warnings && npm run e2e`(Bash では先頭に `. "$HOME/.cargo/env" &&`。e2e は T13 以降) |
| 実行順 | T01→T02→T03→T04→T05→T06→T07→**T15→T16**→T08→T09→T10→T11→T12→**T14→T13→T19**→T17→T18(ID は不変、T15/T16 を前倒し。E2E が履歴 UI も含められるよう T14 を先に) |
| タスク進捗 | MVP T01〜T34・KS・AM・QE すべて実装済み。自動検証 green(vitest 1127 / cargo 503 + doc 2 / e2e 115、2026-10-26)。人間待ち: 手動チェックリスト `testreport/manual/CHECKLIST_T18.md` 41 項目、QE-T24、AM-T24 |
| 既知の壊れている箇所 | なし(自動検証 green)/ Rust は Bash で先に `. "$HOME/.cargo/env"` が必要 / `docs/project.md` 等 4 ファイルは `docs/docs/` 配下(CLAUDE.md の `@docs/*.md` と `.claude/skills` の相対リンクが切れている。移すと `architecture.md`(約 46k トークン)が毎セッション読み込まれるため、移動と同時に CLAUDE.md の `@` を外す判断を人間に委ねる、2026-10-26) |

## 2. フェーズ表(状態列のみ更新)

状態: ⬜ 未着手 / 🔄 作業中 / ⏸ ゲート承認待ち / ✅ 承認済み / ⏭ スキップ

| Phase | 内容 | 担当 | 成果物 | 状態 |
| ----- | ---- | ---- | ------ | ---- |
| 0 | brainstorm(条件付) | アナリスト | — | ⏭(メモは半ページ超・非対象も明記。未決事項は PRD で【要確認】化) |
| 1 | PRD 生成 | アナリスト `/prd` | `output/prd/PRD_tadcap_mvp.md` | ✅(生成済み・11 セクション充足) |
| G1 | ゲート1: PRD 承認 | 人間 | — | ✅(2026-09-23 通過。PRD 反映済み・未解決【要確認】0) |
| 2 | アーキテクチャ設計 | アナリスト `/architecture` | `output/design/ARCH_tadcap_mvp.md` | ✅(384 行・16 セクション) |
| G2 | ゲート2: 設計承認 | 人間 | — | ✅(2026-09-23 通過。ARCH 反映済み・未解決【要確認】0) |
| 3 | タスク分解 | プランナー `/plan` | `output/tasks/TASK_tadcap_mvp.md` | ✅(T01〜T18、317 行) |
| G3 | ゲート3: タスク分解承認 | 人間 | — | ✅(2026-09-23 通過。lint=clippy のみスモークに追加 / CI なし / T15・T16 を T07 直後に前倒し) |
| 4 | 実装(逐次・1 タスクずつ) | 開発者 `/implementing-features` | `src/` `src-tauri/` + §1「タスク進捗」 | ✅(全 19 タスク実装済み・自動検証 green) |
| G4 | ゲート4: テスト全パス | 人間 | `testreport/manual/CHECKLIST_T18.md` | ⏸(手動確認 41 項目の結果待ち。v1.0.0 以降は記録上未完了のまま公開することを人間が了承) |
| 5 | 検証(review / security / legal / e2e / perf) | レビュアー・テスター | `output/reports/**` | 🔄(review/security/legal 完了 → 指摘修正 F1/F2 中。perf 未) |
| G5 | ゲート5: レポート承認 | 人間 | — | ⬜ |
| 6 | 完了報告 | PJM | — | ⬜ |

## 3. 次にやること(優先順)

**小さな編集機能(2026-10-10 タスク分解・同日ゲート 3 承認(`TASK_quick-edits.md` 末尾)。QE-T01〜T23・T25・T26 完了、残りは QE-T24 の実機確認)**: `output/tasks/TASK_quick-edits.md`(QE-T01〜T26、Phase 0〜7)。【要確認】6 件。推奨順 T01(人間の撮影を依頼)→ T02 → T03 → T06 → T07 → T04(T01 の判定後)→ T05 → T08 → T09 → T10 → T11 → T12 → T13 → T14 → T15 → T16 → T17 → T18 → T19 → T20 → T21 → T22 → T23 → T25 → T24(人間)→ T26。🚏 = T01・T24 は人間の実機操作

| ID | 内容 | 受け入れ条件(E2E / 実機で確認できる粒度) | passes |
| -- | ---- | ------------------------------------------ | ------ |
| QE-T01 | 撮影 PNG の pHYs の実機確認(人間の撮影あり) | 倍率 2 / 1 の画面・範囲 / ウィンドウで撮った PNG の pHYs の値と判定が `output/reports/quick-edits/PHYS_<日付>.md` にあり、撮った画像は削除済み | ⏳(倍率 2 の内蔵画面は確認済み `PHYS_2026-10-10.md`。倍率 1・対話撮影は QE-T24 で) |
| QE-T02 | 1 キー切替とツールボタンの名前 | A・R・O・T・M でツールが切り替わり、同じキーで外れ、⌘C・⌘Z を奪わず、テキスト入力中は文字が入る。ツールチップが `矢印(A)` の形 | ✅ |
| QE-T03 | ツールバーの 2 組・折り返し・既定の窓幅 | 幅 1080px で 1 段、800px で 2 段に折り返しボタンが隠れない。`tauri.conf.json` の差分は `width` の 1 行 | ✅ |
| QE-T04 | Rust: pHYs から倍率を読む | 72dpi → 1・144dpi → 2・無し/壊れ → `null` が撮影結果の `pixelRatio` に載る(cargo test) | ✅ |
| QE-T05 | Rust: `SettingsStore` と `get/set_shrink_copy` | ショートカットを変えても `shrinkCopy` が消えない。項目の無いファイルはオフ | ✅ |
| QE-T06 | 縮めた大きさと縮めた RGBA | 2 倍で幅・高さが半分(四捨五入・最小 1px)、倍率 1・不明は元の大きさ(Vitest) | ✅ |
| QE-T07 | IPC: `pixelRatio` の型と縮めてコピーの取得・変更 | 不正な倍率は `null`、取得の失敗はオフ(Vitest) | ✅ |
| QE-T08 | 倍率の受け渡しとコピーの全経路で縮める | 設定オン × 倍率 2 で ⌘C・ボタン・撮った直後の自動コピーが半分、履歴・表示は元の大きさ(E2E) | ✅ |
| QE-T09 | 設定画面「コピーを等倍に縮める」 | オン/オフで次のコピーの大きさが変わり、保存失敗でチェックが戻る。再読み込みで保たれる(E2E) | ✅ |
| QE-T10 | スタンプの寸法・記号の色・番号・描画(純粋関数) | 直径が UI §2.3 の例と一致、黄・橙・緑で黒い記号、番号は置いた順で記号を数えない(Vitest) | ✅ |
| QE-T11 | スタンプをオブジェクトに加え、上限の焼き込みを変える | 番号スタンプは焼き込まれず、焼き込めないとき 51 個目は追加されない(Vitest) | ✅ |
| QE-T12 | スタンプを描く・置く・選ぶ、上限の通知 | N でスタンプツール、クリックで番号が置かれ、上限で「注釈は 50 個までです。…」のトースト | ✅ |
| QE-T13 | スタンプの種類の選択・E2E・見た目 | 3 つ置く → 2 番目を消すと 1・2 → ⌘Z で 1・2・3、記号は番号を増やさない(E2E) | ✅ |
| QE-T14 | `spotlightShadeRects()`(純粋関数) | 返す矩形が互いに重ならず、面積の和が画像 − 穴の和と一致(性質テスト) | ✅ |
| QE-T15 | 穴をオブジェクトに加え、合成に暗さの段 | 塗りは 1 回で注釈より前、穴は焼き込まれない(Vitest) | ✅ |
| QE-T16 | スポットライトのツール・E2E・見た目 | 穴 2 つ(重なり)でコピーの画素が穴の中は元のまま・外は 1 段階・穴の外の矢印は明るい(E2E) | ✅ |
| QE-T17 | 注釈の大きさを `shapeStyleDiagonal()` から決める(下準備) | `styleBasis` 無しで既存と同じ値・既存の見た目の E2E が緑 | ✅ |
| QE-T18 | モザイクの粗さを `captureSize` で決める | ベースの大きさが変わってもブロックの大きさが変わらない(Vitest) | ✅ |
| QE-T19 | `crop.ts` とはみ出した注釈の移動 | 範囲の整数化・0 と全体で何もしない・完全に外の注釈は消す計画(Vitest) | ✅ |
| QE-T20 | `crop` コマンドと `applyCrop()` | 1 回の undo で大きさ・位置・消えた注釈が戻り、トリミングより前の手も続けて戻せる(Vitest) | ✅ |
| QE-T21 | `cropSession` とトリミングツール | C でツール、ドラッグ・8 ハンドルで範囲、Enter で確定、Esc でやめる | ✅ |
| QE-T22 | 確定・やめるの帯と結線 | 帯に寸法、範囲の指定中の ⌘Z は指定をやめるだけ、画像の差し替えで範囲が消える | ✅ |
| QE-T23 | トリミングの E2E・組み合わせ・docs | `e2e/crop.spec.ts` の全シナリオ(確定・取り消し・確定前の ⌘C・自動マスキング中・履歴の切替・縮めてコピー)が緑 | ✅ |
| QE-T24 | 実機確認(人間の操作あり) | 撮る → 番号 → 切る → 穴 → コピー → 他のアプリへ貼る が Tadcap だけでできた記録(縮めてコピーのオン/オフ)、暗さの決定 | ❌ |
| QE-T25 | `/security-scan`・`/review-sweep` | Critical/High・MUST が 0(または修正タスクを追加)、依存・権限の差分 0、`tauri.conf.json` は `width` だけ | ✅ |
| QE-T26 | README・紹介ページ・ADR・ARCH・docs の仕上げ | 4 機能とキーの一覧が載り、紹介ページの表示崩れなし | ✅(README・紹介ページ 2026-10-10、ADR-002・ARCH §17・docs 2026-10-26) |

**機密情報の自動マスキング(2026-10-09 ゲート 3 承認済み。AM-T01〜T23・T25・T26 完了、AM-T24 は実機の手動確認待ち → その後リリース)**: `output/tasks/TASK_auto-masking.md`(AM-T01〜T26)。【要確認】7 件。推奨順 T01→T03→T04→T05→T02→T06→T07→T08→T09→T11→T10→T20→T12→T13→T14→T15→T16→T17→T18→T19→T21→T22→T23→T24→T25→T26。🚏 = T01・T20・T19・T23 の後に人間の承認

| ID | 内容 | 受け入れ条件(E2E / 実機で確認できる粒度) | passes |
| -- | ---- | ------------------------------------------ | ------ |
| AM-T01 | 辞書の出典・ライセンス確認(`/legal-check`) | 姓・ローマ字の姓名・都道府県の出典・ライセンス・再配布可否・表示義務が報告書にあり、人間が承認 | ✅ |
| AM-T02 | UI 仕様の確定(`/ui-ux-design`) | ボタン・結果パネル・印の色・文言が決まり、文言に保証の表現が無い | ✅ |
| AM-T03 | 依存の追加と供給経路の確認 | `Cargo.lock` で増えるパッケージが `objc2-vision` 1 件だけ・`default-features = false`・脆弱性 0 件の証拠が報告書にある | ✅ |
| AM-T04 | Rust の masking 基盤(型・PNG 検証・正規化・UTF-16 位置) | `cargo test masking::` が緑、`SensitiveText` の Debug が伏せ字 | ✅ |
| AM-T05 | 評価用画像セットと生成スクリプト | `npm run mask:fixtures` で 20 枚以上と `truth.json` ができ、自己検査が通る。npm の依存は増えない | ✅ |
| AM-T06 | 候補の状態ストア `maskSession` | 古い token・別の画像の結果を捨て、外す/戻すができる(Vitest) | ✅ |
| AM-T07 | `applyBaseEdits` / `pixelateRect` | 複数矩形が 1 手になり、重なっていても 1 回の undo で元の画素に戻る(Vitest) | ✅ |
| AM-T08 | IPC ラッパー `textScan.ts` | 不正な応答を 1 件でも含めば全体を失敗にする(Vitest) | ✅ |
| AM-T09 | 座標と行の幾何 | 余白・画像内への収め・重複除去・右隣の観測の対応付けが緑(cargo test) | ✅ |
| AM-T10 | Vision の呼び出し `ocr.rs` | 実機の `--ignored` テストで評価画像の行と部分範囲の領域が取れる | ✅ |
| AM-T11 | 検出の基盤と連絡先(メール・電話・郵便番号) | 境界値テストが緑、検出が Vision に依存しない | ✅ |
| AM-T12 | 候補の印 `maskOverlay.ts` | 印が % 配置で、種類・外した状態を `aria-*` で示す | ✅ |
| AM-T13 | 確認中の操作制限 | 確認中はツール・⌘Z・⇧⌘Z・⌘⇧F・⌘⇧B・Delete が効かず、⌘C は効く | ✅ |
| AM-T14 | 認証情報の検出 | トークン・長いランダム列・手がかり語の値・URL の `?` 以降の境界値テストが緑 | ✅ |
| AM-T15 | `autoMask.ts` と `main.ts` の結線 | ボタン・⌘⇧M で開始、処理中表示、結果パネル、まとめてモザイク、画像切替で破棄 | ✅ |
| AM-T16 | 金額・口座と手がかり語付きの番号 | Luhn・4 桁×4 組・通貨付きの金額・口座・番号の境界値テストが緑 | ✅ |
| AM-T17 | E2E と見た目の確認 | `e2e/auto-mask.spec.ts` の全シナリオ(外す→一括→⌘Z→⇧⌘Z、⌘C に印なし、処理中の切替、二重実行、0 件、失敗)が緑 | ✅ |
| AM-T18 | `scan()` の統合と `scan_sensitive_text` | 実機で評価画像から候補が返り、戻り値に文字列が無い。`allow(dead_code)` を外した | ✅ |
| AM-T19 | 評価ハーネスと形が決まっているものの計測 | 細分ごとに 95% 以上(番号は 70%)、結果を `output/reports/masking/` に記録 | ✅ |
| AM-T20 | 辞書データの準備と同梱前の `/security-scan` | 不可視文字 0・件数・SHA-256 の記録があり、Critical/High 0、人間が承認 | ✅ |
| AM-T21 | 辞書の同梱と人名の検出 | 同梱ファイルの SHA-256 が承認時と一致、`THIRD_PARTY_NOTICES.md` に追記 | ✅ |
| AM-T22 | 会社名と住所の検出 | 会社の種類・都道府県で始まる行の境界値テストが緑 | ✅ |
| AM-T23 | 固有名詞の計測・調整 | 人名(日・英)・会社名・住所が 70% 以上、形が決まっているものは 95% を維持 | ✅ |
| AM-T24 | 実機計測と手動確認 | フル HD で中央値・最大値 3 秒以内、処理中の通信 0、macOS 14・実クリップボードの結果を記録 | ⏳(自動部分は完了: `latency-summary.mjs` の `scan_ms` 対応・`CHECKLIST_T18.md` §13。実機の計測・`nettop`・macOS 14・実クリップボードの手動確認は未実施) |
| AM-T25 | 機能全体の `/security-scan`・`/review-sweep` | Critical/High・MUST が 0(または修正タスクを追加)、CSP・権限の差分 0 | ✅ |
| AM-T26 | 文言・README・紹介ページ・ADR・docs | 保証の表現が 0 件、紹介ページの表示崩れなし | ✅ |

**キャプチャのショートカット変更(2026-10-08 承認・実装済み)**: `output/tasks/PLAN_capture_shortcut_settings.md`。【要確認】6 件はすべて推奨案で決定。実機での確認(`testreport/manual/CHECKLIST_T18.md` #42〜#47)待ちの行は ⏳

| ID | 内容 | 受け入れ条件(E2E / 実機で確認できる粒度) | passes |
| -- | ---- | ------------------------------------------ | ------ |
| KS-T1 | 設定ファイルの読込・保存 | 保存 → 再起動でキーが残る。壊れたファイルでも既定キーで起動する | ⏳(自動 green・再起動での確認は実機 #44) |
| KS-T2 | キー入力 → accelerator / 表示ラベルの純粋関数 | ⌘⌥K を押すと `⌘⌥K` と表示、修飾キーなしは理由付きで拒否 | ✅ |
| KS-T3 | 設定 IPC ラッパー | 4 コマンドと `settings://open` をモック経由で呼べる | ✅ |
| KS-T4 | Rust のキー変更機構(検証・巻き戻し・記録中無視・起動時登録) | 登録失敗時に元のキーでキャプチャできる | ⏳(自動 green・OS 登録は実機 #43・#45・#46) |
| KS-T5 | 設定モーダル・表記追従 | モーダルで記録・既定に戻す・エラー表示ができ、裏のエディタが ⌘Z 等で変わらない | ✅ |
| KS-T6 | トレイ / アプリメニューの「設定…」 | どちらからでもエディタ上にモーダルが 1 つだけ開く | ⏳(ID 判定は自動 green・メニューは実機 #42) |
| KS-T7 | main.ts / index.html の結線 | ツールチップと空状態が選んだキーで表示される | ✅ |
| KS-T8 | E2E(`e2e/shortcut-settings.spec.ts`) | 設定フロー 6 シナリオが green | ✅ |
| KS-T9 | docs・README・紹介ページ・手動確認項目 | 「キー変更機能は現在ありません」の記述が無い | ✅ |

**B1 ✅(②〜⑤ 人間確認 OK)/ B2 ✅(人間の実機確認 OK)/ F1 ✅ / 追加機能の PRD・ARCH 改訂 ✅(FR-006 改訂・FR-007/011〜014)→ 人間確認 ✅(#9〜12 すべて推奨)→ タスク分解 ✅(T20〜T30)→ **T20〜T24 ✅ / T25 ✅ / 矢印の太さ調整 ✅(人間の見た目確認待ち)/ T26 ✅ / **T31 ✅・T27 ✅(いずれも人間の実機確認待ち)→ T28 ✅・T29 ✅ → T30 ✅。**追加機能の実装完了 → ゲート4(人間の実機確認 41 項目)待ち**(人間要望: 矢印をもっと太くインパクトある形に。終点胴幅 2000px 画像で 20px 前後、大きめ矢じり、薄いドロップシャドウ → T25 担当に追加)→ T24→…→T30 は逐次**

**追加要望(2026-09-24)**: メニューバー常駐アイコンをモノクロのオタマジャクシ形に(macOS テンプレート画像)→ ✅ 実装済み(`src-tauri/icons/tray/tadpole@2x.png` をテンプレート画像で表示。プレビュー `output/reports/ui/tray-icon-preview.png`)、人間の実機確認待ち → 足 2 本を追加済み(プレビュー更新、PJM 目視では 18pt で足 1 本に見える可能性あり → 人間の判断待ち)

**追加機能の人間決定(2026-09-24)**: ①矢印を始点から終点へ徐々に太くなるテーパー形状に ②矩形枠 ③円(楕円)枠 ④テキスト挿入(フォントサイズは小・中・大の 3 段階を一括指定、解像度から実寸算出)⑤色の一括指定(プリセット色見本+ macOS カラーピッカー)⑥取り消し Cmd+Z。注釈は焼き込みのまま(色・サイズ変更はこれから描くものにだけ効く)。F-06b(枠・テキスト)を MVP に昇格

0. **使用率ガード(2026-09-24 19:20 人間指示で停止。Pro 契約に切替)**: 以下は参考記録。 5h 使用率が 95% 以上なら新しい subagent を起動せず、リセット(0%)まで待つ。確認元 `~/.claude/vscode-claude-status-cache.json` の `utilization5h`。監視スクリプト: セッションの scratchpad の `usage-watch.sh` v2(セッションが切り替わったら新しい scratchpad にコピーして再起動)(人間指定: 3 分間隔・しきい値 95%。安全策として次回予測 98% 以上でも PAUSE。v1 の 15 分間隔では 91%→100% に飛び検知が間に合わなかった)

1. G4 — 人間が `testreport/manual/CHECKLIST_T18.md` を実施。fail 項目があれば 1 件ずつ開発者に修正させ、スモーク(e2e 含む)緑を確認
2. G4 で人間に確認: 履歴上限 50 件【仮定】/ DMG 生成の要否 / コミット方針 / T19 新 UI の好み
3. Phase 5 指摘修正(並行、ファイル非重複):
   - **F1(フロント)✅ 完了**: review MUST-1(ドラッグ中の Canvas 差し替えで古いスナップショットに焼き込み)/ MUST-2(履歴連続クリックの競合で誤上書き)/ SHOULD-2(新規キャプチャ到着時に直前の編集を履歴へ保存)/ SHOULD-3(sidebar のテスト)/ SHOULD-4(main.ts の握りつぶし)。docs 更新は F1 のみ
   - **F2(Rust)✅ 完了**: security HIGH(`write_image_fallback` の checked 演算+上限)/ review SHOULD-4(tray.rs のエラーログ)/ SHOULD-5(未使用 greet 削除)/ `.gitignore` に `.env*`
   - **人間決定(2026-09-24)**: 一時キャプチャファイルは自動削除(起動時と終了時に `tadcap-captures/` を空にする)。ARCH §12 の「MVP 未クリーンアップ」を改訂。実装は F2 に追加
   - 見送り: review SHOULD-1(多重起動で無視された要求のフィードバック)は Rust/TS 双方の変更が要り効果小 → MVP 後 / legal の NOTICE・cargo-deny・Info.plist 確認は公開準備タスクへ
   - review MUST-3(手動チェックリスト未実施)は G4 の人間作業そのもの
4. 修正完了後 performance 計測 → ゲート5

**ゲート2 決定(2026-09-23 人間回答)**: #1 権限チェックは自前 FFI(CGPreflight/CGRequestScreenCaptureAccess)、設定画面は既存 opener で開く / #2 Capture.kind は常に range / #3 fallback は arboard / #4 E2E は Playwright+IPC モック、実機確認は手動チェックリスト

**ゲート1 決定(2026-09-23 人間回答)**: #1 保存機能なし / #2 B案: capture を trait で抽象化し差し替え可能に、SCK 移行は Phase 4 の起動レイテンシ実測で判断 /
#3 編集後画像を保持・再読込 / #4 モザイクのみ / #5 200ms 未満 / #6 B案(PJM 推奨): アプリ内で権限を事前確認し「システム設定を開く」導線 /
#7 F-04 を MVP に含める(既定キー Cmd+Shift+2 等の空きキー、変更 UI は MVP 外) / #8 ライトテーマ固定 / 追加: F-08 メニューバー常駐も MVP に含める(Dock アイコンは非表示で確定)

## 4. セッションログ(新しいものを上に)

### 2026-12-10 — 週次依存更新 CI の失敗(11/30・12/7)を直し、PR チェックと脆弱性通知を足す

- **状況**: weekly-deps は 11/16・11/23 に成功(v1.2.2・v1.2.3 のタグまで自動)。11/30・12/7 は `cargo-cooldown` が若い版を戻せず exit 1 で停止(11/30: tauri 系 12 クレートが同時公開で相互に版固定 / 12/7: `pin-project-lite` 0.2.7〜0.2.18 が全て yank され 0.2.19 だけが残った)。止まると監査も npm 更新も走らない
- **対応**: `scripts/cargo-cooldown.mjs` に `--baseline=<更新前の Cargo.lock>`。戻せない版は更新前の版へ退避(yank 済みでも `--precise` で戻せる)、それも無理なら Cargo.lock を丸ごと据え置き `::warning` を出して exit 0。未確認の若い版は残さない方針は維持。`weekly-deps.yml` が更新前の Cargo.lock を渡す / PR 用 `.github/workflows/ci.yml`(監査 + release.yml と同じチェック、読取専用)を追加
- **人間の決定**: 公開は release 環境の手動承認のまま / Dependabot alerts と security updates を有効化 / push して weekly-deps を手動実行
- **検証**: `npm run test:scripts` 7 pass / actionlint 指摘 0 / 実依存で `--days=9`(pin-project-lite 0.2.19 → 0.2.17 へ退避)と、細工した baseline(丸ごと据え置き、内容一致・exit 0)を確認
- **手動実行の結果**: 1 回目(run 48522287664)は退避処理を通過後、tauri 2.13 の `icon_as_template` 非推奨で `clippy -D warnings` が失敗 → `src-tauri/src/tray.rs` に `#[allow(deprecated)]`(2.12 / 2.13 の両方で通る。`icon_templated` への移行は未着手)。2 回目(run 48524205482)は成功し v1.2.4 を作成: cookie 0.18.3(RUSTSEC-2026-0594)・serde_json 1.0.157(RUSTSEC-2026-0649/0650/0659)・tauri 2.13.0。止まっていた 2 週間、main の Cargo.lock はこれらの既知の脆弱性を含んでいた。更新後の `cargo audit` は脆弱性 0(警告 4 件は許容済み)
- **Dependabot**: 有効化直後に PR #1(setup-node 7.2.0)・#2(cookie 0.18.3、v1.2.4 で解消済み)が開いた。アラートは cookie と glib(GHSA-wrw7-89jp-8q8g)
- **申し送り**: v1.2.2〜v1.2.4 の release 実行が承認待ちのまま(未承認の実行は 30 日で失効)。`pin-project-lite` の一斉 yank の理由は未確認

### 2026-11-14 — v1.2.1: セキュリティ・サプライチェーンの見直しと週次の依存更新 CI

- **人間の指示**: セキュリティ・サプライチェーン(CVE・最新/安定版)の観点で包括的に見直して対応し、リビルド・プッシュ。週 1 回チェックしてビルド&プッシュする CI を構築。人間の回答: 最新の適用は 7 日のクールダウンを入れる / 更新があれば自動リリース
- **監査結果**: npm audit 0・`npm audit signatures` 45 署名 + 26 attestation 検証 OK。`cargo audit`(cargo-audit 0.23.0 を `--locked` で導入)は脆弱性 0。警告は `rustix` unsound(1.1.6 で解消)・`async-executor` yanked(解消)と、macOS の依存木に無い Linux 専用の gtk/zbus 系 5 件(unmaintained/unsound、上流待ち)。fresh context の security-reviewer(v1.1.0→v1.2.0 差分)は Critical/High/Medium 0・LOW 1(既存の一時ディレクトリに 0o700 が効かない)
- **対応**: 依存を範囲内で更新し 7 日クールダウンを適用(Cargo は `scripts/cargo-cooldown.mjs` で 18 クレートを戻した。npm は `--min-release-age=7`、Playwright 1.65.0・Vite 8.3.6・Vitest 5.1.0)。TypeScript 7 はメジャーなので 6.0.3 に据え置き / LOW の修正(既存ディレクトリも確かめ、緩ければ締め直し・他ユーザー所有やリンクなら拒否)/ CSP に `object-src 'none'`・`base-uri 'none'`・`form-action 'none'`、`withGlobalTauri: false`(フロントは `@tauri-apps/api` の import のみで `window.__TAURI__` 未使用)/ Actions の SHA ピンを setup-node v7.1.0・upload-artifact v7.0.2・download-artifact v8.0.2 へ
- **週次 CI**: `.github/workflows/weekly-deps.yml`(月曜 03:17 UTC)。update ジョブ(読取専用・secrets なし)→ publish ジョブ(リポジトリのコードを実行せず、パッチが lockfile・ライセンス一覧・版の行だけか、npm/crates.io 以外の取得元が無いかを検証して main + タグを push、`release.yml`・`pages.yml` を dispatch)。`release.yml` に `workflow_dispatch` を追加(v* タグ以外では build しない)。Actions は `.github/dependabot.yml`(7 日クールダウンの PR)。actionlint 1.7.12 で weekly-deps は指摘 0(release.yml の既存 SC2046 は意図的)
- **検証**: build 0 / vitest 1127 / test:scripts 6 / cargo test 506 + doc 2 / clippy 0 / licenses:check OK / e2e 115(Playwright 1.65 用 chromium を導入後)。`tauri build --bundles app` 成功、実アプリ起動で画面描画・一時ディレクトリ `drwx------` を確認
- **公開(2026-11-14)**: main push(`0fbc625`)→ `v1.2.1` タグ push → 人間が `release` を承認 → run 43560981932 は build / publish とも success。Release https://github.com/froggugugugu/tadcap/releases/tag/v1.2.1(05:38 UTC 公開、draft / pre-release ではない)に `Tadcap-1.2.1-arm64.dmg`(3,440,380 B、sha256 `52cb84f9…`)と `.zip`(3,127,171 B、sha256 `37a5d1a0…`)。手元でダウンロードして `stapler validate` が両方とも成功、`spctl` が DMG・zip 内の app とも「source=Notarized Developer ID」、`codesign --verify --deep --strict` OK、版 1.2.1 を確認。pages も success
- **未完了 / 申し送り**: 週次 CI(weekly-deps)の初回実行結果の確認 / 手元の `/Applications/Tadcap.app` は 0.4.0(入れ直しは人間)

### 2026-10-26 — v1.2.0: 実装の見直し・補完・依存更新・リリース

- **人間の指示**: 現在の実装を見直して補完できる所を補完し、マイナーバージョンを上げてデプロイまで
- **見直し**: fresh context のレビュー subagent 3 本(フロント / Rust / ドキュメント)。MUST 0、SHOULD はフロント 4・Rust 7、ドキュメントの誤記 11 件。実装後にリリース前レビュー 1 本(MUST: Esc の終了コードの仮定 → stderr の有無でも判定するよう修正 / SHOULD: ドラッグ中の矢印キー・選択中のボタン上 Enter → 修正)
- **補完(コミット)**: `build:` 依存を範囲内で更新(Tauri 2.12.5・プラグイン・Playwright 1.64.1・Vite 8.3.5。npm audit 0・署名検証 OK・OSV は macOS の依存木に無い Linux 系 5 件のみ)/ `fix:` Rust 5 件(撮影失敗の通知・絶対パス起動・設定の緩い読み込み・記録中フラグのリセット・一時ディレクトリ 0o700・最前面アプリ ID をリリースでは出さない)/ `fix:` フロント 4 件(画像なしのツール無効・フォーカス中ボタンの Enter・マスキング中の帯・キャプチャ失敗のトースト)/ `feat:` 数字キー 1〜6 で色・矢印キーで注釈の移動(⇧ で 10px)/ `docs:` QE-T26 の仕上げ(ADR-002 実装後記録・ARCH_quick-edits §17・ARCH_tadcap_mvp §17・IPC/テスト/構成の抜け・PROGRESS/TASK の鮮度)
- **検証**: build 0 / vitest 1127 / cargo test 503 + doc 2 / clippy 0 / licenses:check OK / e2e 115(すべて green、`--locked`)。コミット: build 1・fix 4・feat 1・docs 1・chore 1(v1.1.0 → v1.2.0)
- **デプロイ(2026-10-30 タグ push → 2026-11-01 承認)**: main push(HEAD `ffee5a1`)→ `v1.2.0` タグ push。`pages.yml`(run 41006102286)は success。`release.yml`(run 41006103608、https://github.com/froggugugugu/tadcap/actions/runs/41006103608)は Environment `release` の必須レビュアー承認待ち(2026-10-31 17:00 時点で約 36 時間 waiting。AI は承認しない)。人間が Actions の「Review deployments」で `release` を承認すると build/publish job が DMG / zip を署名・公証して Release `v1.2.0` を作る。承認後に成果物(DMG / zip、Notarized)と job の成功を確認して本ノートに追記する
- **公開(2026-11-01)**: 人間が 18:01 JST に `release` を承認 → run 41006103608 は build / publish とも success(18:16 JST 完了)。Release https://github.com/froggugugugu/tadcap/releases/tag/v1.2.0(2026-11-01 09:06 UTC 公開、draft / pre-release ではない)に `Tadcap-1.2.0-arm64.dmg`(3,421,681 B、sha256 `fef2b3b2…3ac2`)と `Tadcap-1.2.0-arm64.zip`(3,107,616 B、sha256 `4a6fb262…e51b`)。手元でダウンロードして `xcrun stapler validate` が両方とも「The validate action worked!」、`spctl -a -t open --context context:primary-signature`(DMG)と `spctl -a -vv`(zip 内の `Tadcap.app`)が「accepted / source=Notarized Developer ID」、`Info.plist` の `CFBundleShortVersionString` = 1.2.0 を確認。リリースノートは `--generate-notes` の既定(PR が無いので Full Changelog の比較リンクのみ。v1.1.0 と同じ)。紹介ページは `pages.yml` が ffee5a1・d1cac18 とも success
- **人間の判断待ち(未着手)**: `panic = "abort"` の是非 / 起動中に溜まる一時 PNG の間引き / 単一起動の保証(依存追加)/ ~~capabilities・CSP(`base-uri`/`form-action`)・`withGlobalTauri` の絞り込み~~(2026-11-14 v1.2.1 で対応)/ `MACOSX_DEPLOYMENT_TARGET` 未指定 / `docs/docs/` の移動と CLAUDE.md の `@` import / git-conventions.md の「Release Please」記述と実態(手作業の版上げ)の不一致 / 全画面キャプチャ(PRD F-03)・遅延撮影などの機能追加
- **実機確認待ち**: QE-T24(新ツール一通り・縮めてコピー・倍率 1 の外部画面・日本語入力オンのキー切替)/ 記録中フラグのリセット(設定モーダルで記録中に再読込 → ⌘⇧2 で撮れる)/ `$TMPDIR/tadcap-captures` が `drwx------` / 新しいキー(1〜6・矢印) / **Esc キャンセル時の `screencapture -i` の終了コード**(端末で `screencapture -i /tmp/x.png; echo $?` → Esc。判定は stderr の有無も見るので 0 でも非 0 でも動くが、記録を残す)/ 設定モーダルで記録中にウィンドウを閉じて再表示したとき、記録中の表示が解除されているか

### 2026-10-10 — v1.1.0 公開・紹介ページ刷新・QE-T23/T25 完了

- **v1.1.0**: 公証付きで公開(DMG・zip とも Notarized を確認)。紹介ページと README を作り直して公開(QE-T26 の README・紹介ページ分)
- **QE-T25**: セキュリティ Critical/High/Medium 0・レビュー MUST 0。SHOULD-1(穴がすべて範囲外ならトリミングで暗さが消える)は人間の決定で現状を仕様とした。他社製品名 2 か所を一般名に
- **QE-T23**: トリミングの組み合わせ E2E 7 件(e2e 全体 103 件 pass)と docs を反映。不具合なし
- **残り**: QE-T24(実機確認。人間が出先で: 新ツール一通り・縮めてコピー・倍率 1 の外部画面・日本語入力オンでのキー切替 → 確認できたら紹介ページに日本語入力の記述を戻す)/ QE-T26 の ADR-002・ARCH §17 相当の仕上げ

### 2026-10-10 — 小さな編集機能(QE)の実装と v1.1.0

- **実装済み(コミット済み)**: QE-T01〜T22(1 キー切替・縮めてコピー・スタンプ・スポットライト・トリミング)。各タスクで vitest / e2e / cargo / build を通してコミット。最終: vitest 1045・e2e 96・cargo 487・依存の追加 0
- **人間の決定**: 実機確認(QE-T24)はリリース後に人間が出先で行う。セマンティックバージョニングで v1.1.0(新機能・後方互換)としてリリース
- **未完了**: QE-T23(トリミングの組み合わせ E2E・見た目・docs。起動が自動許可の判定で止まった)/ QE-T24(実機)/ QE-T25(セキュリティ確認・レビュー)/ QE-T26(README・紹介ページ・docs の仕上げ。小さな編集機能はまだ README・紹介ページに載っていない)
- **申し送り**: 自動許可の判定で subagent の起動が止まることがある(人間がタスク名を挙げて指示すると通ることが多い)

### 2026-10-10 — 小さな編集機能のタスク分解(`/plan`)

- **成果物**: `output/tasks/TASK_quick-edits.md`(QE-T01〜T26、Phase 0〜7)。ソース変更なし
- **入力**: `output/prd/PRD_quick-edits.md`・`output/design/ARCH_quick-edits.md`・`output/design/UI_quick-edits.md`(いずれも承認済み)・`output/design/ADR_002_crop-undo-and-style-basis.md`
- **組み込んだ条件**: 最初のタスクは pHYs の実機確認(QE-T01。人間の撮影手順と、チャンクを直接読む解析スクリプトを明記)/ PRD の Phase 順(1 キー切替 → 縮めてコピー → スタンプ → スポットライト → トリミング → 実機確認)/ 1 タスク 1 セッション・TDD・各タスクに検証コマンドと受け入れ基準 / 依存の差分 0 を毎タスク `NODEPS` で確認 / 並行可能なタスク(T04・T06・T07・T10・T14・T18・T19)は変更ファイルが重ならず、docs も触らない / 最後に `/security-scan`・`/review-sweep`(T25)と README・紹介ページ・ADR・docs(T26)
- **【要確認】**: ①pHYs が想定と違うとき ②倍率 1 の画面が手元に無いとき ③窓幅の変更と ARCH §2 の食い違い ④逐次か並行か ⑤`canvas/` からの通知の渡し方(コールバック)⑥T25 を T24 の前に始めるか
- **気づき**: ①ツールボタンの名前を `矢印(A)` にすると、ツール名を `exact: true` で探す既存 E2E が 4 か所落ちる(T02 で直す)②上限の通知を `shapeTools.ts` から直接出すと `canvas/` → `ui/` の依存になる(【要確認】#5)③`setSelectedFontSize()` も画像の今の大きさで文字を測っており、大きさの基準の置き換え(T17)は `documentState.ts` にも及ぶ(T18 と逐次にした)④`sips` は pHYs が無くても 72dpi と表示しうる【仮定】ため、T01 の判定はチャンクを直接読む
- **次の一手**: 人間がゲート 3 で【要確認】6 件を決める → QE-T01 の撮影を依頼し、並行して QE-T02 から着手

### 2026-10-09 — 自動マスキングの実装・評価・セキュリティ・仕上げ(AM-T02〜T26)

- **実装**: AM-T02(UI 仕様)→ T04〜T18(Rust の masking 基盤・読み取り・4 種の検出・`scan_sensitive_text`、フロントの `maskSession`・`textScan`・`maskOverlay`・`autoMask`・確認中の操作制限・一括モザイク `applyBaseEdits`、E2E 15 件)→ T20・T21(自作辞書の同梱前確認・人間承認・同梱、SHA-256 一致)→ T22・T23(会社名・住所・人名の規則)
- **評価(本番 28 枚)**: AM-T19 で形が決まっている 9 細分をすべて 95% 以上に(余白 0.25・言語補正オフに決定)。AM-T23 で人名 日本語 92.1%・英字 88.3%、会社名 100%・住所 87.5%、誤検出 20→11。記録 `output/reports/masking/eval-2026-10-09.md`
- **ホールドアウト 3 回**(規則の調整に使っていない画面。各 8 枚): holdout1(`holdout-2026-10-09.md`)で手がかり語付きの番号 19.4%・人名 43%前後などの合わせ込みを確認 → 書式の拡張 1 周目(`fae37fb`)→ holdout2 の初回 account 11.1%・person_en 14.7% など → 拡張 2 周目(`3680c14`)→ 最終確認の holdout3 の初回で account 26.8%・cued_number 21.7%・person_en 17.9%・amount 53.9% など。**未知の書式・配置では規則ベースの検出が大きく落ちる**ことを確認。本番 28 枚は拡張の前後で不変
- **人間の決定**: 書式の拡張は 2 周で打ち切る / 得意・苦手を明示して出す / 人名は目安扱い / 1 字の姓・英字の 2 字の辞書の語は手がかり語なしで使わない / ホールドアウトは規則の調整に使わない
- **セキュリティ・レビュー**: AM-T25 `/security-scan`(Critical 0 / High 0 / Medium 1 / Low 3 / Info 5、`output/reports/security/SECURITY_auto-masking_2026-10-09.md`)と `/review-sweep`。修正 AM-T25-F1(画像の差し替え中・処理中の状態の食い違い、MUST-1 ほか)・AM-T25-F2(パニックフックで文言を出さない・検出の文字列切り出しを `str::get` に・実在の金融機関名と他社サービス名を一般名に)。Vision の時間上限なしは既知の制限
- **AM-T26(仕上げ)**: README・紹介ページに機能と得意・苦手を追加(保証の表現なし・他社製品名なし・紹介ページに他製品との比較なし。画像 `docs/media/auto-mask.png`)、ADR `output/design/ADR_001_text-recognition.md` と `ADR_INDEX.md`、ARCH §17「実装での決定」、`docs/docs/*.md`、`project-config.md` §2・§3・§11。検証: 禁止語 0(禁止語の一覧の行を除く)/ build OK / vitest 621 / cargo 453(ignored 8)/ clippy 0 / e2e 77 / 紹介ページの描画で横はみ出し 0
- **次の一手**: ①人間が実機で AM-T24 の手動確認(`testreport/manual/CHECKLIST_T18.md` §13: フル HD の `scan_ms` 10 回の中央値・最大値、`nettop` で通信 0、macOS 14 で日本語の読み取り、印を出したままの ⌘C → 実クリップボード)と、Tauri 更新後の確認(トレイ・ショートカット・キャプチャ・クリップボード・設定画面)→ ②結果を `testreport/masking/latency-<日付>.md` に記録し AM-T24 を ✅ → ③版を上げてリリース(版番号の決定は人間)

### 2026-10-09 — v1.0.1(ライセンス全文の同梱)・Tauri 2.12.1・AM-T03

- **v1.0.1**: 依存のライセンス全文を `THIRD_PARTY_LICENSES.md` に生成して同梱(`npm run licenses`、release.yml で `licenses:check`)。公開物で Notarized・同梱ファイル一致を確認
- **Tauri 2.11.6 → 2.12.1**(人間の決定「先に unic-* を解消」): 保守終了の unic-* 5 件が外れた。公開当日の 2.12.2 は避けた。`source-map-js` 1.2.2(開発用の high を解消)。検証: build / vitest 450 / cargo 137 / clippy 0 / e2e 60 / dist:mac・起動 OK
- **AM-T03**: `objc2-vision` 0.3.2 を default-features 無しで追加。lock の追加は 1 件のみ。証拠 `output/reports/security/DEPS_auto-masking_2026-10-09.md`
- **申し送り**: Tauri 更新後の実機確認(トレイ・グローバルショートカット・キャプチャ・クリップボード・設定画面)は未実施。次のリリース前に人間が確認する。次のタスクは推奨順で AM-T04

### 2026-10-09 — AM-T01 辞書の出典・ライセンス確認

- **成果物**: `output/reports/legal/LEGAL_auto-masking-lexicon_2026-10-09_0721.md`(CRITICAL 0 / WARNING 3 / INFO 5)
- **人間の決定(承認欄)**: 姓は自作(順位・人数を持たず文字コード順)/ 英語圏の姓名は含めない / `objc2-vision` は MIT を選ぶ / 辞書の由来と、既存 objc2 系の MIT 表示(現状不足)を `THIRD_PARTY_NOTICES.md` に追記する
- **申し送り**: `THIRD_PARTY_NOTICES.md` への追記は AM-T03(依存追加)か AM-T21(辞書同梱)で行う。報告書の文面案を使う

### 2026-10-09 — 自動マスキングのタスク分解(`/plan`)

- **成果物**: `output/tasks/TASK_auto-masking.md`(AM-T01〜T26、8 Phase)。ソース変更なし
- **入力**: `output/prd/PRD_auto-masking.md`・`output/design/ARCH_auto-masking.md`(いずれも承認済み)
- **組み込んだ条件**: 1 タスク 1 セッション・TDD・各タスクに検証コマンドと受け入れ基準 / 依存追加(T03)に ARCH §15 の条件(`default-features = false`、Lock 差分は `objc2-vision` 1 件、脆弱性確認)/ 辞書は同梱前に `/legal-check`(T01)と `/security-scan`(T20)、各々人間承認 / npm の依存は増やさない
- **【要確認】**: ①cargo audit 相当の手段 ②版の指定 ③評価の件数の数え方 ④候補の和で覆う場合 ⑤トークン形のテストデータの書き方 ⑥検出率未達時の進め方 ⑦遅い機種・macOS 14 の確認環境
- **気づき**: 手元に `cargo-audit` は未導入。`objc2-exception-helper` は既に `Cargo.lock` にある(`exception` 機能を足しても新規クレートは増えない見込み)

### 2026-10-09 — Developer ID 署名 + 公証(v0.4.0)と v1.0.0

- **やったこと**: `docs/release-notarization.md` §1〜§8。`package-mac.sh` で app・DMG を署名・公証・staple・検証、`release.yml` は Environment `release`(タグ `v*`・承認者あり)の Secrets で署名・公証し、公証されていなければ失敗する。README・紹介ページ・`install.sh` から未公証向けの回避手順を削除
- **検証**: 手元で `spctl` = `source=Notarized Developer ID`(DMG・app)。v0.4.0 の CI build/publish 成功、公開物をダウンロードして DMG・zip 内 app とも Notarized / staple OK
- **CI の失敗 2 回**: Secret `APPLE_SIGNING_IDENTITY` の値違い(`no identity found`)、`.p12` に含まれる中間証明書の二重読み込み(`already exists`)。修正後にタグ v0.4.0 を付け直した(リリース未公開のため影響なし)
- **人間の決定**: 公証を区切りに v1.0.0 とする(中身は v0.4.0 と同じ)。ゲート 4(手動チェックリスト)・5 は記録上未完了のまま出すことを了承(案 B)
- **申し送り**: ブラウザで DMG をダウンロードして警告が出ないかの実機確認が未実施。v1.0.0 以降どうしの更新で画面収録の許可が保たれるかを次の更新時に確認【仮定】

### 2026-10-08 — キャプチャのショートカット変更(KS-T1〜T9)

- **人間の決定**: 範囲はキャプチャのキーのみ / 設定画面はエディタ上のモーダル / 【要確認】6 件は推奨どおり(記録中は Rust で押下を無視、⌘⇧3/4/5 と ⌘+1 キーを拒否、押した時点で即反映、表記は ⌘→⌥→⌃→⇧、保存失敗は元に戻す、起動時の登録失敗は保存値を変えず画面で知らせる)
- **やったこと**: `settings.rs`(設定ファイル)/ `shortcuts.rs`(管理状態・検証・巻き戻し付きの変更・記録中無視・起動時に保存キーを登録)/ 4 コマンドとエラー 5 種 / トレイとアプリメニューの「設定…」(⌘,)・`settings://open` / `ipc/settings.ts`・`ui/shortcutFormat.ts`・`ui/settingsDialog.ts`・`ui/captureShortcutLabel.ts` / README・紹介ページ・docs・`project-config.md` §11(3 件)・手動確認 #42〜#47
- **検証**: build 0 / vitest 443 / cargo 137 / clippy 0 / e2e 60(新規 `e2e/shortcut-settings.spec.ts` 6 件。モーダルのキーの伝播停止を外すと落ちることを確認)
- **計画からの変更**: 設定画面の DOM は jsdom を入れずに E2E で検証(既存方針、依存を増やさない)。記録の開始はキー欄の「フォーカス」ではなく「クリック」(macOS の WebKit はクリックでボタンにフォーカスしないため、クリックで明示的に focus する)
- **人間にお願い**: `project-config.md` §5(データ永続化)に「アプリ設定ファイル(JSON)」と記入 / PRD FR-004「変更 UI は MVP 外」の改訂

### 2026-10-08 — キャプチャのショートカット変更の計画(人間の要望)

- **人間承認済みの範囲**: キャプチャのキーのみ(エディタ内のキーは対象外)/ 設定画面はエディタ上のモーダル
- **成果物**: `output/tasks/PLAN_capture_shortcut_settings.md`(KS-T1〜KS-T9、4 Phase)。ソース変更なし
- **【要確認】**: ①記録中の現在キー押下の扱い ②⌘⇧3/4/5・⌘+1 キーの拒否 ③即適用か保存ボタンか ④記号の並び ⑤保存失敗時の扱い ⑥起動時の登録失敗の扱い

### 2026-10-07 — v0.3.0 公開・Dock にも表示(v0.3.1)

- **v0.3.0**: 履歴の個別削除・全削除・一覧だけのスクロール、キャプチャ取り込みと履歴操作の直列化、キャプチャ直後の自動コピー。Releases に DMG(2.7MB)/ zip(2.4MB)、release ワークフロー build/publish 成功
- **人間の決定(Dock 非表示の決定を変更)**: メニューバーの項目が多くアイコンが隠れるため、Dock にも表示する通常のアプリにする(メニューバー常駐は継続)。⌘ ドラッグでの並べ替えを先に提案したが、人間は Dock 表示を期待していた(行き違い)
- **v0.3.1**: `ActivationPolicy::Accessory` を削除、`RunEvent::Reopen`(Dock のアイコン)でエディタを前面へ。終了は ⌘Q・Dock・トレイ。README・紹介ページ・docs の「Dock には出ない」を更新
- **実機で確認してほしい点**: 既定のアプリメニュー(編集メニューの ⌘C/⌘Z 等)が出るようになるため、エディタの ⌘C・⌘Z・⌘⇧Z が従来どおり効くか

### 2026-10-07 — キャプチャ直後の自動コピー(人間の要望)

- **やったこと**: キャプチャを取り込んだ直後に、無編集の画像をそのままクリップボードへ入れる(`clipboardButton.ts::copyAfterCapture`、`main.ts::handleCaptureCompleted`の末尾)。トーストは「キャプチャをクリップボードにコピーしました。」(失敗は「…コピーできませんでした。」)。画素は呼んだ時点で読むので、直後に描き始めても無編集の画像が入る。手動コピー(ボタン・⌘C)は従来どおり編集後の画像を入れる
- **検証**: build 0 / vitest 418 / cargo 113 / clippy 0 / e2e 54(新規 1 件。既存 6 件はコピー回数に自動コピーの 1 回を足した。`captureReady.ts`が自動コピーの完了を待つ)
- **【仮定】**: 自動コピーは常に有効(切り替え設定は作らない)

### 2026-10-07 — 履歴の削除・一覧だけのスクロール(人間の要望)

- **やったこと**: サムネイルのホバーで右上に×(1件削除)、一覧の上に「すべて削除」(`<dialog>` で確認、既定フォーカスはキャンセル、確認中に件数が変わったら聞き直す)。`.app` を `height: 100vh` に固定し、履歴は `.history-sidebar__list` だけがスクロールする
- **人間の決定**: 表示中を消したら隣(1つ古い→無ければ1つ新しい)を表示、最後の1件なら空状態 / 全削除は確認ダイアログあり
- **検証**: build 0 / vitest 413 / cargo 113 / clippy 0 / e2e 52(新規 `e2e/history-delete.spec.ts` 3 件。レイアウトのテストは修正前の CSS で 769px > 600px と落ちることを確認)
- **レビュー反映**: 消した項目への遅れたクリックを無視 / PNG 化待ちの間に消えた項目の退避を保存しない / 確認中の件数変化で聞き直す
- **追加対応(人間の決定)**: キャプチャ完了の取り込みを履歴のクリック・削除と同じキュー(`src/history/historyQueue.ts`)に並べ、選択中の項目への保存・退避が削除や切替と重ならないようにした。履歴画像の読込に失敗したらエディタを空・未選択にし、トーストで選び直しを促す。vitest 416 / e2e 53
- **却下した案**: 前回から 100ms 以内のキャプチャを排他する案。キャプチャの多重起動は Rust 側で既に防いでおり、範囲選択は対話式で連続しない。競合はキャプチャ完了後の取り込みと履歴操作の間なので、排他では防げない
- **別件**: 公証付き配布の手順を `docs/release-notarization.md` に記録(Apple Developer Program 審査待ち)

### 2026-09-26 — v0.2.2 リリース・日本語入力解消

- **v0.2.2**: ウィンドウのフォーカス時とテキスト入力欄のフォーカス時に NSApplication::activate(`ensure_app_active`・`activate_app` コマンド、入力欄は 150ms 後に 1 回再試行)。vitest 396 / cargo 113 / e2e 49。Releases に DMG/zip、インストーラーで 0.2.2 導入・codesign OK
- **人間の確認**: 一度「何も入らない(Google 日本語入力)」と報告後、「治ってるっぽい」→ 解消と判断(原因=非アクティブの Accessory アプリに IME が効かない)
- **中止**: 診断ログ(`TADCAP_DEBUG_INPUT`)の作成は不要になったため停止し、途中の変更を破棄(HEAD と一致を確認)

### 2026-09-26 — 日本語入力できない不具合

- **人間の報告(v0.2.1)**: テキストに全角文字を入力できない
- **調査**: Web 層(keydown ハンドラ・入力欄・CSS)は原因でないことを実 WebKit ハーネスで確認。非アクティブな Accessory アプリに keyDown を送ると IME が効かず半角が入る → 推定原因=撮影後にアプリが非アクティブのまま前面化されている
- **対応**: ウィンドウのフォーカス時・テキスト入力欄のフォーカス時に NSApplication::activate する修正を v0.2.2 として配布し、人間が配布版で確認(切り分け A・B)

### 2026-09-26 — v0.2.0 / v0.2.1 リリース

- **v0.2.0**: 確定後の再調整(T32〜T34)。Releases に DMG/zip、インストーラーで導入・codesign OK・版 0.2.0
- **v0.2.1**(人間の要望): トースト自動消去(成功 2.5 秒・エラー 5 秒)、矩形の角丸(半径 = min(線幅×2.5, 短辺×0.25))、履歴上限 20 件+合計約 300MB(実測バイト)。vitest 392 / e2e 46。Releases に DMG/zip、インストーラーで導入・codesign OK・版 0.2.1

### 2026-09-25 — T33・T34 完了、v0.2.0

- **T33**: テキストもオブジェクト化(選択・移動・ダブルクリックで再編集、空で確定=削除)
- **T34**: Delete 削除・選択中の色/文字サイズ変更・最前面/最背面(⌘⇧F / ⌘⇧B)・履歴ごとにベース PNG+オブジェクト+取り消しスタックを退避/復元
- **検証(PJM 再実行)**: build 0 / vitest 0(372) / cargo test 0(109) / clippy 0 / e2e 0(41) / dist:mac 0・codesign OK・版 0.2.0
- **README・紹介ページ**: 新しい操作とショートカット表を更新
- **実機未確認(開発者申告)**: WKWebView での createImageBitmap(Blob)、macOS カラーパネルの change 発火

### 2026-09-25 — T32 完了

- **やったこと**: `objectModel`/`commands`/`documentState`/`documentSurface`(ベース canvas + オブジェクト配列、毎回 ベース drawImage + オブジェクト描画)、クリックで選択→移動/リサイズ、上限 50(51 個目で最古をベースへ焼き込み、追加と同じ group で 1 回の取り消し)、コマンド add/update/remove/pixels/flatten/group。モザイク・テキストはベース加工(オブジェクトより下)。pendingShape 系を廃止
- **検証(PJM 再実行)**: build 0 / vitest 0(335) / cargo test 0 / clippy 0 / e2e 0(32)。5K×50 個で約 60fps
- **次**: T33(テキストのオブジェクト化)→ T34 → v0.2.0

### 2026-09-24 — 確定後の再調整(オブジェクト化)の要望

- **人間(v0.1.2 実機確認)**: 「いい具合」。確定後も再調整したい、上限を設けてよい
- **決定(AskUserQuestion)**: 対象=矢印・矩形・円・テキスト(モザイクは画像加工のまま、取り消しで戻す)/ 上限 1 画像 50 個、超えたら古い順に焼き込んで固定 / 履歴を切り替えて戻っても再調整可(履歴ごとに元画像+オブジェクト一覧をメモリ保持)/ 選択中の操作: Delete 削除・色変更・文字サイズ変更・前面/背面
- **計画**: T32(オブジェクト層の基盤: モデル・描画・選択・移動/リサイズ・上限・取り消し/やり直しのコマンド化・PRD/ARCH 改訂)→ T33(テキストのオブジェクト化: 移動・ダブルクリック再編集)→ T34(選択中の操作: 削除・色・文字サイズ・前面/背面、履歴ごとの保持、E2E)→ v0.2.0

### 2026-09-24 — v0.1.1 / v0.1.2 リリース

- **v0.1.1**: アプリアイコンとロゴを案 A(ファインダー記号+テーパー矢印)に。Releases に DMG 2.7MB / zip 2.4MB、インストーラーで導入・codesign OK・版 0.1.1
- **v0.1.2**: メニューバーのアイコンを案 A の白黒テンプレート版(`src-tauri/icons/tray/viewfinder-arrow@2x.png`)に。Releases に DMG / zip、インストーラーで導入・codesign OK・版 0.1.2
- **次**: 人間がリリース版で CHECKLIST_T18(41 項目)を確認中

### 2026-09-24 — v0.1.0 リリース

- **やったこと**: アプリアイコン(オタマジャクシ)一式、ad-hoc 署名(`signingIdentity: "-"`)の DMG/zip(`scripts/package-mac.sh`、`CI=true` で Finder 自動化を回避)、`scripts/install.sh`(sha256 照合)、`release.yml`(build/publish 分離)、紹介ページ・README のインストール節を更新。5 コミット → main push → `v0.1.0` タグ push
- **結果**: release ワークフロー build/publish 成功。Releases に `Tadcap-0.1.0-arm64.dmg`(2.38MB)と `.zip`(2.24MB)。公開された install.sh をパイプ実行して一時ディレクトリに導入 → exit 0、codesign OK、版 0.1.0、quarantine 無し
- **未追跡のまま**: `npm run tauri icon` が生成した `src-tauri/icons/{android,ios,64x64.png}`(削除は deny ルールで拒否されたため add せず残置。人間が削除してよい)
- **人間の要望**: アイコンをキャプチャを連想させる幾何学デザインに(mdslide 参考)→ 3 案 `output/reports/ui/icon-candidates.png`、PJM 推奨 A

### 2026-09-24 — GitHub へ公開

- **人間**: リポジトリ froggugugugu/tadcap を作成し「後はできるかな」
- **やったこと**: 公開前点検(秘密情報・第三者製品名なし、`.vitest/` を ignore、レポート内の絶対パスを除去)→ `feat/mvp` で 6 コミット → main を早送り → GitHub 側の初期コミット(LICENSE、内容同一)を unrelated histories で統合 → push(force なし)→ Pages を GitHub Actions で有効化 → pages ワークフロー成功 → https://froggugugugu.github.io/tadcap/ ほか 6 URL が 200。Lucide のライセンス表記を v1.45.0 原文に修正して追加 push

### 2026-09-24 — 紹介ページ完成(未公開)

- **やったこと**: `.github/pages/index.html`(ヒーロー・流れ・機能・ツールバー・インストール・初回設定・使い方・FAQ、ダーク対応)、`_config.yml`(baseurl /tadcap)、`.github/workflows/pages.yml`、README 全面更新、THIRD_PARTY_NOTICES.md、`docs/media/`(editor/annotated/toolbar/permission/icon)
- **検証(PJM 再実行)**: build 0 / vitest 0 / e2e 0。PJM がヒーローと使用例画像を目視確認
- **公開は人間待ち**: GitHub リポジトリ作成 → push → Settings > Pages = GitHub Actions。【仮定】Lucide の著作権年は公開前に上流 LICENSE と照合

### 2026-09-24 — 紹介ページ作成に着手

- **人間の依頼**: mdslide(`../mdslide/.github/pages/` + `pages.yml`)と同じ方式で紹介ページ(インストール方法・使い方つき)を作る
- **やったこと**: 担当(Opus)に委任。`.github/pages/`・`.github/workflows/pages.yml`・README 全面更新・架空画面のスクショ。tadcap には git remote が無いため URL は https://github.com/froggugugugu/tadcap / https://froggugugugu.github.io/tadcap/ と仮置き。配布ビルドは無いので「ソースからビルド」を正直に記載

### 2026-09-24 — T30 完了(追加機能すべて完了)

- **やったこと**: `e2e/annotation-tools.spec.ts`(横断 5 シナリオ)、共通待機 `e2e/fixtures/captureReady.ts` で既存 spec の `canvas.width>0` 競合を解消、チェックリストに #29〜#41 を追記
- **検証(PJM 再実行)**: build 0 / vitest 0(323) / cargo test 0(109) / clippy 0 / e2e 0(27)。repeat-each 5 で 130/130(テスター報告)

### 2026-09-24 — T28・T29 完了

- **T28**: colorPicker(6 色 #FF5C8A/#FF3B30/#FF9500/#FFCC00/#34C759/#007AFF + OS カラーパネル)、fontSizePicker(A アイコン 2/3:1:1.5)。`isEditableTarget` が type=color の INPUT で真になり Cmd+C/Z が効かなくなる不具合を修正
- **T29**: undoButton(Cmd+Z / Cmd+Shift+Z / ボタン)。編集中図形は取り消し=破棄、その間やり直しは無効。E2E で 3 操作の取り消しが元画像とバイト一致
- **検証(PJM 再実行)**: build 0 / vitest 0(323) / cargo test 0(109) / clippy 0 / e2e 0(22)
- **既知(報告のみ)**: テキスト入力中に取り消しボタン → 確定後に取り消されて文字が消える(やり直しで戻せる)/ 既存 E2E に `canvas.width > 0` 待機の競合余地

### 2026-09-24 — T27 完了

- **やったこと**: textTool.ts(単一行 input、Enter/blur 確定・Esc 取消・IME 中 Enter 無視、フォント実寸 = clamp(round(対角×0.024),18,128)×{2/3,1,1.5}、太さ 600、影は矢印と同トーン)、ToolId に text、E2E 5 件、スクショ `output/reports/ui/text-*.png`
- **検証(PJM 再実行)**: build 0 / vitest 0(300) / cargo test 0(109) / clippy 0 / e2e 0(13)

### 2026-09-24 — T31 完了

- **やったこと**: `shapeEdit.ts`(純粋関数)/`pendingShape.ts`(ストア)/`tools/shapeTools.ts`(共通結線+ハンドルのオーバーレイ canvas)/`ui/pendingShapeKeys.ts`(Enter 確定・Esc 破棄)。確定トリガー: 次の図形・空白/Canvas 外クリック・ツール切替・モザイク・コピー・新規キャプチャ・履歴切替。矢印 1.5 倍(0.0135・9〜72px)。E2E 5 件追加、スクショ `output/reports/ui/edit-*.png`
- **検証(PJM 再実行)**: build 0 / vitest 0(276) / cargo test 0(109) / clippy 0 / e2e 0(8)
- **申し送り**: T29 は編集中なら `discardPendingShape()`、有効判定 `canUndo()||hasPendingShape()` / T27 は配置前に `commitPendingShape()` / 【仮定】色は描いた時点で固定

### 2026-09-24 19:20 — 人間の実機確認と追加要望

- **人間**: Pro に切替、使用率チェックは停止。実機確認済み。矢印はさらに 1.5 倍太く。矩形・円・矢印は配置後にリサイズしたい
- **決定(AskUserQuestion)**: 編集できるのは直前に描いた 1 つだけ(次の図形・ツール切替・コピー・Enter/Esc・画像外クリック等で確定焼き込み)/ リサイズに加えて移動も入れる
- **計画**: T31 を新設し T27 より先に実装(ツールの基本パターンが「pointerup で即焼き込み」から「確定まで保留」に変わるため)

### 2026-09-24 — T26 完了

- **やったこと**: ellipseTool.ts(外接矩形→楕円、Shift で正円【仮定】、太さは矩形と同式)、ToolId に ellipse、スクショ `output/reports/ui/ellipse.png`
- **検証(PJM 再実行)**: build 0 / vitest 0(231) / cargo test 0 / clippy 0 / e2e 0
- **人間確認待ち**: 矩形・円の枠線の太さ(現状 2000px 画像で約 7px)を太い矢印に合わせるか

### 2026-09-24 — 矢印の太さ改訂完了

- **やったこと**: 終点胴幅 = 対角×0.009(6〜48px)、矢じり 胴×3 / 幅 胴×2.4(直交オフセット方式)、始点 胴×0.15、影 rgba(0,0,0,0.35)。スクショ `output/reports/ui/arrow-taper-{2000x1000,5120x2880,400x300}.png`
- **検証(PJM 再実行)**: build 0 / vitest 0(211) / cargo test 0(109) / clippy 0 / e2e 0(3)。PJM 目視で太いテーパー+影を確認

### 2026-09-24 — T25 完了

- **やったこと**: 矩形枠ツール、cropSnapshotRect/roundRect を coords.ts へ集約、スクショ `output/reports/ui/rectangle.png`
- **検証(PJM 再実行)**: build 0 / vitest 0 / cargo test 0 / clippy 0 / e2e 0
- **事象**: 矢印の太さ調整の途中で開発者のコマンド実行が権限判定で拒否され、未検証の変更を戻して報告 → 同じ設計(終点胴幅 = 対角×0.009、6〜48px、矢じり 胴×3 / 幅×2.4、始点 ×0.15、薄い影)で再開を指示。再度拒否されたら回避せず報告させる

### 2026-09-24 — 矢印の太さ要望

- **人間の要望**: テーパー矢印の終点が細すぎる、もっとインパクトを。→ 終点胴幅を大幅に引き上げ、矢じり拡大、薄いドロップシャドウ。arrowTool.ts を触る T25 担当に追加依頼(同一ファイルの同時編集を避けるため)

### 2026-09-24 — T24 完了

- **やったこと**: `computeTaperArrowPolygon`(7 頂点、始点太さ=終点×0.25)、色は toolSettings、矢印・モザイクに pushUndoStep、画像差し替え後に clearUndoStack、スクショ `output/reports/ui/arrow-taper.png`
- **検証(PJM 再実行)**: build 0 / vitest 0(191) / cargo test 0(109) / clippy 0 / e2e 0(3)
- **PJM 目視**: テーパーは出ているが全体に細く矢じりが小さい → 人間に太さの好みを確認中
- **T25 への指示**: cropSnapshotRect/roundRect が 2 か所複製 → 3 か所目になるので coords.ts へ集約

### 2026-09-24 — T23 完了

- **やったこと**: `src/canvas/undoStack.ts`(差分方式・上限 30、`pushUndoStep` / `popUndo(current)` / `popRedo(current)` / `clearUndoStack`)。pop 側は呼び出し側が現在ピクセルを渡す設計(Redo 用)
- **検証(PJM 再実行)**: build 0 / vitest 0(175) / cargo test 0(109) / clippy 0 / e2e 0(3)
- **申し送り(T24〜)**: 焼き込み直前に `pushUndoStep`、画像差し替え完了後に `clearUndoStack`、undoStack.ts 独自の Rect/ImageDataLike は coords.ts に統一

### 2026-09-24 — T20〜T22 完了

- **やったこと**: Rect 系を coords.ts へ移設、`src/canvas/toolSettings.ts`(色・フォントサイズ、既定ピンク・中)、`src/ui/shortcutGuards.ts::isEditableTarget` 抽出
- **検証(開発者報告)**: build 0 / vitest 175 passed / e2e 3 passed(T23 分含む)。PJM の再実行は T23 完了後にまとめて行う

### 2026-09-24 17:40 — 再開

- **状態確認**: 使用率 0%。途中停止の影響で build exit 2 / vitest 6 件失敗(isEditableTarget 移設途中)を確認 → T20〜T22・T23 の開発者を同文脈で再開
- **人間の要望**: トレイのオタマジャクシに小さな足 → アイコン担当を再開
- **監視 v2.1**: キャッシュが 30 分更新されない(使用停止中)ときに終了していた → 警告のみに変更

### 2026-09-24 — 使用率 PAUSE

- **事象**: 監視が PAUSE(util 90%、予測 98% 超)。T20〜T22(clipboardButton.test.ts の移設途中)と T23 を途中停止。途中の編集はディスクに残る
- **再開手順**: 17:30 以降、`git status`/`npm run test:run` で状態確認 → 停止した 2 人の開発者に続きを依頼(同文脈で再開できない場合は同じ指示で新規起動し「途中編集あり」と伝える)

### 2026-09-24 14:10 — セッション切替後の再開

- **確認**: トレイアイコン完了(cargo test 109 / clippy 0 / build 0 と報告)。当初プランナーは切替前に T20〜T30 まで記載済みだった(確認が早すぎて未記載と誤認し再実行→重複編集前に停止。ファイルに重複なしを確認)。監視スクリプトを新 scratchpad で再起動。§1 の古い記述を整理

### 2026-09-24 — B2 実機 OK / 追加機能 承認

- **人間の確認**: B2 前面表示 OK。追加機能 #9 Redo あり / #10 単一行・Enter/blur 確定 / #11 6 色プリセット / #12 フォント実寸は実装時確定 — すべて推奨で承認
- **新要望**: トレイアイコンをモノクロのオタマジャクシ形に

### 2026-09-24 — 追加機能の PRD/ARCH 改訂完了

- **やったこと**: PRD に FR-006 改訂(テーパー)、FR-007 矩形(MVP 化)、FR-011 円、FR-012 テキスト、FR-013 色、FR-014 取り消し。ARCH にテーパー多角形塗り、Undo 差分方式(変更矩形のみ+上限 30 件)、Rect 系を coords.ts へ共通化、`toolSettings` を色の真実源、`shortcutGuards.ts::isEditableTarget()`
- **人間確認待ち**: #9 Redo(推奨: 入れる)/ #10 テキストは単一行・Enter/blur で確定(推奨)/ #11 色プリセット 6 色(推奨)/ #12 フォント実寸は目安に留め実装時確定(推奨)

### 2026-09-24 — F1 完了

- **やったこと**: `isSameCanvasImage` でドラッグ中の画像差し替えを検知して中断(MUST-1)、サイドバークリックを Promise キューで直列化(MUST-2)、新規キャプチャ到着時に現在の編集を選択中項目へ保存(SHOULD-2)、catch に console.error、`e2e/capture-race.spec.ts` 追加
- **検証(PJM 再実行)**: build 0 / vitest 0(138) / cargo test 0(109) / clippy 0 / e2e 0(3)。B2 の docs 同期を doc-synchronizer に依頼
- **追加ツールの注意**: 新ドラッグ系ツールも `imageAtDragStart` + `isSameCanvasImage` を踏襲、undo スタックは画像差し替え時の扱いを設計で決める

### 2026-09-24 — B2 完了(実機確認待ち)

- **やったこと**: `src-tauri/src/window_front.rs` 新設(撮影後: 0/150/350ms に unminimize→show→activate→set_focus→NSFloatingWindowLevel→orderFrontRegardless、500ms 後に通常レベル、1000ms 後 Probe)、`[tadcap:front]` 診断ログ、objc2-app-kit feature 追加(NSRunningApplication/NSWorkspace)
- **検証(PJM 再実行)**: cargo test 0(109) / clippy 0
- **docs**: B2 の docs 同期は doc-synchronizer で反映済み(architecture / development-patterns / project-config §11)

### 2026-09-24 — 実機再確認と追加要望

- **人間の実機確認**: ②〜⑤ OK、①ショートカット後の前面表示は NG のまま
- **追加要望と決定**: §3 の「追加機能の人間決定」参照

### 2026-09-24 — B1 修正完了(実機再確認待ち)

- **根本原因(確定)**: ②〜⑤ = asset URL を crossOrigin なしで描画し Canvas 汚染(別オリジン E2E で red 再現)。① = macOS 14+ の協調的アクティブ化で拒否されうる(推定)
- **修正**: `read_capture_image` コマンド(capture_dir 直下 png のみ、canonicalize 検証)→ Blob/ObjectURL 描画。asset プロトコル・scope・CSP の asset を撤去(img-src 'self' blob:)。前面化は activate + orderFrontRegardless(objc2/objc2-app-kit、tao 既存依存の範囲)。E2E は別オリジン配信+console.error 0 件を検証
- **検証(PJM 再実行)**: build 0 / vitest 0(130) / cargo test 0(98) / clippy 0 / e2e 0(2)

### 2026-09-24 — 実機不具合報告(人間)

- **人間の実機確認**(`npm run tauri dev`): 上記 ①〜⑤。B1 を F1 より優先
- **根拠**: `src/main.ts:71` の catch が例外を握りつぶして文言表示(review SHOULD-4 の指摘箇所)。tauri asset プロトコルは `Access-Control-Allow-Origin: <window_origin>` を返すが `loadImage` は `crossOrigin` 未設定

### 2026-09-24 — F2 完了

- **やったこと**: 画像サイズ上限+checked_mul(各辺 16384 / 256MiB)、tray のエラーログ、greet 削除、`.gitignore` に `.env*`、一時キャプチャ自動削除(起動時 setup・終了時 RunEvent::Exit、*.png のみ・非再帰・symlink 除外)。PJM が project-config §11 と development-patterns §8 の該当行を改訂
- **検証(PJM 再実行)**: build 0 / vitest 0(128) / cargo test 0(84) / clippy 0 / e2e 0(2)
- **使用率**: 90% のため F1 はリセット(12:30)後に開始。監視を resume モードに切替

### 2026-09-24 — 一時ファイル方針変更

- **人間の決定**: 一時キャプチャファイルを自動削除(ARCH §12 改訂)。F2 に追加指示

### 2026-09-24 — Phase 5 コードレビュー完了

- **結果**: 条件付き承認、MUST 3 / SHOULD 5 / CONSIDER 3(`output/reports/review/REVIEW_tadcap_mvp.md`)。依存方向違反 0、docs 同期良好
- **方針**: §3 の F1/F2 で修正、一時ファイル削除は人間に確認

### 2026-09-24 — Phase 5 セキュリティ完了

- **結果**: CRITICAL 0 / HIGH 1 / MEDIUM 1 / LOW 2 / INFO 3(`output/reports/security/SECURITY_20260924.md`)。npm audit 0 件、Cargo 主要クレートの既知アドバイザリ 0(悉皆ではない)
- **HIGH**: `write_image_fallback` の width/height に上限なし・`width*height*4` が release でラップし長さ検証をバイパス → checked 演算 + 上限で修正予定
- **MEDIUM**: 一時キャプチャ未削除(legal と重複)

### 2026-09-24 — Phase 5 法務チェック完了

- **結果**: CRITICAL 0 / WARNING 4 / INFO 8(`output/reports/legal/LEGAL_2026-09-24_0953.md`)。非互換ライセンス検出なし(Rust 推移依存は未機械検証で暫定)
- **WARNING**: 一時キャプチャ未削除 / Rust 依存ライセンス未機械検証 / THIRD-PARTY-NOTICES なし / 画面収録の Info.plist 使用目的キー要否未確認 → security・review の結果と合わせて修正方針を決める

### 2026-09-24 — Phase 5 並行開始

- **人間の指示**: `librust_out.rlib` 削除 OK(削除済み)、「そのまま進めて」→ Phase 5(読取専用レビュー)を G4 手動確認と並行で開始。その他の確認事項(履歴上限・DMG・コミット方針・UI の好み)は未回答のため現状維持

### 2026-09-24 — T18 自動部分完了(ゲート4 提示)

- **やったこと**: 全自動検証(build / vitest 128 / cargo 61 / clippy 0 / e2e 2)、リリースビルド `src-tauri/target/release/bundle/macos/Tadcap.app`(4.5MB、`--bundles app`。DMG は bundle_dmg.sh で失敗)、手動チェックリスト 28 項目、受け入れ基準対応表(未カバー 4 件)
- **証拠**: `testreport/t18/summary.txt`、`output/reports/test/T18_acceptance_matrix.md`

### 2026-09-24 — T17 完了

- **やったこと**: `opener:default` 削除(未使用で攻撃面のみ)、CSP 最小化(default/connect ipc/img asset+blob/style self)、asset scope の /var→/private/var 不一致バグを発見し setup で canonicalize 済みディレクトリを動的許可、レビュー `output/reports/security/T17_capabilities_review.md`
- **検証(PJM 再実行)**: build 0 / vitest 0(128) / cargo test 0(61) / clippy 0 / e2e 0(2)

### 2026-09-24 — T19 完了(UI 見直し)

- **やったこと**: 1 本のアイコンツールバー(インライン SVG、aria-label 維持)、トースト化、空状態「⌘⇧2 でキャプチャ」、アクセント 1 色、`[hidden]{display:none !important}` でバナー常時表示バグを修正。before/after スクショ `output/reports/ui/`、`UI_REVIEW_T19.md`
- **検証(PJM 再実行)**: build 0 / vitest 0(128) / cargo test 0(60) / clippy 0 / e2e 0(2 passed)。リポジトリ内に第三者名なし(grep)
- **人間確認待ち**: 新 UI の見た目の好み(スクショ提示済み)

### 2026-09-24 — T13 完了

- **やったこと**: Playwright(chromium)+ 自己完結 IPC モック(`__TAURI_INTERNALS__` 注入、asset は同一オリジン相対パス)、`e2e/capture-flow.spec.ts` 2 本、レポート `output/reports/test/E2E_T13_capture-flow.md`
- **検証(PJM 再実行)**: `npm run e2e` 1 passed / 1 failed(権限バナー。本体 CSS バグで再現確認)。スモーク 4 コマンド exit 0(vitest 128 / cargo 60)
- **判断**: バナー CSS 修正は同じファイルを作り直す T19 に含め、E2E 全 green を T19 の完了条件にする

### 2026-09-24 — 利用上限からの再開

- **事象**: 2026-09-23 23:36 頃に 5h 枠上限到達。T13 テスターが E2E 実行直前(スモーク全 exit 0)で停止。監視 v1 は 15 分間隔で 98% を飛び越えた
- **対応**: 監視を v2(5 分・予測型)に更新して再起動、T13 テスターを同じ文脈で再開。リポジトリ直下の未追跡 `librust_out.rlib` の出所を確認中

### 2026-09-23 — T11 完了 / 要望追加

- **人間の計測**: 約 25ms → 200ms 未満、CLI 継続(`testreport/nfr-001/result-20260923.md`)
- **人間の要望**: UI 見直し(T19 として T13 の後に追加)、使用率 98% で中断・リセット後に再開(15 分ポーリング)

### 2026-09-23 — T14 完了

- **やったこと**: history/historyStore.ts(純粋関数+薄いストア、上限 50 件【仮定】、ObjectURL を上書き/破棄時 revoke)、ui/sidebar.ts、render.ts `captureHistoryAssets`、コピー成功フック
- **検証(PJM 再実行)**: red 確認済み → build 0 / vitest 0(128) / cargo test 0(60) / clippy 0
- **申し送り**: 手動確認に履歴 5 項目を追加(T18) / 上限 50 件は ゲート4 で人間確認

### 2026-09-23 — T12 完了

- **やったこと**: ipc/clipboard.ts(Image.new+writeImage → 失敗時 Rust `write_image_fallback`(arboard、Raw ボディ))、ui/clipboardButton.ts(ボタン+Cmd+C、編集中入力は奪わない)、capabilities `clipboard-manager:allow-write-image` のみ
- **検証(PJM 再実行)**: red 確認済み → build 0 / vitest 0(111) / cargo test 0(60) / clippy 0
- **PJM 判断**: 受け渡しを PNG→RGBA8 に変更(追加依存回避)を承認し ARCH §4/§5.2/§7 に改訂注記
- **PJM 判断(T14 用)**: 履歴はキャプチャ完了時に追加し、別項目へ切替時とコピー時に現在の Canvas(編集後画像)で上書き(PRD FR-010・決定#3 に整合)

### 2026-09-23 — T11 仕込み完了(計測待ち)

- **やったこと**: 3 入口(button/tray/shortcut)で Instant 起点 → `screencapture` spawn 完了までを `[tadcap:latency]` で stderr 出力、`CaptureProvider::capture` に `on_spawn` 引数追加、`scripts/latency-summary.mjs` + `npm run latency:summary`、手順書 `testreport/nfr-001/README.md`
- **検証(PJM 再実行)**: build 0 / vitest 0(92) / cargo test 0(47) / clippy 0
- **PJM 注記**: spawn 完了は近似で、ほぼ確実に 200ms 未満になる。体感(UI 表示)の判定は人間の目視/動画を併用して行う。T11 の完了判定は人間の計測結果待ち(T12 以降は並行で進める)

### 2026-09-23 — T10 完了

- **やったこと**: canvas/tools/mosaicTool.ts(ブロック=clamp(round(対角×0.008),12,64)、矩形のみ getImageData、端数ブロック対応、正規化・クリップ)、toolbar に mosaic 追加
- **検証(PJM 再実行)**: red(exit 1)確認済み → build 0 / vitest 0(78) / cargo test 0(42) / clippy 0

### 2026-09-23 — T09 完了

- **やったこと**: canvas/coords.ts(表示→画像ピクセル座標)、canvas/tools/arrowTool.ts(線幅=clamp(round(対角×0.0035),2,14)、矢じり=線幅×4・30°、ImageData スナップショットでプレビュー→pointerup で焼き込み)、ui/toolbar.ts、色は CSS `--arrow-color` 1 か所
- **検証(PJM 再実行)**: red 実行確認済み(exit 1)→ build 0 / vitest 0(59) / cargo test 0(42) / clippy 0
- **申し送り(T10)**: toolbar の TOOLS に mosaic 追加、同じスナップショット→焼き込みパターン、activeTool ガード

### 2026-09-23 — T08 完了

- **やったこと**: 権限コマンド 2 つ(check=未許可なら request を 1 回 / 設定画面を開く=固定 URL)、ipc/permissions.ts・ui/permissionBanner.ts、3 入口(ボタン reject・`capture://error`・起動時)で同一バナー。allow 残 0 件。capabilities に `opener:allow-open-url`(固定 URL)
- **検証(PJM 再実行)**: build 0 / vitest 0(33) / cargo test 0(42) / clippy 0
- **申し送り**: TS 側の red 実行は省略された(開発者が開示)→ 以降のタスクで red 実行を明示指示 / 再起動要否は【仮定】で条件付き文言、手動確認#2 / opener の Rust 直呼びは capabilities を経由しない点を T17 で再確認

### 2026-09-23 — T08 中断→再開

- **事象**: T08 開発者がセッションリミット(429)で停止。コード変更なし・スモーク 4 コマンド exit 0 を確認し、同じ指示で再開

### 2026-09-23 — T16 完了

- **やったこと**: `shortcuts.rs`(Cmd+Shift+2、Pressed のみ、登録失敗はログのみで継続)、`tauri-plugin-global-shortcut` 追加。PJM 指摘のメインスレッドブロッキングを修正(`capture_screen` async 化 + `spawn_blocking`、トレイ/ショートカットは `async_runtime::spawn` + `run_on_main_thread` で前面表示)、3 起点共有 AtomicBool 排他(panic 時も JoinError 経由で解放)
- **検証(PJM 再実行)**: build 0 / vitest 0(16) / cargo test 0(36) / clippy 0
- **人間に実機試用を依頼**: `npm run tauri dev` → Cmd+Shift+2(手順は TASK/報告参照)

### 2026-09-23 — T15 完了

- **やったこと**: `tray.rs`(3 項目メニュー、`run_capture_and_show_editor` / `show_and_focus_main_window`)、Dock 非表示(`app.handle().set_activation_policy(Accessory)`)、クローズ→hide、`capture://error` イベント新設、`tray-icon` feature
- **検証(PJM 再実行)**: build 0 / vitest 0(16) / cargo test 0(31) / clippy 0
- **PJM 指摘→T16 で修正**: 同期 `#[tauri::command]` とトレイハンドラはメインスレッドで実行されるため、対話的な `screencapture -i` の待ちで UI/イベントループが固まる。`capture_screen` を async 化、トレイ/ショートカットは `spawn_blocking` 等でバックグラウンド実行に
- **申し送り**: フロントの `capture://error` 購読は T08 で実装 / Esc キャンセル時は何もしない【仮定】

### 2026-09-23 — T07 完了

- **やったこと**: ipc/capture.ts・canvas/canvasState.ts・canvas/render.ts・ui/captureButton.ts、main.ts/index.html/styles.css を置換(greet 撤去・ダーク追従削除)。assetProtocol scope=`$TEMP/tadcap-captures/*`、Cargo に `protocol-asset` feature
- **検証(PJM 再実行)**: build 0 / vitest 0(16 passed) / cargo test 0(26) / clippy 0
- **実機確認の注意**: macOS の一時ディレクトリは `/var/folders/...`(実体 `/private/var/...`)。asset scope とパスの一致を手動確認#1 で確認すること / `csp: null` は T17 で見直す

### 2026-09-23 — T06 完了(Rust 基盤 T01〜T06 完了)

- **やったこと**: `capture_screen` コマンド(戻り値 `CaptureResult|null`、エラー文字列 `permission_denied`、成功時のみ `capture://completed` emit)、AppError::PermissionDenied、created_at は std のみで ISO8601 UTC 生成、id はファイル名 stem
- **検証(PJM 再実行)**: build 0 / vitest 0 / cargo test 0(26 passed) / clippy 0。残 allow 3 件はすべて T08 で除去予定
- **申し送り(T07)**: Canvas 反映の主経路は `capture://completed` イベント購読(ショートカット/トレイ起点と共通化)。IPC 仕様は docs/docs/project.md

### 2026-09-23 — T05 完了

- **やったこと**: `capture/screencapture.rs`(ScreenCaptureCli、ファイル有無で Completed/Cancelled)、`capture::run()` / `run_with()`(権限・プロバイダ注入)、RunError
- **検証(PJM 再実行)**: build 0 / vitest 0 / cargo test 0(12 passed) / clippy 0。テストで実 screencapture は起動しない
- **PJM 判断**: `request_screen_recording_access` は恒久未使用にしない。T08 で未許可時に 1 回呼ぶ(OS ダイアログ表示＋システム設定の画面収録リストにアプリを登録させるため。呼ばないとリストに出ずユーザーが許可できない恐れ)→ その後「システム設定を開く」導線。`capture_dir` の未使用 re-export は T06 で削除(YAGNI)

### 2026-09-23 — T04 完了

- **やったこと**: `capture/permission.rs`(CoreGraphics 自前 FFI、unsafe は 2 呼び出しに限定、`to_permission` 純粋関数テスト 2 件)
- **検証(PJM 再実行)**: build 0 / vitest 0 / cargo test 0(7 passed) / clippy 0
- **申し送り**: T05 は `preflight_screen_recording_access()` を使い permission の allow を外す / フロントの「未確認」状態は T08 で TS 側に持つ / 実機の戻り値は T18 手動確認

### 2026-09-23 — T03 完了

- **やったこと**: `capture/mod.rs`(CaptureProvider trait 1 メソッド・CaptureOutcome・CaptureKind::Range・CaptureResult)、`capture/tempfile.rs`(一意パス生成、std のみ)
- **検証(PJM 再実行)**: build 0 / vitest 0 / cargo test 0(5 passed) / clippy 0
- **申し送り**: 骨組みの `#[allow(dead_code)]` は T06 完了時点で全て外れていること(T06 の完了確認で grep する) / `created_at` の生成方式(std のみ vs chrono)は T06 で決定 / 権限チェックは `capture::run()` 側で呼ぶ(ARCH §7.1)

### 2026-09-23 — T02 完了

- **やったこと**: `error.rs`(AppError, thiserror 2)・`commands.rs`(greet 移設)追加、lib.rs 配線。docs/project-config 反映
- **検証(PJM 再実行)**: build 0 / vitest 0 / cargo test 0(2 passed) / clippy 0
- **申し送り**: `AppError` の `#[allow(dead_code)]` は実際に使うコマンド追加時(T05〜)に外す

### 2026-09-23 — T01 完了

- **やったこと**: 人間が rustup で Rust 1.98.1 を導入。PJM がスモークテスト全体を実行、project-config §11 の Rust 未導入エントリを PATH の注意に更新
- **検証**: `npm run build` exit 0 / `npm run test:run` exit 0 / `cargo test` exit 0(0 tests) / `cargo clippy -D warnings` exit 0
- **コミット**: なし(人間の方針待ち)

### 2026-09-23 — T01 実装(Rust 検証待ち)

- **やったこと**: Vitest 5 導入(`test`/`test:run`)、`src/test/smoke.test.ts`、vite.config.ts に test 設定、lib.rs の format! を clippy 対応、project-config §2/§3/§11・docs/docs 反映
- **検証**: `npm run build` exit 0 / `npm run test:run` 1 passed。`cargo` 未インストールのため Rust 側 2 コマンドは未実行
- **コミット**: なし(人間の方針待ち)

### 2026-09-23 — ゲート3 通過

- **人間の決定**: lint は ESLint なし・`cargo clippy -D warnings` をスモークに追加 / CI は作らない / T15・T16 を T07 直後に前倒し
- **やったこと**: TASK 文書への反映をプランナーに依頼、T01 を開発者に委任

### 2026-09-23 — Phase 3 完了

- **やったこと**: プランナーが TASK_tadcap_mvp.md を生成(T01〜T18、1 タスク=1 セッション粒度、手動確認チェックリスト 7 項目)。並行可能は T13/T14 のみ → 逐次で問題なし
- **スモークテスト案**: `npm run build && npm run test:run && cargo test --manifest-path src-tauri/Cargo.toml`(T01 で導入)

### 2026-09-23 — ゲート2 通過

- **やったこと**: ゲート2 決定を ARCH に反映。grep で未解決【要確認】0・第三者権限プラグイン残存 0 を確認。Phase 3 をプランナーに委任
- **申し送り**: 設定画面 URL `x-apple.systempreferences:...Privacy_ScreenCapture` は非公式のため【仮定】(実機で確認)

### 2026-09-23 — Phase 2 完了

- **やったこと**: アナリストが ARCH を生成(CaptureProvider trait / 画像は一時ファイル+asset protocol・最終画像はバイト列 / OS 起点はイベント / Dock 非表示=ActivationPolicy::Accessory / フロント 4 モジュール)
- **申し送り**: §15【要確認】4 件(権限チェック方式・Capture.kind・クリップボード fallback クレート・E2E 手段)をゲート2 で提示

### 2026-09-23 — ゲート1 通過

- **やったこと**: ゲート1 決定を PRD に反映(MVP 8 機能・全 9 実装フェーズ)。grep で未解決【要確認】0 を確認。人間が「そのまま進めて」と指示 → Phase 2 着手
- **申し送り**: FR-004 既定キーは実装時に衝突確認して確定 / FR-009 Dock 非表示は【仮定】(G2 で確認)→ 同日人間決定済み・PRD 反映済み

### 2026-09-23 — ゲート1 協議中

- **人間の決定**: F-04 グローバルショートカットを MVP に含める(「Cmd+Shift+4 のような使い方」が目的)。PRD へは残りの回答とまとめて反映予定(未反映)
- **協議中**: ScreenCaptureKit 移行の是非(人間は非機能の改善を希望)。PJM 推奨=MVP は CLI+capture trait で差し替え可能にし、Phase 4 で起動レイテンシを実測して判断
- **F-04 派生の未決**: 既定キー(Cmd+Shift+4 は OS 予約)、常駐方式(F-08 を MVP に入れるか)

### 2026-09-23 — Phase 1 完了

- **やったこと**: アナリストが `output/prd/PRD_tadcap_mvp.md`(302 行、出力契約 §1〜§11 充足)を生成。見出し構成を PJM が確認
- **申し送り**: 【要確認】8 件(未決事項 4 + NFR 曖昧点 2 + 整合性 2: F-04 の Must/MVP 外矛盾・テーマ対応)をゲート1 で人間に提示済み

### 2026-09-23 — PJM 起動

- **やったこと**: TEAM_PJM 起動。本ノート作成。Phase 0 はスキップ判定。Phase 1(PRD)をアナリスト subagent に委任
- **判断**: 承認モード=通常、実装モード=逐次(指定なしのため既定)
- **未完了 / 申し送り**: Phase 1 の完了確認と G1 提示
