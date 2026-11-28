# MAGI for Antigravity

Antigravity（App 2.0 / IDE / CLI）向けの MAGI ネイティブプラグインです。

## インストール（推奨：シンボリックリンク）

```bash
mkdir -p "$HOME/.gemini/config/plugins"
ln -s /path/to/MAGI/antigravity "$HOME/.gemini/config/plugins/magi"
```

## 使い方

- チャットで「**MAGIで練って**」「**MAGIで審議して**」と依頼する
- 混成モード（MELCHIOR席を外部モデル Codex に任せる）を使う場合は「**混成で MAGI**」「**Real MELCHIOR で**」と明示する
- **VibesDeGoGo! for Antigravity**（`vibesdegogo-agy`）と併用すると、Step 0 の要件審議および Step 7 の主観的成果物レビューゲートで軽量議として連携します

## アンインストール

```bash
rm "$HOME/.gemini/config/plugins/magi"
```
