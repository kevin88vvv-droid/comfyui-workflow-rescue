# ComfyUI Workflow Rescue

![ComfyUI Workflow Rescue cover](assets/cover.png)

ComfyUI 工作流發布前的本機離線健檢、隱私清理與買家交付包產生器。

Offline preflight, common-secret/path redaction, and buyer handoff packaging for ComfyUI workflows.

## 為什麼需要它

分享或購買 ComfyUI 工作流時，常見問題不是提示詞，而是另一台電腦缺少自訂節點、模型檔案、版本資訊，或工作流意外保留作者的本機路徑與 Token。Workflow Rescue 在發布前先產生可讀報告與清理副本。

![Local app](assets/app-screenshot.png)

## 1.0 功能

- 支援 UI workflow JSON、API prompt JSON，以及含 `workflow`／`prompt` 中繼資料的 PNG。
- 盤點核心節點、自訂節點與 checkpoint、LoRA、VAE、ControlNet、UNet／diffusion 等模型引用。
- 選填比對本機 ComfyUI 的 `models/` 與 `custom_nodes/`。
- 偵測常見 API Token、Bearer Token、macOS／Linux／Windows 絕對路徑。
- 匯出 HTML 健檢報告、JSON manifest、清理後工作流與繁中買家安裝 README。
- 本機瀏覽器介面＋命令列；Python 3.10+，無額外 pip 相依。
- 不上傳雲端、不下載模型、不安裝節點、不執行工作流。

![Result](assets/result-screenshot.png)

## 使用流程

![Workflow](assets/workflow-flow.png)

## 商品內容

買家版包含完整工具、macOS／Windows 啟動器、繁體中文完整指南、英文快速文件、範例與預期輸出，以及單一買家授權。首發價 US$9。

**[在 Gumroad 購買與下載](https://kevinspark7706.gumroad.com/l/comfyui-workflow-rescue)**

## Honest limitations

Automated scanning cannot guarantee discovery of every private value, unsafe custom node, or third-party license issue. Unknown nodes are deliberately marked as unknown rather than mapped to an unverified installer. Always review the sanitized copy before publishing.

## Status

- Product build: v1.0.0 complete.
- Automated tests: 6 passed.
- Clean extraction test: passed on macOS.
- Gumroad listing: published with cover, thumbnail, buyer ZIP, description and US$9 checkout.
- Public product page and checkout link: verified on 2026-08-02.

Copyright © 2026. Product source and buyer ZIP are not distributed through this repository.
