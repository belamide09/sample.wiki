## LINKS
1. [VIEWER TEMPLATES](#viewer-mail-templates)
2. [PERFORMER TEMPLATES](#performer-mail-templates)
3. [ADMIN TEMPLATES](#admin-mail-templates)

***

## VIEWER MAIL TEMPLATES
| CODE | SUBJECT | BODY | TYPE | DESCRIPTION |
| :---: | --- | --- | --- | --- |
| `V001` | 新規登録完了時 | マシェトークへのご登録、誠に有難う御座います。<br>新規でご登録頂いた方限定に1000コインプレゼント中☆<br><br>詳しくはコチラから<br>https://machetalk.jp/mobile_app/notification/155<br><br>好みの女の子を見つけて音声通話?を楽しんで下さい♪<br>※こちらのメッセージに返信は行えません。 | email |  send email to CS when viewer registers a new account. |  
| `V002`  | 【マシェバラTalk】認証コードのお知らせ | マシェバラTalkをご利用いただき、まことにありがとうございます。<br><br>ご依頼いただきました情報を、ご登録いただいておりますメールアドレス宛に送付いたしました。<br>下記「認証コード」を対象ページにて入力していただきますとパスワードの再設定が行えます。<br><br>認証コード　/--パスワードアクティベーションコード--/<br><br>━━━━━━━━━━━━━━━━━━<br>発行元：マシェバラTalk<br>お問い合わせ：support@machetalk.jp<br>ご質問やご不明な点がございましたら、お気軽にお問い合わせください。<br><br>------------------------------------------<br>※このメールはマシェバラTalkにご登録されているメールアドレス宛にお送りしています。<br>------------------------------------------ | email | send email to viewer when he/she tries to reset his/her password |  
| `V003`  | フォロー配信者配信開始 | /--ニックネーム--/：配信見にきてね～ /--配信時のコメント--/ | email | send email to CS when viewer joins a broadcast |  
| `V004`  | メッセージ受信 | /--ニックネーム--/さんからメッセージが届きました | push | send push notification to viewer when he/she receives a new message | 
| `V005`  | フォローされたとき | /--ニックネーム--/ フォローしたよ！よろしくね♪ | push | send push notification to viewer when he/she is being followed |
| `V007`  | プロフ写真を変更した視聴者さんが居ます。 | プロフ写真を変更した視聴者さんが居ます。<br>写真のチェックをしてください。<br>・ID：/-- TALK_VIEWER_ID --/<br>・ニックネーム：/-- TALK_VIEWER_NICKNAME --/ |  email | send email to CS when viewer registers a new image |   
| `V008`  | 【マシェバラTalk】決済完了のお知らせ | /--ニックネーム--/様<br><br>マシェバラトークをご利用いただき、誠にありがとうございます。<br>ご購入して頂きました決済コースのチャージが完了致しました事をご報告させて頂きます。<br><br> ******************************* <br>追加コイン数：/--コイン購入済み--/コイン<br>お支払い金額（税込み）：/--購入金額--/円<br> ******************************* <br><br>皆様に、よりご利用しやすいサービスを提供できるよう努力しております。<br>今後ともマシェバラTalkを宜しくお願い致します。<br><br>マシェバラTalkサポート<br>――――――――――――――――――――――――――<br>お問い合わせはサポートセンターにて承ります。<br>お問い合わせ：support@machetalk.jp<br>―――――――――――――――――――――――――― | email | send email to viewer - the email will confirm his/her coin purchase |
| `V009`  | 【マシェバラtalk】銀行振込申請がありました。 | 件名：【マシェトーク】銀行振込申請がありました。<br><br>ログインID : /--ログインID--/<br>振込名義：/--TRANSFER_NAME--/<br>振込日時：/--TRANSFER_DATE--/<br>振込先口座：/--銀行名--/<br>振込金額：/--振込金額--/円<br><br>対象銀行の入金を確認していただき下記場所より追加処理をお願い致します。<br><br>【追加処理場所】管理画面 → 決済対応 → 銀行振込 | email | send email to viewer - the email will confirm his/her coin purchase |
| `V010` | visited profile - viewer | /--ニックネーム--/さんが足あとをつけました！ | push | send a push notification to the viewer whenever his/her profile is visited by a performer |  
| `V011` | viewer - profile image disapproved | 画像が否認されました | push | send a push notification whenever his/her profile image is disapproved by an administrator |  
| `V012` | viewer - profile image approved | 下記理由により画像が否認されました。<br>・ご本人様本人と確認出来ないお写真<br>・アダルトを彷彿とさせる/過度な露出写真のため<br>上記をふまえて再度お写真のアップをお願い致します。 | push | send a push notification whenever his/her profile image is approved by an administrator |  
| `V013` | マシェバラトーク※初回購入通知 | Userinfo：/-- TALK_VIEWER_NICKNAME --/ */* /-- TALK_VIEWER_ID --/<br>備考：初回購入1000コイン追加<br>初回購入日: /--FIRST_PURCHASE_DATE--/<br>IP: /--TALK_USER_IP--/<br>IDFA: /--TALK_USER_IDFA--/ | email | send email to CS whenever a viewer purchases a coin for the first time |
| `V016` | 【視聴者】退会申請 | 件名: 【視聴者】退会申請<br><br>退会理由<br>/--WITHDRAWAL_REASON--/<br><br>Device: /--TALK_DEVICE--/<br>iOSVersion: /--TALK_IOS_VERSION--/<br>AndroidVersion: /--TALK_ANDROID_VERSION--/<br>appVersion: /--TALK_APP_VERSION--/<br>Userinfo: /--WITHDRAWAL_REQUESTOR_NICKNAME--///--WITHDRAWAL_REQUESTOR_ID--/<br>Countrycode: /--TALK_COUNTRY_CODE--/<br>isJailBreak: /--TALK_IS_JAIL_BREAK--/<br>VerifyType: /--TALK_VERIFY_TYPE--/ | email | send email to CS whenever a viewer requests for account withdrawal |
| `V017` | フォローしたライバーが通話待ち | 今なら/--ニックネーム--/さんと通話ができます | push | sends notification to viewers whenever a followed performer updates call waiting setting |

***

## PERFORMER MAIL TEMPLATES
|	CODE	|	SUBJECT	|	BODY	|	TYPE	|	DESCRIPTION	|
|	:---:	|	---	|	---	|	---	|	---	|
|	`B001`	|	配信者アカウント登録完了	|	"この度はご登録頂きありがとうございます?<br><br>会員様と チャット? 通話? を楽しみながらお小遣いが稼げるアプリです?<br><br>まずは初心者ミッションをクリアし、このアプリに慣れていきましょう✨<br><br>初心者ミッションの詳細は「マイページ」からチェック!!<br>全部クリアして《1000円》獲得しちゃおう?<br><br>また、初心者ミッションの攻略ページをご紹介中ですので是非チェックして見てね?<br>https://machetalk.jp/mobile_app/notification/57"	|	email	|	Send an email to CS whenever a new broadcaster account is created.	|
|	`B002`	|	年齢確認完了時	|	"年齢確認が完了しました。<br>5,000スターを獲得すると、いつでも換金が行えます。引き続き楽しんでいきましょう！<br><br>※こちらのメッセージに返信は行えません。"	|	email	|	Send a system message to a broadcaster when an administrator confirms his/her cashout details.	|
|	`B003`	|	年齢確認再依頼時	|	"本人確認が完了できませんでした。下記の理由をご確認のうえ、再度本人確認の申請をお願いします。<br><br>■理由<br>/--NG理由--/<br><br>※こちらのメッセージに返信は行えません。"	|	system message	|	Send a system message to a broadcaster whenever an administrator denies the his/her cashout details.	|
|	`B004`	|	申請完了（コンビニ受取/Amazonギフト券	|	"換金申請が完了しました。コンビニでの受取番号の発行、Amazonギフト券の発行は下記URLから行えます。<br><br>■内容<br>換金方法：コンビニ受取またはAmazonギフト券<br>日時：/--日付--/<br>換金したスター：/--換金したスター--/スター<br>受取金額：/--振込金額--/円<br><br>■受取番号/ギフト件発行URL<br>/--コード確認用URL--/<br>※上記URLをブラウザへ貼り付けてページを開いてください。<br>※AmazonギフトでのID・パスワードは、下記となります。<br>ID：/--端末ID--/<br>パスワード：/--端末パスワード--/<br><br>■受取番号/ギフト件発行ページ・コンビニの端末（Loppi等）でのID・パスワードは、下記となります。<br>ID：/--端末ID--/<br>パスワード：/--端末パスワード--/<br><br>※詳しくは換金ページで確認できます。<br>※こちらのメッセージに返信は行えません。"	|	system message	|	Send  a system message to a broadcaster whenever he/she completes a "convenience" cashout method.	|
|	`B006`	|	振込完了（銀行振込)	|	"振込完了のお知らせです。<br>/--ニックネーム--/さんが登録している銀行口座に振込が完了しました。<br><br>ご登録された銀行口座へのご入金をご確認ください。<br><br>■内容<br>換金方法：/--精算方法--/<br>日時：/--日付--/<br>換金したコイン：/--換金したスター--/スター<br>受取金額：/--振込金額--/円<br>振込先銀行：/--銀行名--/ /--支店名--/<br><br>※詳しくは換金ページで確認できます。<br>※こちらのメッセージに返信は行えません。"	|	system message	|	Send  a system message to a broadcaster whenever he/she completes a "bank" cashout method.	|
|	`B007`	|	振込エラー（銀行振込)	|	"換金申請を受付ましたが、/--ニックネーム--/さんが登録している銀行口座に振込ができませんでした。今回の換金申請は無効となり、換金申請したスターは保有スターに返還されました。<br><br>■振込ができなかったエラー内容<br>/--エラー内容--/<br><br>■内容<br>換金方法：/--精算方法--/<br>日時：/--日付--/<br>換金したスター：/--換金したスター--/スター<br>※上記より振込不備金額1774円をマイナスしたスター（金額）が返還されました。<br>振込先銀行：/--銀行名--/ /--支店名--/ <br>※銀行口座の変更は、ホーム上部にある「交換」をタップし換金ページよりお願い致します。<br>※こちらのメッセージに返信は行えません。"	|	system message	|	Send  a system message to a broadcaster whenever his/her cashout method fails.	|
|	`B008`	|	月末自動換金　対象時	|	"月末自動換金のお知らせです。<br><br>□内容<br>換金スター：/--精算振込金額--/スター<br>受取金額： /--精算小計--/円<br><br>□振込日<br>2019年8月5日（月）<br>※ご登録されている銀行口座に振込が行われます。<br><br>※詳しくは換金ページで確認できます。<br>※こちらのメッセージに返信は行えません。"	|	system message	|	Send  a system message to a broadcaster when he/she was able to reach the minimum payout during the automated monthly cashout.	|
|	`B009`	|	月末自動換金　対象外時（最低換金額未満）	|	"月末自動換金のお知らせです。<br>月末自動換金にて、保有スターが5,000スター未満でした。そのため、月末自動換金の対象外となり、保有スターは全て繰越されました。<br><br>□内容<br>繰越されたスター：/--繰越精算--/スター<br><br>※詳しくは換金ページで確認できます。<br>※こちらのメッセージに返信は行えません。"	|	system message	|	Send  a system message to a broadcaster when he/she was not able to reach the minimum payout during the automated monthly cashout.	|
|	`B010`	|	「期間中のスター獲得」でレベルアップする（クイーン、ビーナス、マスター、レジェンド	|	"/--クイーン、ビーナス、マスター、レジェンド--/レベルになりましたー！<br>次の期間もレベルアップを目指して楽しく配信していきましょう～♪"	|	system message	|	Send a system message when a performer's rank changes.	|
|	`B011`	|	【マシェバラTalk】認証コードのお知らせ	|	"マシェトークをご利用いただき、まことにありがとうございます。<br><br>ご依頼いただきました情報を、ご登録いただいておりますメールアドレス宛に送付いたしました。<br>下記「認証コード」を対象ページにて入力していただきますとパスワードの再設定が行えます。<br><br>認証コード　/--パスワードアクティベーションコード--/<br><br>━━━━━━━━━━━━━━━━━━<br>発行元：マシェトーク<br>お問い合わせ：supportliver@machetalk.jp<br>ご質問やご不明な点がございましたら、お気軽にお問い合わせください。<br><br>------------------------------------------<br>※このメールはマシェトークにご登録されているメールアドレス宛にお送りしています。<br>------------------------------------------"	|	email	|	Send an email to broadcaster in order to reset his/her account password.	|
|	`B012`	|	フォロワー登録	|	フォローされました！チェックしてみよう♪	|	push notification	|	Send a push notification whenever a viewer follows a performer	|
|	`B013`	|	ダイレクトメッセージ受信	|	メッセージが届きました?	|	push notification	|	Send a push notification whenever a performer receives a message	|
|	`B014`	|	身分証明書NG	|	本人確認が行えませんでした。再申請をお願いします。	|		|		|
|	~`B015`~|	振込口座情報の変更が行われました。	|	"ログインID：/--ログインID--/<br>ニックネーム：/--ニックネーム--/<br>※口座情報の確認をお願いします。"	|		|		|
|	~`B016`~	|	身分証確認の申請が来てます。	|	"ログインID：/--ログインID--/<br>ニックネーム：/--ニックネーム--/"	|		|		|
|	`B017`	|	通報がありました。確認をお願いします。	|	"通報時間：/-- REPORT_TIME --/<br><br>通報者フラグ：/-- REPORT_USER_TYPE --/<br><br>通報者ID：/-- REPORT_REPORTER_ID --/<br><br>通報されたID：/-- REPORT_REPORTEE_ID --/<br><br>通報カテゴリ：/-- REPORT_CATEGORY --/<br><br>通報理由：/-- REPORT_REMARKS --/"	|	email	|	Send an email to CS whenever a performer reports a viewer.	|
|	`B018`	|	マシェバラtalk【配信スタート】通知	|	"配信スタートしたライバーさんが居ます。<br><br>・ID：/-- TALK_CS_BROADCASTER_ID --/<br>・ニックネーム：/-- TALK_CS_BROADCASTER_NICKNAME --/"	|	email	|	Send an email to CS whenever a performer starts a broadcast.	|
|	`B019`	|	マシェバラtalk【新規登録者】通知	|	"新規登録のライバーさんがいます。そのまま対応完了で問題ありません。<br><br>・ID：/-- TALK_CS_BROADCASTER_ID --/"	|	email	|	Send an email to CS whenever a broadcaster creates a new account	|
|	`B020`	|	プロフ写真を変更したライバーさんが居ます。	|	"プロフ写真を変更したライバーさんが居ます。写真のチェックをしてください。<br>必要に応じて３A の発動もお願いします。<br><br>・ID：/-- TALK_BROADCASTER_ID --/<br>・ニックネーム：/-- TALK_BROADCASTER_NICKNAME --/"	|	email	|	Send an email to CS whenever a broadcaster updates his/her profile picture.	|
|	`B021`	|	Twitterプロフィール登録通知	|	"Twitterプロフィール登録通知<br>プロフィールのチェックをしてください。<br><br>・ID：/-- TALK_CS_BROADCASTER_ID --/<br>・ニックネーム：/-- TALK_CS_BROADCASTER_NICKNAME --/"	|	email	|	Send email to CS when the performer's twitter name is updated	|
|	`B022`	|	初心者ミッション	|	"初心者ミッション /-- TALK_BROADCASTER_MISSION_TITLE --/<br>達成者情報<br><br>・ID：/-- TALK_CS_BROADCASTER_ID --/<br>・ニックネーム：/-- TALK_CS_BROADCASTER_NICKNAME --/"	|	slack	|	Send slack message whenever a peformer completes the beginner mission	|
|	`B023`	|	Request Voice Call Message	|	"通話リクエストしました☎<br>/--ニックネーム--/さん、音声通話しましょう♪"	|	system message	|	Send a system message whenever a voice call is requested	|
|	`B024`	|	Request Video Call Message	|	"通話リクエストしました☎<br>/--ニックネーム--/さん、ビデオ通話しましょう♪"	|	system message	|	Send a system message whenever a video call is requested	|
|	`B025`	|	visited profile - broadcaster	|	/--ニックネーム--/さんが足あとをつけました！	|	in-app	|	Send in-app notification whenever a viewer visits a performer's profile	|
|	`B026`	|	broadcaster - profile image approved	|	"下記理由により画像が否認されました。<br>・ご本人様本人と確認出来ないお写真<br>・ご本人様のお顔が見切れてるお写真<br>・アダルトを彷彿とさせる/過度な露出写真のため<br>上記をふまえて再度お写真のアップをお願い致します。"	|	system message	|	Send a system message whenever a performer's profile image is approved	|
|	`B027`	|	broadcaster-profile image approved	|	画像が否認されました	|	in-app	|	Send an in-app notification whenever a performer's profile image is approved	|
|	`B030`	|	broadcaster - image disapproved	|	画像が承認されました	|	in-app	|	Send an in-app notification whenever a performer's profile image is rejected	|
|	`B031`	|	Timeline Post Like	|	/--ニックネーム--/ さんがあなたの投稿にいいねしました	|	push	|	Send push notification whenever a post is liked	|
|	`B032`	|	Timeline Comment Like	|	/--ニックネーム--/ さんがあなたのコメントにいいねしました	|	push	|	Send push notification whenever a comment is liked	|
|	`B033`	|	Timeline Post Reply	|	/--ニックネーム--/ さんがあなたの投稿にコメントしました	|	push	|	Send push notification whenever a post is replied	|
|	`B034`	|	Timeline Comment Reply	|	/--ニックネーム--/さんがあなたのコメントに返事をしました	|	push	|	Send push notification whenever a comment is replied	|
|	`B035`	|	タイムラインに投稿された写真が通報されました。	|	通報時間：/--REPORT_TIME--/<br/><br/>通報者フラグ：/--REPORTER_USER_TYPE--/<br/><br/>通報者ID：/--REPORTER_USER_ID--/<br/><br/>通報されたID：/--REPORTER_TARGET_ID--/<br/><br/>画像ID：/--REPORT_IMAGE_ID--/<br/><br/>通報理由：/--REPORT_REASON--/ |	email	|	send email to CS whenever a viewer/performer reports an image.	|	
|	`B036`	|	友達紹介通知	|	紹介者さんがお友達さんを紹介しました。<br/>チェックをしてください。<br/><br/>※<br/>紹介者さん：/-- TALK_INTRODUCER_NICKNAME --/<br/>お友達さん：/-- TALK_REGISTRANT_NICKNAME --/ |	email	|	Send email to CS whenever the referee enters the "referral" code in his/her screen.	|																				
| `B039` | 【配信者】退会申請 | 件名: 【配信者】退会申請<br><br>退会理由<br>/--WITHDRAWAL_REASON--/<br><br>Device: /--TALK_DEVICE--/<br>iOSVersion: /--TALK_IOS_VERSION--/<br>AndroidVersion: /--TALK_ANDROID_VERSION--/<br>appVersion: /--TALK_APP_VERSION--/<br>Userinfo: /--WITHDRAWAL_REQUESTOR_NICKNAME--///--WITHDRAWAL_REQUESTOR_ID--/<br>Countrycode: /--TALK_COUNTRY_CODE--/<br>isJailBreak: /--TALK_IS_JAIL_BREAK--/<br>VerifyType: /--TALK_VERIFY_TYPE--/ | email | send email to CS whenever a viewer requests for account withdrawal |
| `B040` | フォローしたライバーが通話待ち | 今なら/--ニックネーム--/さんと通話ができます | push | sends notification to viewers whenever a followed viewer updates call waiting setting |
| `B041` | 同一IP帯からの接続 | 同一IP帯から/--BROADCASTER_ACTION_TYPE--/の接続がありました。<br>すぐに確認して対応してください。<br><br>配信者ID：/-- TALK_BROADCASTER_ID --/<br/>IDFA：/--TALK_FEMALE_IDFA--/<br/><br/>視聴者ID：/-- TALK_VIEWER_ID --/<br>IDFA：/--TALK_MALE_IDFA--/<br><br>IP：/--TALK_USER_IP--/| email && slack | Send an email to CS whenever a performer starts a broadcast/ voice call/ video call with  an existing IP address that's on open or private broadcast. |
| `MON001` | 新人配信者の前日数値面報告依頼 | /--date--/ 新規登録 配信者<br><br>前日の配信者登録数：/--members--/人<br><br>オープン配信人数：/--open_broadcast_members--/人<br>オープン配信回数：/--open_broadcast_total--/人<br>配信率：/--open_broadcast_rate--/％<br>オープン配信時間：/--open_broadcast_total_duration--/<br>オープン配信平均：/--open_broadcast_average_duration--/<br><br>音声通話人数：/--voice_call_members--/人<br>音声通話回数：/--voice_call_total--/人<br>音声通話率：/--voice_call_rate--/％<br>音声通話時間：/--voice_call_total_duration--/<br>音声通話平均：/--voice_call_average_duration--/<br><br>ビデオ通話人数：/--video_call_members--/人<br>ビデオ通話回数：/--video_call_total--/人<br>ビデオ通話率：/--video_call_rate--/％<br>ビデオ通話時間：/--video_call_total_duration--/<br>ビデオ通話平均：/--video_call_average_duration--/<br><br>メッセージ送信数：/--message_members--/人<br>メッセージ送信通：/--message_total--/通<br>メッセージ送信率：/--message_rate--/％<br>メッセージ送信平均：/--message_average--/通| slack | send a slack message evert 12:00 PM afternoon for numerical report of the new distributor on the previous day. |
***

## ADMIN MAIL TEMPLATES
| CODE | SUBJECT | BODY | TYPE | DESCRIPTION |
| :---: | --- | --- | --- | --- |
| `MON001` | 新人配信者の前日数値面報告依頼 | /--date--/ 新規登録 配信者<br><br>前日の配信者登録数：/--members--/人<br><br>オープン配信人数：/--open_broadcast_members--/人<br>オープン配信回数：/--open_broadcast_total--/人<br>配信率：/--open_broadcast_rate--/％<br>オープン配信時間：/--open_broadcast_total_duration--/<br>オープン配信平均：/--open_broadcast_average_duration--/<br><br>音声通話人数：/--voice_call_members--/人<br>音声通話回数：/--voice_call_total--/人<br>音声通話率：/--voice_call_rate--/％<br>音声通話時間：/--voice_call_total_duration--/<br>音声通話平均：/--voice_call_average_duration--/<br><br>ビデオ通話人数：/--video_call_members--/人<br>ビデオ通話回数：/--video_call_total--/人<br>ビデオ通話率：/--video_call_rate--/％<br>ビデオ通話時間：/--video_call_total_duration--/<br>ビデオ通話平均：/--video_call_average_duration--/<br><br>メッセージ送信数：/--message_members--/人<br>メッセージ送信通：/--message_total--/通<br>メッセージ送信率：/--message_rate--/％<br>メッセージ送信平均：/--message_average--/通| slack | send a slack message every 12:00 PM afternoon for numerical report of the new distributor on the previous day. |
***


## REFERENCES
- https://docs.google.com/spreadsheets/d/1E64npX3aYf0jPz19gXmVP8wUPtiO60IOpqkqJ-xg4SY/edit#gid=1456230239