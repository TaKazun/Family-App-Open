---
title: いえなび プライバシーポリシー
---


# プライバシーポリシー / Privacy Policy

**アプリ名：いえなび (Family-App)**
**最終更新日：2026年5月21日**

---

## 1. はじめに

「いえなび」（以下「本アプリ」）は、家族間で予定・買い物・タスク・家事情報を共有するためのアプリです。本アプリの開発者（以下「当方」）は、ご利用者のプライバシーを尊重し、個人情報を適切に取り扱います。本ポリシーは、本アプリで取得・利用する情報とその目的を説明するものです。

## 2. 取得する情報

本アプリでは、以下の情報を取得します。

### 2-1. ユーザーが自ら入力した情報
- **メールアドレス**（メールサインアップ時）
- **氏名・ニックネーム**（家族内表示名として）
- **家族グループ名**
- **予定、タスク、買い物リスト、ホーム画面のブックマーク・電話番号、離乳食メモ** など、ご利用者がアプリ内に登録した家族共有情報

### 2-2. 認証サービスから取得する情報
ご利用者が選択した認証方式に応じて、以下を取得します。

- **Sign in with Apple**：Apple ID に紐づくメールアドレス（プライベートリレーアドレスを含む）と氏名
- **Googleでログイン**：Google アカウントのメールアドレスと氏名
- **メール／パスワード**：ご利用者が入力したメールアドレス

### 2-3. 端末・利用状況の自動取得
- Firebase Authentication が発行する**ユーザー識別子（UID）**
- Firestore が記録する**作成日時・更新日時**
- アプリ動作のため必要な範囲での**通信ログ**（Firebase 提供）

本アプリは独自のアクセス解析・広告SDKを組み込んでいません。

## 3. 利用目的

取得した情報は、次の目的でのみ利用します。

1. ユーザー認証および本人確認
2. 家族グループ内でのデータ共有・表示
3. 招待コードを通じた家族メンバー間のグループ参加管理
4. アプリの障害調査および品質改善
5. 法令に基づく開示要求への対応

取得情報を上記以外の目的で利用したり、本人の同意なく第三者へ提供することはありません（法令に基づく場合を除く）。

## 4. データの保管および第三者サービス

本アプリは、データ保管とユーザー認証に Google が提供する **Firebase**（Authentication / Firestore）を利用します。サーバーは Google が管理し、Google のプライバシーポリシー（https://policies.google.com/privacy）が適用されます。

その他、認証のため以下を利用します。
- Apple Inc.（Sign in with Apple）
- Google LLC（Google Sign-In）

## 5. データの開示・第三者提供

当方は、ご本人の同意がある場合または以下のいずれかに該当する場合を除き、取得した情報を第三者に開示・提供しません。

1. 法令に基づく場合
2. 人の生命・身体・財産の保護のために必要であり、本人の同意取得が困難なとき
3. 公衆衛生の向上または児童の健全な育成のために特に必要であるとき
4. 国や地方公共団体への協力に必要なとき

## 6. ユーザーの権利（アクセス・訂正・削除）

ご利用者は、いつでも以下を行えます。

- **データの訂正**：プロフィールや家族グループ名は設定画面から変更できます
- **家族グループからの退出**：設定画面 →「このグループから退出する」
- **アカウントの完全削除**：設定画面 →「アカウントを削除する」を選択すると、当該ユーザーに紐づくユーザードキュメント・家族メンバー情報・Firebase Authentication ユーザーが削除されます。家族の最後のメンバーが削除した場合、家族グループおよび招待コードも併せて削除されます。

なお、共有データの性質上、他のメンバーが作成した予定・タスク・買い物項目等は、ご本人のアカウントを削除しても残ります。

## 7. お子様の利用について

本アプリは、家族による利用を想定していますが、13歳未満のお子様が単独で本アプリを利用することは想定していません。13歳未満のお子様の情報については、保護者の同意の下、保護者の責任において入力・管理してください。

## 8. セキュリティ

- 通信は HTTPS により暗号化されます。
- Firestore セキュリティルールにより、自分が所属する家族グループ以外のデータへのアクセスを禁止しています。
- パスワードは Firebase Authentication により安全に保管され、当方は平文を取得・保持しません。

## 9. Cookie および類似技術

本アプリは Web ブラウザ上で動作するアプリケーションではないため、Cookie は使用しません。

## 10. ポリシーの変更

本ポリシーの内容は、必要に応じて変更されることがあります。重要な変更を行う場合は、アプリまたは App Store の更新情報を通じて周知します。

## 11. お問い合わせ

本ポリシーまたは個人情報の取り扱いに関するお問い合わせは、下記までご連絡ください。

- 開発者名：（※ Apple Developer Kazushige Tanaka）
- お問い合わせ先メール：（※ redray825@gmail.com）

---

# Privacy Policy (English Summary)

This app ("Ienavi" / "Family-App") collects only the information necessary to operate the family-sharing features, including:

- Email address and display name you provide
- Authentication identifiers from Apple Sign-In, Google Sign-In, or email/password sign-up
- Calendar events, tasks, shopping items, bookmarks, baby food memos that you create within the app

We use Firebase (Authentication, Firestore) by Google to store and process this data. We do not use third-party analytics or advertising SDKs.

You can edit your profile, leave the family group, or **permanently delete your account** at any time from the in-app Settings screen. Deletion removes your user document, your membership in the family, and your Firebase Authentication user. If you are the last member, the family group and invite code are also deleted.

For any privacy-related inquiries, please contact us at the email address above.
