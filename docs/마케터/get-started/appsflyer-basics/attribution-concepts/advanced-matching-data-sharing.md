---
title: 고급 매칭 데이터 공유
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2026-06-18T14:23:54Z'
  edited_at: '2026-11-05T14:03:55Z'
  id: 47876839961489
  locale: ko
  section: Attribution concepts
  section_id: 6551394235409
  url: https://support.appsflyer.com/hc/ko/articles/47876839961489
---
> **At a glance:** 고급 매칭 데이터 공유를 사용하면 이메일이나 전화번호와 같은 해시 처리된 사용자 식별자를 앱스플라이어에서 지정된 광고 네트워크로 전송할 수 있어, 파트너사는 디바이스 ID 없이도 이벤트를 광고 참여에 기여할 수 있습니다.

<div id="about-advanced-matching-data-sharing" />

## 고급 매칭 데이터 공유 소개

디바이스 식별자의 활용이 점차 제한됨에 따라, 광고 네트워크는 광고 참여를 매칭하기 위해 퍼스트 파티 데이터에 점점 더 의존하고 있습니다. 고급 매칭 데이터 공유는 프라이버시를 준수하는 형식으로 지원되는 파트너사에 해시된 식별자를 전송하여 이러한 공백을 해결합니다.

이 기능은 선택 사항이며 파트너별로 구성됩니다. 지원되는 네트워크에서 이 기능을 활성화하면, 앱스플라이어는 설치, 리인게이지먼트 및 인앱 이벤트 발생 시 이벤트 데이터와 함께 해시된 식별자를 전송합니다.

> 🚧 **Important**
>
> 모든 식별자는 SDK를 통해 온디바이스에서 처리하거나 S2S API를 통해 서버 사이드에서 처리하여, 앱스플라이어로 전송되기 전에 반드시 SHA-256으로 해시되어야 합니다. 평문 데이터는 절대로 수신, 저장 또는 전송되지 않으며, 유효성 검증에 실패한 모든 값은 수집 단계에서 즉시 폐기됩니다.

<div id="supported-partners" />

### 지원되는 파트너

고급 매칭 데이터 공유는 다음 네트워크에서 지원됩니다:

| 파트너 | 파트너 ID(PID) | 지원되는 고급 매칭 필드 |
| --- | --- | --- |
| Google | googleads\_int | 해시된 이메일, 해시된 전화번호 |
| Meta | facebook\_int | 해시된 이메일, 해시된 전화번호, 해시된 이름, 해시된 성 |
| Meta | metweb\_int | 해시된 이메일, 해시된 전화번호, 해시된 이름, 해시된 성, FB 로그인 ID |
| Moloco | moloco\_int | 해시된 이메일, 해시된 전화번호, 해시된 이름, 해시된 성 |
| ChatGpt Ads | openai\_int | 해시된 이메일, 해시된 전화번호, 해시된 이름, 해시된 성 |
| Pinterest | pinterest\_int | 해시된 이메일, 해시된 전화번호, 해시된 이름, 해시된 성 |
| Snapchat | snapchat\_int | 해시된 이메일, 해시된 전화번호 |
| Snapchat | snapweb\_int | 해시된 이메일, 해시된 전화번호, 해시된 이름, 해시된 성 |
| TikTok | tiktokglobal\_int | 해시된 이메일, 해시된 전화번호, 해시된 이름, 해시된 성 |
| TikTok | tiktokweb\_int | 해시된 이메일, 해시된 전화번호, 해시된 이름, 해시된 성 |
| Reddit | reddit\_int | 해시된 이메일, 해시된 전화번호 |
| Rokt | SRN + CAPI | 해시된 이메일, 해시된 전화번호, 해시된 이름, 해시된 성 |
| Roku | rokuads\_int | 해시된 이메일, 해시된 전화번호 |
| Smadex | smadex\_int | 해시된 이메일, 해시된 전화번호, 해시된 이름, 해시된 성 |

<div id="the-end-to-end-flow" />

## 엔드투엔드 흐름

식별자가 조회되는 시점부터 파트너사에 도달하기까지의 과정은 다음과 같습니다:

1. 앱 또는 백엔드에서 식별자(이메일 주소, 전화번호 또는 기타 지원되는 유형)를 가져옵니다.
2. 앱스플라이어 SDK가 SHA-256을 사용하여 식별자를 자동으로 정규화하고 해시 처리하거나, 서버가 S2S API를 통해 전송하기 전에 이 작업을 수행합니다.
3. SDK 또는 서버는 이벤트(설치, 재설치, 리인게이지먼트 또는 인앱 이벤트)와 함께 해시된 식별자를 앱스플라이어로 전송합니다.
4. 파트너에 대해 고급 매칭 데이터 공유가 활성화되어 있는 경우, 앱스플라이어는 이벤트 페이로드와 함께 해시값을 전송합니다.
5. 파트너사는 해당 해시를 사용하여 이벤트를 기존 사용자와 매칭함으로써, 어트리뷰션 정확도와 매치 품질을 향상시킵니다.

> 📘 **Note**
>
> 해시 처리된 식별자는 고급 매칭 데이터 공유가 활성화된 파트너에게만 전달됩니다. 해당 파트너사에 대해 설정을 해제하면, 이벤트에 식별자가 포함되어 있더라도 해당 파트너사에는 어떠한 해시 데이터도 공유되지 않습니다.

<div id="send-hashed-identifiers-with-the-sdk" />

<div id="how-hashed-user-identifiers-reach-appsflyer" />

## 해시 처리된 사용자 식별자가 앱스플라이어에 전달되는 방법

해시된 식별자는 SDK 또는 서버 투 서버(S2S) API라는 두 가지 경로를 통해 앱스플라이어에 도달합니다. 두 경우 모두 올바르게 해시 처리된 값만 허용됩니다. 아래 탭에서 각 방법을 설명합니다.

<Tabs>
<Tab title="SDK">

SDK V7.0.1에는 원시 식별자를 앱스플라이어 Android 및 iOS SDK로 전달하는 메서드가 도입되었습니다. SDK는 입력값을 앱스플라이어로 전송하기 전에 정규화하고 해시 처리합니다.

SDK는 다음 단계를 순서대로 수행합니다.

1. 각 파트너의 요구사항에 따라 입력값을 정규화합니다.
2. 정규화된 값을 SHA-256을 사용하여 해시 처리합니다.
3. 해시 처리된 값만 앱스플라이어로 전송합니다. 원시 입력값은 기기 외부로 절대 유출되지 않습니다.

유효하지 않은 값은 SDK에서 오류와 함께 거부되며 앱스플라이어로 전송되지 않습니다.

<div id="send-hashed-identifiers-with-the-s2s-api" />

> 📘 **Note**
>
> Android 및 iOS 지원은 SDK V7.0.1부터 제공됩니다.

자세한 구현 방법은 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk">Android SDK 연동 가이드</Anchor> 및 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/ios-sdk">iOS SDK 연동 가이드</Anchor>를 참조하세요.

</Tab>

<Tab title="S2S APIs">

S2S 인앱 이벤트 API를 통해 이벤트를 전송할 때, 식별자는 전송 전 서버에서 반드시 정규화 및 해시 처리되어야 합니다. API는 다음 필드를 허용합니다.

| 필드 | 설명 |
| --- | --- |
| `email_hashed` | 해시된 이메일 주소 |
| `phone_number_hashed` | 해시된 전화번호, 숫자만 |
| `phone_number_e164_hashed` | E.164 형식의 해시된 전화번호 |
| `first_name_hashed` | 해시된 이름 |
| `last_name_hashed` | 해시된 성 |
| `fb_login_id` | Facebook 로그인 ID(해시 처리되지 않음, 원본 그대로 전달됨) |

> 🚧 **Important**
>
> 이 표의 모든 필드(fb\_login\_id 제외)는 SHA-256 형식에 따라 검증됩니다. 일치하지 않는 값은 별도 안내 없이 폐기되며 어떤 파트너에게도 전달되지 않습니다. 이벤트의 다른 필드는 정상적으로 처리됩니다.

<div id="why-are-there-two-phone-number-fields" />

<div id="h_why-two-phone-fields" />

#### 전화번호 필드가 두 개인 이유는 무엇인가요?

네트워크는 앱스플라이어가 전달한 해시값과 자체적으로 보관 중인 사용자 전화번호의 해시값을 비교하여 이벤트를 매칭합니다. 동일한 번호라도 다른 형식으로 정규화되면 서로 다른 해시값이 생성되므로, 매칭이 이루어지려면 양측 모두 동일한 형식을 기준으로 해시 처리해야 합니다. 네트워크마다 전화번호를 정규화하는 방식이 다르고 앱스플라이어는 이미 해시 처리된 값을 수신하기 때문에, 지원되는 모든 파트너사를 포괄하려면 두 가지 버전을 모두 전송해야 합니다.

* `phone_number_hashed`: Meta 및 Snapchat 용 해시 처리 전 정규화 형식: `16501234567`
* `phone_number_e164_hashed`: Google 및 TikTok 용. 해시 처리 전 정규화 형식: `+16501234567`

</Tab>
</Tabs>

<div id="facebook-login-id-fbloginid" />

<div id="first-name-firstnamehashed-and-last-name-lastnamehashed" />

<div id="phone-number-e164-phonenumbere164hashed" />

<div id="phone-number-digits-only-phonenumberhashed" />

<div id="email-emailhashed" />

<div id="normalize-and-hash-identifiers" />

## 식별자 정규화 및 해시 처리

아래 설명된 내용과 정확히 일치하도록 원시값을 정규화한 뒤, SHA-256으로 해시 처리하여 소문자 16진수 다이제스트(hex digest) 형태로 전송하세요.

<Accordion title="이메일(email_hashed)">

다음과 같이 이메일 주소를 정규화하고 해시 처리합니다.

1. 모든 공백을 제거합니다.
2. 소문자로 변환합니다.
3. SHA-256으로 해시 처리합니다.

**예시:**

`User@Example.COM` → `user@example.com` → SHA-256 해시

</Accordion>

<Accordion title="전화번호, 숫자만(phone_number_hashed)">

Meta, Reddit, Pinterest, Snapchat에는 이 값을 사용합니다. 다음과 같이 전화번호를 정규화하고 해시 처리합니다.

1. 국가 코드를 앞에 붙입니다.
2. 모든 기호, 문자 및 선행 0을 제거합니다.
3. SHA-256으로 해시 처리합니다.

**예시:**

`+1 (650) 123-4567` → `16501234567` → SHA-256 해시

</Accordion>

<Accordion title="전화번호, E.164 형식(phone_number_e164_hashed)">

Google, TikTok, Roku에는 이 값을 사용합니다. 다음과 같이 전화번호를 정규화하고 해시 처리합니다.

1. 국가 코드를 앞에 붙입니다.
2. 모든 기호, 문자 및 선행 0을 제거합니다.
3. `+` 기호를 앞에 붙입니다.
4. SHA-256으로 해시합니다.

**예시:**

`+1 (650) 123-4567` → `+16501234567` → SHA-256 해시

</Accordion>

<Accordion title="이름(first_name_hashed) 및 성(last_name_hashed)">

다음과 같이 이름을 정규화하고 해시 처리합니다.

1. 모든 공백을 제거합니다.
2. 소문자로 변환합니다.
3. SHA-256으로 해시 처리합니다.

</Accordion>

<Accordion title="Facebook 로그인 ID(fb_login_id)">

Facebook Login SDK에서 제공하는 원본 Facebook 로그인 ID를 그대로 전송합니다. 이 필드는 해시 처리되지 않습니다.

</Accordion>

<div id="turn-on-advanced-matching-data-sharing" />

## 고급 매칭 데이터 공유 활성화

고급 매칭 데이터 공유는 파트너별, 앱별로 관리되며 각 네트워크에서 명시적으로 활성화해야 합니다.

고급 매칭 데이터 공유를 활성화하려면:

1. 앱스플라이어 사이드 메뉴에서 **협업 > 활성 연동**을 선택합니다.
2. 파트너를 검색하여 선택하세요.
3. **고급 매칭 데이터 공유**를 활성화하세요.
4. **연동 저장**을 클릭합니다.

고급 매칭 데이터 공유가 활성화되면, 지원되는 식별자 필드가 하나 이상 포함된 모든 이벤트에 대해 해당 필드들이 파트너사로 전달됩니다.

> 📘 **Note**
>
> 고급 매칭 데이터 공유를 끄면 해당 파트너사와의 해시 데이터 공유가 즉시 중단됩니다. 포스트백 및 이벤트 데이터를 포함한 다른 연동 설정은 영향을 받지 않습니다.

<div id="privacy-and-data-handling" />

## 개인정보 보호 및 데이터 처리

파트너에 대해 고급 매칭 데이터 공유가 활성화되면, 앱스플라이어는 이벤트 데이터와 함께 해시된 사용자 식별자를 해당 네트워크로 전송하기 시작합니다. 활성화하기 전에 다음 사항을 확인하세요.

* 해당 파트너사와 이 데이터를 공유하기 위한 법적 근거가 관련 개인정보 보호법(예: 일반 데이터 보호 규정(GDPR) 또는 캘리포니아 소비자 프라이버시법(CCPA))에 따라 마련되어 있어야 합니다.
* 개인정보 처리방침이 업데이트되었으며, 필요한 경우 사용자 동의를 획득했습니다.
* 귀사의 데이터 공유 방식이 파트너사의 약관에 부합해야 합니다.

> 🚧 **Important**
>
> 앱스플라이어는 일반 텍스트 형태의 개인 식별 정보(PII)를 처리하거나 저장하지 않습니다. 모든 식별자 필드는 수집 시점에 유효성 검증을 거칩니다. SHA-256 형식과 일치하지 않는 값은 폐기되며 파트너사로 절대 전송되지 않습니다.

<div id="does-appsflyer-ever-receive-plaintext-user-identifiers" />

<div id="will-advancedmatching-data-sharing-improve-install-attribution" />

<div id="do-i-need-to-send-all-supported-fields" />

<div id="what-happens-if-i-send-an-invalid-hash-value" />

<div id="is-advancedmatching-data-sharing-the-same-as-the-audiences-hashed-email-and-phone-feature" />

## FAQ

<Accordion title="고급 매칭 데이터 공유는 오디언스의 해시된 이메일 및 전화번호 기능과 동일한가요?">

아니요. 별개의 메커니즘입니다. 오디언스는 광고 타겟팅을 위한 사용자 목록을 구축합니다. 고급 매칭 데이터 공유는 개별 이벤트와 함께 해시된 식별자를 전달하여 파트너사 수준에서의 매칭률을 향상시킵니다. 앱스플라이어는 고급 매칭 데이터 공유와 오디언스 모두에 새로운 데이터 조회 방식을 적용할 계획입니다.

</Accordion>

<Accordion title="유효하지 않은 해시 값을 보내면 어떻게 되나요?">

해당 필드는 수집 시 삭제되며 어떤 파트너에게도 전달되지 않습니다. 이벤트의 다른 필드는 정상적으로 처리됩니다.

</Accordion>

<Accordion title="지원되는 필드를 모두 전송해야 하나요?">

아니요. 설정된 파트너와 관련이 있으며 사용 가능한 식별자만 포함하면 됩니다. 누락된 필드는 전달되지 않습니다.

</Accordion>

<Accordion title="고급 매칭 데이터 공유로 설치 어트리뷰션이 개선되나요?">

대부분의 파트너사는 설치, 리인게이지먼트, 재설치 매칭에 해시된 이메일이나 전화번호를 사용하지 않습니다. 이 필드들을 전송하면 주로 파트너사 측에서 인앱 이벤트를 더 정확하게 매칭하는 데 도움이 됩니다. 앱스플라이어 어트리뷰션에는 영향을 미치지 않습니다.

</Accordion>

<Accordion title="앱스플라이어가 일반 텍스트 형태의 사용자 식별자를 받는 경우가 있나요?">

아니요. 본 문서 상단의 "중요!(Important!)" 알림창에 설명된 바와 같이, 식별자는 SDK를 통해 기기 내에서 처리되든 S2S API를 통해 서버 측에서 처리되든 앱스플라이어에 도달하기 전에 항상 해시 처리됩니다. 앱스플라이어는 해시된 값만 허용합니다.

</Accordion>

<div data-zendesk-anchors="about-advancedmatching-data-sharing=%EA%B3%A0%EA%B8%89-%EB%A7%A4%EC%B9%AD-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EA%B3%B5%EC%9C%A0-%EC%86%8C%EA%B0%9C h_01KVFJHWK1TYAPPMZDYFAP0RX0=%EA%B3%A0%EA%B8%89-%EB%A7%A4%EC%B9%AD-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EA%B3%B5%EC%9C%A0-%EC%86%8C%EA%B0%9C supported-partners=%EC%A7%80%EC%9B%90%EB%90%98%EB%8A%94-%ED%8C%8C%ED%8A%B8%EB%84%88 h_01KVFJHWK1VTJZH53FKNE8NZ59=%EC%A7%80%EC%9B%90%EB%90%98%EB%8A%94-%ED%8C%8C%ED%8A%B8%EB%84%88 the-endtoend-flow=%EC%97%94%EB%93%9C%ED%88%AC%EC%97%94%EB%93%9C-%ED%9D%90%EB%A6%84 h_01KVFJHWK1JQ7J838YNDTYDD4A=%EC%97%94%EB%93%9C%ED%88%AC%EC%97%94%EB%93%9C-%ED%9D%90%EB%A6%84 how-hashed-user-identifiers-reach-appsflyer=%ED%95%B4%EC%8B%9C-%EC%B2%98%EB%A6%AC%EB%90%9C-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%8B%9D%EB%B3%84%EC%9E%90%EA%B0%80-%EC%95%B1%EC%8A%A4%ED%94%8C%EB%9D%BC%EC%9D%B4%EC%96%B4%EC%97%90-%EC%A0%84%EB%8B%AC%EB%90%98%EB%8A%94-%EB%B0%A9%EB%B2%95 h_01KVFJHWK197KW8YBQ1NBD9XT1=%ED%95%B4%EC%8B%9C-%EC%B2%98%EB%A6%AC%EB%90%9C-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%8B%9D%EB%B3%84%EC%9E%90%EA%B0%80-%EC%95%B1%EC%8A%A4%ED%94%8C%EB%9D%BC%EC%9D%B4%EC%96%B4%EC%97%90-%EC%A0%84%EB%8B%AC%EB%90%98%EB%8A%94-%EB%B0%A9%EB%B2%95 why-are-there-two-phone-number-fields=h_why-two-phone-fields normalize-and-hash-identifiers=%EC%8B%9D%EB%B3%84%EC%9E%90-%EC%A0%95%EA%B7%9C%ED%99%94-%EB%B0%8F-%ED%95%B4%EC%8B%9C-%EC%B2%98%EB%A6%AC h_01KVFJHWK16KQ1X1WFTTTFFND3=%EC%8B%9D%EB%B3%84%EC%9E%90-%EC%A0%95%EA%B7%9C%ED%99%94-%EB%B0%8F-%ED%95%B4%EC%8B%9C-%EC%B2%98%EB%A6%AC turn-on-advancedmatching-data-sharing=%EA%B3%A0%EA%B8%89-%EB%A7%A4%EC%B9%AD-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EA%B3%B5%EC%9C%A0-%ED%99%9C%EC%84%B1%ED%99%94 h_01KVFJHWK27C5FA358M526EJED=%EA%B3%A0%EA%B8%89-%EB%A7%A4%EC%B9%AD-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EA%B3%B5%EC%9C%A0-%ED%99%9C%EC%84%B1%ED%99%94 privacy-and-data-handling=%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4-%EB%B3%B4%ED%98%B8-%EB%B0%8F-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%B2%98%EB%A6%AC h_01KVFJHWK2BN2T7BTXANAWAX4B=%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4-%EB%B3%B4%ED%98%B8-%EB%B0%8F-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%B2%98%EB%A6%AC h_01KVFJHWK2XB5VF8V2KPG62QYV=faq" />
