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
<img alt="Result1" src="https://github.com/user-attachments/assets/fa1b7f22-d2c6-4816-a3eb-22b02edeb45a" />

##### ShadowAcneの問題
ShadowAcneが出ちゃう。

<img alt="ShadowAcne" src="https://github.com/user-attachments/assets/35c4a3c6-c992-402b-95dd-44684aa3f904" />

##### ShadowAcneの解決策
バイアスをかけてあげる。

[ShadowAcneについてとその解決法](https://www.project-asura.com/articles/d3d11/d3d11_008.html)

```a.hlsl
    // 比較 (Shadow Acne対策のバイアスを入れる)
    float bias = 0.005; // 調整が必要な値
    float shadow = (currentDepth - bias > closestDepth) ? 0.0 : 1.0;

    return shadow;
```
<img alt="image" src="https://github.com/user-attachments/assets/5a2ff918-03eb-4eb2-89e0-2875601563ac" />

ただやりすぎるとピーターパン現象が起きちゃうので注意が必要。

<img alt="PeaterPan" src="https://github.com/user-attachments/assets/81c2b7ae-db75-49a6-8630-89984af9c34d" />

なので、この「ピーターパニング(影が浮く現象)」と「シャドウアクネ(縞模様)」のバランスを取る値を探していく必要がある。

###### エイリアシングの問題
手前の屋根からの影がジャギジャギしている。\
奥の電線が点々になってしまっている。

<img alt="Aliasing" src="https://github.com/user-attachments/assets/c7e4039d-163c-4357-862c-3afb19cfb96c" />


###### エイリアシングの解決策
スクリーン上の1ピクセルが参照すべきライト空間の領域が、シャドウマップのテクセルサイズに対して大きくなりすぎる（アンダーサンプリングの状態）ことで発生している。特に、ライトから遠い場所や、ライトの視線と平行に近い面で、シャドウマップの解像度が極端に不足し、テクセルが目立つことが主な原因である。

以下は、先ほどの画像におけるShadowMapを拡大して切り抜いたものである。\
屋根の部分と電線の部分の解像度が足りていないのが認識できる。
<img alt="AliasingShadowMap" src="https://github.com/user-attachments/assets/e0d364e1-26a1-4676-adfc-0cb3e27eab6c" />

解決策として以下があげられる。
- ShadowMapのサイズを大きくする
- ShadowMapの1テクセルあたりの品質を上げる
- 適当にごまかす
- ShadowMappingをあきらめる

今回は、PCFと
PCF->影と日向とをスムーズに


[中級グラフィックス入門～シャドウマッピング総まとめ～](https://www.slideshare.net/slideshow/ss-66370182/66370182#14)

### 余談
ラスタライズベースの環境での、Shadow Mapping以外のShadow実装法
Stencil Shadow
ポリゴンを引き伸ばして影の領域を幾何学的に計算する。
ポリゴン数が増えるとその分負荷が増えるため、現代のハイポリゴンなゲームには不向きだった。

## レイトレーシングベース