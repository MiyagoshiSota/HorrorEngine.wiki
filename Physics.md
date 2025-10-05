## 詳細
- 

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