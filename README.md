# 一捲底片相機

打開網頁就能拍的底片相機。可以即時套底片和 CCD 色彩，也能從相簿選照片來修。

- 32 款濾鏡，照要拍什麼分類：人像、風景、日常街拍、晚上室內、復古、夜拍閃光、富士、CCD、相機品牌、黑白
- 「適合這張」先挑六款，「比較」六款並排看
- 即時取景、焦段切換、格線、直方圖、閃光燈、倒數
- 美顏、背景模糊、亮度和色彩微調、裁切、邊框、日期印
- 曲線、遮色片、去痘這些細修在 [一捲修圖](https://meejam1024.github.io/yijuan-edit/)
- 雙重曝光、拼貼、一次存整批

照片只在使用者的裝置上處理，不會上傳。

## 放上網

1. 把這個資料夾裡的所有檔案上傳到 repo 的最外層。
2. 到 Settings → Pages，Source 選 Deploy from a branch，Branch 選 main 和 / (root)，按 Save。
3. 等一兩分鐘，網址會出現在同一頁。

相機功能需要 https 網址，GitHub Pages 本來就是。

## 閃光燈

- Android 的 Chrome：可以用。
- iPhone：要看 iOS 版本，較新的版本才有機會可以用。不支援時會跳出提示。
- 前鏡頭：用螢幕亮白光補光。

## 授權

- 底片色彩表（`index.html` 裡的 `ASSETS.lut`）改作自 RawTherapee Film Simulation Collection，作者 Pat David、Pavlov Dmitry、Michael Ezra，以 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 釋出，改作後的色彩表也用同一授權。
- 人像辨識：[TensorFlow.js](https://github.com/tensorflow/tfjs)（Apache-2.0），模型為 [MediaPipe Selfie Multiclass](https://ai.google.dev/edge/mediapipe/solutions/vision/image_segmenter) 和 Face Mesh（Google，Apache-2.0）。在 `vision.js` 和 `parts.js` 裡，要跟 `index.html` 放在一起。
- 辨識備援：[Human](https://github.com/vladmandic/human)（MIT），上面的載不到時才從 jsDelivr 載入。
- Nikon 設定檔格式參考 [Nikon-Picture-Control-NCP-Analysis](https://github.com/Pinksert/Nikon-Picture-Control-NCP-Analysis) 和 [nikon-flexible-color-picture-control](https://github.com/ssssota/nikon-flexible-color-picture-control)（MIT）。
- 範例照片：Kodak 公開測試照。

風格名稱只用來說明參考方向，與 Fujifilm、Nikon、Ricoh、OM SYSTEM、Kodak 等品牌無關。
