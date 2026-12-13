---
title: 受众共享 - 配置广告平台受众匹配所需的额外标识符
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
  edited_at: '2026-11-29T08:58:58Z'
  id: 360017807278
  locale: zh-cn
  section: Audiences
  section_id: 6551336428945
  url: https://support.appsflyer.com/hc/zh-cn/articles/360017807278
---
> **At a glance:** 向广告投放渠道发送自定义人群包时，您可以额外配置其他的用户标识符。

<div id="about-additional-identifiers" />

## 其他相关标识符简介

AppsFlyer 受众自动支持使用以下设备标识符向<Anchor target="_blank" href="/marketers/zh/docs/audiences-partner-connections">广告渠道</Anchor>发送自定义人群包：

* **iOS**：IDFA
* **Android (Google Play)：** GAID
* **Android（第三方应用商店）：** <Anchor target="_blank" href="/marketers/zh/docs/android-oaid-implementation-in-the-sdk">OAID</Anchor> 和 IMEI

部分渠道还支持根据额外配置的用户标识符进行自定义的人群匹配。如果您通过 AppsFlyer SDK 或 S2S-mobile API 专门配置了这些标识符，就可以在受众功能中使用。

此类额外标识符可包括电话号码和邮箱地址，但<strong>只有在经过 SHA256 哈希处理后才能使用。</strong>使用此类额外标识符时，您还需要遵守[额外标识符的使用条款](https://drive.google.com/uc?export=download&id=1zhgHG6aFOxTO51PVbAN3Rseymd2im_Cm)。

<div id="next-steps" />

## 下一步

1. 如需使用其他标识符，请从[可用标识符表](/docs/audiences-configure-additional-identifiers-for-partner-audience-creation#additional-identifiers%E2%80%94parameters-and-formatting)中选择您要使用的标识符（如有）。请注意：并非所有广告渠道都支持全部标识符。
2. 开发者—使用以下内容配置所选标识符：
   * 请参阅[可用标识符表](/docs/audiences-configure-additional-identifiers-for-partner-audience-creation#additional-identifiers%E2%80%94parameters-and-formatting)中的参数和格式要求
   * [SDK](/docs/audiences-configure-additional-identifiers-for-partner-audience-creation#sdk参考说明和代码示例) 和 [S2S](/docs/audiences-configure-additional-identifiers-for-partner-audience-creation#s2s-参考和代码示例) 的参考文档和代码示例
3. 在受众数据面板中完成以下操作：
   * 设置<Anchor target="_blank" href="/marketers/zh/docs/audiences-user-identifier-policy">账户级用户标识符政策</Anchor>
   * 在每个<Anchor target="_blank" href="/marketers/zh/docs/audiences-guide#manage-connections">渠道连接</Anchor>中，选择要上传的标识符

<div id="available-identifiers" />

## 可用标识符

您可以配置一个或多个标识符。具体的可用标识符请见下表。

<Accordion title="额外标识符 — 参数和格式">

<table><tbody><tr><td>标识符</td><td>参数名称</td><td>格式</td><td>示例值（加密前）</td></tr><tr><td>邮箱地址</td><td>email_sha256</td><td><p><strong>SDK v7.0.0 及更早版本：</strong></p><ul><li>小写</li><li>无空格</li><li>传入前在客户端进行哈希处理（SHA256）</li></ul><p><strong>SDK v7.0.1 及更高版本：</strong>明文。 SDK 会自动进行规范化处理和哈希处理。</p></td><td></td></tr><tr><td>电话号码<br/>（见下文说明）</td><td><p><strong>v7.0.0 及更早版本（或 S2S）：</strong>phone_number_sha256</p><p><strong>v7.0.1 及更高版本：</strong>phone_number_hashed</p></td><td><p><strong>v7.0.0 及更早版本（或 S2S）：</strong></p><ul><li>无符号、字母，不能以零开头</li><li>须包含国家代码</li><li>须经过 SHA256 加密</li></ul><p><strong>v7.0.1 及更高版本：</strong>明文。 SDK 会自动拼接国家/地区代码和电话号码，然后进行规范化处理和哈希处理。</p></td><td></td></tr><tr><td><p>电话号码 E164</p><p>（见表格下方注释）</p></td><td><p><strong>v7.0.0 及更早版本（或 S2S）：</strong>phone_number_e164_sha256</p><p><strong>v7.0.1 及更高版本：</strong>phone_number_e164_hashed</p></td><td><p><strong>v7.0.0 及更早版本（或 S2S）：</strong></p><ul><li>E164电话号码</li><li>已进行 SHA256 加密</li></ul><p><strong>v7.0.1 及更高版本：</strong>明文。 SDK 会自动拼接国家/地区代码和电话号码，然后进行规范化和哈希处理。</p></td><td></td></tr><tr><td colspan="4"><p><br /><br /><strong>Note</strong><br /></p><p><strong>注意</strong></p><p>各个渠道支持的电话号码格式有所不同。因此，如果您选择使用电话号码，请同时配置这两个标识符：<em>电话号码</em>和<em>电话号码 E164。</em></p></td></tr></tbody></table>

</Accordion>

<div id="sdk-reference-and-code-samples" />

## SDK参考说明和代码示例

通过 SDK 发送标识符用于受众时，请注意以下事项：

* 对于已进行哈希处理的*邮箱地址*或*电话号码*以外的标识符，请使用 `setAdditionalData`。
* 如需发送已进行哈希处理的*邮箱地址*：
  * SDK v7.0.1 及更高版本：使用 `setUserEmail`。
  * SDK v7.0.0 及更早版本：使用 `setUserEmails`。
* 如需发送已进行哈希处理的*电话号码*：
  * SDK v7.0.1 及更高版本：使用 `setUserPhone`（推荐）。
  * SDK v7.0.0 及更早版本：使用 `setAdditionalData` 并传入自定义数据。

> 📘 **Note**
>
> **注意**
>
> 请注意以下因版本不同而存在的差异：
>
> * **邮箱地址：** 从 SDK v7.0.1 起，setUserEmails（iOS/Android）已完全移除，并由 setUserEmail 取代。这是一个不兼容性变更，而非弃用。使用 v7.0.0 及更早版本的应用必须继续使用 setUserEmails。使用 v7.0.1 及更高版本的应用必须改用 setUserEmail。选择参考哪个示例之前，请先检查您已对接的 SDK 版本。
> * **电话号码：** 从 SDK v7.0.1 起，提供专用的 setUserPhone API。建议使用该 API 来发送用于高级匹配的电话号码标识符。这不是不兼容变更：setAdditionalData 仍可使用。对于新对接的客户，以及升级到 v7.0.1 或更高版本的客户，我们建议改用 setUserPhone。使用 v7.0.0 及更早版本的应用必须继续使用 setAdditionalData，因为这些 SDK 版本不包含 setUserPhone。

<div id="ios-sdk-configuration" />

## iOS SDK 配置

如需将已进行哈希处理的*电话号码*设置为额外的用户标识符：

<div id="sdk-v700-and-earlier--setadditionaldata" />

### **SDK v7.0.0 及更早版本 — setAdditionalData**

<Tabs>
<Tab title="Objective-C">

```objectivec
NSDictionary *customData = @{
  @"受众": @{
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
  "受众" : [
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
> 传入前，必须先对这两项数据（SHA-256）进行哈希处理。

<div id="sdk-v701-and-later--setuserphone-recommended" />

### **SDK v7.0.1 及更高版本 — setUserPhone（推荐）**

<div id="method-signature" />

#### 方法签名

```objectivec
- (void)setUserPhone:(NSString *_Nonnull)countryCode
phoneNumber:(NSString *_Nonnull)phoneNumber;
```

<div id="usage-example" />

#### 用法示例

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
> 以明文形式传入国家/地区拨号代码和本地号码。本地号码中可以包含符号和空格。 SDK 会在本地拼接、标准化这价值两个值，并对其进行哈希处理（SHA-256）。请勿预先进行哈希处理。

如需将已进行哈希处理的 *邮箱地址*设置为额外的用户标识符：

<div id="sdk-v700-and-earlier" />

### **SDK v7.0.0 及更早版本**

<div id="method-signature-1" />

#### 方法签名

```objectivec
- (void)setUserEmails:(NSArray<NSString *> *_Nullable)userEmails 
withCryptType:(EmailCryptType)type;
```

<div id="usage-example-1" />

#### 用法示例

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

### **SDK v7.0.1 及更高版本**

<div id="method-signature-2" />

#### 方法签名

```objectivec
- (void)setUserEmail:(NSString *_Nonnull)email;
```

<div id="usage-example-2" />

#### 用法示例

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
> 请传入明文电子邮箱地址。 SDK 会在本地对其进行标准化和哈希处理（SHA-256）。请勿预先进行哈希处理。每次调用仅接受一个电子邮箱地址：再次调用 setUserEmail 会覆盖此前设置的值，而不是新增一个值。

<div id="android-sdk-configuration" />

## Android SDK 配置

如需将已进行哈希处理的 *电话号码*设置为额外的用户标识符：

<div id="sdk-v700-and-earlier--setadditionaldata-1" />

### **SDK v7.0.0 及更早版本 — setAdditionalData**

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
> 传入这两个值之前，必须先对其进行哈希处理（SHA-256）。

<div id="sdk-v701-and-later--setuserphone-recommended-1" />

### **SDK v7.0.1 及更高版本 — setUserPhone（推荐）**

<div id="method-signature-3" />

#### 方法签名

```java
public abstract void setUserPhone(String countryCode, String phoneNumber);
```

<div id="usage-example-3" />

#### 用法示例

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
> 请以明文形式传入国家/地区拨号代码和本地号码。 SDK 会在本地拼接、标准化这两个值，并对其进行哈希处理（SHA-256）。请勿预先进行哈希处理。

如需将已进行哈希处理的*电子邮箱地址*设置为额外的用户标识符：

<div id="sdk-v700-and-earlier-1" />

### **SDK v7.0.0 及更早版本**

<div id="method-signature-4" />

#### 方法签名

```java
public abstract void setUserEmails(
  AppsFlyerProperties.EmailsCryptType cryptMethod,
  String... emails
);
```

<div id="usage-example-4" />

#### 用法示例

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

### **SDK v7.0.1 及更高版本**

<div id="method-signature-5" />

#### 方法签名

```java
public abstract void setUserEmail(String email);
```

<div id="usage-example-5" />

#### 用法示例

```java
AppsFlyerLib.getInstance().setUserEmail("name@domain.com");
```

> 📘 **Note**
>
> **注意**
>
> 在 v7.0.1 及更高版本中，每次调用仅接受一个 email 地址。不支持设置多个 email 地址：再次调用 setUserEmail 会覆盖之前设置的值，而不是新增一个地址。

<div id="s2s-reference-and-code-samples" />

## S2S 参考和代码示例

通过 <Anchor target="_blank" href="/marketers/zh/docs/server-to-server-events-api-for-mobile-s2s-mobile">S2S</Anchor> 发送受众标识符时，请使用 `custom_data` 参数发送**所有标识符（包括已进行哈希处理的*电子邮箱地址***）。您可以发送一个或多个标识符。

<Accordion title="通过 S2S 发送标识符">

格式：

* 嵌套 JSON
* 键值必须为 `audiences`
* 所有值都必须转换为字符串，如以下代码示例所示
* 参数名称必须与上文[可用标识符表](/docs/audiences-configure-additional-identifiers-for-partner-audience-creation#additional-identifiers%E2%80%94parameters-and-formatting)中所列的名称一致

通用格式：

```json
"custom_data" : { 
      \"audiences\" : { 
          \"parameter_name_a\" : \"hashed_identifer_a\",
          \"parameter_name_a\" : \"hashed_identifer_b\",
          \"parameter_name_c\" : \"hashed_identifer_c\" 
       }
 }
```

已进行哈希处理的 *电话号码*和 *电子邮箱地址*示例：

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
> **另请参阅**
>
> * 受众共享渠道连接
> * 受众用户标识符政策

<div data-zendesk-anchors="background=%E5%85%B6%E4%BB%96%E7%9B%B8%E5%85%B3%E6%A0%87%E8%AF%86%E7%AC%A6%E7%AE%80%E4%BB%8B h_01HNZNWZ9WVH11NG94P5YX5CE0=%E5%85%B6%E4%BB%96%E7%9B%B8%E5%85%B3%E6%A0%87%E8%AF%86%E7%AC%A6%E7%AE%80%E4%BB%8B next-steps=%E4%B8%8B%E4%B8%80%E6%AD%A5 h_01HNZNWZ9WYWFE1TTS3CWEBS8N=%E4%B8%8B%E4%B8%80%E6%AD%A5 available-identifiers=%E5%8F%AF%E7%94%A8%E6%A0%87%E8%AF%86%E7%AC%A6 h_01HNZNWZ9XG5P67Y8P08JGFWFD=%E5%8F%AF%E7%94%A8%E6%A0%87%E8%AF%86%E7%AC%A6 sdk-reference-and-code-samples=sdk%E5%8F%82%E8%80%83%E8%AF%B4%E6%98%8E%E5%92%8C%E4%BB%A3%E7%A0%81%E7%A4%BA%E4%BE%8B h_01HNZNWZ9X0N0D3EF9HJ76EVNJ=sdk%E5%8F%82%E8%80%83%E8%AF%B4%E6%98%8E%E5%92%8C%E4%BB%A3%E7%A0%81%E7%A4%BA%E4%BE%8B ios-sdk-configuration=ios-sdk-%E9%85%8D%E7%BD%AE h_01HNZNWZ9XCZFWA7H8BN6J6485=ios-sdk-%E9%85%8D%E7%BD%AE sdk-v700-and-earlier-%E2%80%94-setadditionaldata=sdk-v700-%E5%8F%8A%E6%9B%B4%E6%97%A9%E7%89%88%E6%9C%AC--setadditionaldata h_01KZXZHJZCZ8XNS5Z5JQFGABEJ=sdk-v700-%E5%8F%8A%E6%9B%B4%E6%97%A9%E7%89%88%E6%9C%AC--setadditionaldata sdk-v701-and-later-%E2%80%94-setuserphone-recommended=sdk-v701-%E5%8F%8A%E6%9B%B4%E9%AB%98%E7%89%88%E6%9C%AC--setuserphone%E6%8E%A8%E8%8D%90 h_01KZXZHSF8PCN9A4425217F4YP=sdk-v701-%E5%8F%8A%E6%9B%B4%E9%AB%98%E7%89%88%E6%9C%AC--setuserphone%E6%8E%A8%E8%8D%90 method-signature=%E6%96%B9%E6%B3%95%E7%AD%BE%E5%90%8D h_01KZXZF3GX0HSY4BFYX4N4BTHD=%E6%96%B9%E6%B3%95%E7%AD%BE%E5%90%8D usage-example=%E7%94%A8%E6%B3%95%E7%A4%BA%E4%BE%8B h_01KZXZF3GXN55TJ078CJKMJGSY=%E7%94%A8%E6%B3%95%E7%A4%BA%E4%BE%8B sdk-v700-and-earlier=sdk-v700-%E5%8F%8A%E6%9B%B4%E6%97%A9%E7%89%88%E6%9C%AC h_01KZXZJ3MEQPEJ73798RY3S3R9=sdk-v700-%E5%8F%8A%E6%9B%B4%E6%97%A9%E7%89%88%E6%9C%AC method-signature::a8fd9cf9=%E6%96%B9%E6%B3%95%E7%AD%BE%E5%90%8D-1 h_01KZXZF3GX62EV1TTA689CK59F=%E6%96%B9%E6%B3%95%E7%AD%BE%E5%90%8D-1 usage-example::5a156aca=%E7%94%A8%E6%B3%95%E7%A4%BA%E4%BE%8B-1 h_01KZXZF3GXB5VHHYT3SJ60F94V=%E7%94%A8%E6%B3%95%E7%A4%BA%E4%BE%8B-1 sdk-v701-and-later=sdk-v701-%E5%8F%8A%E6%9B%B4%E9%AB%98%E7%89%88%E6%9C%AC h_01KZXZJ98R1274HPDM9T4RTYDP=sdk-v701-%E5%8F%8A%E6%9B%B4%E9%AB%98%E7%89%88%E6%9C%AC method-signature::6246e0dd=%E6%96%B9%E6%B3%95%E7%AD%BE%E5%90%8D-2 h_01KZXZF3GX9R7J1VF0ZFMJKN4Q=%E6%96%B9%E6%B3%95%E7%AD%BE%E5%90%8D-2 usage-example::b5bfcf61=%E7%94%A8%E6%B3%95%E7%A4%BA%E4%BE%8B-2 h_01KZXZF3GXQ22XRNRP1H0TX1HG=%E7%94%A8%E6%B3%95%E7%A4%BA%E4%BE%8B-2 android-sdk-configuration=android-sdk-%E9%85%8D%E7%BD%AE h_01HNZNWZ9XAF2K6213ZMMGKQ7T=android-sdk-%E9%85%8D%E7%BD%AE sdk-v700-and-earlier-%E2%80%94-setadditionaldata::6dbf5d0c=sdk-v700-%E5%8F%8A%E6%9B%B4%E6%97%A9%E7%89%88%E6%9C%AC--setadditionaldata-1 h_01KZXZJGMVJQAH5XC1BPJS1DGD=sdk-v700-%E5%8F%8A%E6%9B%B4%E6%97%A9%E7%89%88%E6%9C%AC--setadditionaldata-1 sdk-v701-and-later-%E2%80%94-setuserphone-recommended::1b63a185=sdk-v701-%E5%8F%8A%E6%9B%B4%E9%AB%98%E7%89%88%E6%9C%AC--setuserphone%E6%8E%A8%E8%8D%90-1 h_01KZXZJX109FSKCCRPVAA1W2Y2=sdk-v701-%E5%8F%8A%E6%9B%B4%E9%AB%98%E7%89%88%E6%9C%AC--setuserphone%E6%8E%A8%E8%8D%90-1 method-signature::bf39fa28=%E6%96%B9%E6%B3%95%E7%AD%BE%E5%90%8D-3 h_01KZXZF3GX3Q6MZX5KXQJSANVK=%E6%96%B9%E6%B3%95%E7%AD%BE%E5%90%8D-3 usage-example::1515fa60=%E7%94%A8%E6%B3%95%E7%A4%BA%E4%BE%8B-3 h_01KZXZF3GXSXDP4BBFWM7WZ74M=%E7%94%A8%E6%B3%95%E7%A4%BA%E4%BE%8B-3 sdk-v700-and-earlier::5989d839=sdk-v700-%E5%8F%8A%E6%9B%B4%E6%97%A9%E7%89%88%E6%9C%AC-1 h_01KZXZK2H50HJVZKF65H59XVXY=sdk-v700-%E5%8F%8A%E6%9B%B4%E6%97%A9%E7%89%88%E6%9C%AC-1 method-signature::9b0b0248=%E6%96%B9%E6%B3%95%E7%AD%BE%E5%90%8D-4 h_01KZXZF3GXZXD09H3T922TGM7N=%E6%96%B9%E6%B3%95%E7%AD%BE%E5%90%8D-4 usage-example::2bb38341=%E7%94%A8%E6%B3%95%E7%A4%BA%E4%BE%8B-4 h_01KZXZF3GXB7V1YK1584H0NW1G=%E7%94%A8%E6%B3%95%E7%A4%BA%E4%BE%8B-4 sdk-v701-and-later::16b1fdb1=sdk-v701-%E5%8F%8A%E6%9B%B4%E9%AB%98%E7%89%88%E6%9C%AC-1 h_01KZXZK8EXXVDY8P4TR2418FXH=sdk-v701-%E5%8F%8A%E6%9B%B4%E9%AB%98%E7%89%88%E6%9C%AC-1 method-signature::852458c4=%E6%96%B9%E6%B3%95%E7%AD%BE%E5%90%8D-5 h_01KZXZF3GXX4S3P8SE4SBY6WZ2=%E6%96%B9%E6%B3%95%E7%AD%BE%E5%90%8D-5 usage-example::11baa27a=%E7%94%A8%E6%B3%95%E7%A4%BA%E4%BE%8B-5 h_01KZXZF3GXM9Q0MQNX2ASEZ2BJ=%E7%94%A8%E6%B3%95%E7%A4%BA%E4%BE%8B-5 s2s-reference-and-code-samples=s2s-%E5%8F%82%E8%80%83%E5%92%8C%E4%BB%A3%E7%A0%81%E7%A4%BA%E4%BE%8B h_01HNZNWZ9XKM53TJ9Z0FHWGCYC=s2s-%E5%8F%82%E8%80%83%E5%92%8C%E4%BB%A3%E7%A0%81%E7%A4%BA%E4%BE%8B" />
