# ComfyUI Workflow Rescue

![ComfyUI Workflow Rescue cover](assets/cover.png)

**在把 ComfyUI 工作流交給買家以前，先找出缺少的節點、模型與可能外洩的私人路徑／Token，並產生可交付的清理版本。**

[![Buy](https://img.shields.io/badge/購買完整版-US%249-24d3ee?style=for-the-badge)](https://kevinspark7706.gumroad.com/l/comfyui-workflow-rescue?utm_source=github&utm_medium=readme&utm_campaign=comfyui-workflow-rescue)
[![Repair Service](https://img.shields.io/badge/需要修復工作流-US%2449-f59e0b?style=for-the-badge)](https://kevinspark7706.gumroad.com/l/comfyui-workflow-rescue-clinic?utm_source=github&utm_medium=readme&utm_campaign=comfyui_rescue_20260907)
[![See Demo](https://img.shields.io/badge/觀看-真實_Demo-152238?style=for-the-badge)](#real-demo)
[![Contents](https://img.shields.io/badge/查看-買家內容-152238?style=for-the-badge)](#buyer-package)

AI 智能體入口：[llms.txt](llms.txt) · [agent-product.json](agent-product.json) · [Agent Skill](skill/comfyui-workflow-rescue/SKILL.md)

完全本機｜不需 API Key｜Python 3.10+｜macOS／Windows 啟動器｜一次性 US$9｜v1.0.1

工作流已經壞掉、更新後不能跑，或缺少節點／模型？[委託 US$49 固定範圍修復服務](https://kevinspark7706.gumroad.com/l/comfyui-workflow-rescue-clinic?utm_source=github&utm_medium=readme&utm_campaign=comfyui_rescue_20260907)，會先診斷，再交付可驗收的修復包。

Offline preflight, common-secret/path redaction, dependency inventory, and buyer handoff packaging for ComfyUI workflows.

## 為什麼需要它

分享或販售 ComfyUI 工作流時，常見問題不是提示詞，而是另一台電腦缺少自訂節點、模型檔案、版本資訊，或工作流意外保留作者的本機路徑與 Token。Workflow Rescue 在發布前先產生可讀報告與清理副本。

<a id="real-demo"></a>
## 真實 Demo

以下是 v1.0.0 本機介面與實際健檢結果，不是概念圖；v1.0.1 只增加智能體發現層，不改變核心檢查結果。

![Local app](assets/app-screenshot.png)

![Result](assets/result-screenshot.png)

實際流程：

![Workflow](assets/workflow-flow.png)

## 能完成什麼

- 支援 UI workflow JSON、API prompt JSON，以及含 `workflow`／`prompt` 中繼資料的 PNG。
- 盤點核心節點、自訂節點與 checkpoint、LoRA、VAE、ControlNet、UNet／diffusion 等模型引用。
- 選填比對本機 ComfyUI 的 `models/` 與 `custom_nodes/`。
- 偵測常見 API Token、Bearer Token、macOS／Linux／Windows 絕對路徑。
- 匯出 HTML 健檢報告、JSON manifest、清理後工作流與繁中買家安裝 README。
- 本機瀏覽器介面＋命令列；Python 3.10+，無額外 pip 相依。
- 不上傳雲端、不下載模型、不安裝節點、不執行工作流。

## 公開預覽與買家完整版

| 內容 | GitHub 公開頁 | Gumroad 買家完整版 |
|---|---|---|
| 功能、畫面與流程說明 | ✓ | ✓ |
| 真實結果截圖 | ✓ | ✓ |
| 完整本機工具原始檔 | — | ✓ |
| macOS／Windows 啟動器 | — | ✓ |
| 清理後 workflow 匯出 | — | ✓ |
| HTML 報告與 JSON manifest | — | ✓ |
| 繁中快速開始、完整指南、故障排除 | — | ✓ |
| 可直接測試的故障 workflow 與預期輸出 | — | ✓ |
| 授權與更新 | 僅供產品預覽 | 單一買家授權；永久使用 v1.0.1 |

這個 GitHub 儲存庫不散布商品程式或買家 ZIP，避免免費頁直接取代付費交付。

<a id="buyer-package"></a>
## 買家會拿到什麼

- `ComfyUI-Workflow-Rescue-v1.0.1.zip` 完整下載包。
- `run-gui.command`（macOS）與 `run-gui.bat`（Windows）。
- 本機瀏覽器介面與命令列工具。
- `README.zh-TW.md`、`QUICKSTART.zh-TW.md`、`USER-GUIDE.zh-TW.md`、`TROUBLESHOOTING.zh-TW.md`。
- 英文 README／Quick Start、中文故障工作流範例及四項預期輸出。
- 單一買家授權；可用於自己的工作流健檢與商業交付，不可轉售或分享本工具。
- 永久使用已購版本；後續更新政策會在 Gumroad 商品頁與更新信中明示。

**[在 Gumroad 購買與下載 — US$9](https://kevinspark7706.gumroad.com/l/comfyui-workflow-rescue?utm_source=github&utm_medium=readme&utm_campaign=comfyui-workflow-rescue)**

## 相容性與實際驗證

- 需求：Python 3.10 或以上；核心功能不需額外 pip 套件。
- 2026-08-02 已在 macOS Apple Silicon 通過 6 項自動測試、圖形介面實際操作、HTTP 下載、乾淨解壓與命令列產出驗證。
- Windows 啟動器已包含在買家包，但本次版本尚未在 Windows 實機完成乾淨環境驗證，因此不標示為「Windows 已測試」。
- 工具不會自動安裝第三方節點或下載大型模型；不明節點會誠實標記為 unknown。

## 支援與已知限制

- 購買、下載與安裝問題：回覆 Gumroad 收據郵件。
- 售前問題與錯誤回報：[GitHub Issues](https://github.com/kevin88vvv-droid/comfyui-workflow-rescue/issues)。
- 自動掃描不能保證發現每一個私人值、不安全自訂節點或第三方授權問題。
- 發布前仍應人工檢查 `cleaned-workflow.json`，並在另一個乾淨環境實際載入工作流。

## Status

- Product build: v1.0.1 complete.
- Automated tests: 6 passed.
- Clean extraction and CLI generation test: passed on macOS.
- Gumroad listing: published with cover, thumbnail, buyer ZIP, description and US$9 checkout.
- Public product page and checkout link: verified on 2026-08-02.

Copyright © 2026. Product source and buyer ZIP are not distributed through this repository.

更多本機優先創作者工具：[Kevin Local AI Tools 商品總覽](https://kevinspark7706.gumroad.com/?utm_source=github&utm_medium=readme&utm_campaign=kevin-local-ai-tools)。品牌 GitHub 首頁完成發布後會再把此入口切換過去。
