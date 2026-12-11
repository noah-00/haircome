<p align="center">
  <img src="images/logo.png" width="80" alt="ヘアカム" />
</p>

<h1 align="center">ヘアカム（HairCome）</h1>

<p align="center">
  訪問理美容師をエリアから探せるポータルサイト<br />
  <a href="https://haircome.jp">haircome.jp</a>
</p>

<p align="center">
  <b>日本語</b> | <a href="README.en.md">English</a>
</p>

![ヘアカムのトップページ](images/top.jpg)

> このリポジトリは紹介用です。サービスのソースコードは非公開です。

## 概要

自宅や介護施設に来てくれる訪問理美容師を、エリアから探して問い合わせできるサービスです。企画、デザイン、開発、集客、運営まで一人で行っています（2026年4月〜、運営中）。

## 作った理由

元美容師として、高齢化が進むなかで訪問理美容はこれから伸びる分野だと感じていました。一方で、ネットで探しても、料金や対応エリア、施術の写真まで分かるサイトがほとんどありませんでした。

利用者が安心して選べるだけの情報を載せることと、理美容師が「載せたい」と思える道具を用意することの両方を目標にしました。

## 主な機能

<table>
  <tr>
    <th>AIプロフィール入力</th>
    <th>AIチラシ作成</th>
    <th>営業ナビ</th>
  </tr>
  <tr>
    <td><img src="images/profile.jpg" width="240" alt="プロフィール登録画面" /></td>
    <td><img src="images/flyer.jpg" width="240" alt="AIで作ったチラシの例" /></td>
    <td><img src="images/sales-navi.png" width="240" alt="営業ナビの画面" /></td>
  </tr>
  <tr>
    <td>自分のホームページのURLを入れるだけで、メニュー、料金、対応エリア、写真をプロフィールに取り込みます。</td>
    <td>テーマや色、メニューを選ぶと、顔写真とプロフィールへのQRコードが入った縦型のチラシを作ります。</td>
    <td>国の公開データから作った約45万件の施設データベースから営業先を探し、訪問の記録を残せます。</td>
  </tr>
</table>

## 技術

Next.js 16（App Router）, TypeScript, Tailwind CSS, Prisma, Neon（PostgreSQL）, Trigger.dev, OpenAI API, Puppeteer, Resend, Vercel
