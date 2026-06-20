# M5Stack AtomS3 BLE UART Demo

M5Stack AtomS3 上で動作する BLE UART（Nordic UART Service）のデモプロジェクトです。  
PlatformIO + Arduino フレームワークを使用しています。

## 概要

BLE UART サービスを実装した BLE サーバーとして動作します。クライアント（スマートフォンアプリ等）からの接続を受け付け、以下の双方向通信を行います。

- **送信（TX / Notify）**: 接続中、1 秒ごとにインクリメントした 1 バイト値をクライアントに通知
- **受信（RX / Write）**: クライアントから書き込まれたデータをシリアルモニタに出力

## BLE サービス仕様

Nordic UART Service (NUS) 互換

| 項目 | UUID |
|------|------|
| Service | `6E400001-B5A3-F393-E0A9-E50E24DCCA9E` |
| RX Characteristic (Write) | `6E400002-B5A3-F393-E0A9-E50E24DCCA9E` |
| TX Characteristic (Notify) | `6E400003-B5A3-F393-E0A9-E50E24DCCA9E` |

BLE デバイス名: `UART Service`

## 必要なもの

- [M5Stack AtomS3](https://docs.m5stack.com/en/core/AtomS3)
- PlatformIO（VS Code 拡張または CLI）

## ビルドと書き込み

```bash
# ビルド
pio run

# 書き込み（USB 経由）
pio run --target upload

# シリアルモニタ
pio device monitor
```

## 動作確認

スマートフォンから BLE UART 対応アプリ（例: **nRF Toolbox**、**LightBlue**）で `UART Service` に接続します。

- 接続すると TX Characteristic の通知が届き始めます（0, 1, 2, ... と 1 秒ごとに増加）
- RX Characteristic に文字列を書き込むと、シリアルモニタに受信データが表示されます

## プロジェクト構成

```
ble-uart/
├── src/
│   └── main.ino       # メインスケッチ
├── include/           # ヘッダファイル置き場
├── lib/               # ローカルライブラリ置き場
├── platformio.ini     # PlatformIO 設定
└── README.md
```

## 参考

- [Neil Kolban ESP32 BLE Snippets](https://github.com/nkolban/esp32-snippets)
- [PlatformIO ESP32 ドキュメント](https://docs.platformio.org/en/latest/platforms/espressif32.html)
- [Arduino ESP32 BLE ライブラリ](https://github.com/espressif/arduino-esp32/tree/master/libraries/BLE)
