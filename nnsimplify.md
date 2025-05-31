# Overview
選択した連続するエッジの形状を単純化するツールです｡現状の形状を崩さずに単純な曲線に近づくように変形します｡

# Basic Usage
以下のコードで起動できます｡
```python
import nnsimplify.core
nnsimplify.core.main()
```
メッシュの連続するエッジを選択して各ボタンを押すと形状が単純化されます｡

<img width="236" alt="image" src="https://github.com/user-attachments/assets/768215a5-8785-4962-b13f-907f7ffb0544" />
<img width="257" alt="image" src="https://github.com/user-attachments/assets/5808f7a1-81d7-42ef-b94f-202fc57d0e8f" />



## UI
<img width="191" alt="image" src="https://github.com/user-attachments/assets/a2b59176-46da-41d9-972d-37d2e1cf1755" />

- [Simplify] : 形状を単純化します｡スライダーで指定したスパン数で表せるカーブに近づくように変形します｡
- [Smooth] : 形状を平滑化します｡スライダーで指定した数値が大きいほどなめらかになる度合いが強くなります｡
- [Equalize] : エッジの長さを等間隔にします｡ 1.0 以外を指定した場合は隣り合うエッジ同士の長さの比率が指定の数値になります｡

