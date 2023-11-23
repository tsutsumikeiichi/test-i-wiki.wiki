Otonari Api から Firebase pushの通知する。

https://github.com/MarketingApplications/otonari/blob/develop/src/api/app/Services/FcmNotificationPusherService.php#L65

```
        $notification = Notification::fromArray([
            'title' => $title,
            'body' => $body,
        ]);
```
 
####  'body' の定義
```
例)
$body =
     [
       'notification_id' => 'message_created',
       'channel_id' => strval($this->message->channel_id),
     ];
```

### 'notification_id'の種別
'notification_id'は必須項目、それ以外は任意設定項目。


```
チャットメッセージ
  //メッセージの作成
　*'notification_id' => 'message_created',
   'channel_id' => (string) ,

アンバサダー
  //認定
　*'notification_id' => 'ambassador_active'

  //申請却下
　*'notification_id' => 'ambassador_inactive'

プロジェクト(アプリケーション)

　// プロジェクトに参加が決定。(サンプリング：sampling)
　*'notification_id' => 'application_delivered',
  　'project_id' => (string) ,
  　'project_rank' => (string) ,
  　'application_id' => (string) ,

　// プロジェクトへの応募が却下。
　*'notification_id' => 'application_rejected',
  　'project_id' => (string) ,
  　'project_rank' => (string) ,
  　'application_id' => (string) ,


自動チャットメッセージ
  //自動メッセージの作成　（〇〇さんが応募しました。）
　*'notification_id' => 'order_initial',
   'channel_id' => (string) ,

　//自動メッセージの作成　（〇〇を承認しました。）
　*'notification_id' => 'order_accepted',
   'channel_id' => (string) ,

　//自動メッセージの作成　（〇〇をお断りしました。）
　*'notification_id' => 'order_rejected',
   'channel_id' => (string) ,

　//自動メッセージの作成　（〇〇さんがお礼を送りました。）
　*'notification_id' => 'order_paid',
   'channel_id' => (string) ,


出品
  //〇〇さんが新しい品物を公開しました。
　*'notification_id' => 'share_open',
   'share_id' => (string) ,

おとなりさんになる （2020-09-14追加）
  // '〇〇さんが、あなたのおとなりさんになりました。'
  *'notification_id' => 'friend_add'



クーポン機能（福岡障害者施設クーポン　※2021-03-31以降廃止の予定）
　// クーポンがアカウントに付与された時。（2020-11-26追加）
　*'notification_id' => 'coupon_get',


　// クーポンで商品を交換した時。（2020-11-26追加）
　*'notification_id' => 'coupon_exchange',


共通クーポン
　// 来店してお礼品を取得した時。（2021-03-08追加）
　*'notification_id' => 'welcome',　（push通知の廃止 2021/06/09）

　// 共通クーポンを使用して割引を実行した時。（2021-03-08追加）
　*'notification_id' => 'coupon',

　// クーポンが公開がされた時。（2021/06/09追加）
　*'notification_id' => 'ambassador_coupon_open',


アカウント情報変更 （ 2021/06/09 追記）
  // emailアドレスの変更完了
 'notification_id' => 'user_identity_updated'

  // モバイル番号の変更
　'notification_id' => 'user_mobile_updated'

ストライプでの決済の通知 （ 2023/03/03 追記）
  // 決済完了
 'notification_id' => 'payment_succeeded'

  // 決済失敗
　'notification_id' => 'payment_failed'

```

### Firebase Cloud Messaging を curl でデバッグする  
https://github.com/MarketingApplications/otonari-iOS/wiki/Firebase#firebase-cloud-messaging  

開発環境のサーバーキーは[こちら](https://console.firebase.google.com/project/otonari-dev-3b0ef/settings/cloudmessaging/ios:love.otonari.beta)を参照。  
`YOUR-ID-TOKEN`はXcodeでアプリ起動時にデバッグコンソールに「Firebase registration token: xxxxxxx」で出力しているのでコピペする。  

#### Share公開時のプッシュ通知送信例  

```
curl --header "Content-Type: application/json" \
--header "Authorization: key=YOUR-SERVER-KEY" \
https://fcm.googleapis.com/fcm/send \
-d '{"notification": {"body": "〇〇さんが新しい品物を公開しました"},
"priority": "high",
"content_available": true,
"data" {
  "notification_id": "share_open",
  "share_id": "847"
},
"to": "YOUR-ID-TOKEN"}'
```