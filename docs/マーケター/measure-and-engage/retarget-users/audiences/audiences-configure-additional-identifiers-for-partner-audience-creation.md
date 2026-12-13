---
title: Audiences ｜ パートナー側でのオーディエンス作成に使用する追加識別子の設定
metadata:
  keywords:
    - Audiences
    - Advertisers
    - Developers
    - Premium Feature
    - Marketers
    - Audience Segmentation
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-neama-benhabib
    - Marketers
    - Audience Segmentation
  created_at: '2021-02-14T16:23:45Z'
  edited_at: '2026-11-18T18:31:09Z'
  id: 360017807278
  locale: ja
  section: Audiences
  section_id: 6551336428945
  url: https://support.appsflyer.com/hc/ja/articles/360017807278
---
> **At a glance:** カスタムオーディエンスを広告パートナーに送信するための追加ユーザー識別子を設定します。

<div id="about-additional-identifiers" />

## 追加識別子について

AppsFlyer Audiencesは、<Anchor target="_blank" href="/marketers/ja/docs/audiences-partner-connections">広告パートナー</Anchor>にカスタムオーディエンスを送信するため、以下のデバイス識別子に標準で対応しています。

* **iOS**： IDFA
* **Android（Google Play）：** GAID
* **Android（サードパーティのアプリストア）：** <Anchor target="_blank" href="/marketers/ja/docs/android-oaid-implementation-in-the-sdk">OAID</Anchor>とIMEI

一部の広告パートナーは、追加のユーザー識別子によるカスタムオーディエンスのマッチングにも対応しています。 AppsFlyer SDKまたはS2S-mobile APIで明示的に設定すると、Audiencesでこれらの識別子を使用できます。

追加識別子には電話番号やメールアドレスなどを使用できますが、**SHA256でハッシュ化した場合にのみ利用できます**。  追加識別子の使用には、[追加識別子の利用規約](https://drive.google.com/uc?export=download&id=1zhgHG6aFOxTO51PVbAN3Rseymd2im_Cm)が適用されます。

<div id="next-steps" />

## 次の手順

1. [利用可能な識別子の表](/docs/audiences-configure-additional-identifiers-for-partner-audience-creation#additional-identifiers%E2%80%94parameters-and-formatting)から、使用する追加識別子を必要に応じて選択します。すべての広告パートナーがすべての識別子に対応しているわけではありません。
2. 開発者：以下を参照し、選択した識別子を設定します。
   * [利用可能な識別子の表](/docs/audiences-configure-additional-identifiers-for-partner-audience-creation#additional-identifiers%E2%80%94parameters-and-formatting)に記載されたパラメータと形式の要件
   * [SDK](/docs/audiences-configure-additional-identifiers-for-partner-audience-creation#sdkリファレンスとコード例)と[S2S](/docs/audiences-configure-additional-identifiers-for-partner-audience-creation#s2sリファレンスとコード例)のリファレンスとコード例
3. Audiencesの管理画面で、以下を行います。
   * <Anchor target="_blank" href="/marketers/ja/docs/audiences-user-identifier-policy">アカウント単位のユーザー識別子の共有ポリシー</Anchor>を設定します。
   * 各<Anchor target="_blank" href="/marketers/ja/docs/audiences-guide#manage-connections">パートナー接続</Anchor>でアップロードする識別子を選択します。

<div id="available-identifiers" />

## 利用可能な識別子

以下の表から、1つ以上の識別子を選択して設定できます。

<Accordion title="追加識別子 ｜ パラメータと形式">

<table><tbody><tr><td>識別子</td><td>パラメータ名</td><td>形式</td><td>ハッシュ化前の値の例</td></tr><tr><td>メールアドレス</td><td>email_sha256</td><td><p><strong>SDK v7.0.0以前：</strong></p><ul><li>小文字</li><li>空白なし</li><li>渡す前にクライアント側でSHA256によるハッシュ化が必要</li></ul><p><strong>SDK v7.0.1以降：</strong>プレーンテキスト。 SDKが自動的に正規化・ハッシュ化します。</p></td><td>name@domain.com</td></tr><tr><td>電話番号<br/>（下記の注意を参照）</td><td><p><strong>v7.0.0以前（またはS2S）：</strong>phone_number_sha256</p><p><strong>v7.0.1以降：</strong>phone_number_hashed</p></td><td><p><strong>v7.0.0以前（またはS2S）：</strong></p><ul><li>記号、英字、先頭のゼロは使用不可</li><li>国番号を含める</li><li>SHA256でハッシュ化</li></ul><p><strong>v7.0.1以降：</strong>プレーンテキスト。 SDKが国番号と電話番号を連結し、自動的に正規化・ハッシュ化します。</p></td><td>442070313000</td></tr><tr><td><p>E164形式の電話番号</p><p>（下記の注意を参照）</p></td><td><p><strong>v7.0.0以前（またはS2S）：</strong>phone_number_e164_sha256</p><p><strong>v7.0.1以降：</strong>phone_number_e164_hashed</p></td><td><p><strong>v7.0.0以前（またはS2S）：</strong></p><ul><li>E164形式の電話番号</li><li>SHA256でハッシュ化</li></ul><p><strong>v7.0.1以降：</strong>プレーンテキスト。 SDKが国番号と電話番号を連結し、自動的に正規化・ハッシュ化します。</p></td><td>+442070313000</td></tr><tr><td colspan="4"><p><br /><br /><strong>Note</strong><br /></p><p><strong><span id="h_01HNZNWZ9XSY47T58Z5YR7Q65S"></span>注意</strong></p><p>広告パートナーによって、対応する電話番号の形式が異なります。電話番号を使用する場合は、<em>電話番号</em>と<em>E164形式の電話番号</em>の両方を設定してください。</p></td></tr></tbody></table>

</Accordion>

<div id="sdk-reference-and-code-samples" />

## SDKリファレンスとコード例

SDK経由でAudiencesの識別子を送信する場合：

* ハッシュ化した*メールアドレス*や*電話番号*以外の識別子には、`setAdditionalData`を使用します。
* ハッシュ化した*メールアドレス*の場合：
  * SDK v7.0.1以降：`setUserEmail`を使用します。
  * SDK v7.0.0以前：`setUserEmails`を使用します。
* ハッシュ化した*電話番号*の場合：
  * SDK v7.0.1以降：`setUserPhone`を使用します（推奨）。
  * SDK v7.0.0以前：カスタムデータを指定し、`setAdditionalData`を使用します。

> 📘 **Note**
>
> **注意**
>
> バージョンによる以下の違いに注意してください。
>
> * **メールアドレス：** SDK v7.0.1から、setUserEmails（iOS/Android）は完全に削除され、setUserEmailに置き換わりました。非推奨化ではなく、互換性のない変更です。 v7.0.0以前のアプリでは、引き続きsetUserEmailsを使用してください。 v7.0.1以降のアプリでは、setUserEmailへの切り替えが必要です。使用するコード例を選ぶ前に、実装済みのSDKのバージョンを確認してください。
> * **電話番号：** SDK v7.0.1から、専用のsetUserPhone APIを利用できます。 Advanced Matching用の電話番号識別子を送信する推奨方法です。これは互換性のない変更ではありません。setAdditionalDataも引き続き使用できます。新規実装時やv7.0.1以降へのアップグレード時には、setUserPhoneへの移行を推奨します。 v7.0.0以前にはsetUserPhoneがないため、引き続きsetAdditionalDataを使用する必要があります。

<div id="ios-sdk-configuration" />

## iOS SDKの設定

ハッシュ化した*電話番号*を追加ユーザー識別子に設定するには：

<div id="sdk-v700-and-earlier--setadditionaldata" />

### **SDK v7.0.0以前 ｜ setAdditionalData**

<Tabs>
<Tab title="Objective-C">

```objectivec
NSDictionary *customData = @{
  @"audiences": @{
    @"phone_number_sha256": @"6C91C4C640F6EF0162833260DB4F13DEC0DF2B683092F4DBA7E874BEF1ACEA37",
    @"phone_number_e164_sha256":@"F3D7E96C73FB0DE1B66ACFCE541D7AF758FBD4F3FA3AF0EA4E10110000D3625E"
  }
};
[[AppsFlyerLib shared] setAdditionalData:customData];
```

</Tab>

<Tab title="Swift">

```swift
let customData: Dictionary = [
  "audiences" : [
    "phone_number_sha256":"6C91C4C640F6EF0162833260DB4F13DEC0DF2B683092F4DBA7E874BEF1ACEA37",
    "phone_number_e164_sha256":"F3D7E96C73FB0DE1B66ACFCE541D7AF758FBD4F3FA3AF0EA4E10110000D3625E"
  ]
] 
AppsFlyerLib.shared().customData = customData
```

</Tab>
</Tabs>

> 📘 **Note**
>
> **注意**
>
> 渡す前に、両方の値をSHA-256でハッシュ化する必要があります。

<div id="sdk-v701-and-later--setuserphone-recommended" />

### **SDK v7.0.1以降 ｜ setUserPhone（推奨）**

<div id="method-signature" />

#### メソッドのシグネチャ

```objectivec
- (void)setUserPhone:(NSString *_Nonnull)countryCode
phoneNumber:(NSString *_Nonnull)phoneNumber;
```

<div id="usage-example" />

#### 使用例

<Tabs>
<Tab title="Objective-C">

```objectivec
[[AppsFlyerLib shared] setUserPhone:@"1" phoneNumber:@"(650) 555-1212"];
```

</Tab>

<Tab title="Swift">

```swift
AppsFlyerLib.shared().setUserPhone(countryCode: "1", phoneNumber: "(650) 555-1212")
```

</Tab>
</Tabs>

> 📘 **Note**
>
> **注意**
>
> 国番号と国内電話番号をプレーンテキストで渡してください。国内電話番号には、記号や空白を含められます。 SDKが両方の値を連結し、端末内で正規化・ハッシュ化（SHA-256）します。事前にハッシュ化しないでください。

ハッシュ化した*メールアドレス*を追加ユーザー識別子に設定するには：

<div id="sdk-v700-and-earlier" />

### **SDK v7.0.0以前**

<div id="method-signature-1" />

#### メソッドのシグネチャ

```objectivec
- (void)setUserEmails:(NSArray<NSString *> *_Nullable)userEmails 
withCryptType:(EmailCryptType)type;
```

<div id="usage-example-1" />

#### 使用例

<Tabs>
<Tab title="Objective-C">

```objectivec
NSArray *emails = @[@"name@domain.com"];    
[[AppsFlyerLib shared] setUserEmails:emails withCryptType:EmailCryptTypeSHA256];
```

</Tab>

<Tab title="Swift">

```swift
let emails: Array = ["name@domain.com"]
AppsFlyerLib.shared().setUserEmails(emails, with: EmailCryptTypeSHA256)
```

</Tab>
</Tabs>

<div id="sdk-v701-and-later" />

### **SDK v7.0.1以降**

<div id="method-signature-2" />

#### メソッドのシグネチャ

```objectivec
- (void)setUserEmail:(NSString *_Nonnull)email;
```

<div id="usage-example-2" />

#### 使用例

<Tabs>
<Tab title="Objective-C">

```objectivec
[[AppsFlyerLib shared] setUserEmail:@"name@domain.com"];
```

</Tab>

<Tab title="Swift">

```swift
AppsFlyerLib.shared().setUserEmail("name@domain.com")
```

</Tab>
</Tabs>

> 📘 **Note**
>
> **注意**
>
> メールアドレスをプレーンテキストで渡してください。 SDKが端末内で正規化・ハッシュ化（SHA-256）します。事前にハッシュ化しないでください。 1回の呼び出しで指定できるメールアドレスは1つのみです。setUserEmailを再度呼び出すと、以前の値に追加されるのではなく、その値が上書きされます。

<div id="android-sdk-configuration" />

## Android SDKの設定

ハッシュ化した*電話番号*を追加ユーザー識別子に設定するには：

<div id="sdk-v700-and-earlier--setadditionaldata-1" />

### **SDK v7.0.0以前 ｜ setAdditionalData**

<Tabs>
<Tab title="Java">

```java
HashMap<String, Object> audiences = new HashMap<>();
audiences.put("phone_number_sha256", "6C91C4C640F6EF0162833260DB4F13DEC0DF2B683092F4DBA7E874BEF1ACEA37");
audiences.put("phone_number_e164_sha256", "F3D7E96C73FB0DE1B66ACFCE541D7AF758FBD4F3FA3AF0EA4E10110000D3625E");
HashMap<String, Object> customDataMap = new HashMap<>();
customDataMap.put("audiences", audiences);
AppsFlyerLib.getInstance().setAdditionalData(customDataMap);
```

</Tab>

<Tab title="Kotlin">

```kotlin
val audiences = hashMapOf<String, Any>(
   "phone_number_sha256" to "6C91C4C640F6EF0162833260DB4F13DEC0DF2B683092F4DBA7E874BEF1ACEA37",
   "phone_number_e164_sha256" to "F3D7E96C73FB0DE1B66ACFCE541D7AF758FBD4F3FA3AF0EA4E10110000D3625E"
)
val customDataMap = hashMapOf<String, Any>("audiences" to audiences)
AppsFlyerLib.getInstance().setAdditionalData(customDataMap)
```

</Tab>
</Tabs>

> 📘 **Note**
>
> **注意**
>
> 渡す前に、両方の値をSHA-256でハッシュ化する必要があります。

<div id="sdk-v701-and-later--setuserphone-recommended-1" />

### **SDK v7.0.1以降 ｜ setUserPhone（推奨）**

<div id="method-signature-3" />

#### メソッドのシグネチャ

```java
public abstract void setUserPhone(String countryCode, String phoneNumber);
```

<div id="usage-example-3" />

#### 使用例

<Tabs>
<Tab title="Java">

```java
AppsFlyerLib.getInstance().setUserPhone("1", "(650) 555-1212");
```

</Tab>

<Tab title="Kotlin">

```java
AppsFlyerLib.getInstance().setUserPhone("1", "(650) 555-1212")
```

</Tab>
</Tabs>

> 📘 **Note**
>
> **注意**
>
> 国番号と国内電話番号をプレーンテキストで渡してください。 SDKが両方の値を連結し、端末内で正規化・ハッシュ化（SHA-256）します。事前にハッシュ化しないでください。

ハッシュ化した*メールアドレス*を追加ユーザー識別子に設定するには：

<div id="sdk-v700-and-earlier-1" />

### **SDK v7.0.0以前**

<div id="method-signature-4" />

#### メソッドのシグネチャ

```java
public abstract void setUserEmails(
  AppsFlyerProperties.EmailsCryptType cryptMethod,
  String... emails
);
```

<div id="usage-example-4" />

#### 使用例

<Tabs>
<Tab title="Java">

```java
AppsFlyerLib.getInstance().setUserEmails(
  AppsFlyerProperties.EmailsCryptType.SHA256,
  "name@domain.com",
  "another_name@another_domain.com"
);
```

</Tab>

<Tab title="Kotlin">

```java
AppsFlyerLib.getInstance().setUserEmails(
  AppsFlyerProperties.EmailsCryptType.SHA256,
  "name@domain.com",
  "another_name@another_domain.com"
);
```

</Tab>
</Tabs>

<div id="sdk-v701-and-later-1" />

### **SDK v7.0.1以降**

<div id="method-signature-5" />

#### メソッドのシグネチャ

```java
public abstract void setUserEmail(String email);
```

<div id="usage-example-5" />

#### 使用例

```java
AppsFlyerLib.getInstance().setUserEmail("name@domain.com");
```

> 📘 **Note**
>
> **注意**
>
> v7.0.1以降では、1回の呼び出しで指定できるメールアドレスは1つのみです。複数のメールアドレスには対応していません。setUserEmailを再度呼び出すと、以前の値に追加されるのではなく、その値が上書きされます。

<div id="s2s-reference-and-code-samples" />

## S2Sリファレンスとコード例

<Anchor target="_blank" href="/marketers/ja/docs/server-to-server-events-api-for-mobile-s2s-mobile">S2S</Anchor>経由でAudiencesの識別子を送信する場合は、**すべての識別子（ハッシュ化した***メールアドレス*を含む）に、`custom_data`パラメータを使用します。 1つ以上の識別子を送信できます。

<Accordion title="S2Sによる識別子の送信">

形式：

* ネストされたJSON
* キーの値は`audiences`である必要があります。
* 以下のコード例のように、すべての値を文字列化する必要があります。
* パラメータ名は、上記の[利用可能な識別子の表](/docs/audiences-configure-additional-identifiers-for-partner-audience-creation#additional-identifiers%E2%80%94parameters-and-formatting)と一致させてください。

基本形式：

```json
"custom_data" : { 
      \"audiences\" : { 
          \"parameter_name_a\" : \"hashed_identifer_a\",
          \"parameter_name_a\" : \"hashed_identifer_b\",
          \"parameter_name_c\" : \"hashed_identifer_c\" 
       }
 }
```

ハッシュ化した*電話番号*と*メールアドレス*を設定した例：

```json
"custom_data" : {
     \"audiences\" : { 
         \"phone_number_sha256\" : \"6C91C4C640F6EF0162833260DB4F13DEC0DF2B683092F4DBA7E874BEF1ACEA37\",
         \"phone_number_e164_sha256\" : \"F3D7E96C73FB0DE1B66ACFCE541D7AF758FBD4F3FA3AF0EA4E10110000D3625E\",
         \"email_sha256\"         : \"34D31BE18022626DE6B311D6A76E791176D2691B6EEF406F524D8F56364C187A\"
     }
}
```

</Accordion>

> 📘 **Note**
>
> **関連情報**
>
> * Audiencesのパートナー接続
> * Audiencesのユーザー識別子の共有ポリシー

<div data-zendesk-anchors="background=%E8%BF%BD%E5%8A%A0%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01HNZNWZ9WVH11NG94P5YX5CE0=%E8%BF%BD%E5%8A%A0%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 next-steps=%E6%AC%A1%E3%81%AE%E6%89%8B%E9%A0%86 h_01HNZNWZ9WYWFE1TTS3CWEBS8N=%E6%AC%A1%E3%81%AE%E6%89%8B%E9%A0%86 available-identifiers=%E5%88%A9%E7%94%A8%E5%8F%AF%E8%83%BD%E3%81%AA%E8%AD%98%E5%88%A5%E5%AD%90 h_01HNZNWZ9XG5P67Y8P08JGFWFD=%E5%88%A9%E7%94%A8%E5%8F%AF%E8%83%BD%E3%81%AA%E8%AD%98%E5%88%A5%E5%AD%90 sdk-reference-and-code-samples=sdk%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%E3%81%A8%E3%82%B3%E3%83%BC%E3%83%89%E4%BE%8B h_01HNZNWZ9X0N0D3EF9HJ76EVNJ=sdk%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%E3%81%A8%E3%82%B3%E3%83%BC%E3%83%89%E4%BE%8B ios-sdk-configuration=ios-sdk%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HNZNWZ9XCZFWA7H8BN6J6485=ios-sdk%E3%81%AE%E8%A8%AD%E5%AE%9A sdk-v700-and-earlier-%E2%80%94-setadditionaldata=sdk-v700%E4%BB%A5%E5%89%8D--setadditionaldata h_01KZXZHJZCZ8XNS5Z5JQFGABEJ=sdk-v700%E4%BB%A5%E5%89%8D--setadditionaldata sdk-v701-and-later-%E2%80%94-setuserphone-recommended=sdk-v701%E4%BB%A5%E9%99%8D--setuserphone%E6%8E%A8%E5%A5%A8 h_01KZXZHSF8PCN9A4425217F4YP=sdk-v701%E4%BB%A5%E9%99%8D--setuserphone%E6%8E%A8%E5%A5%A8 method-signature=%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%AE%E3%82%B7%E3%82%B0%E3%83%8D%E3%83%81%E3%83%A3 h_01KZXZF3GX0HSY4BFYX4N4BTHD=%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%AE%E3%82%B7%E3%82%B0%E3%83%8D%E3%83%81%E3%83%A3 usage-example=%E4%BD%BF%E7%94%A8%E4%BE%8B h_01KZXZF3GXN55TJ078CJKMJGSY=%E4%BD%BF%E7%94%A8%E4%BE%8B sdk-v700-and-earlier=sdk-v700%E4%BB%A5%E5%89%8D h_01KZXZJ3MEQPEJ73798RY3S3R9=sdk-v700%E4%BB%A5%E5%89%8D method-signature::a8fd9cf9=%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%AE%E3%82%B7%E3%82%B0%E3%83%8D%E3%83%81%E3%83%A3-1 h_01KZXZF3GX62EV1TTA689CK59F=%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%AE%E3%82%B7%E3%82%B0%E3%83%8D%E3%83%81%E3%83%A3-1 usage-example::5a156aca=%E4%BD%BF%E7%94%A8%E4%BE%8B-1 h_01KZXZF3GXB5VHHYT3SJ60F94V=%E4%BD%BF%E7%94%A8%E4%BE%8B-1 sdk-v701-and-later=sdk-v701%E4%BB%A5%E9%99%8D h_01KZXZJ98R1274HPDM9T4RTYDP=sdk-v701%E4%BB%A5%E9%99%8D method-signature::6246e0dd=%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%AE%E3%82%B7%E3%82%B0%E3%83%8D%E3%83%81%E3%83%A3-2 h_01KZXZF3GX9R7J1VF0ZFMJKN4Q=%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%AE%E3%82%B7%E3%82%B0%E3%83%8D%E3%83%81%E3%83%A3-2 usage-example::b5bfcf61=%E4%BD%BF%E7%94%A8%E4%BE%8B-2 h_01KZXZF3GXQ22XRNRP1H0TX1HG=%E4%BD%BF%E7%94%A8%E4%BE%8B-2 android-sdk-configuration=android-sdk%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HNZNWZ9XAF2K6213ZMMGKQ7T=android-sdk%E3%81%AE%E8%A8%AD%E5%AE%9A sdk-v700-and-earlier-%E2%80%94-setadditionaldata::6dbf5d0c=sdk-v700%E4%BB%A5%E5%89%8D--setadditionaldata-1 h_01KZXZJGMVJQAH5XC1BPJS1DGD=sdk-v700%E4%BB%A5%E5%89%8D--setadditionaldata-1 sdk-v701-and-later-%E2%80%94-setuserphone-recommended::1b63a185=sdk-v701%E4%BB%A5%E9%99%8D--setuserphone%E6%8E%A8%E5%A5%A8-1 h_01KZXZJX109FSKCCRPVAA1W2Y2=sdk-v701%E4%BB%A5%E9%99%8D--setuserphone%E6%8E%A8%E5%A5%A8-1 method-signature::bf39fa28=%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%AE%E3%82%B7%E3%82%B0%E3%83%8D%E3%83%81%E3%83%A3-3 h_01KZXZF3GX3Q6MZX5KXQJSANVK=%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%AE%E3%82%B7%E3%82%B0%E3%83%8D%E3%83%81%E3%83%A3-3 usage-example::1515fa60=%E4%BD%BF%E7%94%A8%E4%BE%8B-3 h_01KZXZF3GXSXDP4BBFWM7WZ74M=%E4%BD%BF%E7%94%A8%E4%BE%8B-3 sdk-v700-and-earlier::5989d839=sdk-v700%E4%BB%A5%E5%89%8D-1 h_01KZXZK2H50HJVZKF65H59XVXY=sdk-v700%E4%BB%A5%E5%89%8D-1 method-signature::9b0b0248=%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%AE%E3%82%B7%E3%82%B0%E3%83%8D%E3%83%81%E3%83%A3-4 h_01KZXZF3GXZXD09H3T922TGM7N=%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%AE%E3%82%B7%E3%82%B0%E3%83%8D%E3%83%81%E3%83%A3-4 usage-example::2bb38341=%E4%BD%BF%E7%94%A8%E4%BE%8B-4 h_01KZXZF3GXB7V1YK1584H0NW1G=%E4%BD%BF%E7%94%A8%E4%BE%8B-4 sdk-v701-and-later::16b1fdb1=sdk-v701%E4%BB%A5%E9%99%8D-1 h_01KZXZK8EXXVDY8P4TR2418FXH=sdk-v701%E4%BB%A5%E9%99%8D-1 method-signature::852458c4=%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%AE%E3%82%B7%E3%82%B0%E3%83%8D%E3%83%81%E3%83%A3-5 h_01KZXZF3GXX4S3P8SE4SBY6WZ2=%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%AE%E3%82%B7%E3%82%B0%E3%83%8D%E3%83%81%E3%83%A3-5 usage-example::11baa27a=%E4%BD%BF%E7%94%A8%E4%BE%8B-5 h_01KZXZF3GXM9Q0MQNX2ASEZ2BJ=%E4%BD%BF%E7%94%A8%E4%BE%8B-5 s2s-reference-and-code-samples=s2s%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%E3%81%A8%E3%82%B3%E3%83%BC%E3%83%89%E4%BE%8B h_01HNZNWZ9XKM53TJ9Z0FHWGCYC=s2s%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%E3%81%A8%E3%82%B3%E3%83%BC%E3%83%89%E4%BE%8B" />
