# ComfyUI-H3-Edit

[English README](./README.md)

**MiniMax-H3** 向けのオールインワン動画編集カスタムノードです。フィルムストリップ付きトリミングバーでの動画読み込み・範囲指定、**ネイティブ SAM 3.1** によるリアルタイムマスクプレビュー＆トラッキング、内蔵 `vfx_edit` LoRA（`MiniMaxH3AddGuide`）、**ネイティブ Context Windows**（`STATIC_STANDARD`）、ドラフト生成からの `MiniMaxH3LatentUpscaleWithModel` による元解像度復元、`VideoDeflicker`、元動画への自動差し戻し結合までを 1 ノードに統合しています。**Nodes 1.0 / Nodes 2.0** 両対応です。

> *このノードは **Gemini** で作成しました。*

---

## 主な機能

* **動画読み込み＆フィルムストリップ付きトリミングバー**
  * **Load Video** またはプレビュー領域へのドラッグ＆ドロップで動画を読み込み。
  * フィルムストリップ（コマサムネイル）付きトリミングバーに、ズーム（`-` / `1.0x` / `+`）、表示 ON/OFF、`All` リセット、`Shift+クリック` での端スナップ、再生／一時停止（`▶ / ⏸`）、シークバー、ミュート、ボリュームスライダーを搭載。
  * 生成時のみ MiniMax-H3 の `17k + 5` フレーム格子へ自動パディング整合（`Snap 17k+5`）し、デコード後に元の編集区間長へ正確に戻します。
* **ネイティブ SAM 3.1 マスク＆リアルタイムプレビュー**
  * ComfyUI ネイティブの SAM 3.1 パイプライン（`CheckpointLoaderSimple` → `CLIPTextEncode` → `SAM3_VideoTrack` → `SAM3_TrackToMask`）を内蔵。
  * **🎯 Preview** で現在フレームを即座にマスク確認、**🎬 Track** でトリム区間全体をトラッキング＆キャッシュ（そのまま Queue 実行するとキャッシュを再利用）、**✕** でマスクと SAM プロンプトを一括クリア。
  * **SAM Threshold**（`0.05–0.99`、既定 `0.50`）に加え、**Mask Grow**・**Mask Blur**・**Mask Invert**・オーバーレイ透明度をプレビューへリアルタイム反映。
  * マスク適用方式は `post_composite`（推奨・光影が自然）／`latent_mask`／`both`／`off` を切替可能。
* **3 つの編集モード＆内蔵 Edit LoRA**
  * `addguide_edit` *（既定）*：`MiniMaxH3AddGuide`（`frame_idx=0`）＋内蔵 Edit LoRA（[Alissonerdx/Minimax-H3-ComfyUI](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI) の `vfx_edit` LoRA 等）を使用。プロンプト先頭に `vfx_edit:` が無ければ自動付与。FFP（First Frame Propagate）用の `ref_image` 入力にも対応。
  * `refvideo_no_lora`：`MiniMaxH3ReferenceToVideo` を使った LoRA 不要の参照編集モード。
  * `latent_inpaint`：SAM マスク領域のみを再生成する LoRA 不要のインペイントモード。
  * 外部 `prompt_input` ソケットを接続すると、ノード内の Edit Prompt 欄が自動でグレーアウトして外部入力優先になります。
* **ネイティブ Context Windows ＋ ドラフト → Latent Upscale ＋ Deflicker**
  * CCW ではなく ComfyUI ネイティブの `IndexListContextHandler`（`STATIC_STANDARD`、`pyramid` / `overlap-linear` / `flat`、`FreeNoise`）を適用（H3 ネイティブ既定値 `length = 124`, `overlap = 39`）。
  * `Draft Scale`（既定 `auto_960`）で 1 パス目を高速生成し、2 パス目で `MiniMaxH3LatentUpscaleWithModel` により元解像度へ復元（AddGuide 適用前の素のコンディションを使用、既定 `upscale_denoise = 0.30`）。
  * `VideoDeflicker` 内蔵（既定 `1.00`、`optical_flow_model` 未接続時は自動スキップ）。
  * `splice_full_video` で編集区間だけを元動画の前後・元音声へ自動差し戻ししてフル尺出力（`edited_segment_only` も選択可能）。
* **コンパクトな 2 カラム UI**
  * 接続数バッジ付きの I/O 折りたたみボタン（`▾ I/O` / `▸ I/O`）。
  * フォルダ型 3 タブ（`Edit / Mask` / `Sampler / Ctx` / `Up / Out`）、数値の水平ドラッグ調整、ネイティブ準拠の 32-bit シードシャッフル、全項目英語ツールチップ完備。

---

## インストール

### ComfyUI Registry / ComfyUI-Manager から導入

ComfyUI-Manager で **`ComfyUI-H3-Edit`** を検索するか、`comfy-cli` でインストールします：

```bash
comfy node registry-install comfyui-h3-edit
```

### 手動インストール

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/javawock7618/ComfyUI-H3-Edit.git
cd ComfyUI-H3-Edit
pip install -r requirements.txt
```

配置後、ComfyUI を再起動してブラウザを強制リロード（`Ctrl + F5`）してください。

---

## 基本的な使い方

1. **`ComfyUI-H3-Edit`** ノードを配置し、MiniMax-H3 の `model`・`clip`・`vae_video`・`vae_audio`（および任意で `latent_upscale_model`・`optical_flow_model`・`ref_image`・`prompt_input`）を接続します。
2. 動画をプレビュー領域へドロップ（または **Load Video**）し、フィルムストリップの左右ハンドルで編集区間を指定します。
3. **`Edit / Mask`** タブで設定します：
   * `addguide_edit` モード時は **Edit LoRA** に `vfx_edit` LoRA を選択します。
   * *（マスクを使う場合）* **SAM 3.1 Ckpt** を選択し、対象を英語で入力して **🎯 Preview**（1フレーム確認）または **🎬 Track**（区間トラッキング）を実行します。必要に応じて **SAM Threshold**・**Mask Grow**・**Mask Blur** を調整します。
4. **Edit Prompt** に編集指示を入力（または `prompt_input` を接続）して Queue 実行します。

---

## 入出力

* **必須入力：** `model`, `clip`, `vae_video`, `vae_audio`
* **任意入力：** `prompt_input`, `ref_image`, `latent_upscale_model`, `optical_flow_model`
* **出力：**
  * `images` (`IMAGE`)：元動画へ差し戻し結合したフル尺動画（または編集区間のみ）
  * `audio` (`AUDIO`)：元音声維持（`keep_original`）／H3生成音声（`generated_h3`）／無音（`mute`）
  * `mask` (`MASK`)：後処理済みの SAM 3.1 マスク
  * `edited_segment` (`IMAGE`)：編集区間のみのフレーム列
  * `fps` (`FLOAT`)：元動画のフレームレート

---

## 同梱ワークフロー

* **`workflows/ComfyUI-H3-Edit.json`**：MiniMax-H3 ローダー群（Model / CLIP / Video・Audio VAE / Latent Upscale Model / Optical Flow）、任意の `llama.cpp` プロンプト拡張（`prompt_input`）、`ComfyUI-H3-Edit`、`jvX_PreviewVideo` を接続したサンプルワークフローです。

---

## ライセンス

GNU General Public License v3.0 — 詳細は [LICENSE](./LICENSE) を参照してください。
