# AGENTS.md

このファイルは、このリポジトリで作業する**人間と AI エージェント共通のガイド**です。

## 1. まず読む順番

1. [README.md](README.md) / [READMEJP.md](READMEJP.md) — MMAPs / VCF Blender アドオンの構成と使い方
2. 研究全体の背景・課題は `~/ai-brain/memory/projects/research-koizumi-lab.md`（Zed ACP からは `ai-brain-vaults` MCP の `brain_read_note` / `brain_search` で参照）

## 2. 真実の置き場所（Single Source of Truth）

| 情報 | 置き場所 |
|---|---|
| Blender アドオン実装 | 本リポ（`mmaps/` が MMAPs 本体、`vcf/` が開発中 VCF） |
| 論文メモ・光学テーマ・班 MTG 議事録 | `~/Research/atlas/`（`ai-brain-vaults` MCP で `MMAPs` 等を検索） |
| 光学の基礎理論・2D 幾何学検証 | `~/Research/optics-study/`（第7章 `07_aerial_imaging_and_mmaps.md` 等） |
| 実験・レンダリング生データ（非 Git） | 高速ローカル書込は `~/exp_data/` → 完了後は `~/GoogleDrive/exp_data/` へアーカイブ |

## 3. 絶対に守ること

- **大容量の `.blend` 実験データやレンダリング出力を不用意にコミットしない。**
- **Windows ユーザー名（`ivy` / `masak`）をコードにハードコードしない。** 相対パスまたは `~` / `os.path.expanduser` を使う。
- **大学 Google Drive（`G:\`）に新規データを保存しない。** 個人 `~/GoogleDrive/` を使用する。
