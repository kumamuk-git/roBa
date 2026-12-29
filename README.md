# roBa
roBaは[keyball](https://github.com/Yowkees/keyball/)に影響を受けたワイヤレスキーボードです  

![白いケースとキーキャップを装着した左右分割キーボード roBa](doc/img/roba_v4.png)

特徴:
+ ZMK firmwareによるbluetooth(BLE)対応
+ 分割カラムスタッガード配列(キー数:42)
+ トラックボール搭載
+ 水平ロータリーエンコーダ搭載（v1: evqwgd001, v2以降: [CKW12](https://github.com/kumamuk-git/CKW12/tree/main)）

## Where to Buy

[BOOTH](https://kumamuk.booth.pm/)にて組み立てキットが購入可能

## Build Guide

[ビルドガイド v4](doc/v4/buildguide_v4.md)

## Firmware

- [roBa v2.0.0 のダウンロード](https://github.com/kumamuk-git/zmk-config-roBa/releases/tag/v2.0.0) · [左右への書込み手順](doc/v4/buildguide_v4.md#5ファームウェアの書込み)
- [DYA Studio でキーマップを編集する手順](doc/v4/buildguide_v4.md#6キーマップの編集)
- [ファームウェアのリポジトリ](https://github.com/kumamuk-git/zmk-config-roBa)

[ZMK Studio](https://zmk.studio/) でもキーマップを編集できます。

デフォルトでは以下のように設定されています
+ オートマウスレイヤー：4
+ スクロールレイヤー：5  
+ CPI：400
