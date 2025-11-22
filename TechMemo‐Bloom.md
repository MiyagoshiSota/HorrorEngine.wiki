## はじめに
より写実的な表現に近づけるためにBloomを実装する。
<img alt="before" src="https://github.com/user-attachments/assets/d276080d-7b7f-4150-a66d-43496703bce9" />

結果としてこんな感じになった。

<img alt="result" src="https://github.com/user-attachments/assets/e3ca8ea5-e47f-45ee-ad85-0ba96e0a8a21" />

https://github.com/user-attachments/assets/41fa2b8c-766b-4734-9915-9edf4472342e

## Bloomについて
一言でいうと「強い光が周囲に溢れ出し、ふわっと光輝いて見える現象」である。

現実世界でカメラや人間の目が非常に明るい光源を見たとき、レンズや眼球内の散乱によって光が周囲ににじんで見える。\
この現象をシミュレーションしたものがBloomである。

## 実装
### 全体の流れ
<img alt="image" src="https://github.com/user-attachments/assets/e3102747-2d22-4ca1-9aaa-3969e2ed3ce0" />

### 1. 高輝度部分の抽出
レンダリングされたシーン画像から一定の明るさを超えた部分だけを切り出す。\
HDRレンダリング環境下で行われ、輝度が1.0を超えるような明るいピクセルだけを抽出する。
<img alt="Ext" src="https://github.com/user-attachments/assets/95ca725e-ab13-4009-bfcc-88800b4f4f16" />
```a.hlsl
Texture2D inputTexture : register(t0);
SamplerState samplerState : register(s0);

cbuffer BloomParameters : register(b0)
{
	float bloomThreshold;
	float4 padding; // Padding to align to 16 bytes
}

float4 main(float4 position : SV_POSITION, float2 uv : TEXCOORD0) : SV_TARGET
{
    float4 color = inputTexture.Sample(samplerState, uv);

    // NaNチェック
    if (any(isnan(color.rgb)) || any(isinf(color.rgb)))
    {
        return float4(0, 0, 0, 1);
    }

    // 明るさの上限キャップ (Firefly抑制)
    color.rgb = min(color.rgb, 100.0f);
    
    float brightness = dot(color.rgb, float3(0.2126, 0.7152, 0.0722));

    if (brightness > bloomThreshold)
    {
        return color;
    }
    else
    {
        return float4(0, 0, 0, 1);
    }
}
```

### 2. ブラー処理
次に、抽出した明るい画像をぼかす。

今回は、標準的かつ効率的なセパラブル・ガウシアンブラーを実装した。\
シーンをレンダリングしたRTをダウンサンプルし、そのRTに対して縦と横に1回ずつブラーをかけそれぞれをTempRTに保存する。

### ガウス重み係数について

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

### 結果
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

### トーンマッピングについて
従来のLDRでは、色の明るさを0 ~ 255(0.0 ~ 1.0)の範囲で管理していた。
しかし、これだと「白い紙の明るさ = 1.0」「蛍光灯の明るさ = 1.0」「太陽の明るさ = 1.0」という風に内部データ上で同じ明るさとして扱われてしまう。

これをHDR環境では、色のデータを浮動小数点バッファ(FP16,FP32)に保存することで、「白い紙の明るさ = 1.0」「蛍光灯の明るさ = 5.0」「太陽の明るさ = 10000.0」といったようにデータを保持でき、今回のBloom処理などで3.0を超えている部分だけを光らせるといったようなより正確な判定が可能になる。

しかし、計算結果として10000.0が保持できても、依然としてモニタは1.0までしか表示できない。\
この問題を解決するのが、トーンマッピングである。\
0.0〜無限大の広い範囲（HDR）にある色情報を、モニタが表示できる0.0〜1.0の範囲（LDR）に、人間の目の仕組みを模倣して上手く押し込める。

今回はトーンマッピングとしてACES関数を利用している。\
理由としては、色々な関数を試してみて一番ハイコントラストで鮮やかであったからである。

<img alt="tonemapping" src="https://github.com/user-attachments/assets/ea201b62-9222-4912-a1c1-50d46aa9ec6d" />


```a.hlsl
float3 ACESFilm(float3 x)
{
　　float a = 2.51f; // カーブの急激さ（コントラストの強さ）
　　float b = 0.03f; // トゥ（暗部）の沈み込み具合
　　float c = 2.43f; // ショルダー（明部）の曲がり具合
　　float d = 0.59f; // 1.0へ向かう収束スピード
　　float e = 0.14f; // 暗部のオフセット
    
　　return saturate((x * (a * x + b)) / (x * (c * x + d) + e));
}
```

```a.hlsl
float3 Reinhard(float3 x)
{
    return x / (x + 1.0f);
}
```

```a.hlsl
float3 Uncharted2Tonemap(float3 x)
{
    float A = 0.15; // Shoulder Strength
    float B = 0.50; // Linear Strength
    float C = 0.10; // Linear Angle
    float D = 0.20; // Toe Strength
    float E = 0.02; // Toe Numerator
    float F = 0.30; // Toe Denominator
    return ((x * (A * x + C * B) + D * E) / (x * (A * x + B) + D * F)) - E / F;
}
```

```a.hlsl
float3 Hable(float3 x)
{
    float exposure_bias = 2.0f;
    float3 curr = Uncharted2Tonemap(x * exposure_bias);
    
    // 白（11.2）がちゃんと1.0になるように正規化する
    float3 whiteScale = 1.0f / Uncharted2Tonemap(11.2f);
    return curr * whiteScale;
}
```

```a.hlsl
// 単純化されたもの
float3 GTTonemap(float3 x) {
    float P = 1.0;  // 最大輝度
    float a = 1.0;  // コントラスト
    float m = 0.22; // 線形部分の始まり
    float l = 0.4;  // 線形部分の長さ
    float c = 1.33; // 黒の締まり
    float b = 0.0;  // 黒の浮き

    float l0 = ((P - m) * l) / a;
    float L0 = m - m / a;
    float L1 = m + (1.0 - m) / a;
    float S0 = m + l0;
    float S1 = m + a * l0;
    float C2 = (a * P) / (P - S1);
    float CP = -C2 / P;

    float3 w0 = 1.0 - smoothstep(0.0, m, x);
    float3 w2 = step(m + l0, x);
    float3 w1 = 1.0 - w0 - w2;

    float3 T = m * pow(x / m, c) + b;
    float3 S = P - (P - S1) * exp(CP * (x - S0));
    float3 L = m + a * (x - m);

    return T * w0 + L * w1 + S * w2;
}
```

### 結果
結構 Good Kanji
<img alt="result" src="https://github.com/user-attachments/assets/c16c368b-0cb1-44f6-9c2b-1aa25fab835f" />

https://github.com/user-attachments/assets/41fa2b8c-766b-4734-9915-9edf4472342e

```a.hlsl
Texture2D g_SceneTexture : register(t0);
Texture2D g_BloomTexture : register(t1);
SamplerState g_Sampler : register(s0);

float3 ACESFilm(float3 x)
{
    float a = 2.51f;
    float b = 0.03f;
    float c = 2.43f;
    float d = 0.59f;
    float e = 0.14f;
    return saturate((x * (a * x + b)) / (x * (c * x + d) + e));
}

float4 main(float4 position : SV_POSITION, float2 uv : TEXCOORD0) : SV_TARGET
{
    // 元の絵を取得
    float3 sceneColor = g_SceneTexture.Sample(g_Sampler, uv).rgb;
    
    // Bloom画像を取得
    float3 bloomColor = g_BloomTexture.Sample(g_Sampler, uv).rgb;
	
	// 加算合成
    float3 finalColor = sceneColor + bloomColor;
    
    // トーンマッピング
    finalColor = ACESFilm(finalColor);

    return float4(finalColor, 1.0);
}
```

