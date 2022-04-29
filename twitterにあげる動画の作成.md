# twitterにあげる動画の作成
## 仕様
https://help.twitter.com/ja/using-twitter/twitter-videos
> 最小解像度: 32 x 32  
> 最大解像度: 1920 x 1200（および1200 x 1900）  
> アスペクト比: 1:2.39～2.39:1の範囲（上下限値を含む）  
> 最大フレームレート: 40fps  
> 最大ビットレート: 25Mbps  
> 形式: h264(mp4)

## エンコード
```
$ ffmpeg -i 3.mov -ac 2 -b:v 25M -maxrate 25M -bufsize 12M -r 40 3.mp4
```
ビットレートは動画ごとに25Mを超えないよう適宜調整したほうがいいかも。

## 音声のゲイン調整
### 音量レベルを確認する
```
$ ffmpeg -i input.mp3 -vn -af volumedetect -f null -

[Parsed_volumedetect_0 @ 0x149e19c80] n_samples: 2410088
[Parsed_volumedetect_0 @ 0x149e19c80] mean_volume: -22.2 dB
[Parsed_volumedetect_0 @ 0x149e19c80] max_volume: -6.3 dB
[Parsed_volumedetect_0 @ 0x149e19c80] histogram_6db: 219
[Parsed_volumedetect_0 @ 0x149e19c80] histogram_7db: 1786
[Parsed_volumedetect_0 @ 0x149e19c80] histogram_8db: 4850
```

### -5くらいになるように調整
```
$ ffmpeg -i input.mp3 -af volume=1.3dB output.mp3
```