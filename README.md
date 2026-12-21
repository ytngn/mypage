# ytngn — Portfolio

<img src="img/portfolio.png" alt="トップページのスクリーンショット">

永野裕翔（Yuto Nagano）のポートフォリオサイト。
フレームワークやテンプレートを使わず、HTML と CSS だけで一から制作した。

**公開URL：** https://ytngn.github.io/mypage/

## ページ構成

1ページで全体をまとめたトップページ。

| セクション | 内容 |
|---|---|
| Vision / Purpose | 目指す未来と、そのために取り組むこと |
| About | 所属・専攻・研究室 |
| Research | 研究テーマとキーワード |
| Skills | 使用できる言語・ツール |
| Works | 制作物（動画付きのカード） |
| Contact | メール・GitHub |

## 使用技術

- HTML
- CSS
- GitHub Pages（公開）

## 工夫したところ

- **アイコンに合わせたデザイン**
  天使の彫像のアイコンに合わせ、クリーム・えんじ・グレーの配色とセリフ体のフォントを選んだ。色とフォントは CSS 変数（`:root`）にまとめ、1か所で変更できるようにしている。
- **スマホ対応**
  Works のカードは CSS Grid の `repeat(auto-fit, minmax())` で、画面幅に応じて列の数が自動で変わる。ヘッダーはメディアクエリで、スマホでは縦並びに切り替えている。
- **意味に合わせたタグ選び**
  プロフィールや連絡先は `<dl>`、作品は `<article>` のように、見た目ではなく内容の意味で HTML のタグを選んだ。
- **再利用できる CSS**
  横並びのリスト（`.inline-list`）やタグ（`.tags`）を class としてまとめ、ナビ・Skills・Works で使い回している。

## ファイル構成

```
mypage/
├── index.html    # トップページ
├── style.css     # スタイル
├── img/          # アイコン・画像
└── video/        # 作品の動画
```

## ローカルで見る方法

リポジトリをクローンして `index.html` をブラウザで開くと表示できる。
VS Code の拡張機能「Live Server」を使うと、保存するたびに自動で更新される。

## 今後の予定

- About・Works の詳細ページの追加
- JavaScript を用いた動きの追加

## 開発環境

- エディタ：Visual Studio Code
- OS：Windows 11
