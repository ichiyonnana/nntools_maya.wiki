# Overview
Maya 向けモデリング補助ツールです｡

# Installation
Pythonのパスが通っているディレクトリにファイルをコピーしてください｡
実行には PyMEL が必要です｡ (廃止予定)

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
| [nnalign](./tree/main/nnalign)          | アライン関連               |
| [nnanim](./tree/main/nnanim)            | ポーズ補助関連             |
| [nncamera](./tree/main/nncamera)        | カメラ関連                 |
| [nncurve](./tree/main/nncurve)          | カーブによるモデリングツール |
| [nndeform](./tree/main/nndeform)        | デフォーマ関連             |
| [nnlattice](./tree/main/nnlattice)      | ラティス関連               |
| [nnlauncher](./tree/main/nnlauncher)    | ランチャー                 |
| [nnmirror](./tree/main/nnmirror)        | モデリング全般             |
| [nnmisc](./tree/main/nnmisc)            | UIを持たない機能           |
| [nnprimitive](./tree/main/nnprimitive)  | プリミティブ生成関連       |
| [nnringwidth](./tree/main/nnringwidth)  | エッジ幅調整ツール         |
| [nnsimplify](./tree/main/nnsimplify)    | エッジのスムージングツール |
| [nnskin](./tree/main/nnskin)            | ウェイト関連               |
| [nnstraighten](./tree/main/nnstraighten)| 直線化ツール               |
| [nnsubdiv](./tree/main/nnsubdiv)        | サブディビジョン関連       |
| [nnsweep](./tree/main/nnsweep)          | sweepMesh 補助ツール       |
| [nntransform](./tree/main/nntransform)  | トランスフォーム関連       |
| [nnutil](./tree/main/nnutil)            | 起動出来ない共有コード     |
| [nnuvtoolkit](./tree/main/nnuvtoolkit)  | UV関連                     |
| [nnvcolor](./tree/main/nnvcolor)        | 頂点カラーツール           |
| [plug-ins](./tree/main/plug-ins)        | プラグイン用本体           |
| [plugin_util](./tree/main/plugin_util)  | プラグイン用ユーティリティ |
