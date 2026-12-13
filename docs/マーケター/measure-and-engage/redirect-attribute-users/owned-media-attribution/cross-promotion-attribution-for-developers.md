---
title: 開発者向けクロスプロモーション計測
metadata:
  keywords:
    - tracking
    - Cross Promotion
    - cross-promotion
    - Developers
    - Marketers
    - OneLink
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-asaf-mashiah
    - Marketers
    - OneLink
  created_at: '2021-11-09T09:21:34Z'
  edited_at: '2026-11-26T15:00:29Z'
  id: 4410480466065
  locale: ja
  section: Owned media attribution
  section_id: 6551214397585
  url: https://support.appsflyer.com/hc/ja/articles/4410480466065
---
> **At a glance:** AppsFlyer SDKにコードを追加して、クロスプロモーションを計測できるようにします。

<div id="implementing-cross-promotion-attribution-in-the-sdk" />

## SDKでのクロスプロモーション計測の実装

> 📘 **Note**
>
> **注意**
>
> 通常のモバイル広告をクリックすると、リンク先のURLが開きます。クロスプロモーション用のモバイル広告にはリンクがなく、クリックするとAppsFlyer SDKの***logAndOpenStore***メソッドが呼び出されます。

クロスプロモーションのクリックとインプレッションは、以下で説明する別々のAPI呼び出しで計測します。どちらのAPI呼び出しにも、用途に応じた任意のキーと値の組み合わせをマップとして渡せます。

例えば、このマップでクリックのルックバック期間のほか、広告IDや広告セットなどのパラメータを指定できます。インセンティブ付きキャンペーンとして指定することもできます。詳細は、AppsFlyerの計測リンクパラメータの説明を参照してください。

APIメソッドに渡せる標準パラメータの一覧は、<Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters">AppsFlyerの計測リンクパラメータ</Anchor>を参照してください。

宣伝対象のアプリが初めて起動したときに、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/conversion-data-android">Android</Anchor>版または<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/conversion-data-ios">iOS</Anchor>版SDKのコンバージョンデータAPIを使って、元のパラメータをすべて取得できます。

<div id="attribute-cross-promotion-clicks" />

### クロスプロモーションのクリック計測

次のコードを使うと、クリックを計測し、アプリストアで対象アプリのページを開けます。このコードは、計測リンクを生成し、そのリンクにデバイスの広告IDを追加します。

<Tabs>
<Tab title="Android">

```java
String campaign = "Cross Promo Campaign";
Map<String, String> parameters = new HashMap();
parameters.put("af_sub1", "val");
parameters.put("custom_param", "val2");
CrossPromotionHelper.logAndOpenStore(this, "com.mygosoftware.android.loginbox", campaign, parameters);
```

</Tab>

<Tab title="iOS">

iOSでは、StoreKitコンポーネントを使って、アプリ内でApp Storeを開けます。次のコード例では、StoreKitのクラスを使ってストアを開き、クラスが正しく初期化されたことを確認する方法を示します。詳しくは、<Anchor target="_blank" href="https://developer.apple.com/reference/storekit/skstoreproductviewcontroller">StoreKitのドキュメント</Anchor>を参照してください。

```objectivec
static NSString *const kCrossPromotedAppId = @"123456789";
static NSString *const kCrossPromotedCampaign = @"test campaign";
- (void) crossPromotion {
  NSDictionary *parameters = @{@"af_sub1": @"val", @"custom_param": @"val2" };
  [AppsFlyerCrossPromotionHelper logAndOpenStore:kCrossPromotedAppId
               campaign:kCrossPromotedCampaign
               parameters:parameters
               openStore:^(NSURLSession *urlSession, NSURL *clickURL)
  {
  NSURLSessionDataTask *dataTask;
  dataTask = [urlSession dataTaskWithURL:clickURL
             completionHandler:^(NSData * _Nullable data,
                       NSURLResponse * _Nullable response,
                       NSError * _Nullable error)
    {
      if (error) {
        NSLog(@"AppsFlyer crossPromotionViewed Connection failed! Error - %@",[error localizedDescription]);
      }
      else
      {
         if (NSClassFromString(@"SKStoreProductViewController") == nil) {
           NSString *iTunesLink = [linkGenerator generateLink];
             [[UIApplication sharedApplication] openURL:[NSURL URLWithString:iTunesLink] options:@{} completionHandler:^(BOOL success) {
                 NSLog(@"AppsFlyer openAppStoreForAppID completionHandler result %d",success);
               }];
             }
           }
         }];
    [dataTask resume];
     if (NSClassFromString(@"SKStoreProductViewController") != nil) {
       [self openStoreKit:kCrossPromotedAppId viewController:self];
     }
  }];
}

- (void) openStoreKit:(NSString*) appID
   viewController: (UIViewController*) viewController
{
    SKStoreProductViewController *storeController = [[ SKStoreProductViewController alloc ] init ];
  NSDictionary *productParameters = @{ SKStoreProductParameterITunesItemIdentifier : appID };
  [ storeController loadProductWithParameters: productParameters completionBlock:^( BOOL result, NSError *error )
  {
    if ( result )
    {
      [viewController presentViewController:storeController animated:YES completion:nil];
    }

  }];
```

</Tab>

<Tab title="Unity - Android">

```csharp
Dictionary<string,string> parameters = new Dictionary<string,string>();
parameters.Add("af_sub1","val");
parameters.Add("custom_param","val2");
AppsFlyer.attributeAndOpenStore("com.mygosoftware.android.loginbox","test campaign",parameters);
```

Androidでは、このメソッドを呼び出すとGoogle Playストアが開き、該当するアプリのページに移動します。

</Tab>

<Tab title="Unity - iOS">

```csharp
Dictionary<string,string> parameters = new Dictionary<string,string>();
parameters.Add("af_sub1","val");
parameters.Add("custom_param","val2")
AppsFlyer.attributeAndOpenStore("123456789","test campaign",parameters);
```

iOSでは、計測リンクが生成され、`onOpenStoreLinkGenerated`メソッド（`IAppsFlyerUserInvite`インターフェース）に返されます。

</Tab>
</Tabs>

> 📘 **Note**
>
> **注意**
>
> 生成されたリンクには、<Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters#計測リンクのパラメータ">計測リンクパラメータ</Anchor>の一覧から任意のパラメータを追加できます。

<div id="attribute-cross-promotion-impressions" />

### クロスプロモーションのインプレッション計測

インプレッションを計測するには、次のAPIを呼び出します。宣伝対象のアプリのIDは、AppsFlyer管理画面に表示されているとおりに指定してください。

<Tabs>
<Tab title="Java">

```java
String appID = "com.app";
String campaign = "Cross Promo Campaign";
Map<String, String> parameters = new HashMap();
parameters.put("af_sub1", "val");
parameters.put("custom_param", "val2");
CrossPromotionHelper.logCrossPromoteImpression(this, appID, campaign, parameters);
```

</Tab>

<Tab title="Kotlin">

```kotlin
val appID = "com.app"
val campaign = "Cross Promo Campaign"
val parameters = HashMap<String, String>()
parameters.put("af_sub1", "val")
parameters.put("custom_param", "val2")
CrossPromotionHelper.logCrossPromoteImpression(
    this,
    appID,
    campaign,
    parameters
)
```

</Tab>

<Tab title="Objective C">

```objectivec
static NSString *const kCrossPromotedAppId = @"123456789";
static NSString *const kCrossPromotedCampaign = @"test campaign";
/*...*/
- (void)viewDidLoad {
  [super viewDidLoad];
    NSDictionary *kCrossPromotedParameters = @{@"af_sub1": @"val", @"custom_param": @"val2" };
    /* generate impression for cross-promotion */
     [AppsFlyerCrossPromotionHelper logCrossPromoteImpression:kCrossPromotedAppId
                       campaign:kCrossPromotedCampaign parameters:kCrossPromotedParameters];
 }
```

</Tab>

<Tab title="Swift">

```swift
var appID = "com.app"
var campaign = "Cross Promo Campaign"
var parameters = [String : String]()
parameters["af_sub1"] = "val"
parameters["custom_param"] = "val2"
AppsFlyerCrossPromotionHelper.logCrossPromoteImpression(appID, campaign: campaign, parameters: parameters)
```

</Tab>

<Tab title="Unity">

```csharp
AppsFlyer.recordCrossPromoteImpression(string promotedAppID, string campaign);
```

</Tab>
</Tabs>

<div id="attribute-cross-promotion-with-non-native-platforms" />

### 非ネイティブプラットフォームでのクロスプロモーション計測

現時点で、クロスプロモーション計測用のAPIは、AndroidおよびiOSのネイティブSDKとUnityでのみ利用できます。一方、<strong>非ネイティブプラットフォームでも、同様にクロスプロモーションを計測できます。</strong>対象には、Adobe AIR、Cordova、Xamarin、React Native、Marmaladeなどが含まれます。

**計測するには、ユーザーがクロスプロモーション広告をクリックしたときに呼び出される計測リンクを作成します**。リンクには、メディアソース名の***af\_cross\_promotion***と、広告掲載元アプリのサイトIDを必ず含めてください。

クロスプロモーションのクリック計測用URLの形式

```http
https://{PREFIX}.app.appsflyersdk.com/{PROMOTED APP ID}?pid=af_cross_promotion&
af_siteid={SOURCE APP NAME}
```

クロスプロモーションのインプレッション計測用URLの形式

```http
https://impression.appsflyer.com/{PROMOTED APP ID}?pid=af_cross_promotion&
af_siteid={SOURCE APP NAME}
```

<div data-zendesk-anchors="implementing-crosspromotion-attribution-in-the-sdk=sdk%E3%81%A7%E3%81%AE%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%AD%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E8%A8%88%E6%B8%AC%E3%81%AE%E5%AE%9F%E8%A3%85 h_01HBDHCWSEPQFTYPXGZG2Y770S=sdk%E3%81%A7%E3%81%AE%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%AD%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E8%A8%88%E6%B8%AC%E3%81%AE%E5%AE%9F%E8%A3%85 attribute-crosspromotion-clicks=%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%AD%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E8%A8%88%E6%B8%AC h_01HBDHCWSEB2709HGSKDR78J36=%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%AD%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E8%A8%88%E6%B8%AC attribute-crosspromotion-impressions=%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%AD%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%97%E3%83%AC%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E8%A8%88%E6%B8%AC h_01HBDHCWSE5CVWP7AMJ533S7DG=%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%AD%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%97%E3%83%AC%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E8%A8%88%E6%B8%AC attribute-crosspromotion-with-nonnative-platforms=%E9%9D%9E%E3%83%8D%E3%82%A4%E3%83%86%E3%82%A3%E3%83%96%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%81%A7%E3%81%AE%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%AD%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E8%A8%88%E6%B8%AC h_01HBDHCWSEKH16WSW0ANYFFH7A=%E9%9D%9E%E3%83%8D%E3%82%A4%E3%83%86%E3%82%A3%E3%83%96%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%81%A7%E3%81%AE%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%AD%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E8%A8%88%E6%B8%AC" />
