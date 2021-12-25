# Introduction

実際のアプリは
https://clock-in-app-98e85.web.app/
で確認できます。

※ 
自由に使っていただいて全然OKですが、自己責任でお願いします。
データのマイグレーションとかも現状やっていないので、入力したデータ表示されなくなる恐れがあります。
入力したデータと表示される勤務時間の計算が合わないなどもあるかもなので、自己責任でお願いします。

## このアプリを作った動機

1. 勤務表や社内で利用しているアプリなどで別に作業時間を計算するのが面倒だったから
2. Knowledge の記事執筆時に具体的な事例やサンプルソースとして利用できるから
3. 思いついた実装を実際に試せる環境が欲しかったから

## アプリについて

画面とその機能について簡単にまとめました。

- Top 画面

LP的な画面なので、申し訳程度にPRの文章を付けてます。
本当はイラストとかつけていい感じにしたいのですが、外注すると金がかかるのでやってません。

<img width="365" alt="スクリーンショット 2021-12-25 16 50 31" src="https://user-images.githubusercontent.com/48591598/147380692-217bdf6f-d784-4532-981b-baad207617a8.png">

- サインイン/サインアップ

ログインとユーザー登録画面です。
gith○bを参考に作成しています。
idとpasswordでログインするのは古い感じがするので、googleとかtwitterとかgithubのアカウントからもログインできるようにするつもりです。

<img width="369" alt="スクリーンショット 2021-12-25 16 51 00" src="https://user-images.githubusercontent.com/48591598/147380695-22a70c4b-d4b5-45e0-9c61-7eb32c6c9ebe.png">

<img width="371" alt="スクリーンショット 2021-12-25 17 40 21" src="https://user-images.githubusercontent.com/48591598/147381130-0f078768-28ff-4fd6-b59f-ae712a34b861.png">

- （ユーザー）ホーム画面

現在はコンテンツがなく寂しいですが、一応ログイン後に表示されるユーザーのhome画面です。

<img width="366" alt="スクリーンショット 2021-12-25 16 51 33" src="https://user-images.githubusercontent.com/48591598/147380697-9c54040e-b0e5-4d1d-8531-fb0aee2e2ae6.png">

- 勤怠詳細画面

勤怠の入力/確認を行う画面です。
Teams○litsに勤怠表のデザインをよせてますが、これが失敗だった気がするので、早めに変更したいです。
あと、PCは情報量もっと表示しても良さそうなので、PCとスマホでデザインを分ける予定です。

<img width="369" alt="スクリーンショット 2021-12-25 16 51 53" src="https://user-images.githubusercontent.com/48591598/147380698-52dd8c92-286b-4749-896c-6eaaa71a6b5d.png">


鉛筆のアイコンを押すことで、入力画面が表示されます。
スマホの場合、ダイアログに収まりきらないので、別画面に分けようかなと思ってます。

<img width="366" alt="スクリーンショット 2021-12-25 17 35 58" src="https://user-images.githubusercontent.com/48591598/147381056-3a9906f0-2303-417c-aa1d-ebce853de43f.png">

右下のfloatingボタンを押すことで週報用のテキストが表示されます。
これは別画面でできるようにしようかなと思ってます。

<img width="365" alt="スクリーンショット 2021-12-25 17 36 11" src="https://user-images.githubusercontent.com/48591598/147381058-de3fd688-b9f4-43c2-b6a2-bfab1e821c16.png">

- 設定画面

設定画面です。
現在は勤怠についての設定しかできませんが、ダークモードの設定とかそのうち増やそうかと思います。

<img width="370" alt="スクリーンショット 2021-12-25 16 52 10" src="https://user-images.githubusercontent.com/48591598/147380700-2b2acfda-54c2-43f8-b36e-d0230682037b.png">

## 利用した技術など

今回は早く開発することとタダで作ることを目指したので、特に目新しい技術は使っておらず、なるべく利用経験があるものを主に採用しています。

- 言語

  - TypeScript
    - https://www.typescriptlang.org/
    - わざわざ JavaScript で書くつもりもなかったので、Web アプリケーションを作る上で他に選択肢がなかったから。

- フレームワーク

  - React.js（create-react-app）
    - https://ja.reactjs.org/
    - こちらは Vue.js を使ってみたいということもあり悩んだが、今回は早く開発して利用したかったので、React.js を利用した。

- スタイリング

  - styled-components
    - https://styled-components.com/
    - こちらは業務で使い慣れており、特に困ったことがない。というより結構気に入っているから。
    - CSSModules や SCSS（BEM）を使うという選択肢よりは別ファイルを増やさなくて良いし、個人的にこれが楽かなと思ってます。

- テスティング

  - Jest
    - https://jestjs.io/ja/
    - create-react-app でプロジェクトを作ると最初から入っているため。
    - 多くのプロジェクトがそうだと思いますが、テストコード書くのを後回しにしているので、現状余り活用されていないのが、残念です。
    - hooks については記事用に@testing-library を利用したテストについてを別記事で書く予定です。

- コードフォーマッター

  - ESLint
  - Prettier
    - https://eslint.org/
    - https://prettier.io/
    - フォーマットとかはツールに任せて、コードを書きたいので導入しています。
    - ルールは他のプロジェクトから引っ張ってきたものなので、見直そうと思ってます。

- サーバーサイド

  - Firebase

    - https://firebase.google.com/?hl=ja
    - 最大の理由がタダで使えるNode 用の Web サーバーを選定するのが面倒だったので。
    - とりあえずサーバーサイドはお試しでということもあり、サーバーサイド周りは以前個人で利用したことがある Firebase を利用しました。
    - Firestore ではいろいろ結構悩んで余計に時間を食った気がするが、Express.js とか使って一から開発するよりは工数がかかっていないと信じたい。
    - 本当は Cloud Functions を利用したかったのだが、有料プランでしか利用できなくて残念だった。
    - 認証認可周りは 1 から実装することなく、Authentication を使うことでかなり時間を節約できた。

  - Firestore
    - https://firebase.google.com/docs/firestore
    - 前述の通り、Web サーバーを立てるのが面倒だったが、DB は利用したかったため。
    - 多分アプリの機能的には RDB とかの方が良さそうだったが、早く開発するという面では時間を節約できたと思ってます。
    - データ構造の設計とか、セキュリティルールについては別途記事化する予定です。

  - Firebase Hosting
    - https://firebase.google.com/docs/hosting?hl=ja
    - こちらも利用経験があるので、Firebase を利用しました。
    - 以前利用していた時と異なり、Github Actions の CD の設定の自動コマンドとかが追加されていたので、開発時間を節約できました。

  - github pages
    - https://docs.github.com/ja/pages/getting-started-with-github-pages/about-github-pages
    - 無料で使えるので、利用しています。
    - Web アプリのホスティングとは別に、storybook や typedoc などの開発ドキュメントをこちらに公開しています。

- その他

  - github actions
    - https://github.co.jp/features/actions
    - CI/CD で利用しています。
    - 無料でほぼ利用制限がないので。

  - storybook
    - https://storybook.js.org/
    - 最初はコンポーネントから開発したので、storybook を利用して作成しました。
    - @storybook/addon-storyshots と組み合わせることで、snapshot テストも自動でやっています。
    - このプロジェクトのコンポーネントは下記で確認できます。
    - https://50ra4.github.io/clock-in-app/storybook/

  - typedoc
    - https://typedoc.org/
    - 一部のソースコードのドキュメントを作成する目的で導入しました。
    - 導入したが、全く使ってないので、knowledge 記事向けに使おうかなと思っています。気が向いたら記事を書きます。
    - このプロジェクトのtypedocは下記で確認できます。
    - https://50ra4.github.io/clock-in-app/typedoc/

  - @reduxjs/toolkit（+redux-thunk）
    - https://redux-toolkit.js.org/
    - https://github.com/reduxjs/redux-thunk
    - redux を使いたかったので、導入しました。
    - redux-thunk が最も使われているかなということでそれ以上の理由もなく採用しました。

  - date-fns
    - https://date-fns.org/
    - 機能的に Date をよく扱うので追加しました。
    - 候補は day.js か date-fns の 2 択ぐらいしかない気がしますが、個人的に date-fns が使いやすいので、こっちを採用しました。

  - fp-ts
    - https://github.com/gcanti/fp-ts
    - バリデーションで利用しています。
    - 正直、Either 型の型定義以外いらないので、バリデーション機能の修正をしたらuninstallしようと思ってます。

## 実際の開発について

<!-- 設計と乖離があった点、苦労した点などを記載する -->

## 課題
ここに挙げたもの以外にも多くありますが、例としては

- パスワードをリセットする画面がない
- 設定画面でユーザが設定した分の単位で指定できるが、現状丸められていない
- 一度にデータを取得する回数が多すぎる
- firestoreのセキュリティルールが設定されていない
- 複合項目でのバリデーションがなされていない
    - クライアントでも単項目のバリデーションを行っているが、出勤〜退勤時間外に社内作業時間を追加できてしまうなど。
    - 時間かけて実装した割に使えない機能になってしまった...
- 社内作業を除いた稼働時間を算出できていない
    - 例えば、作業時間が18:30までだったとして、18:30-19:00を週報記入を社内作業に追加した場合、作業工数として19:00までが出力されてしまう。
    - 別画面に切り出して、ユーザー側で出力情報を設定できるようにする予定。

## 未実装機能

- 組織で運用できる機能
  - 組織内に勤怠の担当者アカウントの作成や、グループの作成やグループの承認者を設定、承認処理などを行える機能を追加して、最終的には現状の社内のフローで利用できる程度まで開発しようかなと考えています。

- 社内ツールへの自動入力機能
  - 「TSに定時を自動で入力しよう」という記事が既にあって、この記事を流用して自動で入力できるようにしようと思ってます。

## 今後やりたいことの予定

- Next.js の導入
- ダークモード対応
  - styled-component の ThemeProvider を利用して、ダークモードを実装したい。
  - 現状だと型に難があってうまくできていない。

- 各種パッケージのアップデート
  - firebase
    - バージョン 9 だと tree shaking が使えるらしいので、早めにバージョンアップしたい。
      - https://firebase.google.com/docs/web/modular-upgrade?hl=ja
    - なお v9 について調べていたところ、より軽量の lite があるので、機能的に十分そうなのでこっちに置き換えた方が良さそう。
      - https://firebase.google.com/docs/firestore/solutions/firestore-lite?hl=ja

  - react-router
    - バージョン 6 だとそれ以前のバージョンとはパスの指定などが異なり、より直感的に Route を設定できるため。
    - いずれ現場とかでも移行が発生すると思うので、先取りしてやれたらいいなと思ってます。
      - https://coders-shelf.com/react-router-v6-intro/

