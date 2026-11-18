# LizzieYzy 加牆版：安裝與接上 KataGo

這是 LizzieYzy 2.5.3（yzyray/lizzieyzy 最新原始碼）加上「顯示牆」的修改版。
牆會畫成灰色方塊，滑鼠點不下去，LizzieYzy 自己算提子時也把牆當成棋盤邊，跟 KataGo 一致。

## 改了什麼（共 85 行，見 lizzieyzy-walls.patch）

| 檔案 | 修改 |
|---|---|
| `rules/Board.java` | 新增 `wallPoints`、`isWall()`；`isValid()` 對牆回傳 false（不能下、不算氣，跟 KataGo 的 `isOnBoard` 一樣） |
| `Config.java` | 從 config.txt 的 `ui` 讀 `wall-points` |
| `gui/BoardRenderer.java`、`SubBoardRenderer.java`、`FloatBoardRenderer.java` | 畫棋盤格線後把牆畫成灰色方塊 |

## 安裝步驟（Windows）

1. 到 https://github.com/yzyray/lizzieyzy/releases 下載 Windows 版（2.5.3），解壓縮。建議選有附 Java 的版本，就不用另外裝 Java。
2. 關掉 LizzieYzy。把資料夾裡原本的 `lizzie-yzy2.5.3-shaded.jar`（或名稱類似的 .jar）先備份，再用這個資料夾的 `lizzie-yzy2.5.3-shaded.jar` 取代（檔名要跟原本的一樣，啟動用的 .bat/.exe 才找得到）。
3. 先開一次 LizzieYzy 再關掉，讓它產生 `config.txt`。打開 `config.txt`，在 `"ui": {` 的下一行加上：
   ```json
   "wall-points": "D4,E4,F4,D5,E5,F5,D6,E6,F6",
   ```
   內容要跟 walls.cfg 的 `wallPoints` 一樣。不加這行就跟原版完全一樣。
4. 開 LizzieYzy，到「設定 → 引擎」新增一個引擎，命令填：
   ```
   C:\Users\brian\KataGo\cpp\build\Release\katago.exe gtp -model C:\Users\brian\KataGo\cpp\model.bin.gz -config C:\Users\brian\KataGo\cpp\walls.cfg
   ```
   「宽」「高」填 9（載入引擎時就會切成 9 路），貼目填 7，勾「默认」，按保存；「自动加载」選「默认引擎」。
5. **一律用 `bat starter(only exe failed).bat` 啟動**。資料夾裡的 `Lizzieyzy-2.5.3-win64.exe` 內建一份原版程式，用它開不會有牆。

## 數地規則

- LizzieYzy 不改規則時，用的就是 walls.cfg 的 `rules`。但如果在 LizzieYzy 的規則視窗勾了「自動載入規則」，每次啟動引擎都會用 LizzieYzy 存的規則蓋過 walls.cfg。
- 也可以在 LizzieYzy 工具列的「規則（Rules）」切換，它會送 `kata-set-rules` 給 KataGo，不用重開引擎。

## 已知限制

- LizzieYzy 自己的「點目／數地模式」不知道牆不算分，可能把牆算成某一方的地。要看結果請用 KataGo 的形勢判斷（KataEstimate）或終局時 KataGo 的分數。
- 存成 SGF 時不會記錄牆的位置，讀回來要靠同一份 `wall-points` 設定。
- 2026-11-17 已在 Windows 上接 KataGo 確認：9 路中央牆正確顯示，KataGo 分析與對局正常。

## 自己重新編譯

```
git clone https://github.com/yzyray/lizzieyzy.git
cd lizzieyzy
git apply lizzieyzy-walls.patch
mvn -DskipTests package
```
產生的 `target/lizzie-yzy2.5.3-shaded.jar` 就是修改版。
