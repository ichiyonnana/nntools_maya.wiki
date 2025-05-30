# Overview
選択したコンポーネントの座標を成分毎に整列するツールです｡メッシュに対してのみ使用出来ます｡

# Basic Usage
以下のコードで起動できます｡
```python
import nnalign.core
nnalign.core.main()
```
頂点を選択した状態で実行すると押すとXYZの各成分を選択頂点の最大値･最小値･平均値に統一します｡

<img width="393" alt="image" src="https://github.com/user-attachments/assets/dd6903f7-e998-4cd8-8d33-6925bde45dda" />

エッジを選択した状態で実行するとエッジを構成する2頂点毎に最大値･最小値･平均値が計算されます｡

<img width="494" alt="image" src="https://github.com/user-attachments/assets/784d3c28-1acc-4758-90aa-e956941dab8b" />


## UI
<img width="178" alt="image" src="https://github.com/user-attachments/assets/84d669c2-c780-48e9-9b37-88f09f33b768" />

- x
    - [min] : 選択範囲内の X 座標の最小値を新しい X 座標として設定します｡
    - [max] : 選択範囲内の X 座標の最大値を新しい X 座標として設定します｡
    - [avg] : 選択範囲内の X 座標の平均値を新しい X 座標として設定します｡
- y
    - [min] : 選択範囲内の Y 座標の最小値を新しい X 座標として設定します｡
    - [max] : 選択範囲内の Y 座標の最大値を新しい X 座標として設定します｡
    - [avg] : 選択範囲内の Y 座標の平均値を新しい X 座標として設定します｡
- z
    - [min] : 選択範囲内の Z 座標の最小値を新しい X 座標として設定します｡
    - [max] : 選択範囲内の Z 座標の最大値を新しい X 座標として設定します｡
    - [avg] : 選択範囲内の Z 座標の平均値を新しい X 座標として設定します｡
