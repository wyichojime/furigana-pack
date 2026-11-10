# furigana-pack での作業ルール

日本語の文章に振り仮名を付けるライブラリ（JavaScript・C#・Python）。使い方と仕組みは `README.md`。
**公開リポジトリ**なので、このファイル・コード・コミットメッセージに、秘密の値・個人の情報・公開前の予定を書かない。

## 確認コマンド（直したら通す。CI `.github/workflows/ci.yml` と同じ）

```bash
npm test                # ビルドしてから JavaScript のテスト（1分ほど）
npm run typecheck
npm run compile:check   # data/ のコンパイル済みデータが元と合っているか
dotnet test csharp/FuriganaPack.Tests/FuriganaPack.Tests.csproj
npm run test:python
npm run security        # 脆弱性と秘密の値の点検
```

JavaScript だけを直したときは上の3つ、C#・Python や `data/` に関わるときは全部を通す。

## 決まり

- JavaScript・C#・Python は同じ入力に同じ結果を返す。1つの版の振る舞いを変えたら、3つとも直してそれぞれのテストを通す
- 外部への通信をしない。実行時の依存パッケージを足さない（`README.md` に書いてある約束）
- `dist/` `dist-demo/` は作られるもので、git に入れない。`/tegaki/` は公開しない（`.gitignore`）
- `npm run demo:deploy:staging` `npm run demo:deploy:production` は公開の命令。頼まれたときだけ実行し、本番は実行の前に確かめる
- push すると誰でも見られる。push は頼まれたときだけ
