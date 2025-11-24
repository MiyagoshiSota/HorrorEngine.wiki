## はじめに
より写実的な表現を求めるために陰影を実装します。
<img alt="before" src="https://github.com/user-attachments/assets/85da9bd6-4640-4298-a968-02d2162ab4a9" />

## カゲについて
3DCGにおけるカゲ表現には、光源と法線の向きなどから計算され、オブジェクト自身の表面が暗くなる「陰（シェード / Self-Shadow）」と、オブジェクトが光を遮ることで背後の他の物体に落ちる「影（キャストシャドウ / Cast Shadow）」の2種類がある。今回は、後者の「影」の実装行っていく。
![unnamed](https://github.com/user-attachments/assets/ee552f88-ce51-436c-a977-3f36fa46e56b)

## ラスタライズベース
### Shadow Mapping
#### Simple Shadow Mapping
##### 1. ライト視点でのデプスマップを作成する
まず、ライト視点での深度をテクスチャに書き込む。

<img alt="image" src="https://github.com/user-attachments/assets/114c4ae7-4c4a-4f6e-80cf-f7a688efab0a" />

##### 2. World座標からClip座標への変換

カレントピクセルを「ライトから見たらどこか」というClip座標に変換する。\
今のピクセルの絶対位置とライトから見た場合のViewProjection行例を乗算することで、そのライトから見た場合のClip座標がわかる。([kwsk](https://github.com/MiyagoshiSota/HorrorEngine/wiki/TechMemo%E2%80%90%E5%BA%A7%E6%A8%99%E7%B3%BB))

`World Space -(ViewMatrix)-> View Space -(ProjMatrix)-> Clip Space`

```a.hlsl
output.posLight = mul(worldPos, LightViewProj);
```

##### 3. Clip座標からUV座標への変換

現状の座標はClip座標なので、NDCに変換後、UV座標に変換する。

`Clip --> NDC --> UV`

```a.hlsl
    // 射影変換後の座標にする (w除算)
    float3 projCoords = posLight.xyz / posLight.w;

    // NDC座標(-1~1) を UV座標(0~1) に変換
    // DX12のUVは左上原点、Y下向きなのでYを反転
    projCoords.x = projCoords.x * 0.5 + 0.5;
    projCoords.y = -projCoords.y * 0.5 + 0.5;
```

##### 4. ShadowMapの深度値とカレントピクセルの深度値を比較
ShadowMapから取得した深度値と、カレントピクセルでの深度値(Lightからの深度値)を比較する。

```a.hlsl
    // ShadowMapから深度を取得
    float closestDepth = g_shadowMap.Sample(g_Sampler, projCoords.xy).r;

    // カレントピクセルの深度
    float currentDepth = projCoords.z;

    // 比較
    float shadow = (currentDepth > closestDepth) ? 0.0 : 1.0;
```
##### 5. 影の描画
Loに対してShadowFactorをかける。
```a.hlsl
    float3 color = ambient + Lo * shadowFactor + emissive;
	
    return float4(color, albedoSample.a);
```

<img alt="image" src="https://github.com/user-attachments/assets/b002b24f-2f8a-4db2-bae8-59a0fd609462" />

##### ShadowAcneの問題
ShadowAcneが出ちゃう。\
画像ペシ

##### ShadowAcneの解決策
バイアスをかけてあげる。
[ShadowScneについて](https://www.project-asura.com/articles/d3d11/d3d11_008.html)

```a.hlsl
    // 比較 (Shadow Acne対策のバイアスを入れる)
    float bias = 0.005; // 調整が必要な値
    float shadow = (currentDepth - bias > closestDepth) ? 0.0 : 1.0;

    return shadow;
```
画像ペシ

ただやりすぎるとピーターパン現象が起きちゃうよ。\

画像ペシ

だから、この「ピーターパニング(影が浮く現象)」と「シャドウアクネ(縞模様)」のバランスを取る値を探していく必要があるよねと言うお話。

###### エイリアシングの問題
ジャギジャギしているのがわかると思う。

###### エイリアシングの解決策

### 余談
ラスタライズベースの環境での、Shadow Mapping以外のShadow実装法
Stencil Shadow
ポリゴンを引き伸ばして影の領域を幾何学的に計算する。
ポリゴン数が増えるとその分負荷が増えるため、現代のハイポリゴンなゲームには不向きだった。

## レイトレーシングベース