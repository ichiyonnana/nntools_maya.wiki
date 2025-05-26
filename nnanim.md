# Overview
アニメーション補助ツール｡現状は簡単なIK作成のみあり､ジョイントの妥当性チェックが主になっています｡

# Basic Usage
以下のコードで起動できます｡
```python
import nnanim.core
nnanim.core.main()
```

## UI
<img width="239" alt="image" src="https://github.com/user-attachments/assets/697267f0-2966-4f52-9045-362ba2389255" />

[IK(Plane)], [IK(Chain)], [IK(Spline)] : 始点と終点のジョイントを選択して実行すると IK を作成します｡

[IK(Hair)] : 始点と終点のジョイントを選択して実行すると nHair を使用した揺れ物設定がされます｡

[Delete IK] : このツールで作成した IK を削除します｡

[Interactive] :  シミュレーションのインタラクティブ再生を実行します｡

[Set to Passive]: 選択メッシュをパッシブコライダに設定します｡

