### 動画メディエーション概要

PolymorphicAds SDKバージョン1.2.0以降、「動画リワード」の広告ユニットにおいて、PolymorphicAdsに加え他アドネットワークとのメディエーションが可能となります。

メディエーション先アドネットワーク
* PolymorphicAds
* AdColony
* AppLovin
* Unity Ads
* Vungle

各メディエーション先とSDKバージョンとの対応は以下のようになります。

| メディエーション先アドネットワーク | PolymorphicAds iOS SDK | PolymorphicAdsメディエーションアダプタ for iOS |
|:-----------|:-----------|:-----------|
| PolymorphicAds | 1.2.0〜 | 1.0.0〜 |
| AdColony | 1.2.0〜 | 1.0.0〜 |
| AppLovin | 1.2.0〜 | 1.0.0〜 |
| Unity Ads | 1.2.0〜 | 1.0.0〜※1 |
| Vungle | 2.0.0〜 | 1.1.0〜 |

（*1）
UnityAds SDK v2.0.0以降を導入の場合、対応するメディエーションアダプタはv2.0.0以降となります。

PolymorphicAdsはメディエーション先を自動的に判断し、より効果の高いネットワークの広告を配信します。
メディエーション先の設定に関して、アプリ側での制御およびPolymorphicAdsの管理画面での操作は必要ありません。

##### 対応環境

**iOS 8.0 以上**
（iOS 7系での動作時は、メディエーションが行われずにPolymorphicAdsの広告が表示されるため、アプリ側での制御は特に必要ありません）

##### 前提

メディエーションを行う場合、各アドネットワークが提供しているSDKおよびそれらが依存するライブラリを追加しておく必要があります。
各社のドキュメントによる依存ライブラリは以下の通りです。（2016/06/06時点）

<pre>
AdSupport.framework
AudioToolbox.framework
AVFoundation.framework
CoreGraphics.framework
CoreMedia.framework
CoreTelephony.framework
EventKit.framework
EventKitUI.framework
MediaPlayer.framework
MessageUI.framework
QuartzCore.framework
CoreLocation.framework
StoreKit.framework
WebKit.framework
UIKit.framework
Social.framework
</pre>

##### 事前準備

* 広告枠の設定
<pre>
管理画面からメディア登録/広告枠の作成を行い、"ユニットid"を取得ください。
(https://www.polymorphicads.jp/media/login)
※メディアのご登録には弊社にて登録審査を実施させて頂きます。
　　(3営業日以内に審査が完了しない場合は、大変お手数ですがお問い合わせください。）
※メディエーションが可能な広告フォーマットは「動画リワード」のみとなります。
</pre>

---

###導入手順

####各社SDKの取得

すでにSDKをお使いの方は下記のサポートバージョンをご確認ください。
サポート範囲のSDKは入れ替える必要はありません。

メディエーション先アドネットワークのSDKはそれぞれのダウンロードページまたは以下リポジトリの"adnetwork"にも格納されています。

https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-mediation-adapter-iOS

格納されているSDKバージョン
* PolymorphicAds SDK 1.2.0
* AdColony SDK 2.6.1
* UnityAds SDK 1.5.6
* AppLovin SDK 3.3.1
* Vungle SDK 3.2.1

#####プロジェクトへの追加

上記URLをダウンロードし、adnetworkディレクトリにある各社SDKをXCODEプロジェクトに追加します。

PolymorphicAdsは以下の手順でも導入できます。

* [手動による追加](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-ios/wiki/%E6%89%8B%E5%8B%95%E3%81%A7SDK%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B)
* [cocoaPodsによる追加](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-ios/wiki/cocoaPods%E3%82%92%E4
%BD%BF%E7%94%A8%E3%81%97%E3%81%A6%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B)

すでに導入いただいている場合、以下の検証済みバージョンをご確認頂き、できるだけ新しいバージョンをご使用ください。

#####各SDKサポートバージョン（2016/09/27時点）

* PolymorphicAds SDK 1.2.0以上
* AdColony SDK 2.5.0以上
* UnityAds SDK 1.4.2以上（ただし、UnityAds SDK v2.0.0以降はメディエーションアダプタv2.0.0を使用）
* AppLovin SDK 3.3.1以上
* Vungle SDK 3.2.1以上

####メディエーションアダプタの導入

以下のURLから"libFSAdNetworkAdapter.a"をダウンロードし、プロジェクトに追加してください。

https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-mediation-adapter-iOS

####広告の表示

[実装方法を参照してください](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-mediation-adapter-iOS/wiki/%E5%AE%9F%E8%A3%85%E6%96%B9%E6%B3%95)

---

###ご注意

####動画広告の表示に関して

* テストモードでの実行時はメディエーションは行われず、PolymorphicAdsのテスト広告が表示されます。
* メディエーションの開始はアプリのリリースを確認後となります。アプリをリリース後、メディエーションができるようになるまで1〜数営業日かかる場合がございます。
* ネットワーク環境によっては動画の再生準備が完了するまで時間がかかることがあります。

####インセンティブのコールバック通知について

メディエーション時のインセンティブのサーバーコールバックには対応しておりません。アプリ内通知のみとなります。

####メインウィンドウ設定

PolymorphicAds SDKバージョン1.2.0より、アプリのメインウィンドウをあらかじめセットしておくオプションが追加されました。
ウィンドウ(UIWindow)の重ね合わせを行っているアプリにおいて、特に動画再生後などにエンドカードの表示や呼び出し元ビューでのdelegateのキャッチがうまくいかないとき、あらかじめこちらのメソッドに呼び出し元のウィンドウオブジェクトをセットおくと解決する場合があります。

```objective-c
    // AppDelegate.m - didFinishLaunchingWithOptions
    [FSAdOption setMainKeyWindow:self.window];
```

####ATS(App Transport Security)について

メディエーション先アドネットワークのATS対応状況が異なるため、現時点（2016/06/06）ではATSを無効、または、無効にした上でATS要件を満たした通信に対して有効とすることを推奨しております。info.plistに以下のいずれかの設定を定義してください。

（方法1）ATSを完全に無効にする
```objective-c
    <key>NSAppTransportSecurity</key>
    <dict>
        <key>NSAllowsArbitraryLoads</key>
        <true/>
    </dict>
```

（方法2）ATSを無効にした上で有効にするドメインを指定する
```objective-c
    <key>NSAppTransportSecurity</key>
    <dict>
        <key>NSAllowsArbitraryLoads</key>
        <true/>
        <key>NSExceptionDomains</key>
        <dict>
            <key>yourdomain.com</key>
            <dict>
                <key>NSIncludesSubdomains</key>
                <true/>
            </dict>
        </dict>
    </dict>
```

####deep-link対応

メディエーション先アドネットワークの広告によってはdeep-linkを使用するものがあります。その場合、以下の設定がされていないと正しく表示されません。info.plistに以下の設定を定義してください。

```objective-c
    <key>LSApplicationQueriesSchemes</key>
        <array>
            <string>fb</string>
            <string>instagram</string>
            <string>tumblr</string>
            <string>twitter</string>
        </array>
    </key>
```

####動画ダウンロードに関して

広告表示の際にネットワークや動画ファイルの容量によってはダウンロードが終了していないため、広告が表示されない場合があります。
こちらの実装方法を参考にして頂き、表示までの時間的余裕の確保と再生準備の判定を行うようにしてください。

---

### お問い合わせ
メディエーションに関してご不明な点などがあればお問い合わせフォームよりご連絡ください。

<a href="https://www.polymorphicads.jp/contact.html" target="_blank">お問い合わせフォーム</a>

※お問い合わせ時には、メディア登録名、ユニットid、SDKバージョンを情報として頂ければ幸いです。

****