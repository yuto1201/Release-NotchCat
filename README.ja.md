<div align="center">

<img src="icon.png" width="104" alt="NotchCat のアイコン。黒猫">

# NotchCat

**すべての AI エージェントを、見える場所に。**

Claude Code、Codex、Gemini、Grok Build が今なにをしているか、別の作業をしながら分かります。<br>
Claude Code と Codex が許可を求めてきたら、その場で答えられます。<br>
Mac と Windows で、無料で使えます。

<a href="https://github.com/yuto1201/Release-NotchCat/releases/latest/download/NotchCat-macOS-universal.dmg"><kbd>&nbsp;&nbsp;<br>&nbsp;&nbsp;<b>Mac 版をダウンロード</b>&nbsp;&nbsp;<br>&nbsp;&nbsp;</kbd></a>
&nbsp;
<a href="https://github.com/yuto1201/Release-NotchCat/releases/latest/download/NotchCat-Windows-setup.exe"><kbd>&nbsp;&nbsp;<br>&nbsp;&nbsp;<b>Windows 版をダウンロード</b>&nbsp;&nbsp;<br>&nbsp;&nbsp;</kbd></a>

[ホームページ](https://notchcat.yutodev.com/) · [更新履歴](https://notchcat.yutodev.com/changelog/) · [English](README.md)

<img src="docs/media/demo-ja.gif" alt="メモを書いていると、Claude Code がビルドの許可を求めて NotchCat が開く。「許可」を押してメモに戻り、作業が終わると NotchCat が知らせる。">

<sub>アプリのデモを録ったものです。セッションの内容は架空で、ターミナルとメモは説明用に描いています。</sub>

</div>

## できること

### 全部のセッションを、ひと目で

<img src="docs/media/sessions-ja.webp" alt="3 つのセッションの一覧。Claude Code は許可待ち、Codex は作業中、Grok Build は完了。">

返事を待っているものがいちばん上に来ます。続いて、エラー、作業中、完了の順に並びます。↗ を押すと、そのセッションを動かしているアプリに戻れます。

### 画面を切り替えずに答える

<img src="docs/media/approval-ja.webp" alt="Claude Code がファイルの編集の許可を求めている。消える行と増える行が見え、「拒否」と「許可」がある。">

Claude Code と Codex が返事を待つと、NotchCat が自動で開き、実行するコマンドや変更の中身を見せます。押すまで、何も許可されません。長すぎて全部を見せられない依頼は、ツール側の画面に戻します。

### あとどれくらい使えるか

<img src="docs/media/limits-ja.webp" alt="Claude Code の使用量。5 時間の上限は残り 82%、7 日の上限は残り 91% で、リセットまでの時間も出ている。">

ロゴのまわりの輪が、使用量の残りです。カーソルを合わせると、残りの割合とリセットまでの時間が出ます。Claude Code、Codex、Grok Build は、残りが少なくなると短くお知らせします。

### ほかにも

- **セッションごとの顔。** 作業中は考えごとをして、返事を待つ間はこちらを見ます。
- **AI ツールの更新。** つないだ AI の CLI の更新コマンドを、1 日 1 回、代わりに実行します。
- **Mac の調子。** メニューバーの猫を押すと、ディスク、メモリ、CPU、ネットワーク、外付けドライブの様子が出ます（macOS だけの機能です）。
- **じゃまをしない。** 使わないときは自動で小さくなり、隠れている間は CPU をほとんど使いません。Windows では、全画面のアプリを使っている間は隠れます。

## 入れ方

### Mac

macOS 12 以降。Apple シリコンと Intel の両方で使えます。

1. [Mac 版](https://github.com/yuto1201/Release-NotchCat/releases/latest/download/NotchCat-macOS-universal.dmg)をダウンロードして開き、**NotchCat** を **Applications** に入れます。
2. 「アプリケーション」から NotchCat を開きます。画面の上の端とメニューバーに出ます。Dock には出ません。
3. NotchCat の設定の「エージェント」で、使っているツールをオンにします。

Apple の Developer ID で署名し、公証を受けています。

### Windows

64 ビット版の Windows 10・11 で使えます。

1. [Windows 版](https://github.com/yuto1201/Release-NotchCat/releases/latest/download/NotchCat-Windows-setup.exe)をダウンロードして実行します。管理者の権限はいりません。
2. 「Windows によって PC が保護されました」と出たら、「詳細情報」を押してから「実行」を選びます。まだコード署名をしていないために出る表示です。
3. NotchCat の設定の「エージェント」で、使っているツールをオンにします。

<details>
<summary>ツールをオンにすると変わるものと、ダウンロードしたファイルの確かめ方</summary>

<br>

ツールをオンにすると、そのツールのフックのファイルを日付つきで控えてから、NotchCat の項目を書き足します。オフにすると、書き足した分を取り除きます。

ファイルを確かめるときは、SHA-256 を [`SHA256SUMS.txt`](https://github.com/yuto1201/Release-NotchCat/releases/latest/download/SHA256SUMS.txt) の値と比べてください。

```sh
# Mac
shasum -a 256 NotchCat-macOS-universal.dmg
```

```powershell
# Windows
Get-FileHash .\NotchCat-Windows-setup.exe
```

</details>

## 対応しているツール

| ツール | Mac | Windows | 返答 |
|---|:---:|:---:|:---:|
| Claude Code | ✓ | ✓ | ✓ |
| Codex | ✓ | ✓ | ✓ |
| Grok Build（旧 Cursor） | ✓ | ✓ | – |
| Gemini（Antigravity） | ✓ | まだ | – |

4 つとも、NotchCat で様子が見えます。Grok Build と Gemini の許可は、それぞれの画面で答えます。

## プライバシー

アカウントはいりません。利用状況の送信もありません。セッションの内容は、お使いのパソコンの中だけで受け取り、メモリの上にだけ置きます。

通信するのは、新しい版があるかの確認、つないだツールの使用量の読み取り、その CLI の更新の 3 つです。どれも最初はオンで、設定でオフにできます。詳しくは[プライバシーポリシー](https://notchcat.yutodev.com/privacy/)をご覧ください。

## フィードバック

不具合や、ほしい機能は、[フィードバックのページ](https://notchcat.yutodev.com/feedback/)から送ってください。

## 元にしたアプリ

NotchCat は、Zubair Bin Shaukat さんの [Nook](https://github.com/zubairbinshaukat/nook) を元にしています。Nook は、Louis Raillé さんの [Coucou](https://github.com/Louis-CFM/coucou) から派生したアプリです。[Edurique さんの Windows 版](https://github.com/Edurique/coucou_edu_windows_implementation)も土台になっています。ありがとうございます。受け継いだコードは MIT ライセンスのままです。著作権の表示は、ほかに使っているものと合わせて [NOTICE](NOTICE) にあります。NotchCat は、これらの作者とは提携しておらず、承認も受けていません。

## ライセンス

個人でも仕事でも、無料で使えます。オープンソースではありません。このリポジトリに置いているのは配布用のファイルだけで、ソースコードは公開していません。詳しくは [LICENSE](LICENSE)（英語）をご覧ください。

<sub>Claude、Claude Code と Claude のロゴは Anthropic, PBC の、Codex と OpenAI のロゴは OpenAI の、Cursor とそのロゴは Anysphere, Inc. の、Grok、Grok Build と Grok のロゴは SpaceXSI の、Gemini、Antigravity と Antigravity のロゴは Google LLC の商標です。どのツールのセッションかを示すためだけに使っています。NotchCat は独立したアプリで、これらの会社とは提携しておらず、承認や後援も受けていません。</sub>
