# Silver Lily Studio

銀髪の姫がドレスの裾をつまみ、一礼するまでの8秒間。元動画と3Dモデルを並べて再生し、手の動きや髪、スカートの揺れを好きな角度から見比べられるブラウザアプリです。

**[Silver Lily Studio を開く](https://tsurumakishunta.github.io/silver-lily-studio/)**

公開URL　<https://tsurumakishunta.github.io/silver-lily-studio/>

## 最初に試すこと

1. **3D再生**で再生ボタンを押します。左が無音の元動画、右がリアルタイムの3Dモデルです。
2. **3.50秒**で止め、右側のモデルをドラッグします。横や後ろから、両手と裾の位置を確認できます。「比較」を押すと3Dだけの表示に切り替わります。
3. **動作編集**を開くと、同じ時刻のポーズが表示されます。首の傾きや横風を変えてキーを打ち、3D再生に戻って編集前後を見比べてください。

スマートフォンでは左上のメニューから各画面を選べます。

## 5つの画面

| 画面 | できること |
| --- | --- |
| [3D再生](https://tsurumakishunta.github.io/silver-lily-studio/#view) | 元動画との同期再生、コマ送り、視点変更、風の追加、ボーン表示。10秒のループでは最後の2秒間、元動画の最終フレームを表示します。 |
| [動作編集](https://tsurumakishunta.github.io/silver-lily-studio/#edit) | 7種類の動作から選び、ポーズ・表情・指先・髪や衣装の揺れを調整。編集キーをJSONで保存・復元し、PNGや無音MP4を書き出せます。 |
| [衣装分解](https://tsurumakishunta.github.io/silver-lily-studio/#dress) | 髪飾りや衣装など24種類のパーツを回転・拡大。スカートは6層の間隔を変えられます。 |
| [設定画](https://tsurumakishunta.github.io/silver-lily-studio/#ref) | 正面・側面・背面の設定画と3Dのレンダーを並べて比較。境界線を動かしたり、透かして重ねたりできます。三面図、頭部・宝飾、衣装分解図は原寸で閲覧できます。 |
| [作品集](https://tsurumakishunta.github.io/silver-lily-studio/#book) | 13枚の画像を拡大して細部を確認し、対応する部位を3Dで開けます。 |

## 動作環境と保存

- PC版の Chrome または Edge を推奨します。3D表示には WebGL 2、動画の書き出しには H.264 エンコードに対応した WebCodecs が必要です。
- モデル・動画・設定画を含む約75.5 MBの単独HTMLです。初回の読み込み中は「先に設定画を見る」から資料を開けます。設定画3枚は元の1536 × 1024ピクセルのまま、可逆圧縮のWebP形式で収録しています。
- オフラインで使う場合は、[リポジトリのZIP](https://github.com/tsurumakishunta/silver-lily-studio/archive/refs/heads/main.zip)を展開して `index.html` をブラウザで開きます。インストールやサーバーの起動は不要です。
- 編集したキーや作成した動画は、画面を閉じる前に端末へ保存してください。
