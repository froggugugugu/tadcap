# プロジェクト情報

> **これはテンプレートです。** セットアップ直後は空の状態です。
> 以下のいずれかの方法で内容が生成されます:
> - `/architecture` スキル実行時に自動生成
> - `/implementing-features` スキル実行時に自動更新
> - PJMチームのPhase 2以降で自動生成
>
> **生成方法**: `project-config.md` のセクション1〜3, 5, 7, 11〜12 を基にAIが生成・メンテナンスする。
> ルーティング・ストア一覧はAIがコードベースから自動生成する。
> 人間が直接編集しても良いが、`project-config.md` との整合性を保つこと。

## 概要

<!-- project-config.md セクション1 から展開 -->

## コマンド

<!-- project-config.md セクション3 から展開 -->

```bash
npm install                # 依存インストール
npm run dev                # Vite 開発サーバー
npm run build              # tsc && vite build
npm run test               # Vitest（watch）
npm run test:run           # Vitest 一回実行
npm run test:scripts       # scripts/*.test.mjs(node --test)
npm run deps:cooldown      # Cargo.lock の公開 7 日未満の版を互換範囲の古い版へ戻す(--check で確認だけ)。npm 側は npm update --min-release-age=7
cargo test --manifest-path src-tauri/Cargo.toml
cargo clippy --manifest-path src-tauri/Cargo.toml -- -D warnings
npm run e2e               # Playwright E2E(chromium のみ。初回は npx playwright install chromium)。Tauri IPC は e2e/fixtures/tauriMock.ts のモック
npm run mask:fixtures      # 自動マスキングの本番の評価セット(eval/masking/)の画像と truth.json を作り直し、自己検査する(:holdout / :holdout2 / :holdout3 で各ホールドアウト)
MASK_EVAL_LABEL=<名前> cargo test --manifest-path src-tauri/Cargo.toml masking::eval -- --ignored --nocapture
                           # 実機で検出率を測る(読み取りに OS の文字認識を使うため Mac で実行)。MASK_EVAL_SET=holdout3 等でホールドアウト。使い方と注意は project-config.md §3
npm run licenses           # THIRD_PARTY_LICENSES.md(依存のライセンス全文)を作り直す。依存を変えたら実行してコミット(release.yml が licenses:check で照合)
npm run dist:mac           # 配布物 release/Tadcap-<版>-arm64.dmg / .zip(APPLE_SIGNING_IDENTITY 等があれば Developer ID 署名 + 公証、無ければアドホック署名)
```

リリース: 3 ファイル(`package.json`・`src-tauri/tauri.conf.json`・`src-tauri/Cargo.toml`)の版を揃えてコミット → `git tag v<版>` → タグを push。`.github/workflows/release.yml` が検証して GitHub Releases に公開し、`scripts/install.sh`(紹介ページから配信)が最新版を入れる。
release.yml は Environment `release` の Secrets で Developer ID 署名 + 公証し、公証されていなければ失敗する。手順と Secrets は `docs/release-notarization.md`。
週次の依存更新: `.github/workflows/weekly-deps.yml`(毎週月曜 03:17 UTC)が公開 7 日以上の版へ更新(脆弱性の修正は即時)→ 監査 → パッチ版上げ → release.yml と同じチェックを読取専用ジョブで行い、更新があれば別ジョブが lockfile・ライセンス一覧・版の行だけであることを検証して main とタグ `v<版>` を push し、release.yml を起動する(公開前に Environment `release` の承認が要る)。GitHub Actions の更新は `.github/dependabot.yml`(7 日クールダウンの PR)。 Cargo で 7 日未満の版を戻せないときは更新前の版へ退避し、それも無理なら Cargo.lock を据え置いて警告だけ出す(次回に持ち越し、npm 更新と監査は続行)。PR(Dependabot 含む)には `.github/workflows/ci.yml`(監査 + release.yml と同じチェック、読取専用・secrets なし)が走る。リポジトリ設定で Dependabot alerts / security updates を有効化(2026-12-10)。

スモークテストコマンド(全タスク共通、ゲート3 決定):

```bash
npm run build && npm run test:run && cargo test --manifest-path src-tauri/Cargo.toml && cargo clippy --manifest-path src-tauri/Cargo.toml -- -D warnings && npm run e2e
```

(E2E は T13 以降に含める。Bash では先頭に `. "$HOME/.cargo/env" &&` が要る)

## 技術スタック

<!-- project-config.md セクション2 から展開 -->

| カテゴリ | 技術 |
| -------- | ---- |
| テスト   | Vitest 5.0.1（TS ユニット、T01 で追加） |
| 状態管理 | ライブラリ導入なし。`src/canvas/canvasState.ts` 等モジュール単位の薄い状態オブジェクト + 購読関数(ARCH §1.3 決定#1、T07 で `canvasState` を追加) |
| 画像描画 | HTML5 Canvas(ブラウザ標準API）。`src/canvas/render.ts` が画像を読み込み Canvas に原寸描画する(T07)。画像は `read_capture_image` コマンドのバイト列 → `Blob` → ObjectURL で読む(asset protocol は webview と別オリジンで Canvas を汚染するため撤去、実機不具合②〜⑤)。矢印描画(`src/canvas/tools/arrowTool.ts`、既定色 `#FF5C8A`)・座標変換(`src/canvas/coords.ts`)・ツール切替UI(`src/ui/toolbar.ts`)をT09で追加。T24【改訂 2026-09-24】で矢印をテーパー形状(`computeTaperArrowPolygon()`)化し、描画色の参照元を`--arrow-color`から`toolSettings`(下記)へ変更した。T25【新設 2026-09-24】で矩形枠ツール(`src/canvas/tools/rectangleTool.ts`、塗りつぶしなしの`ctx.strokeRect()`、線幅はCanvas対角線基準のローカル定数)を追加した。T26【新設 2026-09-24】で円(楕円)枠ツール(`src/canvas/tools/ellipseTool.ts`、塗りつぶしなしの`ctx.ellipse()`+`ctx.stroke()`、線幅・Shift正円補正はT25と同じ算出式をローカルに複製)を追加した。T25追補【改訂 2026-09-24】で人間フィードバックを受け、矢印の終点側太さ(典型サイズ20px前後、上限48px/下限6px)・矢じり寸法(長さ=胴×3、幅=胴×2.4)・始点比率(0.15)を引き上げ、焼き込み時に半透明ドロップシャドウ(`arrowShadowParams()`)を追加した(project-config.md §11参照)。T31【改訂 2026-09-24】で矢印の終点側太さをさらに1.5倍(典型30px、上限72px/下限9px)にし、矢印・矩形・円は描いた直後に「編集中」(ハンドルでリサイズ・移動、ハンドルは重ねたオーバーレイcanvasに描画)となり確定操作で焼き込む方式にした(`src/canvas/pendingShape.ts`・`shapeEdit.ts`・`tools/shapeTools.ts`)。T32【改訂 2026-09-24】で矢印・矩形・円は焼き込まずオブジェクト(1画像50個まで、超過分は古い順にベースへ焼き込み)として保持し、表示canvasは毎回「ベース(オフスクリーンcanvas)+全オブジェクト」を合成する方式にした(`src/canvas/documentState.ts`・`documentSurface.ts`・`objectModel.ts`・`commands.ts`)。T27【新設 2026-09-24】でテキストツール(`src/canvas/tools/textTool.ts`、クリック位置に重ねた`<input>`で入力しEnter/blurで`ctx.fillText()`焼き込み、フォントはシステムフォント・実寸は画像対角線基準) |
| メニューバー常駐 | Tauri コア機能 `tray-icon` feature（追加クレートなし、T15）。`src-tauri/src/tray.rs` が「キャプチャ/エディタを開く/終了」3項目メニューを構築し、Dockアイコンは v0.3.1 から表示する(以前は `ActivationPolicy::Accessory` で非表示。Dockのアイコンを押すと`RunEvent::Reopen`でエディタを前面に出す)。エディタの前面化は `objc2` 0.6 / `objc2-app-kit` 0.3(macOSのみ。tao が既に依存している版・機能の範囲)で `NSApplication::activate` + `NSWindow::orderFrontRegardless` を併用する(実機不具合①) |
| グローバルショートカット | `tauri-plugin-global-shortcut` 2.x（Rustクレートのみ、T16）。`src-tauri/src/shortcuts.rs` が既定キー `Cmd+Shift+2` を登録し、押下（`ShortcutState::Pressed`）時に `tray::run_capture_and_show_editor()` を呼ぶ。JS側パッケージ・`capabilities/default.json` の権限追加はいずれも不要(フロントから呼ばずRustネイティブAPIのみで完結するため) |
| クリップボード | `tauri-plugin-clipboard-manager` 2.x（JS/Rust両方、T12）+ `arboard` 3.x（Rustフォールバックのみ、T12）。`src/ipc/clipboard.ts::copyToClipboard()` がまず `@tauri-apps/api/image::Image.new(rgba, width, height)` + `writeImage()`(主経路)を試行し、失敗時のみ Rust コマンド `write_image_fallback`(`src-tauri/src/clipboard/mod.rs` が `arboard::Clipboard::set_image()` を呼ぶ)へ切り替える。Canvas の `getImageData()` 由来の生RGBA8を主経路・フォールバック共通のペイロードにしている(ARCH §5.2は`toBlob('image/png')`のPNGバイト列を想定していたが、`arboard`がPNGデコードをサポートせずデコード用クレート追加はARCH承認範囲外のため変更した。理由はproject-config.md §11参照)。フォールバックへの転送は`invoke()`の生ボディ渡し(`Uint8Array`をpayload引数に直接渡す)を使い、JSON配列化によるサイズ膨張を避ける(`width`/`height`はヘッダーで渡す)。`capabilities/default.json` は `clipboard-manager:allow-write-image` のみ追加(読み取り権限は付与しない) |
| 自動マスキング(AM-T03〜T25) | `objc2-vision` 0.3.2(新規、`default-features = false`、文字の読み取りに要る機能だけ)で OS の文字認識を Rust から直接呼ぶ。`objc2-foundation`・`objc2-core-foundation`・`regex` を直接依存に昇格(いずれも既に `Cargo.lock` にあった)。辞書は `include_str!` で埋め込む自作のテキスト。npm の依存は増やしていない。方式の判断は `output/design/ADR_001_text-recognition.md` |

## IPC コマンド一覧

<!-- AIがコードベース(src-tauri/src/commands.rs, lib.rs の invoke_handler)から自動生成 -->

| コマンド | 引数 | 戻り値 | エラー | 送出イベント |
| -------- | ---- | ------ | ------ | ------------ |
| `capture_screen`(T06、T16で `async fn` 化) | なし(`AppHandle` は Tauri が自動注入。フロントの `invoke()` 呼び出しに引数不要) | `Option<CaptureResult>`。`CaptureResult = { id: string, sourcePath: string, kind: "range", createdAt: string(ISO8601, UTC, 例: `2024-01-01T00:00:00.000Z`), pixelRatio: 1 | 2 | null }`(`pixelRatio` は撮影 PNG の pHYs から読んだ画面の倍率。分からなければ `null`、QE-T04)。Escキャンセル時、または他起点(トレイ/ショートカット)が実行中で多重起動を防いだ場合は `null`(`Ok(None)`) | `AppError` は文字列としてシリアライズされる。固定文字列 `"permission_denied"` = 画面収録権限未許可(NFR-002。フロント側はこの文字列で専用の案内導線に分岐する、T08)。v1.2.0: `screencapture` が非 0 で終わり、stderr に出力があり、ファイルも無いときは `Internal`(「screencapture が失敗しました(終了コード: N)」。stderr の中身は含めない)。ファイル無しで終了コード 0 または stderr が空なら Esc キャンセル(`null`)。トレイ・ショートカット起点では `capture://error` で届き、フロントは `captureErrorMessage()` を通したトーストで知らせる | 撮影成功時(`CaptureResult` が取得できた場合)のみ `capture://completed` に `CaptureResult` と同じペイロードを emit。Escキャンセル時はイベントを送出しない。グローバルショートカット(T16)・トレイメニュー(T15)起点のキャプチャも同じイベントで通知され、フロントエンドは起点を区別しない(ARCH §5.2) |
| `check_screen_recording_permission`(T08、`async fn`) | なし | `ScreenRecordingPermission`(camelCaseにシリアライズされ `"granted"`/`"notGranted"` のいずれか)。未許可の場合、Rust側が `request_screen_recording_access()` を1回呼びOSの許可ダイアログ表示とシステム設定「画面収録」一覧へのアプリ登録を行う(PJM決定 2026-09-23) | 発生しない(`spawn_blocking` の `JoinError` のみ `AppError::Internal` に変換) | なし |
| `read_capture_image`(実機不具合②〜⑤、`async fn`) | `{ path: string }`(`CaptureResult.sourcePath`) | `tauri::ipc::Response`(PNGの生バイナリ。JSは `ArrayBuffer` で受け取る) | `AppError::Internal`(正規化後のパスがキャプチャ専用ディレクトリ直下でない・PNG通常ファイルでない・I/Oエラー) | なし |
| `activate_app`(v0.2.2、`async fn`) | なし | `()` | 発生しない(OSがアクティブ化を拒否しても成功扱い) | なし。テキスト入力欄のフォーカス時にフロント(`ipc/app.ts::requestAppActivation`、即時+150ms後に1回)が呼ぶ。非アクティブかつウィンドウ表示中のときだけ`NSApplication::activate`を要求(`window_front.rs::should_request_activation`)。`WindowEvent::Focused(true)`でも同じ処理を行う(`lib.rs`) |
| `open_screen_recording_settings`(T08) | なし | `()` | `AppError::Internal`(`opener` プラグインの起動失敗時) | なし。固定URL `x-apple.systempreferences:com.apple.preference.security?Privacy_ScreenCapture` のみを開く(フロントエンドからURLは渡せない、ARCH §12) |
| `write_image_fallback`(T12、`async fn`) | 通常のJSON引数ではなく `tauri::ipc::Request` の生ボディ(RGBA8バイト列)+ ヘッダー(`x-tadcap-image-width`/`x-tadcap-image-height`) | `()` | `AppError::Internal`(ヘッダー欠落・不正値、`width*height*4`とバイト長の不一致、`arboard`の書込失敗のいずれも`Internal`に集約。専用バリアントは追加しない、YAGNI) | なし |
| `scan_sensitive_text`(AM-T18、`async fn`) | `tauri::ipc::Request` の生ボディ(ベースの PNG のバイト列。ヘッダーなし、幅・高さは IHDR から読む) | `MaskCandidate[]` = `{ x, y, width, height, kind }`(整数ピクセル・余白込み・画像内、`kind` は 4 分類。文字列は含まない。`docs/data-model.md`) | `"text_scan_busy"`(別の読み取りが実行中)/ `"text_scan_failed"`(生ボディでない・PNG でない・上限超過・読み取りの失敗)。原因の詳細は含めない | なし。`spawn_blocking` で実行し、経過時間だけを `[tadcap:latency] origin=mask scan_ms=<ms> size=<w>x<h>` で標準エラーへ |
| `get_shrink_copy`(QE-T05、`async fn`) | なし | `boolean`(縮めてコピーがオンか。`settings.json` の `shrinkCopy`) | 発生しない | なし |
| `set_shrink_copy`(QE-T05、`async fn`) | `{ enabled: boolean }` | `boolean`(保存後の値) | `"settings_save_failed"`(保存に失敗。値は変わらない) | なし。`SettingsStore::update()` で `shrinkCopy` の 1 項目だけを変えて保存する |
| `get_capture_shortcut`(KS-T4、`async fn`) | なし | `CaptureShortcutInfo`(camelCase: `{ accelerator: string(`global-hotkey` 形式、例 `"shift+super+Digit2"`), isDefault: boolean, registered: boolean }`) | 発生しない | なし |
| `set_capture_shortcut`(KS-T4、`async fn`) | `{ accelerator: string }` | `CaptureShortcutInfo`(変更後の状態) | 固定文字列 `"shortcut_invalid"`(修飾キーなし等)/ `"shortcut_cmd_only"`(⌘ と 1 キーだけ)/ `"shortcut_reserved"`(⌘⇧3/4/5)/ `"shortcut_register_failed"`(OS 登録に失敗。元のキーに巻き戻す)/ `"settings_save_failed"`(保存に失敗) | なし。`shortcuts.rs::swap_registration()` が 登録解除 → 新キー登録 → 保存 の順に進め、途中で失敗したら元のキーを登録し直す |
| `reset_capture_shortcut`(KS-T4、`async fn`) | なし | `CaptureShortcutInfo`(既定 ⌘⇧2 に戻した状態) | `set_capture_shortcut` と同じ | なし |
| `set_shortcut_recording`(KS-T4、`async fn`) | `{ recording: boolean }` | `()` | 発生しない | なし。`true` の間はキャプチャのショートカットを押してもキャプチャしない(設定画面の入力欄にフォーカスがある間)。フロントは起動時にも `false` を送って再読込後の記録中を解除する |

トレイメニュー(`src-tauri/src/tray.rs`、T15)・グローバルショートカット(`src-tauri/src/shortcuts.rs`、T16)は
`#[tauri::command]` ではなく、それぞれ `on_menu_event`/`with_handler` ハンドラから直接
`tray::run_capture_and_show_editor()`(内部で `commands::run_capture` を呼ぶ共通処理)を呼ぶ。失敗時(画面収録権限未許可 等)は
`capture://error` イベントに `AppError` と同じ文字列ペイロードを emit したうえでエディタウィンドウを前面表示する
(ARCHに失敗系イベント名の規定が無いため T15 で最小追加。フロント側は `src/ipc/capture.ts::onCaptureError()` で購読する、T08)。
トレイメニューとアプリメニューの「設定…」(KS-T6)は `settings://open` イベント(ペイロードなし)を emit し、フロントは `src/ipc/settings.ts::onSettingsOpen()` で購読して設定モーダルを 1 つだけ開く(二重に届いても 1 つ)。
アプリ内ボタン・トレイ・グローバルショートカットの3起点は `commands::CAPTURE_IN_PROGRESS`(`AtomicBool`)を共有し、
いずれかが実行中は他の起点からの呼び出しを無視する(多重起動防止、T16)。

## ルーティング

<!-- AIがコードベースから自動生成 -->

| パス | ページ | 機能 |
| ---- | ------ | ---- |
| `/`(`index.html` 単一) | メインエディタ画面 | キャプチャ起動ボタン・Canvas表示(T07)。クライアントサイドルーターは導入しない(ARCH §8) |

## ストア一覧

<!-- AIがコードベースから自動生成 -->

| ストア | 責務 |
| ------ | ---- |
| `canvasState`(`src/canvas/canvasState.ts`、T07) | Canvasに表示中の画像(`CanvasImage \| null`)の保持・購読通知(ARCH §6.1)。T09で選択中ツール(`activeTool: "arrow" \| "mosaic" \| "rectangle" \| null`)・描画中フラグ(`isDrawing`)を追加。T25で`"rectangle"`を追加。今の `ToolId` は `"arrow" \| "mosaic" \| "rectangle" \| "ellipse" \| "text" \| "stamp" \| "spotlight" \| "crop"`(QE-T13・T16・T21 でスタンプ・スポットライト・トリミングを追加) |
| `permissionState`(`src/ipc/permissions.ts` の `PermissionState` 型、T08) | 画面収録権限の状態(`"unconfirmed" \| "granted" \| "notGranted"` の3値、ARCH §6.1)。Rust側は `Granted`/`NotGranted` の2値のみ(PJM決定 2026-09-23)。専用のシングルトンストアは持たず、`src/main.ts` がボタンの `invoke` reject・`capture://error` イベント・起動時チェックの3入口から `src/ui/permissionBanner.ts` の表示/非表示を直接呼び出す |
| `historyStore`(`src/history/historyStore.ts`、T14) | セッション内 `HistoryItem[]`(`id`/`thumbnail`/`image`/`createdAt`)の保持・購読通知(ARCH §6.1、FR-010)。永続化なし(アプリ終了で破棄)。`capture://completed`受信時に追加・選択、履歴切替直前・クリップボードコピー成功時に選択中項目のimage/thumbnailを上書き(PJM決定 2026-09-23)。上限は件数`HISTORY_LIMIT`(20件)と合計バイト数`HISTORY_BYTES_LIMIT`(300MB、履歴画像・サムネイル+退避の実測値)。超えたら表示中以外の古いものから破棄(v0.2.0後フィードバック、旧【仮定】50件) |
| `toolSettings`(`src/canvas/toolSettings.ts`、T21) | 矢印/矩形/円/テキスト共通の現在色(`color: string`、既定`#FF5C8A`)・テキストのフォントサイズ段階(`fontSize: "small" \| "medium" \| "large"`、既定`"medium"`)の保持・購読通知(ARCH §6.1、FR-013)。QE-T12 でこれから置くスタンプの種類 `stampKind`(`StampGlyph`、既定 `"number"`、取り消し対象外)を追加し、QE-T13 で `ui/stampKindPicker.ts` から切り替える。永続化なし(アプリ起動中のみ)。モザイクは参照しない |
| `undoStack`(`src/canvas/undoStack.ts`、T23) | 焼き込み操作(矢印/矩形/円/テキスト/モザイク)ごとの差分(変更矩形+ピクセル)を保持するUndo/Redoスタックの保持・購読通知(ARCH §6.1・§6.4、FR-014)。永続化なし。件数上限`UNDO_STACK_LIMIT`(30件、Undo・Redo双方)超過時は最も古いものから破棄。`clearUndoStack()`は新規Capture読込・履歴項目再読込の完了後に呼ぶ想定(呼び出しは`main.ts`側、T24以降)。T32で要素を`DocumentCommand`に変更し、クリアは`documentState.ts::resetDocument()`経由 |
| `documentState`(`src/canvas/documentState.ts`、T32) | 表示中画像のドキュメント(ベース・オブジェクト配列・選択中id・ドラッグ中の下書き)の保持・操作・購読通知。永続化なし。新規Capture読込・履歴項目再読込で`resetDocument()`。QE-T18 で撮った時点の画像の大きさ `captureSize`(`getCaptureSize()`。モザイクの粗さの基準。`resetDocument()` で画像の大きさ、`restoreDocument()` で退避の値、トリミングでは変えない)、QE-T20 で `applyCrop(rect)`(切り詰めを取り消し 1 手の `group` で積む) |
| `cropSession`(`src/canvas/cropSession.ts`、QE-T21) | 確定前のトリミング範囲(`{ rect } \| null`、画像の内側に収めた小数のまま。整数化は確定時の `normalizeCropRect()`)。取り消し対象外・永続化なし。書き換えるのは `tools/cropTool.ts`(開始・範囲の変更・Enter / Esc・やめる条件の購読: ツールの変化・自動マスキングの開始・ドキュメントの大きさの変化)・`ui/cropBar.ts`(確定・やめる)・`main.ts`(画像を差し替える前の `cancelCrop()`)・`ui/undoButton.ts`(範囲の指定中の ⌘Z)だけ |
| `maskSession`(`src/canvas/maskSession.ts`、AM-T06) | 自動マスキングの処理の状態(`idle`/`scanning`/`review`)・token・対象の画像の参照・候補(矩形・種類・外したか)。永続化なし(メモリのみ)。読み取った文字列は持たない。書き換えるのは `ui/autoMask.ts`(開始・結果・一括モザイク・やめる)・`ui/maskOverlay.ts`(外す/戻す)・`main.ts`(画像を差し替える前の `discardMaskSession()`)だけ |

## アプリ内のキー操作(ツールの 1 キー切替・色のプリセット・矢印キー)

<!-- AIがコードベースから自動生成(QE-T02) -->

修飾キーなしの 1 キーでツールを切り替える(FR-013)。表は `src/ui/toolKeys.ts` の `TOOL_KEYS` 1 か所で、ツールボタンの `aria-label`・`title`(`矢印(A)` の形)・`aria-keyshortcuts` も同じ表から組み立てる。`event.code`(物理キー)で引くので日本語入力がオンでも同じキーで動く。

| キー | ツール |
| ---- | ------ |
| `A` | 矢印 |
| `R` | 矩形 |
| `O` | 円 |
| `T` | テキスト |
| `N` | スタンプ(番号・✓・×・!・?。種類はスタンプツールの間だけ出る切替で選ぶ、QE-T13) |
| `M` | モザイク |
| `S` | スポットライト(QE-T16) |
| `C` | トリミング(QE-T21) |
| `1`〜`6` | 色のプリセット(v1.2.0。`src/ui/colorKeys.ts`。`Digit1`〜`Digit6` → `COLOR_PRESETS` の 1〜6 番目。色見本のボタンと同じ `applyPresetColor()` の経路で、選択中の注釈があればその色も変わる。ツールチップは `ピンク(1)` の形) |
| 矢印キー | 選択中の注釈を 1px 動かす(`⇧` で 10px。v1.2.0。`src/ui/selectionKeys.ts::selectionMoveDelta()` → `documentState.ts::moveSelected()`。画像の内側に収め、1 押下 = 取り消し 1 手、端で動かなければ手を積まない) |

- 選んでいるツールのキーをもう一度押すと選択が外れる(ボタンと同じ `toggleActiveTool()`)
- 数字キーが効かない条件はツールの 1 キーと同じ(`toolKeys.ts::isPlainShortcutKey()` と `currentToolButtonContext()` を共有)。矢印キーは選択中のみで、⌘・⌥・⌃ 付き・IME の変換中・入力欄・自動マスキングの処理中/確認中は扱わない(`Shift` と押し続けは許す)
- 効かないとき: 修飾キー付き(⌘C・⌘Z など)・押しっぱなしの繰り返し・IME の変換中・入力欄への入力中・画像が無いとき・ツールボタンが押せないとき(描画中・自動マスキングの処理中/確認中)・設定画面を開いている間
- トリミングの範囲がある間(QE-T22): `Enter` で確定(`applyCrop()`。トースト「切り抜きました。⌘Z で戻せます。」)、`Esc` でやめる。範囲が無いときの `Enter` / `Esc` は既存の選択の操作へ渡す(`bindCropTool()` を `bindSelectionKeys()` より前に結線)。範囲の指定中の ⌘Z / ⇧⌘Z と取り消しボタンは範囲をやめるだけ(`ui/undoButton.ts::resolveUndoCommand()` の `cancelCrop`)

## 制約事項

<!-- project-config.md セクション1, 5, 11, 12 から展開 -->

- パスエイリアス: <!-- project-config.md セクション4.2 -->
- E2Eテスト: <!-- project-config.md セクション8 -->
- Git Hooks: <!-- project-config.md セクション9 -->
