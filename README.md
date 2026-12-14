# Write CV — Bilingual (RTL/LTR) AI-Assisted ATS Resume Builder *(Architecture Showcase)*

![Live](https://img.shields.io/badge/Live_App-write--cv.vercel.app-10B981?style=for-the-badge&logo=vercel&logoColor=white)
![React](https://img.shields.io/badge/React_19-Vite-61DAFB?style=for-the-badge&logo=react&logoColor=0B0E14)
![Gemini](https://img.shields.io/badge/Google_Gemini-AI_Optimizer-E6B85C?style=for-the-badge)
![Source](https://img.shields.io/badge/Source_Code-Private_IP-334155?style=for-the-badge)

> **Live Application:** [https://write-cv.vercel.app](https://write-cv.vercel.app)

## Architecture Overview

```mermaid
flowchart LR
  ED["Structured Form Editor + @dnd-kit<br/>Section & Entry Reordering"] --> ST["Reactive Bilingual State (EN LTR / AR RTL)"]
  AI["Google Gemini AI JD Optimizer"] --> ST
  ST --> PV["Live Dual-A4 Preview Renderer"]
  PV --> PDF["Native ATS-Selectable PDF Export"]
```

---
**Author:** [Ziad Sadawy](https://s3dawy.vercel.app) · [LinkedIn](https://linkedin.com/in/s3dawy)
