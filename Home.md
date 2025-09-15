## Welcome to the HorrorEngine wiki!

このゲームエンジンはDirectX12を用いた3Dホラーゲームの作成に特化したものです。

また、ゲームエンジンの仕組みを学習することを目的に開発しているため、実用的なレベルまで完成しているわけではありません。設計や実装のアイデアを記録し、知識を整理するためのWikiです。

## 機能概要

このエンジンは、ホラーゲーム特有の雰囲気や体験を生み出すために、以下の主要機能の実装を目指しています。
### Scene 🌎
- 固有のシーン作成：ユーザは固有のSceneを作成することでゲームを作ることができる。

### Renderer 🎨
- 動的ライティング: 懐中電灯を表現するスポットライトや、点光源を重視し、光と闇のコントラストを強調します。
- シャドウマッピング: リアルタイムで影を生成し、視覚的な恐怖と没入感を高めます。
- ポストプロセス: フォグ、ブルーム、フィルムグレインといったエフェクトにより、不気味な雰囲気を演出します。

### Audio 🔊
- 3Dポジショナルオーディオ: 音の発生源に応じて、聞こえる方向や距離が変化します。背後から忍び寄る敵の足音などをリアルに表現します。
- イベントドリブンサウンド: 特定のイベント（トリガーに侵入するなど）に応じて効果音を再生し、ジャンプスケアを演出します。

### AI 🧠
- ステートマシンベースAI: 敵キャラクターの振る舞いを「巡回」「追跡」「待機」などのステートで管理し、シンプルなAIロジックを実装します。

### Physics ⚙️
- 衝突判定: プレイヤーやオブジェクトが壁を通り抜けないようにするための、基本的なコリジョン判定機能を持ちます。

## 構成
```
HorrorEngine/
├── 📂 assets/              # ゲームで使う素材
│   ├── 📂 models/          # 3Dモデル (.obj, .fbx)
│   ├── 📂 textures/        # テクスチャ (.png, .jpg)
│   ├── 📂 sounds/          # 音声ファイル (.wav, .ogg)
│   └── 📂 shaders/         # GLSLシェーダーファイル (.vert, .frag)
│
├── 📂 src/                 # ソースコード
│   ├── 📂 Core/            # コア層
│   │   ├── Application.h/.cpp
│   │   ├── Window.h/.cpp
│   │   └── Time.h/.cpp
│   │
│   ├── 📂 Renderer/        # レンダリングエンジン
│   │   ├── Renderer.h/.cpp
│   │   ├── Shader.h/.cpp
│   │   ├── Texture.h/.cpp
│   │   ├── Mesh.h/.cpp
│   │   └── Light.h/.cpp
│   │
│   ├── 📂 Scene/           # シーン管理
│   │   ├── Scene.h/.cpp
│   │   ├── GameObject.h/.cpp
│   │   ├── Component.h/.cpp
│   │   └── components/     # 具体的なコンポーネント
│   │       ├── TransformComponent.h/.cpp
│   │       └── MeshRendererComponent.h/.cpp
│   │
│   ├── 📂 Input/           # 入力システム
│   │   └── InputManager.h/.cpp
│   │
│   ├── 📂 Audio/           # オーディオエンジン
│   │   └── AudioManager.h/.cpp
│   │
│   ├── 📂 Physics/         # 物理エンジン
│   │   ├── PhysicsSystem.h/.cpp
│   │   └── Collider.h/.cpp
│   │
│   ├── 📂 AI/              # AIシステム
│   │   ├── AIController.h/.cpp
│   │   └── StateMachine.h/.cpp
│   │
│   └── main.cpp            # プログラムのエントリーポイント
│
└── 📂 Game/                 # このエンジンを使って作るゲーム固有のコード
    └── 📂 scripts/
        ├── PlayerController.h/.cpp
        └── EnemyAI.h/.cpp
```