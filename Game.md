## 概要
このエンジンを使って作るゲーム固有のコードを置く場所

## 詳細
①ツクール形式の場合
- 基本的にはGUIでゲームを作成していく
- SceneはいじらずにDefaultSceneを使用していくだろうという方針
- GameObjectは多少いじるだろうという方針

②グラフィクスを強化したい場合
- ISceneBaseを継承したオリジナルのSceneを作成後、Scene内にIGameObjectBaseを継承したGameObjectをおいていく
- Scene(というかレンダリングパイプラインの周り)はいじるだろうから

## 構成
```
└── 📂 Game/
    └── 📂 Scripts/
        ├── 📂 GameObject/
        |　　└── DefaultGameObject.h/cpp
        └── 📂 Scene/
         　　└── DefaultScene.h/cpp
```
