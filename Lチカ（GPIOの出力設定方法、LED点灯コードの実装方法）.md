# 確認内容
frdmmcxn947のRGB LEDのGPIO出力設定し、LEDを点灯する。

# 確認方法
## GPIO出力設定
Config ToolsのOpen PinsからRGB LEDの出力設定する。

* RGB LEDのIdentifier（LED_RED, LED_BLUE, LED_GREEN）はデフォルトで記入されていたので変更していない。
* DirectionをOutputに設定した
* GPIO initial stateをLogical 1に設定した（RGB LEDは0で点灯、1で消灯。デフォルトで消灯状態とするため）

![GPIO設定](https://github.com/grace2riku/frdmmcxn947_laboratory/blob/main/img/hello_world_cm33_core0/pin_setting.png)

## コード生成
Open Pinsの画面の上部中央のUpdate Codeを選択すると下図の画面になる。

![コード差分確認](https://github.com/grace2riku/frdmmcxn947_laboratory/blob/main/img/hello_world_cm33_core0/pin_update_files.png)

OKボタン押下でコード生成する。


## 生成コードを反映
RGB LEDを点灯するコードを実装する

実装内容は[こちらのコミットログ](https://github.com/grace2riku/frdmmcxn947_laboratory/commit/3b4ef87f5134cdb434b993cb05a93754495fa9ce)を参照のこと


# 動作確認環境
* Host PC : macOS Ventura 13.7.8
* MCUXpresso IDE v25.6 [Build 136][2005-06-27]
* SDK_2.x_FRDM-MCXN947 SDK Version 25.09.00
