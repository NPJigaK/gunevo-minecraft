『GUNDAM EVOLUTION』の非公式ファンMODです。

## 対応環境

| Minecraft | ローダー | Java | リリース日 | JAR |
| --- | --- | --- | --- | --- |
| 1.21.1 | NeoForge 21.1.265 | 21 | 2026-12-04 | [0.12.0-alpha.10](https://github.com/NPJigaK/gunevo-minecraft/releases/download/v0.12.0-alpha.10/gunevo-neoforge-mc1.21.1-0.12.0-alpha.10.jar) |
| 1.20.1 | Forge 47.2.18 | 17 | 2023-12-24 | [0.0.1-alpha.1](https://github.com/NPJigaK/gunevo-minecraft/raw/a14b5e23dbc818517d45a184e77d7aead623245a/gunevo-forge-mc1.20.1-0.0.1-alpha.1.jar) |

> [!NOTE]
> Minecraft 1.20.1（Forge）版の開発は停止しています。現在の開発対象は Minecraft 1.21.1（NeoForge）版です。

ダウンロードしたJARを、対応するMinecraftプロファイルの `mods` フォルダに入れてください。

NeoForge版では、案山子に使う **MmmMmmMmmMmm** と **Moonlight Lib** も必要です。マルチプレイではクライアントとサーバーの両方に入れてください。 [MmmMmmMmmMmm 1.21-2.1.2（NeoForge）](https://modrinth.com/mod/mmmmmmmmmmmm/version/DldwQTMc) · [Moonlight Lib 1.21.1-3.8.5（NeoForge）](https://modrinth.com/mod/moonlight/version/FhoIf5nd)

## 試遊ディメンション

1. オーバーワールドで、コマンド権限のある人が `/give @s gunevo:gundarium_alloy_block 14` でガンダリウム合金ブロックを取り出します。
2. 外寸が横4×高さ5、内側の開口部が横2×高さ3のゲート枠を組みます。両手を空にして、しゃがみながら枠を右クリックすると開通します。
3. 開いたゲートの内側を右クリックして入場し、「RX-78-2装備貸出」「サザビー装備貸出」「アッシマー装備貸出」のいずれかのボタンで装備を借りられます。東に固定標的とダメージ測定用の案山子、西に反撃するゾンビとスケルトンの区画があります。敵対Mobを出すには難易度をイージー以上にしてください。

入口そばの帰還ゲートを使うと、入場前の持ち物・体力・ゲームモードが戻ります。

## NeoForge版の実装状況

### ガンダム（RX-78-2）

- [x] ビーム・ライフル
- [x] ガンダム・シールド
- [x] ハイパー・ハンマー
- [x] スーパー・ナパーム（Gマニューバ）

### サザビー（MSN-04）

- [x] ビーム・ショット・ライフル
- [x] シールド（武器アクション）
- [x] ホーミングブースト
- [x] ビーム・トマホーク
- [x] 索敵
- [x] ファンネル（Gマニューバ）

### アッシマー（NRX-044）

- [x] 大型ビーム・ライフル
- [x] 変形
- [x] ナパーム弾
- [x] チャージショット（脚装甲と大型ビーム・ライフルを装備して右クリック）
- [x] パンチ（Gマニューバ）

### 共通アクション

- [x] ブーストステップ
- [x] 半ステップ
- [x] ブーストダッシュ
- [x] Gダッシュ（G-Dash）
- [x] ホバリング
- [x] 敵や地点へのピン・味方のピンへの返答
- [x] 中破時の救助要請・味方のリペア

原作および同梱する原作素材に関する一切の権利は、『GUNDAM EVOLUTION』の各権利者に帰属します。
