# Token Usage Monitor — SPEC.md

## 1. Concept & Vision

一個視覺化工具，幫助追蹤 AI API token 用量。分為兩種模式：**訂閱制**（看吃了多少、還剩多少）和**隨用隨付**（看累積多少、花了多少）。乾淨、資訊密集、適合工程師每天開著看。

---

## 2. Design Language

**Aesthetic:**  Dark dashboard，參考 Vercel/Linear 風格——深色背景、亮色漸層強調、清晰數字。

**Color palette:**
- Background: `#0f0f1a`
- Card: `#1a1a2e`
- Primary accent: `#667eea` → `#764ba2`（漸層）
- Success/under limit: `#4ade80`
- Warning/75%+ usage: `#fbbf24`
- Danger/over limit: `#f87171`
- Text primary: `#e0e0e0`
- Text muted: `#888`

**Typography:** `'Segoe UI', 'PingFang TC', 'Microsoft JhengHei', sans-serif`

**Motion:** Subtle only—按鈕 hover transform、進度條動畫（CSS transition 0.3s）

---

## 3. Layout & Structure

```
┌─────────────────────────────────────┐
│  Header: Token Monitor              │
├─────────────────────────────────────┤
│  [Subscription] [Pay-as-you-go]      │  ← Tab toggle
├─────────────────────────────────────┤
│  ┌─────────────────────────────┐     │
│  │  模式說明卡片               │     │
│  └─────────────────────────────┘     │
│  ┌─────────────────────────────┐     │
│  │  輸入面板                   │     │
│  │  - 目前用量                 │     │
│  │  - [其他相關欄位]          │     │
│  └─────────────────────────────┘     │
│  ┌─────────────────────────────┐     │
│  │  視覺化結果                 │     │
│  │  [progress bar]             │     │
│  │  數字面板                   │     │
│  └─────────────────────────────┘     │
└─────────────────────────────────────┘
```

響應式：行動版同樣架構，padding 減少。

---

## 4. Features & Interactions

### 4-1. Subscription Mode（訂閱制）

**輸入欄位：**
- 目前用量（token 數）
- 月度上限（token 數）

**輸出：**
- 進度條（%），顏色漸變：<75% 綠、75-90% 黃、>90% 紅
- 剩餘量（tokens + %）
- 狀態文字：正常 / 警告 / 接近上限 / 已用完

**邏輯：**
```
used% = used / limit * 100
remaining = limit - used
status:
  < 75% → "正常" (green)
  75-90% → "注意" (yellow)
  90-100% → "快要吃完了" (orange)
  >= 100% → "已超標" (red)
```

### 4-2. Pay-as-you-go Mode（隨用隨付）

**輸入欄位：**
- 目前用量（token 數）
- 每 1M tokens 單價（預設 `0.5` USD）
- 已累計金額（USD）

**輸出：**
- 目前用量數字
- 累計金額
- 估算下次費用（根據目前用量 vs 每M單價）
- 進度條（無上限則只顯示用量趨勢，用漸層色表達累積）

**邏輯：**
```
estimated_cost = (used / 1_000_000) * price_per_million
display: 已用 XXX tokens，約 $XX.XX USD
```

### 4-3. 共同行為

- 即時計算，無需 submit 按鈕（input onChange 觸發）
- 數字格式化（每千位加逗號）
- 進度條 smooth transition
- LocalStorage 持久化輸入值（下次開啟恢復）

---

## 5. Component Inventory

### Tab Toggle
- 兩個按鈕，切換 subscription / pay-as-you-go
- Active: 漸層背景；Inactive: 深色邊框

### Input Card
- 標題 + 說明
- 輸入框：dark theme，紫色 focus 框
- 即時 validation（數字為正）

### Progress Bar
- 高度 12px，圓角
- 漸層 fill，width = used%
- 背景 `#0f0f1a`

### Result Panel
- 大數字顯示（用量、剩餘/金額）
- 狀態標籤（彩色 badge）
- 四格數字牆（天/時/分/秒 僅用於倒數相關，这里不適用）

### Status Badge
- 4種狀態：正常/注意/快要吃完了/已超標
- 對應顏色背景

---

## 6. Technical Approach

- 單一 HTML 檔，無需建構
- Vanilla JS，CSS Grid/Flexbox
- 所有計算在 client-side
- LocalStorage 持久化
- 無外部依賴（不用 CDN，純 inline）
