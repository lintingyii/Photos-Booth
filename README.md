# Photo Booth

可以互動的復古照相亭網頁：拉開門簾走進去，選相框、選底片、拍照，照片會從外面的出片口掉出來。

## 流程

1. 往左拖曳門簾，進到照相亭裡
2. 選相框：三格 Golden Blessings 或四格 Year of Sheep
3. 轉動轉盤選底片：True Color、Silver Film、Jade Green、Golden Hour
4. 按下紅色按鈕，倒數拍照
5. 選 Discard 重拍，或選 Save 走出去拿照片

## 檔案

- `index.html`：整個網頁，樣式和程式都在裡面
- `assets/`：圖片素材

## 在自己的電腦上打開

相機只能在 `https` 或 `localhost` 使用，所以要用本機伺服器開，不能直接點兩下檔案：

```sh
python3 -m http.server 8000
```

然後打開 <http://localhost:8000>。

## 儲存照片

- 電腦：按 Download 會下載 PNG。
- 手機：按 Download 會打開分享選單，選「儲存影像」就會進相簿；也可以長按照片儲存。
