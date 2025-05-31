# Overview
メッシュのエッジからカーブを作成し､カーブを使いメッシュの形状を編集するツールです｡

# Basic Usage
以下のコードで起動できます｡
```python
import nncurve.core
nncurve.core.main()
```

1. メッシュのエッジを選択して [Make Curve] を押下するとエッジからカーブを作成します｡ (最後に作成されたカーブがアクティブなカーブとして記憶されます)

    <img width="288" alt="image" src="https://github.com/user-attachments/assets/b41e3d51-1722-4e46-b73e-08109cd1b36a" />
    <img width="257" alt="image" src="https://github.com/user-attachments/assets/9fc91e29-0d7b-4946-bfe4-e4ca55859a56" />

1. カーブを編集した後 [Fit to Curve] を押下すると元のエッジがカーブの形状に一致するように変形されます｡

    <img width="271" alt="image" src="https://github.com/user-attachments/assets/9d13ef8e-daf4-490d-a5c3-eee01f2f508e" />
    <img width="271" alt="image" src="https://github.com/user-attachments/assets/a0fbbcd5-3cdb-47ec-a4e7-4a9e127ed5c8" />

1. 複数のカーブを同時に作成することができます｡エッジ同士が接しているところは交点として扱われ別のカーブに分割されます｡

    <img width="278" alt="image" src="https://github.com/user-attachments/assets/e7f64664-c7c0-4f19-8d2a-b5e06b6e8f22" />
    <img width="258" alt="image" src="https://github.com/user-attachments/assets/91ed80c4-613e-4ae4-b1a3-bb65d08b5a57" />



## UI
![image](https://github.com/user-attachments/assets/db91a265-0811-41c4-9029-6b97bf64c1b6)

- [Make Curve] : 現在選択されているエッジからカーブを作成します｡
- Curve
    - [] : アクティブなカーブ名です｡基本的には編集しません｡
    - [Set] : アクティブなカーブを上書きする際に使用します｡
    - [Sel] : アクティブなカーブを選択します｡
- Edges : 
    - [] : アクティブなエッジリストです｡基本的には編集しません｡
    - [Set] : アクティブなエッジリストを上書きする際に使用します｡
    - [Sel] : アクティブなエッジリストを選択します｡
- [Active] : ビューポートで選択しているカーブをアクティブなカーブにします｡
    - [Fit to Curve] : アクティブなカーブを利用してエッジを変形します｡
    - [Smooth] : アクティブなカーブに対して Maya 標準の Smooth Curves を実行します｡
    - []keep ratio : チェックを入れると元のエッジの長さの比率を維持して変形します｡チェックを外すと等間隔になります｡
    - [Remake] : アクティブなエッジからカーブを再作成します｡
    - [Reassign] : 未実装
    - [Rebuild] : 右にあるエディットボックスのスパン数でカーブを再構成します｡
    - [/2] : エディットボックスの値を半分にします｡
    - [] : リビルドに使用されるスパン数
    - [x2] : エディットボックスの値を倍にします｡
- Selected : 
    - [Fit] : 選択している全てのカーブで Fit to Curve を実行します｡
    - [Rebuild [Op]] : 選択している全てのカーブに Rebuild を実行します｡中クリックでオプションを表示します｡
    - [Smooth [Op]] : 選択している全てのカーブに Smooth を実行します｡中クリックでオプションを表示します｡
- Select : 
    - [All] : このツールで作成したカーブを全て選択します｡
    - [Visible[invis]] : このツールで作成したカーブのうち表示されている物を全て選択します｡中クリックした場合は非表示のみ選択します｡
- Display : 
- [Draw On Top [off]] : カーブをオブジェクトより前に表示します｡中クリックで通常の表示に戻します｡
- [Show Curve [off]] : カーブをビューポートの設定で表示状態にします｡中クリックで非表示にします｡


