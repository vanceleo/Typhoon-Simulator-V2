# 颱風模擬器 V2

在自己的電腦上養一個颱風：雲、風、雨、眼牆都是一步一步算出來的，不是播影片。

![衛星雲圖](cloud.jpg)

## 下載

到右邊的 **Releases** 下載 `typhoon.zip`，解壓縮後點兩下 `Typhoon-Simulator.exe` 就能玩，不用安裝，也不用連網。

- 需要 Windows 10 或 11，電腦裡要有 Edge 或 Chrome（Windows 本來就有 Edge）
- 有獨立顯示卡會比較順
- 第一次打開時 Windows 可能跳出「已保護您的電腦」，因為這個程式沒有買簽章。按「其他資訊」→「仍要執行」
- 遊戲會在旁邊建一個「存檔」資料夾，刪掉就會回到剛下載的樣子。**要傳給別人時，只傳 `Typhoon-Simulator.exe`，不要連「存檔」一起傳**，裡面有你自己的資料

## 可以做什麼

- **67 種颱風**：38 個真實颱風（狄普、海燕、莫蘭蒂、哈吉貝、凱米、樺加沙……）照官方路徑走，另外 29 種情境可以改
- **衛星雲圖**：彩色、黑白，太陽時間可以自己調
- **紅外線**：黑白、CIMSS、CIRA 三種配色
- **水氣圖**：彩色、黑白，看乾空氣在哪裡
- **各種風眼**：針眼、大眼、環狀颱風，雨帶、眼牆、風眼都對著向日葵衛星一項一項修過
- **雷達、風場、降雨、海溫**
- **自己畫路徑**，放暖水、冷水、強風切，看颱風怎麼變
- **眼牆置換**：會成功，也會因為風切、乾空氣、冷水失敗
- **各地風雨**：21 個國家和地區、400 多個真實氣象站，看每一站的平均風、陣風、氣壓和雨量。真實颱風照當時的實測紀錄校準過
- **颱風總結**：跑完以後看路徑圖、強度、經過、影響的地方，還有哪些測站實測到多少，圖和表都可以存下來
- **儲存颱風動畫**

![紅外線](infrared.jpg)

![水氣圖](vapor.jpg)

![雷達](radar.jpg)

![颱風總結](summary.jpg)

![真實颱風](storms.jpg)

![區域風切](shear.jpg)

## 請注意

這是模擬，不是預報。颱風動態和停班停課請看[中央氣象署](https://www.cwa.gov.tw/)和各縣市政府公告。

## 資料來源

- 颱風路徑、日期、中心氣壓：日本氣象廳最佳路徑，查自 [Digital Typhoon](http://agora.ex.nii.ac.jp/digital-typhoon/)
- 測站實測風、氣壓、雨量：[中央氣象署颱風資料庫](https://rdc28.cwa.gov.tw/TDB/)、[日本氣象廳](https://www.data.jma.go.jp/stats/etrn/)、[香港天文台](https://www.hko.gov.hk/en/publica/pubtc.htm)、[NOAA Integrated Surface Database](https://www.ncei.noaa.gov/products/land-based-station/integrated-surface-database)、[Iowa Environmental Mesonet](https://mesonet.agron.iastate.edu/)
- 測站位置：中央氣象署、NOAA、[OGIMET](https://www.ogimet.com/)
- 雲的細紋和顏色對照：向日葵八號、九號（日本氣象廳觀測），由 [NOAA 開放資料](https://registry.opendata.aws/noaa-himawari/)取得
- 地表：[NASA Blue Marble Next Generation](https://science.nasa.gov/earth/earth-observatory/blue-marble-next-generation/base-topography/)
- 海岸線：[Natural Earth](https://www.naturalearthdata.com/)
- 地形：[Terrain Tiles](https://registry.opendata.aws/terrain-tiles/)（[來源與授權](https://github.com/tilezen/joerd/blob/master/docs/attribution.md)）
- 完整的參考資料寫在程式裡的「更多」→「模型說明」

## 授權

這裡只放成品，沒有公開原始碼。保留所有權利，請不要拆解、改作或拿去賣。
