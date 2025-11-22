## はじめに
より写実的な表現を求めるために陰影を実装します。
<img alt="before" src="https://github.com/user-attachments/assets/85da9bd6-4640-4298-a968-02d2162ab4a9" />

## カゲについて
3DCGにおけるカゲ表現には、光源と法線の向きなどから計算され、オブジェクト自身の表面が暗くなる「陰（シェード / Self-Shadow）」と、オブジェクトが光を遮ることで背後の他の物体に落ちる「影（キャストシャドウ / Cast Shadow）」の2種類がある。今回は、後者の「影」の実装行っていく。
![unnamed](https://github.com/user-attachments/assets/ee552f88-ce51-436c-a977-3f36fa46e56b)

## ラスタライズベース
### Shadow Mapping
#### Simple Shadow Mapping


### 余談
ラスタライズベースの環境での、Shadow Mapping以外のShadow実装法
Stencil Shadow
ポリゴンを引き伸ばして影の領域を幾何学的に計算する。
ポリゴン数が増えるとその分負荷が増えるため、現代のハイポリゴンなゲームには不向きだった。

## レイトレーシングベース