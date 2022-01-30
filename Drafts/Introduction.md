# Introduction

実際のアプリは
https://clock-in-app-98e85.web.app/
で確認できます。

※ 自由に使って問題ないですが、ベータ版かつ開発中なので特定のケースで時間の計算が合わない不具合があります。

## このアプリを作った動機

列挙すると下記の4つからです。

1. 勤務表とTeamSplitsなどで別に作業時間を手計算するのが、面倒だった
2. 勤怠表やTeamSplitsの入力が合致しないと部長やサポート課の方々に迷惑がかかる
3. Knowledge の記事執筆時に具体的な事例やサンプルソースとして利用できる
4. 思いついた実装を実際に試せる環境が欲しい

1.に2.について、共感できない人の方が多いと思うので、経緯を記載します。
自分でExcelの勤怠表を編集できなかったので、このアプリを作る前は以下のようなフローで週報と月末勤務表を報告していました。

1. （毎日〜毎週）TeamSplitsに勤怠を入力する
2. （週末）TeamSplitsの入力を元に週報用の社内作業や休憩時間を除いた作業時間を手で計算する
3. （月末）TeamSplitsと週報を元に月の勤務表をテキストで作成する
4. （月末）勤務情報をサポート課の人に連絡して、Excelの勤務表に入力してもらう（代わりにExcelに入力して貰ってます）
5. 部長チェックでTeamSplitsと勤怠表が一致しない場合、勤務表の修正をサポート課の人にお願いする（or 自分でTeamSplitsの入力修正する）

多くの人は勤務表を先に入力し、月末にTeamSplitsに転記するというフローを取っていると思いますが、Excelの勤怠表を編集できないので、TeamSplitsの入力を元に作業時間などを手で計算したり、月の作業時間帯を作成していました。

この時に、計算を間違えて作業時間が合わなかったり、社内作業を含んだ時間帯で連携してしまうなどのミスをしていました。

一部不具合や未実装機能があって、完成していない部分がありますが、今回のアプリでは下記のフローを目指しています。

1. （毎日〜毎週）ClockIn（今回作ったアプリ）に勤怠を入力する
2. （週末）ClockInから週報用のテキストを出力し、週報に貼り付ける
3. （月末）ClockInのデータを元にTeamSplitsへ自動入力する
4. （月末）ClockInから勤務表のテキストを出力する

## アプリについて

現在、以下のような画面が存在します。

- Top 画面

LP的な画面なので、申し訳程度にPRの文章を付けてます。
本当はイラストとかつけていい感じにしたいのですが、外注すると金がかかるのでやってません。

<img width="365" alt="スクリーンショット 2021-12-25 16 50 31" src="https://user-images.githubusercontent.com/48591598/147380692-217bdf6f-d784-4532-981b-baad207617a8.png">

- サインイン/サインアップ

ログインとユーザー登録画面です。
デザインはgithubを参考に作成しています。
今後の改修でgoogleとかのアカウントを利用してログインできるようにする機能をつける予定です。

<img width="369" alt="スクリーンショット 2021-12-25 16 51 00" src="https://user-images.githubusercontent.com/48591598/147380695-22a70c4b-d4b5-45e0-9c61-7eb32c6c9ebe.png">

<img width="371" alt="スクリーンショット 2021-12-25 17 40 21" src="https://user-images.githubusercontent.com/48591598/147381130-0f078768-28ff-4fd6-b59f-ae712a34b861.png">

- （ユーザー）ホーム画面

現在はコンテンツが全くなく寂しいですが、一応ログイン後に表示されるユーザーのhome画面です。

<img width="366" alt="スクリーンショット 2021-12-25 16 51 33" src="https://user-images.githubusercontent.com/48591598/147380697-9c54040e-b0e5-4d1d-8531-fb0aee2e2ae6.png">

- 勤怠詳細画面

勤怠の入力/確認を行う画面です。
Teams○litsに勤怠表のデザインをよせてますが、これが失敗だった気がするので、早めに変更したいです。
現在はモバイル用の画面しかないので、PC向けの画面も作成する予定です。

<img width="369" alt="スクリーンショット 2021-12-25 16 51 53" src="https://user-images.githubusercontent.com/48591598/147380698-52dd8c92-286b-4749-896c-6eaaa71a6b5d.png">


鉛筆のアイコンを押すことで、入力画面が表示されます。
スマホの場合、ダイアログに収まりきらないので、別画面に分けようかなと思ってます。

<img width="366" alt="スクリーンショット 2021-12-25 17 35 58" src="https://user-images.githubusercontent.com/48591598/147381056-3a9906f0-2303-417c-aa1d-ebce853de43f.png">

右下のfloatingボタンを押すことで週報用のテキストが表示されます。
これもダイアログ上だと使いづらいので、別画面にする予定です。

<img width="365" alt="スクリーンショット 2021-12-25 17 36 11" src="https://user-images.githubusercontent.com/48591598/147381058-de3fd688-b9f4-43c2-b6a2-bfab1e821c16.png">

- 設定画面

設定画面です。
現在は勤怠についての設定しかできませんが、ダークモードの設定や言語設定などを追加する予定です。

<img width="370" alt="スクリーンショット 2021-12-25 16 52 10" src="https://user-images.githubusercontent.com/48591598/147380700-2b2acfda-54c2-43f8-b36e-d0230682037b.png">

## 利用した技術など

このアプリは下記のような言語・フレームワークを使って開発しています。

- 言語

  - TypeScript
    - https://www.typescriptlang.org/
    - わざわざ JavaScript で書くつもりもなかったので。

- フレームワーク

  - React.js（create-react-app）
    - https://ja.reactjs.org/
    - Vue.js を使ってみたいということもあり、少し悩んだが、無難に React.js を利用した。

- スタイリング

  - styled-components
    - https://styled-components.com/
    - 現在の現場でも利用していて、個人的に結構気に入っている。
    - CSSModules や SCSS（BEM）を使うという選択肢よりは別に`xxx.scss`ファイルを増やさなくて良いので。

- テスティング

  - Jest
    - https://jestjs.io/ja/
    - create-react-app でプロジェクトを作ると最初から入っているため。
    - テストコード書くのを後回しにしているので、現状余り活用されていないのが、ちょっと残念です。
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


## 実際の開発について

<!-- 設計と乖離があった点、苦労した点などを記載する -->

## 課題

githubのissueにも記載していますが、現状は下記のような課題や不具合があります。

- パスワードをリセットする画面がない
- 設定画面でユーザが設定した分の単位で指定できるが、現状丸められていない
- 一度にデータを取得する回数が多すぎる
- firestoreのセキュリティルールが設定されていない
- 複合項目でのバリデーションがなされていない
    - クライアントでも単項目のバリデーションを行っているが、出勤〜退勤時間外に社内作業時間を追加できてしまう
    - 時間かけて実装した割に使えない。。。
- 社内作業を除いた稼働時間を算出できていない
    - 例えば、作業時間が18:30までだったとして、18:30-19:00を週報記入を社内作業に追加した場合、作業工数として19:00までが出力されてしまう
    - 別画面に切り出して、ユーザー側で出力情報を設定できるようにする予定です

## 未実装機能

今後の機能追加や改修で最終的には下記のような機能を追加する想定です。

- 組織で運用できる機能
  - 組織内に勤怠の担当者アカウントの作成や、グループの作成やグループの承認者を設定、承認処理などを行える機能を追加して、最終的には現状の社内のフローで利用できる程度まで開発する予定です

- 社内ツールへの自動入力機能
  - 「TSに定時を自動で入力しよう」という記事が既にあって、この記事を流用して自動入力できるようにしたい

## 今後やりたいことの予定

- Next.js の導入

- ダークモード対応
  - styled-component の ThemeProvider を利用して、ダークモードを実装したい

- 各種パッケージのアップデート
  - firebase
    - より軽量の lite があるので、こっちに置き換えたい
      - https://firebase.google.com/docs/firestore/solutions/firestore-lite?hl=ja


## 今後の記事追加の展望

今後はこのアプリで解決した課題などについて記事にする予定です。
現在考えているのは以下です。

- ディレクトリ構成
- firestoreのスキーマ設計
- 祝日判定
