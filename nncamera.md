# Overview
カメラとイメージプレーンを切り替えるツールです｡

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
- [Select] : リストでアクティブなカメラを選択します｡
- [Lock] : リストでアクティブなカメラのTRSをロックします｡

右側(イメージプレーンリスト)
- [Lock] : リストでアクティブなイメージプレーンのTRSをロックします｡
- [Dup] : リストでアクティブなイメージプレーンを複製します｡
- [Edit] : リストでアクティブなイメージプレーンを画像編集ツールで編集します｡
- リスト : イメージプレーンの Visibility を変更します｡アクティブなら 1 にし､非アクティブなら 0 にします｡ Shift,Ctrl 等で複数選択が出来ます｡

下部ボタン
- [TearOff] : 
- [Toggle Display] : 
- [Hide Camera] : 
- [Fix Panel] : 
- [ ]Fix Panel : 
- [LookThroughParent] : 
- [CreateImagePlane] : 