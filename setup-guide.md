# ◆KAWARIMI セットアップ手順ガイド◆

あなた（ひろみつ）がやること と Claude Code に任せること の整理。

---

## ◆あなたが先にやること（ターミナルで手動）◆

### 1. tweakcc を初回インストール・初期化

どのフォルダでもOK（ホームディレクトリ推奨）：

```bash
cd ~
npx tweakcc
```

初回は対話UIが起動する。何も変更せず `q` で抜けてOK。
これで `~/.tweakcc/` ディレクトリが作成される。

### 2. 設定ファイルの配置場所を確認

```bash
ls ~/.tweakcc/
```

`config.json` があることを確認。なければ空の `{}` で作成：

```bash
echo '{}' > ~/.tweakcc/config.json
```

### 3. CLAUDE.md を作業ディレクトリに配置

添付の `CLAUDE.md` を任意のプロジェクトフォルダに置く：

```bash
# 例：ホームディレクトリ直下に置く場合
cp CLAUDE.md ~/CLAUDE.md

# 例：専用フォルダを作る場合
mkdir -p ~/kawarimi-setup
cp CLAUDE.md ~/kawarimi-setup/CLAUDE.md
```

---

## ◆Claude Code に任せる部分◆

### 4. Claude Code を起動してCLAUDE.mdを読ませる

```bash
cd ~/kawarimi-setup   # CLAUDE.md があるフォルダに移動
claude                 # Claude Code を起動
```

Claude Code が起動したら：

```
このCLAUDE.mdに従って、tweakccのKAWARIMIセットアップを実行して
```

と指示する。Claude Code が以下を自動でやってくれる：
- `~/.tweakcc/config.json` の書き込み
- `npx tweakcc --apply` の実行
- 動作確認

### 5. テーマ切り替え（Claude Code内で手動）

セットアップ完了後、Claude Code 内で：

```
/theme
```

と入力して `NeoCyberSaitama` を選択。

---

## ◆フォルダ構成まとめ◆

```
~/ （ホームディレクトリ）
├── .tweakcc/
│   ├── config.json          ← tweakcc設定（Claude Codeが書き込む）
│   └── system-prompts/      ← システムプロンプト（後で追加可能）
├── .claude/
│   └── settings.json        ← Claude Code標準設定（今回は触らない）
└── kawarimi-setup/          ← 作業フォルダ（任意）
    └── CLAUDE.md            ← Claude Codeへの指示書
```

---

## ◆トラブルシューティング◆

### バナーが変わらない場合
```bash
npx tweakcc --apply    # 再適用
claude                 # 再起動
```

### テーマが一覧に出ない場合
```bash
npx tweakcc            # UI起動
# → Themes → 手動でNeoCyberSaitamaを作成 → Apply
```

### Claude Code更新後にカスタマイズが消えた場合
```bash
npx tweakcc --apply    # 設定はconfig.jsonに残っているので再適用するだけ
```

### 全部元に戻したい場合
```bash
npx tweakcc --restore
```

---

## ◆後からシステムプロンプト（AIの口調）も追加する場合◆

前回作成したニンジャ口調のペルソナを入れたい場合は、
`~/.tweakcc/system-prompts/` 内のメインプロンプトを編集する。

```bash
npx tweakcc
# → System Prompts を選択
# → メインプロンプトのmdファイルが開く
# → ペルソナ設定を末尾に追記
# → Apply
```

これは見た目の設定とは別なので、まず見た目を完成させてから
追加で対応するのがおすすめ。

◆以上◆
