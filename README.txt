殭屍生存挑戰｜GitHub Pages 部署

檔案：
- index.html：完整遊戲，無需安裝套件或建置工具。

本機測試：
1. 解壓縮 ZIP。
2. 直接用 Chrome / Edge 開啟 index.html。

上傳 GitHub Pages：
1. 在 GitHub 建立一個新的 repository。
2. 將 index.html 上傳到 repository 根目錄（不要放進額外子資料夾）。
3. 進入 Settings → Pages。
4. 在 Build and deployment 選擇 Deploy from a branch。
5. Branch 選 main、資料夾選 /(root)，按 Save。
6. 等待部署完成後，開啟 GitHub Pages 顯示的網址。

操作：
- WASD：移動
- 滑鼠移動：瞄準
- 滑鼠左鍵：射擊
- 1 / 2 / 3 或 Q：切換武器
- R：重新裝填
- ESC：暫停提示；Enter：繼續

玩法：
- 無盡生存、六關挑戰
- 第 2、4、6 關出現 Boss，具備範圍彈幕攻擊
- 玩家生命歸零才會結束
- 一般殭屍接觸傷害 15
- 三種武器彈藥上限各 100 發
- 經驗升級、補給掉落、最高分紀錄（瀏覽器 localStorage）

注意：最高紀錄保存在玩家目前使用的瀏覽器與網域中；清除網站資料或更換裝置/瀏覽器後不會同步。
