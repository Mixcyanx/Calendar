# Calendar

![Calendar｜軟創行事曆系統](.github/media/project-cover.png)

**軟創行事曆系統**

以網頁介面查看軟創相關日程的行事曆專案。

[開啟線上展示](https://mixcyanx.github.io/Calendar/) · [MakerLog 作品集](https://mixcyanx.github.io/makerlog/)

## 專案重點

- 從行事曆畫面瀏覽日程。
- 原始碼、Vite 建置和 Firebase 設定檔分開管理。
- 雲端資料可用性取決於部署環境。

## 如何開始

開啟展示，或參照下方原有的本機設定文件。

## 專案入口

- [`src`](src)
- [`package.json`](package.json)
- [`firestore.rules`](firestore.rules)
- [`.env.example`](.env.example)

---

## 既有文件

<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/d406875e-e6e1-40dd-aa93-04d4fbd53e56

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`
