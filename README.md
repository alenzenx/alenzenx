![Alen Zenx — Sports AI & Language Models](./court.svg)

嗨，我是 **Alen**，目前在國立中興大學資訊管理學系讀碩士。我喜歡研究球場上的動作，也會把自己在 Windows 上訓練語言模型的過程寫成教學。

## 運動 AI

### [TrackNetV3](https://github.com/alenzenx/TrackNetV3)　羽球飛到哪裡了？

羽球飛得快，在畫面裡又小。我在 TrackNet 中加入 Attention，讓模型一次看連續三格畫面，追蹤羽球的位置。把每一格的位置連起來，再去除雜訊，就能畫出飛行軌跡，進一步推算擊球時刻。

### [AI CUP 2025 🥇](https://github.com/alenzenx/AICUP2025-Gold-Medal-Solution)　只看球拍，能推測選手的球齡嗎？

在桌球智慧球拍競賽中，我們用球拍記錄的加速度和角速度，預測選手的球齡、等級、持拍手和性別。我們從 11,873 個特徵中選出 951 個，用 XGBoost 訓練模型，拿下 **Private leaderboard 第 1 名**。

[查看重現步驟](https://github.com/alenzenx/AICUP2025-Gold-Medal-Solution/blob/main/USAGE.md) · [下載資料與模型](https://github.com/alenzenx/AICUP2025-Gold-Medal-Solution/releases/latest)

## 動手做語言模型

- **[在 Windows 上微調 Llama 2](https://github.com/alenzenx/WindowsEasyFinetuneLLM)**　從設定 Windows 11 和 CUDA 環境開始，用 torchtune 微調 7B 模型。
- **[自訂 Hugging Face 模型](https://github.com/alenzenx/generate_huggingface_model)**　以 Qwen 為例，修改模型結構和設定檔，產生模型程式碼並執行推論。
