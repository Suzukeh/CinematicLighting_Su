# シネマティックライティング_Su

YouTube でよく見る「シネマティック」な色と光を、AviUtl2 のフィルタ効果 1 つにまとめました。

<img src="https://raw.githubusercontent.com/Suzukeh/CinematicLighting_Su/refs/heads/main/docs/before-after.png" width="720" alt="適用前と適用後">

> 作例はシェーダーの実出力です（合成した検証用画像に既定値を適用）。

## AI利用について

スクリプトの一部はAIによって作成されています。問題や改善については私の責任感に従い誠実な対応をするつもりですが、私の能力を超えて対応不能なケースが生じうることをご理解ください。

## 特長

- **ティール&オレンジ** — 暗部を青緑、明部をオレンジへ。明るさは変えずに色味だけ寄せます
- **フィルミック** — ハイライトを滑らかに転がすトーンカーブ。白飛びしにくくなります
- **ブルーム / ハレーション** — 明るい所のにじみと、フィルムの赤い滲み
- **光芒** — 光源から放射状に伸びる光の筋（既定はオフ）
- **ビネット・色収差・フィルムグレイン** — レンズとフィルムの質感
- **レターボックス** — 上下の黒帯（シネスコ 2.39 など）
- **軽い** — フル解像度の処理は最後の合成 1 回だけ。1920x1080 で 0.34ms

## 動作環境

- AviUtl2 2.1.x（Windows 10 / 11 64bit）
- 追加のランタイムや外部ツールは不要

## インストール

1. [Releases](https://github.com/Suzukeh/CinematicLighting_Su/releases) から
   `CinematicLighting_Su-v1.0.0.zip` をダウンロードします。
2. zip の中の `Script/シネマティックライティング_Su.anm2` を、
   AviUtl2 の `data/Script/` 以下（例: `data/Script/Suzuke/`）に置きます。
3. AviUtl2 を起動し、フィルタ効果の「色調整」から
   `シネマティックライティング_Su` を追加します。

詳しくは [インストール](https://github.com/Suzukeh/CinematicLighting_Su/blob/main/docs/install.md)。

## 使い方

動画や画像のオブジェクトに、フィルタ効果として追加するだけです。
既定値のままで「やや強めの映画風」になります。

シーン全体に掛けたいときは、レイヤーに**フィルタオブジェクト**として置いてください。
この場合、ビネットと黒帯は画面全体が基準になります。

効き具合は **ティール&オレンジ** と **ブルーム** で調整するのが早道です。

パラメータの一覧と意味は [使い方](https://github.com/Suzukeh/CinematicLighting_Su/blob/main/docs/usage.md)。

## ドキュメント

- [インストール](https://github.com/Suzukeh/CinematicLighting_Su/blob/main/docs/install.md)
- [使い方・パラメータ](https://github.com/Suzukeh/CinematicLighting_Su/blob/main/docs/usage.md)
- [しくみと制限](https://github.com/Suzukeh/CinematicLighting_Su/blob/main/docs/notes.md)

## ライセンス

MIT License（[LICENSE](https://github.com/Suzukeh/CinematicLighting_Su/blob/main/LICENSE)）
