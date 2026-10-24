---
layout: doc
title: まめーんBot
...
---
# まめーんBot
名前の通り[まめーん](/wiki/persons/mameeenn)によるBot。  
まともな機能がない。

## Mk3
**作成開始**: 2024/12/28  
**使用場所**:
- 緑鯖V3
- 緑鯖V4

現行のまめーんBot。  
もともとあっきーサーバーの管理を行っていたProBotと、あっきー自作のVertexがどちらも機能停止し、それを見かねたまめーんがそれらの機能をMk3へ統合した。  
本人曰く「Vertex(あっきー製)の意思を受け継ぐ、あっきーサーバーの管理・ユーティリティBOT」らしい。  

### コマンド
- /tellraw: MinecraftのtellrawコマンドをDiscordで疑似再現する。
- /tellrawimg: テキストを画像で出力する。色が適用されてより見やすく。
- /selectgame: 四則演算を駆使して数値を増やす広告みたいなやつ。
- /createakki: あっきーのアイコンを任意の絵文字で再現。
- /coin: このサーバーで用いられる通貨Mod「Lightman's Currency」の通貨の計算とフォーマット。
  - マイクラ内から使用可能。
- /calculate: 四則演算とかができる数式評価コマンド。
  - マイクラ内からでも使えるのでちょっとした計算に便利。
- /playing: Botが聞いてる曲の情報を表示する。
  - もちろんBotなので曲は聞かないのだが、まめーんが曲を設定するとそれを表示する。
- /userinfo: ユーザー情報を表示する。
  - あっきーVertexの`/userinfo`, `/avatar`に相当する。
  - Strike数、発言により蓄積されるスコア、[総モカペッチオ](https://youtu.be/OH09a4BiAHg)などを確認できる。
- /scoretop: 発言スコアのランクボードを表示する。
  - あっきーVertexの`/top`, ProBotの`/top`に該当する。
- /homepage: なぜかこのWikiをコマンドで閲覧できる。
  - このページは`/homepage page:/wiki/persons/mameeennBot`で見れる。
- /control: Bot管理者用の操作パネルを表示する。
  - つまり、まめーん以外使えない。

### ProBot/Vertexからの引き継ぎ
もともとProBotに搭載されていたスコア機能。  
いつの間にかあれが有料機能となり、対応を迫られたあっきーサーバーは、スコア機能を自作することで解決した。  
それがあっきーVertexに搭載されたのだが、[8月のサーバートラブル](/wiki/accident/2026/aug_server)の修正などで、Vertexの実行環境が消滅。  
別にJava製なので立て直しも可能なのだが、その後も一騒動あってVertexを稼働させるやる気が完全に消滅。  
そしてとうとう、その管理はもともとコミュニティBotだったまめーんMk3が請け負うことに。
もともとProBotとあっきーVertexによって管理されていたこのサーバーは、いつの間にかこのBotだけで管理されるようになってきている。

### その他
- Raspberry Piを入手したことにより、このBotは2026年8月よりほぼ常時稼働し続けている。
- 7月鯖/9月鯖での活動に役立つコマンドがいくつかあった。(いまは削除済み)

:::details 過去の遺産: MK2
## Mk2
**作成開始**: 2023/08/02  
**使用場所**:
- 緑鯖V1
- 緑鯖V2
- 緑鯖V3
  
Mk1は別のサーバーで使われていたためなし。  
このバージョンが一番長く使われた。  

### コマンド
☆付き: Mk3に受け継がれた。
- /abbb: 「あばばばばば...」を特定の条件に沿ってランダムに生成する
- /afdsgfdskhfbkds: テスト用コマンドらしい。
- /basesixtyfour: テキストとBase64の変換。
- /createakki: 任意の文字であっきーのアイコンを表現する。☆
- /embedcreate: 極めて使いづらいUIで埋め込みを作れる。
- /enemy: 任意の文字列を敵としてそれっぽいHPで召喚する。
- /game: 入力した文字列によって出力が変わる。
- /ggrbk: [https://ggrbk.github.io](https://ggrbk.github.io)☆
- /mameeenn: 謎言語Mameeenn語を実行する。
- /minesweeper: トリッキーな操作でマインスイーパーをプレイする。
- /mix: 2つの文字列を混ぜ合わせる。
- /moonchat: ローマ字で打たれたチャットを日本語に変換するLunachatのようなもの。
- /nickname: botの名前を変更する。
- /pico: はーすむ案。`あいうえお→ぁぃぅぇぉ`のように文字を小さくする。
- /server: APIを用いてMinecraftサーバーの状態を確認する。
- /tellraw: MinecraftのtellrawコマンドをDiscordで疑似再現する。☆
- /testcommand: テスト用コマンドらしい。
- /tofile: 入力したテキストをファイルにして返す。
- /totuzenshi: 突　然　の　死
- /zxcvbn: パスワード強度判定システム[zxcvbn](https://github.com/dropbox/zxcvbn)をDiscord上で実行する。
  
### 追加機能
Minecraftのチャット連携を行うBotを利用し、Minecraftのチャット上からコマンドを実行することが可能。  
ただし本来コマンド実行時に要求されるInteractionインスタンスを偽装しているため、互換性が低い。

:::