# skill-human-readable-writing

人間が少ない負担で理解できる日本語の文章を書くための、AI エージェント向けのスキルです。Claude Code などの、Agent Skills(`SKILL.md`)に対応したエージェントで使えます。

AI エージェントを使った開発では、AI 同士が情報を伝えるための文書(設計書、作業プラン、調査結果など)が増えていきます。こうした文書は情報が圧縮されていて、人間には読みにくいことがあります。このスキルは、元の文書をそのまま残したうえで、人間が読むための版を必要なときに作れるようにします。人間向けの説明を新しく書くときにも使えます。

## インストール

[skills CLI](https://github.com/vercel-labs/skills) を使う場合は、次のコマンドを実行します。

```sh
npx skills add yfujita/skill-human-readable-writing
```

手動で入れる場合は、`skills/human-readable-writing/` ディレクトリを、使っているエージェントのスキル用ディレクトリにコピーします。Claude Code の場合は、プロジェクトごとに使うなら `.claude/skills/`、すべてのプロジェクトで使うなら `~/.claude/skills/` に置きます。

## 使い方

人間向けの文章を明示的に求めたときに使われます。

```text
この設計書を人間が読みやすい文章にして。
この作業プランの人間向けの版を作って。
キャッシュの無効化の仕組みを分かりやすく説明して。
```

Claude Code では、スラッシュコマンドとして呼び出すこともできます。

```text
/human-readable-writing docs/design/api/spec.md
```

AI による処理を主な目的とした文書や、厳密な出力形式が指定された文書を書くときには、指示がない限り使われないように、利用条件を限定しています。

## 出力

短い文章はチャットに出力します。長い文書を書き直した場合や、保存を求めた場合は、ファイルに保存します。保存先は、ユーザーの指定、プロジェクトのルール(`CLAUDE.md`・`AGENTS.md` など)での指定、既定の `human-readable/{元文書の相対パス}` の順に優先します。保存したファイルの冒頭には、変換元のパス・版・作成日を記載します。

`human-readable/` の内容は元の文書から作った派生物です。正式な文書と混同しないよう、`.gitignore` に追加しておくことを推奨します。

```gitignore
human-readable/
```

## 内容

- `skills/human-readable-writing/SKILL.md`: 文章の書き方のルール(文の書き方、文体と構成、既存文書を書き直すときの制約、正確さを保つための指示、出力先、作業手順)
- `skills/human-readable-writing/examples.md`: 書き換えの例

## ライセンス

[MIT](LICENSE)
