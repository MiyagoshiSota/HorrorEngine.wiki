## 概要
このエンジンでは以下のシステムを使用できます。
- 基本的なCollision機能
- 基本的なTrigger機能
- Rigidbody

また本エンジンではReactPhysics3Dを使用して物理演算の実装を行っています。
このライブラリを使用している理由は以下の点からになります。
- 本エンジンに必要な機能を持ち合わせている
- 導入コストが低い
- 細かいドキュメントが存在している

## 詳細
Rigidbodyコンポーネントをオブジェクトに設定することでPhysicsシステムを有効化することができる。

"type": "Rigidbody" → Rigidbodyコンポーネントであることを明示 \
"isGravityEnabled" : bool(true,false) → 重力の有効・無効 \
"bodyTyp" : str(STATIC,DYNAMIC,KINEMATIC) → オブジェクトの振る舞い 

"isCollider" struct(shapeType,AdvancedSettings) → Colliderの設定 \
Capsule -> height(float),radius(float) \
Box -> x(float),y(float),z(float) \
Sphere -> radius(float)

example.json
```json
"type": "Rigidbody", 
"isGravityEnabled": false,
"bodyType": "STATIC",
"isCollider": {
   "shape": "Capsule",
   "height": 10,
   "radius": 30
}
```

## 構成

```
   └── 📂 Renderer/
        |
        ├── 📂 Graphics/  // グラフィックスAPI関連の低レベルな処理
        │   ├── 📂 Buffer/  // GPUバッファ関連
        │   └── ...
        |
        ├── 📂 Assimp/  // Assimpを用いた3D Modelの読み込み関連
        |
        ├── 📂 StandardShader/  // DefaultのShader関連
        │   ├── 📂 Shader/ 
        │   └── 📂 Struct/
        |
        ├── 📂 Texture/  // Textureの読み込み関連
        |
        ├── 📂 PipelineManager/  // PiplineManager関連
        |
        ├── 📂 RenderContext/  // RenderContext関連
        |
        ├── 📂 RenderPass/  // RenderPass関連
        |
        ├── 📂 Target/  // Target関連
        |
        └── Engine.h/.cpp // 描画エンジンの作成などを行うベースクラス
```
