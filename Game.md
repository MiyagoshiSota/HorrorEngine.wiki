## 概要
ユーザーがオリジナルのスクリプトを置くところ
基本的な流れとして、ISceneBaseを継承したオリジナルのSceneを作成後、Scene内にIGameObjectBaseを継承したGameObjectをおいていく。

## 構成
```
└── 📂 Game/                 # このエンジンを使って作るゲーム固有のコード
    └── 📂 Scripts/
        ├── 📂 GameObject/
        └── 📂 Scene/
```

