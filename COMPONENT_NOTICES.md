# ライセンスと共通基盤の由来

エレベーター演出（SYNC_Elevator） © 2026 VRAMの魔術師

本体コードは GNU General Public License v3.0（GPL-3.0-only）です。全文は [LICENSE](LICENSE) にあります。

AviUtl2との接続には、VRAMの魔術師が作成したDelphi用SDKを使用しています。

## 継承元

- SYNC_WeatherFX の Delphi プロジェクト、DLL の公開関数、フィルターテーブル登録処理を継承しました。登録処理は SYNC_AquaFX、SYNC_ParticleFX、SYNC_Mine を経由して Syncroh2 / SYNC_Lyrics に由来します。
- SYNC_Clock の SDK 定義、Direct2D/WIC による RGBA 出力、数字と図形の描画コードを利用しています。
- SYNC_PianoRoll の2Dメディアオブジェクトの画像出力方式を参照しました。

