現在は fastlane 経由で Firebase App Distribution を利用している。  

配布用ロールを付与したサービスアカウントを作成し鍵発行を行った。その鍵を使って認証を行っている。  
https://firebase.google.com/docs/app-distribution/ios/distribute-fastlane#service-acc-fastlane  
https://console.cloud.google.com/iam-admin/serviceaccounts?authuser=0&project=otonari-dev-3b0ef

配布に最低限必要なロール
- firebaseappdistro.releases.list
- firebaseappdistro.releases.update  

のみ持つカスタムロールを作ってそれを付与したが、`otonari@mkt-apps.com`アカウントでないと作成、設定ができなかったので注意。  


----
## Firebase CLI インストール

Firebase App Distribution  |  Firebase  
<https://firebase.google.com/docs/app-distribution?hl=ja>  

Firebase CLI リファレンス  |  Firebase  
<https://firebase.google.com/docs/cli?hl=ja>  

Firebase CLI を使用してテスターに iOS アプリを配布する  |  Firebase  
<https://firebase.google.com/docs/app-distribution/ios/distribute-cli?hl=ja>  

fastlane を使用して iOS アプリをテスターに配布する  |  Firebase  
<https://firebase.google.com/docs/app-distribution/ios/distribute-fastlane?hl=ja>  

CI システムで CLI を使用する  |  Firebase  
<https://firebase.google.com/docs/cli?hl=ja#cli-ci-systems>  

App Distribution テスターを管理する  |  Firebase  
<https://firebase.google.com/docs/app-distribution/manage-testers?hl=ja>  


1. Firebase CLI をインストールする    

```sh
$ firebase -V
7.13.0

$ firebase login

$ firebase projects:list
✔ Preparing the list of your Firebase projects
┌──────────────────────┬────────────────────────────┬──────────────────────┐
│ Project Display Name │ Project ID                 │ Resource Location ID │
├──────────────────────┼────────────────────────────┼──────────────────────┤
│ otonari              │ otonari-production         │ us-central           │
├──────────────────────┼────────────────────────────┼──────────────────────┤
│ otonari-dev          │ otonari-dev-3b0ef          │ us-central           │
└──────────────────────┴────────────────────────────┴──────────────────────┘
```

2. Fastfile のレーンに `firebase_app_distribution` ブロックを追加

```rb
  platform :ios do
      desc "My awesome app"
      lane :distribute do
          build_ios_app(...) # build_ios_app is a built-in fastlane action.

          firebase_app_distribution(
              app: "1:123456789:ios:abcd1234",
              testers: "tester1@company.com, tester2@company.com",
              release_notes: "Lots of amazing new features to test out!",
              firebase_cli_path: "/absolute/path/to/firebase/cli/binary"
          )

      end
  end
```  

## Firebase CLI アップデート

```
$ bundle exec fastlane update_plugins
```


## CircleCI で Firebase CLI を使う  

https://circleci.com/docs/2.0/deploying-ios/#deploying-to-firebase  

環境変数 `FIREBASE_TOKEN` を設定する。  

----

## `App Distribution could not generate credentials from the refresh token specified.`エラーが発生した場合 

トークンの更新を行う  

```
$ bundle exec fastlane run firebase_app_distribution_login

[✔] 🚀
+-------------------------------------------+---------+-----------------------------------------------------------+
|                                                  Used plugins                                                   |
+-------------------------------------------+---------+-----------------------------------------------------------+
| Plugin                                    | Version | Action                                                    |
+-------------------------------------------+---------+-----------------------------------------------------------+
| fastlane-plugin-firebase_app_distribution | 0.2.5   | firebase_app_distribution_login firebase_app_distribution |
+-------------------------------------------+---------+-----------------------------------------------------------+

[10:35:48]: ---------------------------------------------
[10:35:48]: --- Step: firebase_app_distribution_login ---
[10:35:48]: ---------------------------------------------
[10:35:48]: Open the following address in your browser and sign in with your Google account:
[10:35:48]: *******************
[10:35:48]: Enter the resulting code here: *******************
[10:37:12]:
[10:37:12]: Set the refresh token as the FIREBASE_TOKEN environment variable
[10:37:12]: Refresh Token: *******************
[10:37:12]: Result: true
```