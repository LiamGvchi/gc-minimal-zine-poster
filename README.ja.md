# GC Minimal Zine Poster

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語**

テーマ、文章、物、ムード、記事のアイデア、写真、コンテンツ概要を、静かでミニマルな ZINE 風エディトリアルポスターのプロンプトと生成済みラスター画像へ変換する Codex スキルです。

呼び出し可能なスキル名は `gc-minimal-zine-poster-v0-1` です。

## ビジュアル方針

このスキルは各リクエストを、余白の多い縦長の紙ポスターへ構成します：

- 3:5 比率の古紙キャンバス
- 70%～90% のネガティブスペース
- 画像化できる小さな主題、または視覚的なまとまりを 1 つ
- セリフ、タイプライター、または等幅書体
- はっきり見える高彩度のカラーアンカーを 1 つ
- ゼロックス、リソグラフ、ハーフトーン、活版印刷、またはスキャン紙の欠陥
- 静かな日本／韓国のインディー ZINE、またはミニマルなエディトリアルのムード

商業広告のレイアウト、光沢のあるモックアップ、映画的な照明、3D レンダリング、ネオン、密集したスクラップブック、長く整然としたテキストブロックは避けます。

## 例

| Night Door | Yellow Step |
| --- | --- |
| ![Night Door](examples/night-door.jpeg) | ![Yellow Step](examples/yellow-step.jpeg) |

| Shore Pause | Pause Map |
| --- | --- |
| ![Shore Pause](examples/shore-pause.jpeg) | ![Pause Map](examples/pause-map.jpeg) |

| Typhoon Memory | Moon Tide |
| --- | --- |
| ![Typhoon Memory](examples/typhoon-memory.jpeg) | ![Moon Tide](examples/moon-tide.jpeg) |

## インストール

公開リポジトリを Codex のスキルディレクトリへ直接クローンします：

```bash
git clone https://github.com/LiamGvchi/gc-minimal-zine-poster.git \
  ~/.codex/skills/gc-minimal-zine-poster-v0-1
```

スキルがすぐに表示されない場合は Codex を再起動してください。

## 使い方

スキル名を指定し、テーマまたは概要を渡します：

```text
用 $gc-minimal-zine-poster-v0-1 做一张关于雨天旧书店的海报
```

文章、記事のアイデア、物、ムード、参照画像を渡すこともできます。

## 出力

各生成リクエストに対して、このスキルは次の内容を返します：

1. 生成されたラスター形式のポスター画像
2. 最終的な画像生成プロンプト
3. 選択したバリエーションレシピと短い解釈メモ

ワークフローは Standard Mode を使い、デフォルトで画像を生成します。ユーザーがプロンプトのみの出力を明示的に求めた場合に限り、プロンプトの出力だけで終了します。

## リポジトリ構成

- `SKILL.md`：Codex スキルの完全な手順
- `README.md`：公開概要とインストール手順
- `LICENSE`：MIT ライセンス
- `examples/`：選定された生成済みポスター

このリポジトリでは、単独のスキルを 1 つ公開しています。別の非公開保管庫で複数のローカルスキルのバックアップをまとめる場合がありますが、非公開のバックアップ自動化と無関係なスキルは意図的にここから除外しています。

## ライセンス

MIT。`LICENSE` を参照してください。
