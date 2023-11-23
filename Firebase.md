Google アカウント  
otonari@mkt-apps.com  

コンソール  

開発環境用  
https://console.firebase.google.com/project/otonari-dev-3b0ef/overview?hl=ja  
本番環境用  
https://console.firebase.google.com/project/otonari-production/overview?hl=ja

APNs Authentication Key  
https://drive.google.com/drive/folders/1ECA8Br2fNUHvA8UXWKo07lko9ljMxPNx  

----
## Firebase Cloud Messaging  

### iOS プッシュ通知を Curl で疎通確認  

レガシー HTTP API  
```
curl --header "Content-Type: application/json" \
--header "Authorization: key=YOUR-SERVER-KEY" \
https://fcm.googleapis.com/fcm/send \
-d '{"notification": {"body": "Hello from curl via FCM!", "sound": "default"},
"priority": "high",
"to": "YOUR-ID-TOKEN"}'
```

data にカスタムの Key-Value ペアを追加可能。
  
```
curl --header "Content-Type: application/json" \
--header "Authorization: key=YOUR-SERVER-KEY" \
https://fcm.googleapis.com/fcm/send \
-d '{"notification": {"body": "Hello from curl via FCM!", "sound": "default"},
"priority": "high",
"content_available": true,
"data" {
  "foo": "bar"
},
"to": "YOUR-ID-TOKEN"}'
```

参考:  
Google Developers Japan: iOS で Firebase Cloud Messaging をデバッグする  
https://developers-jp.googleblog.com/2017/02/debugging-firebase-cloud-messaging-on.html  

----
## Firebase Crashlytics SDK で dSYM をアップロードする

ターミナルから以下を実行する
```
$ Pods/FirebaseCrashlytics/upload-symbols -gsp otonari-iOS/Resources/Plists/GoogleService-Info-Release.plist -p ios ~/Downloads/appDsyms
```

サンプル
```
/path/to/pods/directory/FirebaseCrashlytics/upload-symbols -gsp /path/to/GoogleService-Info.plist -p ios /path/to/dSYMs
```

https://firebase.google.com/docs/crashlytics/get-deobfuscated-reports?platform=ios&authuser=0