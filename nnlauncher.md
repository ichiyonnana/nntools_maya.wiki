# Overview
nntools_maya のランチャーです｡頻繁に使うツールのみ登録されています｡

# Basic Usage
以下のコードで起動できます｡
```python
import nnlauncher.core
nnlauncher.core.main()
```

## UI
<img width="240" alt="image" src="https://github.com/user-attachments/assets/1b1f00b0-5e03-4054-be39-280f14b33c46" />

- 各ボタン : ラベルのツールを起動します｡ Shift を押しながらクリックするとランチャーは閉じません｡
- [Close All] : 全てのツールを閉じます｡起動後はランチャーを自動で閉じます｡
- [Reload All] : 全てのツールのパッケージを importlib.reload() します｡
- [Close] : ランチャーを閉じます｡