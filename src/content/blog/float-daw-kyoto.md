---

title: '生成AIなんでも展示会 in 京都 vol.2で「Float DAW」を展示しました'
description: '京都経済センターで、人とAIが同じ曲を交互に編集できる音楽制作ソフト「Float DAW」を紹介しました。当日のブースの様子と、AIが58トラックを使って制作した管弦楽曲「近日点」をご紹介します。'
publishedAt: 2026-12-21T00:00:00+09:00
authors: [alg]
category: activity
tags: [ai, community]
cover: ../../assets/kyoto/demo.webp
coverAlt: Float DAWの編集画面を開いたノートPCと試聴用のヘッドホン
---

2026年12月20日（日）、京都経済センターで開催された「生成AIなんでも展示会 in 京都 vol.2」に、芝浦工業大学の学生AIサークル、ALG（AI Love GPU）が出展しました。

ブースに用意したのは、音楽制作ソフト「Float DAW」を開いたノートPCとヘッドホンです。AIが作った曲を聴きながら、その曲を自分の手で音符一つから直せるところまで、実際に試せるようにしました。

![ブースの机に表と裏を並べたFloat DAWのフライヤーとヘッドホン](../../assets/kyoto/desk.webp)

## 「山場の金管を前に」と頼んだら？

当日のフライヤーで紹介した、オーケストラの曲を編集する例です。曲が盛り上がるところで、金管楽器の音をもう少し目立たせたい。そんなときは、画面の右側にあるチャットで「山場の金管を前に」と伝えます。

AIは音を測りながら、トラックやミキサーの設定を調整します。聴き直してみて、たとえばトランペットだけが少し大きいと感じたら、今度は自分でそのトラックの音量を下げられます。

人が画面で操作するときも、AIに言葉で頼むときも、編集するのは同じプロジェクトです。自分で調整したところから、またAIに続きを頼めます。

### ミキサーとピアノロールを開いてみる

先ほどの例でトランペットの音量を変えるなら、ミキサーを開きます。下の画面では、左から2番目が「Trumpet」です。隣の「Horn」や「Trombone」の音量はそのままに、トランペットだけを調整できます。

![ミキサーに並ぶ6つのトラック。左から2番目がトランペットの音量を調整するフェーダー](../../assets/kyoto/mixer.webp)

一方、「ピアノの最後の一音だけ変えたい」というときは、ピアノロールに切り替えます。オレンジや黄色の横棒が一つひとつの音符です。上下に動かすと音の高さが、左右に動かすと音を鳴らすタイミングが変わります。

![ピアノロールに表示したフレーズの冒頭。左の鍵盤に沿って、音の高さが異なる音符が並ぶ](../../assets/kyoto/piano.webp)

この2枚は、記事用に用意した6トラックの作例を、Float DAWのブラウザー用UIテスト環境で開いて撮影しました。次に紹介する「近日点」とは別の曲です。

## 58トラック、4,203個の音符でできた「近日点」

フライヤーの表面に載っている編集画面には、実際にFloat DAWで制作した管弦楽曲「近日点 — Perihelion」が開かれています。

制作の出発点は、Claude Fable 5.2への「外部プラグインを使った本格的な曲を」という依頼でした。作曲から楽器の音色選び、ミックス、最後の音声ファイルの書き出しまでをAIに任せました。完成した4分8秒の曲には、58トラックにわたって4,203個の音符が並んでいます。

<iframe src="https://www.youtube-nocookie.com/embed/D1Spg0MRX5E" title="近日点 — Perihelion（ミュージックビデオ）" loading="lazy" referrerpolicy="strict-origin-when-cross-origin" allow="
  encrypted-media;
  picture-in-picture;
  fullscreen;
" style="display:block;width:100%;aspect-ratio:16/9;border:0"></iframe>

[「近日点 — Perihelion」のミュージックビデオをYouTubeで見る](https://youtu.be/D1Spg0MRX5E)

## Float DAWを試すには

[GitHubのリポジトリ（ALG-SIT/floatDAW）](https://github.com/ALG-SIT/floatDAW)で、アプリとソースコードを公開しています。内蔵のAIのほか、普段使っているCodexやClaudeをつないで制作することもできます。

## 当日のフライヤー

![フライヤー表面。「近日点」の制作画面と、画面操作・AI・コマンドで同じ曲を編集できる仕組み](../../assets/kyoto/flyer-1.webp)

![フライヤー裏面。AIに言葉で頼み、結果を聴いて決めるまでの手順と対応プラグインの紹介](../../assets/kyoto/flyer-2.webp)

[当日配布したFloat DAWのフライヤーを読む（PDF・全2ページ）](/downloads/float-daw-kyoto.pdf)

当日、ブースにお立ち寄りくださった皆さん、ありがとうございました。
