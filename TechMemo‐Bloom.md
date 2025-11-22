## はじめに
より写実的な表現に近づけるためにBloomを実装する。
<img alt="before" src="https://github.com/user-attachments/assets/d276080d-7b7f-4150-a66d-43496703bce9" />


## Bloomについて
一言でいうと「強い光が周囲に溢れ出し、ふわっと光輝いて見える現象」である。

現実世界でカメラや人間の目が非常に明るい光源を見たとき、レンズや眼球内の散乱によって光が周囲ににじんで見える。\
この現象をシミュレーションしたものがBloomである。

## 実装
### 1. 高輝度部分の抽出
レンダリングされたシーン画像から一定の明るさを超えた部分だけを切り出す。\
HDRレンダリング環境下で行われ、輝度が1.0を超えるような明るいピクセルだけを抽出する。
<img alt="Ext" src="https://github.com/user-attachments/assets/95ca725e-ab13-4009-bfcc-88800b4f4f16" />

### 2. ブラー処理
次に、抽出した明るい画像をぼかす。

今回は、標準的かつ効率的なセパラブル・ガウシアンブラーを実装した。\
シーンをレンダリングしたRTをダウンサンプルし、そのRTに対して縦と横に1回ずつブラーをかけそれぞれをTempRTに保存する。

<details>
<summary>ガウス重み係数について</summary>

この係数は「そのピクセルの色を、どれくらいの割合で混ぜるか？」という影響力を表している。

- weights[0] (0.227...): 山の頂上（中心）
  - 今処理しているピクセルそのもの。一番影響力が大きく、元の色がしっかり残る。
- weights[1] (0.194...): 中心のすぐ隣
  - 少しだけ影響力が弱くなる。
- weights[4] (0.016...): 一番遠い場所（端っこ）
  - 影響力はごくわずか。

またこの係数に使用されている数値は、正規分布である。
![licensed-image](https://github.com/user-attachments/assets/55787508-5692-4234-96cd-7ceca53678a0)

なぜこの形なのかというと、自然界の光の拡散やボケは、中心が一番明るく、距離が離れるにつれて滑らかに薄くなっていくからである。この「滑らかな減衰」を表現するために、この釣り鐘型の数値セットが使われる。
</details>

<img alt="blur" src="https://github.com/user-attachments/assets/5d2353e0-5deb-4409-8698-1e2dceb8bcbe" />

```GaussianBlurPS.hlsl
Texture2D inputTexture : register(t0);
SamplerState samplerState : register(s0);

cbuffer BlurParameters : register(b0)
{
    float2 g_Direction; // ブラーの方向 (例: (1,0) は水平、(0,1) は垂直)
    float g_TextureWidth; // テクスチャの幅
    float g_TextureHeight; // テクスチャの高さ
}

// ガウス重み係数 (5サンプル分)
static const float weights[5] = { 0.227027f, 0.1945946f, 0.1216216f, 0.054054f, 0.016216f };

float4 main(float4 position : SV_POSITION, float2 uv : TEXCOORD0) : SV_TARGET
{
    float2 tex_offset = float2(1.0 / g_TextureWidth, 1.0 / g_TextureHeight);

    // 中心ピクセル (Weight[0])
    float3 result = inputTexture.Sample(samplerState, uv).rgb * weights[0];

    // 周辺ピクセル
    for (int i = 1; i < 5; ++i)
    {
        float2 offsetVector = g_Direction * tex_offset * i;

        float2 offsetPos = uv + offsetVector; 
        float2 offsetNeg = uv - offsetVector; 

        result += inputTexture.Sample(samplerState, offsetPos).rgb * weights[i];
        result += inputTexture.Sample(samplerState, offsetNeg).rgb * weights[i];
    }

    return float4(result, 1.0);
}
```

### 3. 合成
ぼかした画像を、元のシーン画像に加算合成する。最後にトーンマッピングを行い、モニタに表示できるLDRに落とし込む。


