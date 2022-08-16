# Punching◇Panels における制限事項
- Punching◇Panels では、 Dancing☆Onigiri (CW Edition) における[矢印モーション](https://github.com/cwtickle/danoniplus/wiki/dos-e0005-motionData)を利用しています。
- このため、機能上いくつか使用できる機能に制限があります。

## 種類における制限
- 現状、フリーズアローは使用できません。

## 設定（オプション）における制限
- Motion, Reverse, Appearance 及び DisplayオプションのArrowEffect は使用できません。

## 譜面エフェクトにおける制限
- :heavy_check_mark: 制限なし / :warning: 一部制限あり / :x: 使用不可

|エフェクトの種類|主な変数|使用可否|制限内容|
|----|----|----|----|
|[速度変化(全体)](https://github.com/cwtickle/danoniplus/wiki/dos-e0001-speedData)|speed_data|:warning:|緩やかな個別速度変化に変わります。<br>また、ストップは使用できません。|
|[速度変化(個別)](https://github.com/cwtickle/danoniplus/wiki/dos-e0001-speedData)|boost_data|:x:|使用できません（無効化されます）。|
|[色変化](https://github.com/cwtickle/danoniplus/wiki/dos-e0002-colorData)|color_data<br>acolor_data|:x:|直接色を付けている箇所があるため、使用できません。|
|[歌詞表示](https://github.com/cwtickle/danoniplus/wiki/dos-e0003-wordData)|word_data|:warning:|下側は制限なく使用できます。上側は判定と被る可能性があります。|
|[背景・マスクモーション](https://github.com/cwtickle/danoniplus/wiki/dos-e0004-animationData)|back_data<br>mask_data|:heavy_check_mark:|特に制限なく使用できます。|
|[矢印モーション](https://github.com/cwtickle/danoniplus/wiki/dos-e0005-motionData)|arrowMotion_data|:x:|Punching◇Panelsで使用するため、使用できません。|
