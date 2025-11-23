## 3DCGにおける座標系
### 全体
<img alt="image" src="https://github.com/user-attachments/assets/88452d26-5df0-45d0-b1eb-ffe8f17d299a" />

[LearnOpenGL-CoordinateSystems](https://learnopengl.com/Getting-started/Coordinate-Systems)

### モデル座標(Local/ModelSpace)
素材のままの状態 \
キャラクター単体の中心を原点とする座標

### ワールド座標(WorldSpace)
世界に配置した状態\
ゲーム内のマップのどこにいるのか。ここで位置・回転・大きさが決まる。

### ビュー座標(View/CameraSpace)
カメラから見た状態\
カメラを原点とし、カメラが向いている方向を基準にした相対座標。

### クリップ座標(ClipSpace)
フィルムに焼き付ける準備\
遠近法を適用するための準備段階。

### NDC座標
正規化された状態
すべての座標を-1.0 ~ +1.0の立方体の中に押し込めた状態

### スクリーン座標(ScreenSpace)
画面上のピクセル
(0,0)から(1920,1080)などの実際のピクセル座標
