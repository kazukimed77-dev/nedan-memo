# 値段メモ（Vlog用）

飲食店や美術館などで、メニュー名と値段をその場で記録し、Final Cut Pro の文字入れ用にコピーするための PWA。ビルド不要の静的サイト（index.html / sw.js / manifest.webmanifest / icons）。

- データは端末の IndexedDB にのみ保存（サーバー送信なし）
- オフライン対応（service worker）
- 更新時は `sw.js` の `CACHE` 名を上げること
