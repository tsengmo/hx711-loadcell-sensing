# HX711 秤重與四肢壓力感測

HX711 秤重感測測試合集：
- `HX711_play_test1`：單通道秤重測試
- `HX711_LED_4_test1`：四通道 + LED
- `HX711_teacher_1` / `HX711_teacher_2`：老師版本（含四肢壓力感測 limbfit，WiFi + MQTT）

Wi-Fi 名稱與密碼已改為 `YOUR_WIFI_SSID` / `YOUR_WIFI_PASSWORD` 預留位置，燒錄前請自行填入。

## 使用方式

1. 用 Arduino IDE 開啟對應資料夾內的 `.ino` 檔。
2. 開發板選 ESP32 Dev Module，選對 COM 埠後上傳燒錄。
3. 需要 Wi-Fi／MQTT 的版本，燒錄前先把程式中的 `YOUR_WIFI_SSID` / `YOUR_WIFI_PASSWORD` 改成自己的網路資訊（請勿把真實帳密提交到公開 repo）。
4. 開啟序列埠監控視窗確認感測器輸出與連線狀態。
