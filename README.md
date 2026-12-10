# 奏汰 Live2D風ビューア（live2d-forge 製 .k2d 再生ページ）

live2d-forge の公式 WebGPU プレイヤーで `avatar.k2d`（首清掃済み・再ビルド版）を再生する単体ページ。

## 構成（CDN 依存なし・全ファイル同梱）
- `index.html` — ビューア本体（このフォルダをそのまま静的配信すれば動く）
- `avatar.k2d` — 奏汰モデル（forge-build/avatar.k2d のコピー、SHA256 一致確認済み）
- `k2d/` — forge 本体 `stage/k2d/` の公式プレイヤー一式（k2d_stage_player.js / engine.js / webgpu_renderer.js / head3d_k2d.js / hair_inertia_k2d.js / acting_director.js / keyshape_k2d.js）

## 再生方式の根拠
- forge README「WebGPU Stage & Embedding .k2d」節の公式スニペットどおり：
  `K2DStagePlayer.fromBytes(canvas, bytes)` → `player.update(dt)` / `player.draw()` を requestAnimationFrame で回す。
- 瞬き・呼吸・体の揺れ・髪物理・微表情（acting director）はエンジン内蔵のアイドル動作で、プレイヤーの `draw()` が `idle/acting` 有効で `stepExternal` を呼ぶため、追加実装なしで自動再生される。

## 操作
- 画面をなぞる／タップ：視線と顔がそちらを向く（ParamAngleX/Y・ParamEyeBallX/Y）
- 「おしゃべり」ボタン：口パクアニメーション ON/OFF（ParamMouthOpenY＋ParamA）
- 「にっこり」ボタン：笑い目＋口角＋ほっぺ（約1.6秒）
- 「ぽよん」ボタン：弾み（triggerBounce、髪物理が揺れる）

## 動作条件
- WebGPU 対応ブラウザ必須（Android：最新 Chrome／iPhone：iOS 26 以降 Safari 等）
- `file://` では動かない。HTTPS または localhost で配信すること（WebGPU はセキュアコンテキスト必須、.k2d の fetch と ES Modules のため）

## 実機フィードバック対応（2026-12-10 第2便）
- 視線追従：Pointer Events に統一し、canvas に `touch-action: none` とポインタキャプチャを付け、ドラッグ中にジェスチャへ奪われないようにした。追従ゲインも拡大（頭ヨー入力 ±20／視線 ±1.0、体の追従も追加）。Playwright のタッチシミュレーション実測：pointermove 24回発火・pointercancel 0、実効 yaw +26.8／−25.0、pitch +17.4、gazeX +0.92／−0.86。
- おしゃべり：口パク波形を変更。ParamMouthOpenY は 1＝原画の開いた笑顔、0＝閉口で、閉↔全開を往復＋フレーズ休止入りの波形にした。実測で mouthOpen が 0.000〜1.000 を往復（>0.9 が約11%／<0.1 が約32%のサンプル）。
- 鼻〜頬の茶色い帯（実機指摘）：PSD 側で確認。頬紅レイヤー（130×42、最大α78の淡いウォッシュ）が帯の位置にあるが、PSD 合成は元絵（clean-rembg.png）と同位置で切り比べて陰影の分布・濃さが一致＝原画どおり。レイヤーのズレや過濃はなし。

## 検証状況（2026-12-10）
- ローカル配信（python http.server）＋ Playwright Chromium で検証：
  - モデル読み込み・初期化成功、コンソールエラー／警告ゼロ
  - テレメトリ：28 描画レイヤー、髪クランプ 15 本、true3d 頭部セーフエンベロープ有効
  - ぽよん：bounceY と髪先端角が反応／おしゃべり：口開きパラメータが変動／ポインタ追従：顔角度・視線が追従／放置時：瞬き（まぶた開度変化）と髪の揺れが継続
- 注意：この VM の Chromium はソフトウェア WebGPU（SwiftShader）のキャンバスをスクリーンショットに合成できず（最小の WebGPU 三角形テストでも真っ白になることを確認）、画素レベルの見た目は VM 内では撮影できなかった。実機 GPU では公式デモ（live2d-workflow.pages.dev/stage/）と同じプレイヤーが動く。
