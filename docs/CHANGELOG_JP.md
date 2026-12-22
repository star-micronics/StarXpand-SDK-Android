- [English](../CHANGELOG.md)

# 変更履歴

## 1.15.1 (2026/12/22)

#### 修正

* mPOPでバーコードを1回読み取ったときに、`InputDeviceDelegate.onDataReceived`が同じデータで繰り返し呼び出されることがある問題を修正

## 1.15.0 (2026/11/30)

#### 追加

* mC-Label2 (ファームウェア Ver 3.0以降) で利用可能な、縦1.41倍フォントを設定するAPIを追加
  * Enum `BaseMagnification.X1_41_Height`
* `StarPrinter`クラスのメソッドの引数として利用する、以下のOptionsクラスを追加
  * `OpenOptions`
  * `PrintOptions`
  * `SpoolPrintOptions`
  * `GetStatusOptions`
  * `GetSpoolJobStatusOptions`
  * `GetSpoolJobStatusListOptions`
  * `GetStarConfigurationOptions`
  * `SetStarConfigurationOptions`
* プリンターが用紙切れやカバーオープンなどのエラー状態でも、プリンターにデータを送信可能にするためのプロパティを追加
  * `PrintOptions.enableCheckStatus`
* 印刷処理の進捗、エラー、プリンターが印刷可能になるまでの待機を通知するAPIを追加
  * `StarPrinter.printProgressDelegate`
  * `PrintProgressDelegate`
  * Enum `PrintProgressStep`
  * `PrintOptions.requestId` : 通知に含める識別子を指定可能
* ファームウェア更新の状態を表すEnum `FirmwareUpdateStep`に値を追加し、より詳しい進捗を確認可能
* 端末のメモリを確保できなかったことを表す例外を追加
  * `StarIO10MemoryAllocationFailedException`

#### 変更

* 以下のAPIで印刷データを生成する際のメモリ使用量を削減
  * `PrinterBuilder.actionPrintImage`
  * `PageModeBuilder.actionPrintImage`
  * `DisplayBuilder.actionShowImage`

#### 廃止予定

* 以下のAPIを非推奨に設定 : これらは、2028年11月以降の機能追加のリリースで削除する予定です
  * `StarPrinter.openTimeout`
  * `StarPrinter.getStatusTimeout`
  * `StarPrinter.printTimeout`
  * `StarPrinter.template`
  * `StarPrinter.starConfigurationTimeout`
  * `StarPrinter.getStarConfigurationAsync(password: String? = null)`

#### 修正

* 以下のAPIで、画像処理のためのメモリ確保に失敗した場合に、意図しない例外 (`OutOfMemoryError`、`NullPointerException`) をスローすることがある問題を修正 : 本バージョンより、左記ケースでは、`StarPrinter.printAsync()`で`StarIO10MemoryAllocationFailedException`が発生します。印刷データをテンプレートとして指定した場合も同様です
  * `PrinterBuilder.actionPrintImage`
  * `PageModeBuilder.actionPrintImage`
  * `DisplayBuilder.actionShowImage`
* 以下のAPIで、ハードウェアビットマップ (`Bitmap.Config.HARDWARE`) を指定し、幅が8の倍数でない場合に`IllegalArgumentException`をスローする問題を修正
  * `PrinterBuilder.actionPrintImage`
  * `PageModeBuilder.actionPrintImage`
* `StarIO10Logger` クラスでログ収集中に、約2.5MB以上のデータを一度にプリンターへ送信すると、StarIO10ライブラリが提供するAPIが応答しなくなることがある問題を修正

#### 変更の予告

* StarIO10ライブラリのkotlinバージョンは、次回以降のアップデート時に[AGP組み込みのkotlinバージョン](https://developer.android.com/build/migrate-to-built-in-kotlin)となる予定です。

## 1.14.0 (2026/9/15)

#### 追加

* プリンターのメンテナンス情報を取得・リセットするAPIを追加
  * `StarPrinterSetting`の`maintenance`プロパティ
  * `StarPrinterSettingMaintenance`
  * `MaintenanceInformationType`

## 1.13.0 (2026/7/10)

#### 追加

* Bluetooth LE通信用情報取得API (`StarPrinterInformationBluetoothLE`) に`rssi`プロパティを追加
* デバイス検索用API (`StarDeviceDiscoveryManager`) に、同じデバイスに対する発見通知 (`onPrinterFound`) を繰り返し行えるようにするプロパティ`isEnabledFindSameDevice`を追加

#### 変更

* Android 17に対応
* `ACCESS_LOCAL_NETWORK`権限がないときのLAN通信にて、以下のAPIが適切な例外を出力するように変更
  * `StarDeviceDiscoveryManager.startDiscovery()`
  * `StarPrinter.openAsync()`

## 1.12.1 (2026/05/22)

#### 追加

* JNIによる呼び出し箇所のPAC/BTI対応

#### 修正

* 接続先のLANプリンターが他ホストデバイスから利用されていて接続できなかったとき、`StarPrinter.errorDetail`に格納される接続失敗要因が`StarIO10InUseException`にならないことがある問題を修正
* LAN通信を可能とするアドレス範囲の制限を解除 [#56](https://github.com/star-micronics/StarXpand-SDK-Android/issues/56)

## 1.12.0 (2026/03/31)

#### 追加

* MCD10UEWB(mC-Connect Drawer)、およびCD5に対応
* mC-Label2のBluetooth Low Energy (BluetoothLE) インターフェイス通信に対応
* Bluetooth LEインターフェイス通信対応に伴い、以下APIを追加
  * インターフェイスタイプ指定API (`InterfaceType`) に`BluetoothLE`を追加
  * Bluetooth LE通信用情報取得API (`StarPrinterInformationBluetoothLE`)
* StarPrinterクラスにバイナリデータ送受信API (`write()` / `read()`) を追加
* 以下APIに2個目の外部機器駆動用ポート対応を追加
  * 詳細ステータス取得API (`StarPrinterStatusDetail`)
  * キャッシュドロアーチャネル (`stario10.starxpandcommand.drawer.Channel`)
  * ブザーチャネル (`stario10.starxpandcommand.buzzer.Channel`)
* キャッシュドロアーのステータスイベント取得API (`DrawerDelegate`) に、接続状態などの詳細情報取得機能を追加
* LAN通信用情報取得API (`StarPrinterInformationLan`) に`uniqueId`プロパティを追加

#### 変更

* 最低サポートOSバージョンを10から11に変更
* サンプルコードの実装をJetpack Composeベースに変更

#### 修正

* インターフェイス自動切り替え機能 (デフォルトで有効)が有効の場合、まれにLANインターフェイス通信が失敗する不具合を修正

## 1.11.2 (2025/12/08)

* USBプリンター(Android Open Accessory)との通信がまれに失敗することがある問題を修正 [#49](https://github.com/star-micronics/StarXpand-SDK-Android/issues/49)
* USBプリンターを検索する際、USB権限がないとクラッシュする問題を修正 [#52](https://github.com/star-micronics/StarXpand-SDK-Android/issues/52)
* JaCoCoライブラリを利用した場合、Discovery実行することでクラッシュする問題を修正 [#51](https://github.com/star-micronics/StarXpand-SDK-Android/issues/51)

## 1.11.1 (2025/10/31)

* USBプリンター(USB Printer Class)との通信がまれに失敗することがある問題を修正 [#49](https://github.com/star-micronics/StarXpand-SDK-Android/issues/49)

## 1.11.0 (2025/8/21)

* 以下のプリンター機種のUSBインターフェイスに対応
  * TSP650II
  * TSP650IISK
  * TSP700II
  * TSP800II
  * SP700

## 1.10.0 (2025/7/14)

* プリンターファームウェアの更新を行うAPIを追加
* 以下のプリンター機種をメンテナンスサポートとして対応
  * TSP100LAN
  * TSP100ECO
  * TSP650II (LAN : IFBD-HE05)
  * SP700 (LAN : IFBD-HE06)
* 詳細ステータス取得API (StarPrinterStatusDetail)にプロパティを追加
* PrinterBuilder actionSeparatorFeed()メソッドの対応機種を追加
* ネイティブライブラリの16KBページサイズのサポート [#42](https://github.com/star-micronics/StarXpand-SDK-Android/issues/42)
* StarIO10Loggerによるログ保存のパフォーマンス改善
* 不具合修正
  * actionPrintImage()メソッドのパフォーマンス改善 [#44](https://github.com/star-micronics/StarXpand-SDK-Android/issues/44)
  * 権限がない状態でBluetoothプリンターの検索を行うとクラッシュする [#45](https://github.com/star-micronics/StarXpand-SDK-Android/issues/45)
  * StarXpandCommandBuilder APIのパラメータの指定によっては、StarPrinter.printAsync()メソッドでクラッシュする
  
## 1.9.0 (2025/05/19)

* mC-Label2 に対応
* ブラックマークやダイカットラベル紙等のギャップ単位で用紙送りを実行するactionSeparatorFeedメソッドを追加
* 基本印字サイズを設定するstyleBaseMagnificationメソッドを追加
* mC-Label2（300dpiモデル）用の[Printing Samples](../app/src/main/java/com/starmicronics/starxpandsdk/printingsamples/README.md)を追加
* 最低サポートOSバージョンを9から10に変更
* Android16 に対応（プラットフォーム安定版で動作確認）
* 不具合修正
  * TSP650II、TSP700II、TSP800II、SP700のLAN I/Fでオンライン復帰直後（PrinterDelegateのonReady()が呼ばれた時）のStarPrinter.printAsync()の実行がまれに失敗する問題を修正 [#38](https://github.com/star-micronics/StarXpand-SDK-Android/issues/38)

## 1.8.0 (2024/11/01)

* TSP100IV-UEWB およびTSP100IV-UEWB SK に対応
* プリンターの詳細情報を取得するAPIを追加
  * StarPrinterInformationのdetailプロパティ
  * StarPrinterInformationDetail
  * StarPrinterInformationLAN
  * StarPrinterInformationBluetooth
  * StarPrinterInformationUSB
* エラーの詳細情報を取得するAPIを追加
  * StarPrinterのerrorDetailプロパティ
  * StarIO10ErrorDetail

## 1.7.0 (2024/06/24)

* BSC10II に対応
* CutTypeのenumにTearOff（ティアバーまで用紙送り）を追加
* printer.InternationalCharacterTypeのenumにIndiaを追加

## 1.6.0 (2024/02/09)

* POP10CBI に対応
* テンプレート印刷APIを追加
* サンプルアプリにテンプレート印刷画面を追加
* 文字数指定APIを追加
* Unicodeあいまい文字全半角設定APIを追加
* インターフェイス自動切り替え機能をデフォルト有効に変更
* インターフェイス自動切り替え機能の切り替え速度を改善
* テンプレート印刷APIを使った印刷パターンのサンプルを複数追加
* Android14 に対応

## 1.5.0 (2023/10/27)

* MCP31CI/CBI に対応
* テキストデータからレシート画像を生成するサンプルを追加

* 不具合修正
  * `DocumentBuilder.addPrinter()`で設定した装飾（styleで始まるメソッド）が、メソッド終了時に解除されない問題を修正

## 1.4.0 (2023/09/08)

* TSP100IV SK に対応
* Kiosk SKシリーズ（SK1-211/221/V211、SK1-311/321/V311、SK1-41、SK5-31） に対応
* プレゼンターAPIとベゼルAPIを追加
* 最低サポートOSバージョンを6から9に変更
* SM-L200のBluetoothモジュール情報を更新

## 1.3.0 (2023/03/31)

* mC-Label3 に対応
* SM-S210i/SM-S230i/SM-T300i/SM-T400iのBluetooth変更に伴い必要な内部処理を追加
* スプーラー機能APIを追加
* ページモードAPIを追加
* Star Configuration設定・読み込みAPIを追加
* 詳細ステータス取得APIを追加
* スプーラー機能の印刷サンプルと、ラベル用の印刷パターンのサンプルを複数追加

* 不具合修正
  * インスタンス生成直後のBuilderをaddすると、コマンド生成が行われない問題を修正

  * Android
    * 検索の実行中にまれにクラッシュする問題を修正 [#3](https://github.com/star-micronics/StarXpand-SDK-Android/issues/3)
    * 特定の端末においてUSBで印刷に失敗することがあり、失敗後はUSBケーブルの挿抜を行わないと復帰しない問題を修正

## 1.0.1 (2022/05/10)

* SM-L200のBluetoothモジュール情報を新規追加

* 不要な部分まで難読化されないように修正

## 1.0.0 (2022/01/31)

* 初回リリース
