## ViewPortのアスペクト比
なんか横に引き伸ばされてるな～という印象があったので調査。

ViewPort周りのアスペクト比設定にて以下のコードを発見 \
`m_Aspect = WINDOW_WIDTH / WINDOW_HEIGHT;` 

これでは、整数同士の割り算になってしまっており、少数の切り捨てが生じていた。(1280:720の場合に1280 ÷ 720 = 1.777...の.7以降が切り捨てられてしまう。)

そのため、floatにキャストしてから除算するように変更した。\
`m_Aspect = static_cast<float>(WINDOW_WIDTH) / static_cast<float>(WINDOW_HEIGHT);` 

かなり初歩的なミスだったが、かなり見た目に差が出るので自戒の意を込めてメモ

<img alt="aspect-bug" src="https://github.com/user-attachments/assets/06aa3096-7ed4-4a7f-b0c1-b2409476116d" />

## ViewPortの変更忘れ
ShadowMapの実装中に以下のように拡大された感じで表示されてしまった。

<img alt="image" src="https://github.com/user-attachments/assets/9a531ed9-6705-430e-afdc-c6fc504d74d9" />

原因としては、GeometryPassの前段階にてShadowMapPassを行っているのだが、その際にDepthRTのサイズ(2048×2048)でViewPortとScissorRectを設定していた。この設定のままGeometryPassを描画していたのでこのような現象が起きた。

<img alt="Gemini_Generated_Image_sm3h17sm3h17sm3h" src="https://github.com/user-attachments/assets/2ca45685-aed6-4ae2-910e-32422878e5b4" />

なので以下のようにGeometryPassのRTを設定する際に、ViewPortとScissorRectを切り替えるように変更した。

RTを切り替えたら、必ずセットでViewPortとScissorRectも切り替える意識を持とう。

```a.hlsl
	// ビューポートとシザーの設定
	auto resourceDesc = msaaColorRT->GetResource()->GetDesc();
	D3D12_VIEWPORT viewport = {};
	viewport.Width = static_cast<float>(resourceDesc.Width);
	viewport.Height = static_cast<float>(resourceDesc.Height);
	viewport.MinDepth = 0.0f;
	viewport.MaxDepth = 1.0f;
	viewport.TopLeftX = 0;
	viewport.TopLeftY = 0;

	D3D12_RECT scissorRect = {};
	scissorRect.left = 0;
	scissorRect.top = 0;
	scissorRect.right = static_cast<LONG>(resourceDesc.Width);
	scissorRect.bottom = static_cast<LONG>(resourceDesc.Height);

	cmdList->RSSetViewports(1, &viewport);
	cmdList->RSSetScissorRects(1, &scissorRect);

	cmdList->OMSetRenderTargets(1, sceneColorRTVHandle, FALSE, &sceneDepthRHandle);
```

## DefaulGameobjectのサイズがでかすぎる
デフォルトで用意しているGameObjectのサイズが大きすぎたのでbug fix

<img alt="image" src="https://github.com/user-attachments/assets/0895c7ef-9435-42cb-87c8-c4a0eeaf5aeb" />




