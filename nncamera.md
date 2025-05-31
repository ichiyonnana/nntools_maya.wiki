# Overview
カメラとイメージプレーンを切り替えるツールです｡シーンに存在するカメラとその子に設定されたイメージプレーンをリストで表示し､表示カメラの変更やイメージプレーンの表示･非表示を簡単に切り替えられます｡

# Basic Usage
以下のコードで起動できます｡
```python
import nncamera.core
nncamera.core.main()
```

## UI
<img width="275" alt="image" src="https://github.com/user-attachments/assets/033c29c7-6e36-44be-a273-201653dd3eb1" />

左側(カメラリスト)
- [Update] : カメラリストを更新します｡
- [Select] : リストでアクティブになっているカメラをシーンで選択状態にします｡
- [Lock] : リストでアクティブなカメラのTRSをロックします｡

右側(イメージプレーンリスト)
- [Lock] : リストでアクティブなイメージプレーンのTRSをロックします｡
- [Dup] : リストでアクティブなイメージプレーンを複製します｡
- [Edit] : リストでアクティブなイメージプレーンを画像編集ツールで編集します｡
- リスト : イメージプレーンの Visibility を変更します｡アクティブなら 1 にし､非アクティブなら 0 にします｡ Shift,Ctrl 等で複数選択が出来ます｡

下部ボタン
- [TearOff] : 別ウィンドウで新しいビューポートを作成します｡
- [Toggle Display] : 全てのイメージプレーンの lokking through camera / in all views をトグルします｡
- [Hide Camera] : 全てのビューポートでカメラを非表示にします｡
- [Fix Panel] : カメラの切り替え対象を現在アクティブなパネルに固定します｡
- [ ]Fix Panel : パネルの固定が有効な場合にチェックが入ります｡
- [LookThroughParent] : 全てのイメージプレーンの looking through camera にイメージプレーンの親となっているカメラに設定します｡
- [CreateImagePlane] : リストでアクティブになっているカメラの子にイメージプレーンを作成します｡