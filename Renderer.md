## 詳細
**PipelineManager** : RenderPathを順番に処理してレンダリングを行っていく。複数のRenderPathと単一のRenderContexを持っている。`Renderer/PipelineManager/IPipelineManager.h`をインクルードすることで自作可能。


**RenderContext** : RenderTargetを管理する場所。RenderTargetの登録や取得を行える。 \
**Target** : 各RenderPathのRTV、SRVなどを作成する。`Renderer/Target/ITargetBase.h`をインクルードすることで自作可能。

**RenderPass** : 自作の描画処理を書く。前段階のRenderTargetを読み込んで、いろいろして、RenderTargetに書き込んでいく。`Renderer/RenderPass/IRenderPass.h`をインクルードすることで自作可能。

**PipelineManager**: PassやRenderContextの管理を行うクラス。`Renderer/PipelineManager/IPipelineManager`で自作可能。\
**PipelineStateManager**: PSOやルートシグネチャの管理を行うクラス。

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