# Summary

## title

Craft Authを使った認証付きカスタム管理画面

## blogUrl

https://solution.karte.io/blog/2026/02/build-admin-console-with-craft-auth-and-sites/

## description

Craft Authを使って認証したユーザーだけが閲覧可能なサイトのバックエンドファンクションです。同一エンドポイントでCraft Authによるサインインと署名付きCookieの発行、およびユーザーロールに応じたダミーコンテンツの返却を提供します。リクエストボディのactionパラメータで処理を分岐し、最新のロールに `REQUIRED_ROLE` があるユーザーに署名付きCookieを発行し、コンテンツを返却します。設定が空の場合は、認証済みの全ユーザーに許可します。

## category

Craft Functions,Craft Sites,Craft Auth,CRAFT_ENDPOINT

## functionType

http
