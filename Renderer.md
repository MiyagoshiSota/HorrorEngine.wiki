## 詳細
**PipelineManager** : RenderPathを順番に処理してレンダリングを行っていく。複数のRenderPathと単一のRenderContexを持っている。

**RenderContext** : RenderTargetを管理する場所。RenderTargetの登録や取得を行える。 \
**RenderTarget** : 各RenderPathのRTV、SRVを作成するクラス。

**RenderPass** : 自作の描画処理を書くクラス。前段階のRenderTargetを読み込んで、いろいろして、RenderTargetに書き込んでいく。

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
        └── Engine.h/.cpp // 描画エンジンの作成などを行うベースクラス
```