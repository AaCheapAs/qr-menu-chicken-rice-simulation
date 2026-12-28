# 椰林雞飯小館點餐模擬練習

**Coconut Grove Chicken Rice — QR Ordering Simulation**

Mobile-first QR ordering simulation for a fictional Singapore/Malaysian
chicken-rice restaurant — 14 categories, 137 menu items,
mandatory 1 food pairing + 1 drink per meal with popup validation, cart and
order record. Single-file HTML/CSS/JS, no database.

> 虛構店名模擬練習：按一段手機掃碼點餐影片的網頁元素與餐單結構還原，
> 所有授權／招牌名稱已改為虛構或通用名稱；不連接真實資料庫，
> 不會真實落單或付款。標示「補充模擬」的選項為影片未出現、
> 按同類餐點補齊的練習選項。

## 功能

- 掃碼落地頁：枱號 05、「開始點餐」、營業中、全日免收加一服務費
- 分類主目錄（兩欄圖磚）＋橫向分類頁籤，14 個分類、共 137 項餐點
- 餐點詳情底部彈窗：食物配搭、轉髀／多飯少飯／辣度（補充模擬）、
  跟餐飲品（按影片優惠價自動計算）、甜度／冰量、追加小食 +$22、抵食配加 +$7
- **每份餐點必須選 1 項食物配搭 ＋ 1 杯飲品**（二人餐 2 杯、四人餐 4 杯）；
  未選齊按「加入」會彈出提示並標示未選的項目
- 購物籃（改數量／刪除）、確認送出、點餐紀錄（合計、服務費 $0、模擬 QR、取單→點餐→結賬進度）
- 搜尋餐點（補充模擬）、枱號與計時器、手機優先排版（max-width 480px）

## 餐單分類

| 分類 | 項目數 |
|---|---|
| 全日飯餐 | 12 |
| 星洲咖哩配米飯 | 4 |
| 娘惹喇沙 | 6 |
| 香濃檳城蝦面 | 7 |
| 暖笠笠肉骨茶 | 2 |
| 滋味地道小食 | 15 |
| 街頭沙嗲串燒 | 5 |
| 招牌套餐 | 14 |
| 下午茶 | 16 |
| 椰林招牌菜 | 19 |
| 港式飲品 | 12 |
| 罐裝汽水 | 5 |
| 特色飲品 | 13 |
| 特色飲品／蘇打 | 7 |
| **總計** | **137** |

跟餐飲品優惠（影片所示）：全日餐 熱飲+$6／凍飲或罐裝+$8／特色熱+$9／
特色凍+$12／蘇打+$16／椰青+$28；招牌套餐與下午茶 湯或熱飲$0／凍飲或罐裝+$4／
特色熱+$6／特色凍+$8／蘇打+$12／椰青+$24。

## 使用

直接用瀏覽器開啟 `index.html` 即可，或部署到 GitHub Pages：
Settings → Pages → Branch: `main` / `(root)`。

## 技術

單一檔案 `index.html`（HTML + CSS + Vanilla JavaScript），無框架、無後端、
無資料庫，狀態只存在頁面記憶體，重新整理即重置。

## GitHub About 描述（複製貼上）

```
Mobile-first QR ordering simulation for a fictional Singapore/Malaysian chicken-rice restaurant — 14 categories, 137 menu items, mandatory 1 food pairing + 1 drink per meal with popup validation, cart and order record. Single-file HTML/CSS/JS, no database.
```

## Topics / 標籤（複製貼上）

```
qr-ordering, restaurant-ordering, ordering-simulation, mobile-first, single-file, html, css, javascript, vanilla-javascript, github-pages, static-site, hong-kong, chicken-rice, hainanese-chicken-rice, laksa, menu, cart, ui-simulation, practice, no-backend, responsive-design, chinese
```

## 授權

MIT — 見 [LICENSE](LICENSE)。本專案為介面模擬練習，與任何真實餐廳無關。
