# Asset Up

![Asset Up](../assets/banner.png)

[English](../README.md) · [한국어](README.ko.md) · **日本語** · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md)

Asset Up は、ゲーム開発用のコーディングエージェントで使える Markdown 形式のスキルです。「森が平面的」「攻撃が当たった感触が弱い」など、気になる点を普段の言葉で伝えてください。エージェントがシーンで使われているアセットを特定し、改善の計画を立てて結果を検証します。

[23 種類の制作工程](../skills/asset-up/references/pipelines.md) · [用語集 470 項目](../skills/asset-up/references/terms.md) · [症状から探す](../skills/asset-up/references/symptoms.md) · [実行手順](../skills/asset-up/references/run.md)

## 依頼の例

> asset-up を使って、2D アクションゲームの森に奥行きを出して。衝突判定とドット絵のパレットは維持して、編集前に絵作りの方向性を選ばせてほしい。

[2D 背景の工程](../skills/asset-up/references/pipelines/tile.md)には、明暗と奥行き（`tile-4`）、視差スクロール（`tile-5`）、前景による遮蔽（`tile-6`）があります。方向性を選んだ後は、カメラが動いても敵や着地地点が見えるか確認できます。

## プロジェクトへの導入

[`skills/asset-up/`](../skills/asset-up/) フォルダーを丸ごとエージェントのスキル用ディレクトリにコピーします。下表の配置先の直下に `SKILL.md` と `references/` があることを確認してください。スキルの読み込みにスクリプトの実行やパッケージの導入は不要です。

| エージェント | プロジェクト内の配置先 | 呼び出し方 |
|---|---|---|
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/asset-up/` | `$asset-up` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/asset-up/` | `/asset-up` |
| [Cursor](https://cursor.com/docs/context/skills) | `.agents/skills/asset-up/` | `/` を入力して `asset-up` を選択 |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.agents/skills/asset-up/` | `asset-up` を使うように依頼 |
| [Antigravity](https://antigravity.google/docs/skills/) | `.agents/skills/asset-up/` | `/asset-up` |

Codex、Cursor のエージェントウィンドウ、Gemini CLI、Antigravity では同じコピーを共有できます。Claude Code は別のパスを使います。ファイルを読める他のエージェントには [SKILL.md](../skills/asset-up/SKILL.md) のパスと依頼内容を伝えます。

### インストールの確認

> asset-up で `prop-4` を調べ、使用する手法と合格基準を教えて。ファイルは変更しないで。

**Bevel** と **Weighted Normals**、回転時にハイライトが安定するという基準が表示されれば成功です。[この工程](../skills/asset-up/references/pipelines/prop.md)が見つからない場合は、フォルダーが `asset-up/asset-up/` と重複していないか確認してください。

## 進め方を選ぶ

- **一通り改善** — 「asset-up で剣を改善して。手に持った状態で輪郭、面取り、材質を確認してほしい」
- **計画のみ** — 「夜の市場の照明を改善する計画を立てて。ファイルは編集せず、変更点と確認方法を挙げて」
- **先に選択** — 「魔法のエフェクトを 2 案出して、見た目と処理負荷の違いを説明して。選ぶまで待ってほしい」

## 作業結果の確認

エージェントは関連するページだけを参照し、工程 ID を記録して必要に応じて手順を追加します。報告では、変更して検証した箇所、維持または除外した項目、未確認の項目を区別します。シーンの実行やフレーム時間の測定には開発ツールへのアクセスが必要です。
