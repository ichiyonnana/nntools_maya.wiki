# Overview
選択したコンポーネントの座標を成分毎に整列するツールです｡メッシュに対してのみ使用出来ます｡

# Basic Usage
以下のコードで起動できます｡
```python
import nnalign.core
nnalign.core.main()
```

## UI
<img width="178" alt="image" src="https://github.com/user-attachments/assets/84d669c2-c780-48e9-9b37-88f09f33b768" />

頂点を選択した状態でボタンを押すとXYZの各成分を選択頂点の最大値･最小値･平均値に統一します｡
エッジを選択した状態でボタンを押すとエッジを構成する2頂点毎に処理が行われます｡
