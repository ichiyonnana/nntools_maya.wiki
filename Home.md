# Overview
Maya 向けモデリング補助ツールです｡ドキュメントは整備中です｡

# Installation
install.bat を実行してください。
実行には PyMEL が必要です｡ PyMEL を簡単にインストールするスクリプトを用意してあります→ [pymel_installer](https://github.com/ichiyonnana/pymel_installer)

PyMEL はいずれ不要にする予定です。

# Basic Usage
以下のコードでランチャーを起動できます｡
```python
import nnlauncher.core
nnlauncher.core.main()
```

# Packages
各パッケージの内容は以下の通りです｡基本的にはライブラリではなく UI があり起動出来るツールです｡

| パッケージ名      | 説明                      |
|------------------|--------------------------|
| [nnalign](./nnalign)          | アライン関連               |
| [nnanim](./nnanim)            | ポーズ補助関連             |
| [nncamera](./nncamera)        | カメラ関連                 |
| [nncurve](./nncurve)          | カーブによるモデリングツール |
| [nndeform](./nndeform)        | デフォーマ関連             |
| [nnlattice](./nnlattice)      | ラティス関連               |
| [nnlauncher](./nnlauncher)    | ランチャー                 |
| [nnmirror](./nnmirror)        | モデリング全般             |
| [nnmisc](./nnmisc)            | UIを持たない機能           |
| [nnprimitive](./nnprimitive)  | プリミティブ生成関連       |
| [nnringwidth](./nnringwidth)  | エッジ幅調整ツール         |
| [nnsimplify](./nnsimplify)    | エッジのスムージングツール |
| [nnskin](./nnskin)            | ウェイト関連               |
| [nnstraighten](./nnstraighten)| 直線化ツール               |
| [nnsubdiv](./nnsubdiv)        | サブディビジョン関連       |
| [nnsweep](./nnsweep)          | sweepMesh 補助ツール       |
| [nntransform](./nntransform)  | トランスフォーム関連       |
| [nnutil](./nnutil)            | 起動出来ない共有コード     |
| [nnuvtoolkit](./nnuvtoolkit)  | UV関連                     |
| [nnvcolor](./nnvcolor)        | 頂点カラーツール           |
| [plug-ins](./plug-ins)        | プラグイン用 (本体)           |
| [plugin_util](./plugin_util)  | プラグイン用 (ユーティリティ) |
