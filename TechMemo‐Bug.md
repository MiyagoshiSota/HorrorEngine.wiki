## ViewPortのアスペクト比
なんか横に引き伸ばされてるな～という印象があったので調査。\

ViewPort周りのアスペクト比設定にて以下のコードを発見 \
`m_Aspect = WINDOW_WIDTH / WINDOW_HEIGHT;` 

これでは、整数同士の割り算になってしまっており、少数の切り捨てが生じていた。(1280:720の場合に1280 ÷ 720 = 1.777...の.7以降が切り捨てられてしまう。)

そのため、floatにキャストしてから除算するように変更した。\
`m_Aspect = static_cast<float>(WINDOW_WIDTH) / static_cast<float>(WINDOW_HEIGHT);` 

かなり初歩的なミスだったが、かなり見た目に差が出るので自戒の意を込めてメモ

<img alt="aspect-bug" src="https://github.com/user-attachments/assets/06aa3096-7ed4-4a7f-b0c1-b2409476116d" />
