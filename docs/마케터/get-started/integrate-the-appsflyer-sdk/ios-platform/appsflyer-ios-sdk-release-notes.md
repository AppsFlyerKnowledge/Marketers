---
title: 앱스플라이어 iOS SDK 릴리스 정보
metadata:
  keywords:
    - Advertisers
    - Release Notes
    - Developers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-guy-sarfatty
    - Marketers
    - Mobile Attribution
  created_at: '2017-03-09T19:49:54Z'
  edited_at: '2026-11-09T14:50:20Z'
  id: 115001224823
  locale: ko
  section: iOS platform
  section_id: 6551263106577
  url: https://support.appsflyer.com/hc/ko/articles/115001224823
---
> **한눈에 보기:** SDK 릴리스 노트를 통해 iOS SDK의 최신 변경 사항을 빠르게 확인할 수 있습니다. 보다 자세한 내용이 필요한 개발자는 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/ios-release-notes">Dev Hub의 iOS 릴리스 노트</Anchor>를 확인하시기 바랍니다.

**iOS 및 Android용 구버전(레거시) SDK는 정기적인 6개월 주기에 따라 지원이 중단됩니다.** 이러한 지원 주기는 사전 안내를 제공하여 각 팀이 미리 계획을 수립하고 중단 없이 앱의 모든 기능을 원활하게 유지할 수 있도록 지원하기 위해 마련되었습니다. 최신 SDK로 업그레이드하면 새로운 기능과 향상된 안정성, 지속적인 기술 지원을 받을 수 있습니다.

<div id="important" />

> 🚧 **중요!**
>
> 안정적인 전환을 위해 앱 개발자는 지원 종료(End-of-Support)일 이전에 최신 SDK 버전으로 업데이트하는 것을 권장합니다.

<div id="end-of-support-vs-deprecated" />

## 지원 종료(End of support)와 지원 중단 예정(Deprecated)의 차이점

앱스플라이어는 지원 수준과 데이터 측정에 미치는 영향을 명확히 구분하고자 **지원 중단 예정(Deprecated)** 버전과 **지원 종료(End-of-Support)** SDK 버전을 다음과 같이 구분합니다.

* **지원 중단 예정(Deprecated) 버전:** 치명적인 버그 등 알려진 문제로 인해 더 이상 권장하지 않는 SDK 버전입니다. 해당 버전도 앱스플라이어로 데이터를 전송할 수는 있지만, 계속 사용하는 것은 권장되지 않습니다. 지원되는 버전으로 업그레이드할 것을 강력히 권장합니다.
* **지원 종료(End-of-Support) 버전:** 모든 플랫폼에서 데이터 측정이 완전히 중단되는 SDK 버전입니다. Android 및 iOS 모두에서 설치, 세션 및 인앱 이벤트가 측정되지 않습니다. 앱스플라이어에서 별도로 예외 처리하지 않는 한, 이러한 버전에서 발생하는 모든 트래픽에는 400 상태 코드가 반환됩니다. 즉, SDK는 평소와 같이 API 호출을 시도하지만 앱스플라이어 서버에서 이를 거부하므로 데이터가 처리되지 않습니다.

<div id="ios-sdk-release-notes" />

## iOS SDK 릴리스 노트

아래 표는 지원되는 iOS SDK 버전에 대한 릴리스 노트를 제공하며, 출시일 및 개발자를 위한 주요 업데이트 내용을 포함합니다. 개발자 관련 상세 정보는 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/ios-sdk">개발자를 위한 iOS SDK 연동 가이드</Anchor>를 확인하시기 바랍니다.

| 버전 | 출시일 | 참고 |
| --- | --- | --- |
| 7.0.4 | 2026-10-27 | <ul><li>`setUserEmail` API에서 Gmail 이메일 주소를 처리하는 방식을 개선했습니다.</li></ul> |
| 7.0.3 | 2026-10-12 | <ul><li>이제 SDK에서 광고 수익 미디에이션 파트너로 googleAdManager 및 cloudX를 지원합니다.</li><li>더 정밀한 수익 보고를 위해 개발자가 인앱 이벤트에 첨부할 수 있는 순매출(net revenue) 필드를 추가했습니다.</li><li>SDK의 메모리 사용량을 줄였습니다.</li></ul> |
| 7.0.1 | 2026-07-22 | <ul><li>앱에서 해시 처리된 고객 이메일, 전화번호, 이름 및 Facebook 로그인 ID를 SDK에 전달하여 광고 네트워크 파트너와 공유할 수 있습니다. SDK가 해당 정보를 직접 수집하지는 않습니다. 앱에서 해당 데이터를 제공하며, 일반 텍스트가 아닌 해시 처리된 값만 전송됩니다.</li><li>`setUserEmails` 및 `setPhoneNumber` 메서드를 삭제했습니다. 해당 메서드를 사용 중인 개발자는 `setUserEmail` 및 `setUserPhone`으로 전환해야 합니다.</li></ul> |
| 6.18.1 | 2026-05-25 | <ul><li>네트워크 오류로 인해 실패한 Purchase Connector의 구매 검증 요청이 앱 재시작 후 영구적으로 유실되던 문제를 해결했습니다.</li></ul> |
| 6.18.0 | 2026-04-21 | <ul><li>앱 스토어에서 암호화 방식으로 서명한 앱 다운로드 기록인 AppTransaction 가져오기 지원을 추가했습니다.</li><li>버그 수정 및 유지 관리</li></ul> |
| 6.17.9 | 2026-03-10 | <ul><li>SDK가 ODM 데이터를 가져오는 도중 멈춰 서버로 요청이 전송되지 않던 문제를 해결했습니다.</li><li>앱에서 설정한 Customer User ID가 설치 이벤트에 포함되어 전송되지 않던 문제를 해결했습니다.</li></ul> |
| 6.17.8 | 2025-12-03 | <ul><li>새로운 구매 검증 API(validate and log purchase)가 정식 출시(GA)되었습니다.</li></ul> |
| 6.17.7 | 2025-10-15 | <ul><li>Google의 ICM 라이브러리에서 데이터를 가져오는 과정에서 발생하던 문제를 해결했습니다.</li></ul> |
| 6.17.6 | 2025-09-21 | <ul><li>SDK가 앱스플라이어로 ICM 데이터를 전송할 때 비정상 종료(크래시)가 발생할 수 있던 v6.17.3의 오류를 수정했습니다.</li></ul> |
| 6.17.5  <br />지원 중단 예정(Deprecated) | 2025-09-03 | <ul><li>**이 버전은 지원 중단 예정(deprecated)되었으므로 사용하지 마십시오.**</li></ul> |
| 6.17.4  <br />지원 중단 예정(Deprecated) | 2025-08-27 | <ul><li>**이 버전은 지원 중단 예정(deprecated)되었으므로 사용하지 마십시오.**</li><li>SDK 초기화 시 드물게 앱이 비정상 종료(크래시)되던 문제를 해결했습니다.</li></ul> |
| 6.17.3  <br />지원 중단 예정(Deprecated) | 2019-03-18 | <ul><li>**이 버전은 지원 중단 예정(deprecated)되었으므로 사용하지 마십시오.**</li><li>정확도를 높이기 위해 Google ICM 라이브러리에서 데이터를 가져오는 로직을 개선했습니다.</li></ul> |
| 6.17.2 | 2025-07-15 | <ul><li>`validateAndLogInAppPurchase` API(베타)를 업데이트했습니다.</li><li>ATT(AppTrackingTransparency) 동의를 수집하는 앱을 위해 Apple Search Ads(ASA) 토큰 처리 방식을 개선했습니다.</li></ul> |
| 6.17.1 | 2025-06-24 | <ul><li><Anchor target="_blank" href="https://support.google.com/google-ads/answer/16203286">Google 통합 전환</Anchor>(ICM) 측정 지원을 추가했습니다.</li><li>개발 환경에서 SDK를 실행할 때 App Store 로그인 팝업이 나타나던 문제를 해결했습니다.</li></ul> |
| 6.17.0 | 2025-04-23 | <ul><li>안정성 및 성능 개선</li></ul> |
| 6.16.2 | 2025-03-10 | <ul><li>해당 버전을 플러그인에 배포하기 위해 필요한 기술적 업데이트를 적용했습니다.</li></ul> |
| 6.16.1 | 2025-02-18 | <ul><li>앱스플라이어로 DMA 동의 데이터를 수동 전송하는 API를 업데이트했습니다.</li></ul> |
| 6.16.0 | 2025-01-19 | <ul><li>Purchase Connector를 통한 구독 및 인앱 구매 리포팅을 위해 Apple의 StoreKit 2 API 지원을 추가했습니다. 이 기능은 현재 비공개 베타 버전입니다.</li></ul> |
| 6.15.3 | 2024-09-23 | SDK 유지 관리 |
| 6.15.2 | 2024-08-28 | <ul><li>Purchase Connector의 이벤트 전송 관련 문제를 해결했습니다. 이 수정 사항은 Purchase Connector의 프로덕션 버전에 영향을 미치지 않으며, 6.15.x 버전으로의 업데이트와 관련되어 있습니다.</li></ul> |
| 6.15.1 | 2024-08-19 | <ul><li>기기에 동일한 벤더의 앱이 2개 이상 설치되어 있을 때 재설치 감지에서 발생하던 문제를 해결했습니다.</li></ul> |
| 6.15.0 | 2024-08-06 | <ul><li>앱스플라이어로 광고 수익 데이터를 전송할 수 있는 `logAdRevenue` API를 추가했습니다. **참고:** 이번 버전부터는 AdRevenue Connector를 더 이상 사용할 수 없으며, `logAdRevenue` 메서드로 대체해야 합니다. 자세한 내용은 [여기](https://dev.appsflyer.com/hc/docs/ad-revenue-2)를 참조하세요.</li><li>Purchase Connector와 관련된 내부 업데이트를 진행했습니다. Purchase Connector를 사용하는 앱이 이번 SDK 릴리스로 업데이트하는 경우, Purchase Connector 역시 v6.15.0으로 함께 업데이트해야 합니다.</li></ul> |
| 6.14.6  <br />지원 종료:  <br />2027-03-08 | 2024-07-24 | <ul><li>새 세션을 시작할 때 SDK가 `getConversionData` API (GCD)를 중복 호출하던 문제를 해결했습니다(측정 결과에는 영향을 미치지 않음).</li></ul> |
| 6.14.5  <br />지원 종료:  <br />2027-03-08 | 2024-07-03 | <ul><li>앱에서 수동 동의 데이터를 전송하는 코드를 삭제했음에도 불구하고, 이전에 설정되었던 수동 동의 데이터를 SDK가 계속 전송하던 문제를 수정했습니다.</li></ul> |
| 6.14.4  <br />지원 종료:  <br />2027-03-08 | 2024-06-10 | <ul><li><Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/install-ios-sdk#strict-mode-sdk">Strict-Mode SDK</Anchor>를 위한 개인정보 처리 매니페스트(Privacy Manifest)를 업데이트했습니다.</li></ul> |
| 6.14.3  <br />지원 종료:  <br />2027-03-08 | 2024-04-26 | <ul><li>Cocoapods를 사용하는 앱에서 Privacy Manifest가 자동으로 병합되도록 수정했습니다.</li></ul> |
| 6.14.2  <br />지원 종료:  <br />2027-03-08 | 2024-04-19 | SDK 유지 관리 |
| 6.14.1  <br />지원 종료:  <br />2027-03-08 | 2024-04-18 | <ul><li>업데이트된 구매 검증 플로우 지원을 추가했습니다. 이 기능은 현재 비공개 베타 버전입니다. 더 알아보기.</li></ul> |
| 6.14.0  <br />지원 종료:  <br />2027-03-08 | 2024-04-07 | <ul><li>개인정보 보호 매니페스트 지원이 추가되었습니다. <Anchor target="_blank" href="/marketers/ko/docs/implement-privacy-manifest-in-your-app">앱스플라이어에서의 개인정보 보호 매니페스트에 대해 자세히 알아보세요</Anchor>.</li><li>SDK에 XCFramework 서명을 추가하여 Xcode 15를 사용하는 개발자가 SDK의 출처와 무결성을 검증할 수 있도록 지원합니다.</li></ul> |
| 6.13.2  <br />지원 종료:  <br />2027-03-08 | 2024-03-26 | <ul><li>Xcode 15.3 환경에서 SPM을 사용하는 앱의 릴리스 빌드가 실패하던 문제를 해결했습니다. 자세한 내용은<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/ios-release-notes#version-6132">개발자 릴리스 노트를</Anchor>참조하세요.</li></ul> |
| 6.13.1  <br />지원 종료:  <br />2027-03-08 | 2024-03-05 | <ul><li>CMP 동의 플로우(DMA)에서 비 GDPR 사용자의 동의 데이터가 전송되던 오류를 수정했습니다.</li></ul> |
| 6.13.0   <br />지원 종료:  <br />2027-03-08 | 2024-02-08 | <ul><li>Google의 새로운 EU 사용자 동의 정책 지원을 추가했습니다.</li></ul> |

<div id="unsupported-sdk-versions" />

## 지원 종료된 버전

다음 SDK 버전이 **지원 종료** 상태에 도달했습니다. 해당 버전은 더 이상 앱스플라이어로 데이터를 전송할 수 없으며, 발생하는 모든 트래픽은 거부 처리됩니다.

| 버전 | 출시일 | 참고 사항 |
| --- | --- | --- |
| 6.12.3 | 2024-01-04 | <ul><li>이메일 서비스 제공업체(ESP) 리졸빙 플로우 내 딥링킹 콜백에 새로운 `original_link` 파라미터가 추가되었습니다.</li><li>iAd 프레임워크에 대한 모든 참조를 제거했습니다.</li></ul> |
| 6.12.2 | 2023-08-24 | SDK 유지 관리 |
| 6.12.1 | 2023-07-20 | <ul><li>SKAdNetwork 4.0에서 대략적 전환 값(Coarse conversion value)이 "None"으로 보고되던 문제를 해결했습니다.</li><li>tvOS 구현에서 발생하던 비정상 종료 문제를 해결했습니다.</li></ul> |
| 6.12.0 | 2023-06-28 | SDK에서 비트코드 지원을 제거했습니다. |
| 6.11.2 | 2023-06-13 | v6.11.0에서 발생한 문제로, 구매 검증 및 기록을 위한 기존 레거시 API인 `validateAndLogInAppPurchase`를 호출할 때 구매 이벤트가 기록되지 않던 오류를 수정했습니다.   <br />  <br />**중요:** `v6.11.0` 또는 `v6.11.1`을 사용 중이며 `validateAndLogInAppPurchase` API를 호출하고 있다면, 본 버전으로 업그레이드하시기 바랍니다. |
| 6.11.1 | 2023-05-24 | SDK 유지 관리 |
| 6.11.0 | 2023-04-25 | <ul><li>SDK가 앱스플라이어 서버로 요청을 전송할 때 사용하는 URL에 새로운 앱스플라이어 도메인 이름이 적용되었습니다.</li><li>빈 값 또는 null 값이 전달될 때 setHost API의 동작 방식을 변경했습니다. [더 알아보기](https://dev.appsflyer.com/hc/docs/ios-sdk-reference-appsflyerlib#sethost)</li></ul> |
| 6.10.1 | 2023-04-02 | 다이렉트 딥링킹 시나리오의 UDL 페이로드에 `link` 파라미터를 추가했습니다. |
| 6.10.0 | 2023-02-15 | SKAdNetwork 4.0 지원. <Anchor target="_blank" href="/marketers/ko/docs/skadnetwork-skan-solution-guide">앱스플라이어 SKAdNetwork 솔루션 자세히 알아보기</Anchor> |
| 6.9.2  <br />지원 종료:  <br />2025-09-08 | 2023-01-31 | 전환 데이터 가져오기(GCD)의 내부 요청 구조를 업데이트했습니다. **참고**: 응답 데이터는 동일하게 유지됩니다. |
| 6.9.1  <br />지원 종료:  <br />2025-09-08 | 2022-11-28 | 전환 데이터 가져오기(GCD)의 내부 요청 구조를 업데이트했습니다. **참고**: 응답 데이터는 기존과 동일하게 유지됩니다. |
| 6.9.0  <br />지원 종료:  <br />2025-09-08 | 2022-11-06 | AdRevenue 보고를 위한 내부 API를 업데이트했습니다. 이번 버전부터 [AdRevenue용 Generic Connector](https://dev.appsflyer.com/hc/docs/ad-revenue-2)만 지원됩니다.<br /><br />본 SDK 버전은 AdRevenue Connector `V6.9.0`과 호환됩니다. |
| 6.8.1  <br />지원 종료:  <br />2025-09-08 | 2022-08-09 | **재설치 감지**: 온디바이스 스토리지를 활용하여 앱 재설치를 감지하고 보고하는 기능을 개선했습니다. 해당 기능은 앱스플라이어 대시보드의 <Anchor target="_blank" href="/marketers/ko/docs/app-settings">앱 설정(Apps Setting) 페이지</Anchor>에서 설정할 수 있습니다. |
| 6.8.0  <br />지원 종료:  <br />2025-03-03 | 2022-07-19 | 재설치 감지 기능을 이용하려면 SDK V6.8.1 이상 버전을 사용해 주시기 바랍니다. |
| 6.7.0  <br />지원 종료:  <br />2025-03-03 | 2022-06-19 | iOS 15.4에서 새로 제공된 Apple API `updatePostbackConversionValue`를 채택하도록 SKAdNetwork 연동 로직을 최신화했습니다.<br /><br />이는 SKAdNetwork 전송 데이터에 아무런 변화를 주지 않으며, 개발자 측의 앱 코드 변경도 요구되지 않습니다. |
| 6.6.1  <br />지원 종료:  <br />2025-03-03 | 2022-05-16 | SDK 유지 관리 |
| 6.6.0  <br />지원 종료  <br />2025-03-03 | 2022-05-01 | 다이렉트 딥링크 경로(기존 사용자 타겟)의 UDL `didResolveDeepLink` 콜백 페이로드에 파라미터를 추가했습니다. <Anchor target="_blank" href="/marketers/ko/docs/bulletin-additional-parameters-available-for-deep-linking-existing-users">더 알아보기</Anchor>. |
| 6.5.4  <br />지원 종료:  <br />2025-03-03 | 2022-03-23 | SDK 유지 관리 |
| 6.5.3  <br />지원 종료:  <br />2025-03-03 | 2022-03-02 | **버그 수정:** URI 스키마 링크 유입 시 `didResolveDeepLink` 콜백이 중복 실행되던 현상을 수정했습니다. |
| 6.5.2  <br />지원 종료:  <br />2025-03-03 | 2022-01-26 | SDK 유지 관리 |
| 6.5.1  <br />지원 종료:  <br />2025-03-03 | 2022-01-03 | SDK 유지 관리 |
| 6.5.0  <br />지원 종료:  <br />2025-03-03 | 2021-12-22 | 리팩터링 및 내부 변경 사항. |
| 6.4.4  <br />지원 종료:  <br />2025-03-03 | 2021-12-12 | SDK 유지 관리 |
| 6.4.3  <br />지원 종료:  <br />2025-03-03 | 2021-11-30 | macOS 10.14.6 및 xcframework 연동 시 안정화 패치를 적용했습니다. |
| 6.4.2  <br />지원 종료:  <br />2025-03-03 | 2021-10-28 | SDK 유지 관리 |
| 6.4.1  <br />지원 종료:  <br />2025-03-03 | 2021-10-24 | Unity 앱 내 안정성 문제를 해결했습니다. |
| 6.4.0  <br />지원 종료:  <br />2025-03-03 | 2021-09-12 | **API 추가:** <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/ios-sdk-reference-appsflyerlib#setsharingfilterforpartners">`setSharingFilterForPartners`</Anchor> 메서드를 통해 데이터 공유에서 제외할 파트너사를 지정할 수 있습니다.<br /><br />해당 버전부터 `setSharingFilter`와 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/ios-sdk-reference-appsflyerlib#setsharingfilterforallpartners">`setSharingFilterForAllPartners`</Anchor> 메서드는 지원 중단 예정(deprecated) 처리되었습니다. |
| 6.3.5  <br />지원 종료: 2024-08-31 | 2021-08-19 | **API 추가**: [`setCurrentDeviceLanguage`](https://dev.appsflyer.com/hc/docs/ios-sdk-reference-appsflyerlib#setcurrentdevicelanguage)<br /><br />해당 버전부터 SDK 단에서 사용자 언어 정보를 자동 수집하는 동작이 중단됩니다. |
| 6.3.4  <br />지원 종료: 2024-08-31 | 2021-07-21 | <ul><li>**버그 수정:** Xcode 12.5 시뮬레이터 환경에서 SDK가 정상 작동하지 않던 이슈를 수정했습니다.</li><li>사소한 수정 및 업데이트.</li></ul> |
| 6.3.2  <br />지원 종료: 2024-08-31 | 2021-06-17 | 디버그 로그가 개선되었습니다. |
| 6.3.1  <br />지원 종료: 2024-08-31 | 2021-06-02 | SDK 유지 관리 |
| 6.3.0  <br />지원 종료: 2024-08-31 | 2021-05-13 | <ul><li>Apple Silicon 지원: M1 칩셋이 탑재된 Mac 기기에서 시뮬레이터를 통해 SDK를 실행할 수 있도록 지원을 추가했습니다.</li><li>이번 버전부터 SDK는 iOS `9` 이상을 지원합니다. iOS `8`은 더 이상 지원되지 않습니다.</li><li>iOS Strict Mode SDK: Carthage 의존성 관리자 지원을 추가했습니다.</li><li>OneLink API에 대한 기술적 업데이트를 적용했습니다.</li></ul> |
| 6.2.6  <br />지원 종료: 2024-08-31 | 2021-04-25 | <ul><li>버그 수정: `didFinishLaunchingWithOptions` 이후에 SDK 초기화가 이루어질 경우 SKAdNetwork 규칙이 로드되지 않던 문제를 해결했습니다.</li><li>버그 수정: 사용자 동의가 완료되었음에도 불구하고 시작(launch) 이벤트가 IDFA 없이 전송되던 `waitForATTUserAuthorization` 엣지 케이스 문제를 해결했습니다.</li><li>SDK를 iOS 8 기기에서 실행할 수 있도록 허용했습니다.</li><li>미사용 코드 및 데이터 정리와 제거를 진행했습니다.</li></ul> |
| 6.2.5  <br />지원 종료: 2024-08-31 | 2021-04-06 | 리팩토링, 코드 정리 및 SDK 내 미사용 데이터를 제거했습니다.<br /><br />해당 버전 부터:<ul><li>`setShouldCollectDeviceName` 메서드는 지원 중단 예정(deprecated)되었으며 더 이상 기기 이름을 반환하지 않습니다.</li><li>SDK에서 전송되는 `wifi` 파라미터가 `False`로 설정됩니다.</li></ul> |
| 6.2.4  <br />지원 종료: 2024-08-31 | 2021-03-15 | SKAdNetwork 매출 측정 모드 및 `AF_REVENUE` 파라미터가 포함된 인앱 이벤트와 관련된 버그를 수정했습니다.<br /><br />이번 버전부터 매출 측정 시 `AF_REVENUE`가 포함된 모든 이벤트가 전환 값에 반영됩니다. 이전에는 `AF_PURCHASE` 이벤트 프레임워크 내에 있을 때만 전환 값이 설정되었습니다.<br /><br />**참고:** SKAdNetwork 매출 측정을 구현하는 경우 반드시 본 버전으로 업그레이드해야 합니다. |
| 6.2.3  <br />지원 종료: 2024-08-31 | 2021-03-07 | SKAdNetwork의 `updateConversionValue` 호출과 관련된 버그를 수정했습니다. |
| 6.2.2  <br />지원 종료: 2024-08-31 | 2021-02-18 | SDK 유지 관리 |
| 6.2.1  <br />지원 종료: 2024-08-31 | 2021-02-15 | <Anchor target="_blank" href="/marketers/ko/docs/server-to-server-events-api-for-mobile-s2s-mobile">S2S 방식의 이벤트 보고</Anchor>를 지원합니다. |
| 6.2.0  <br />지원 종료: 2024-08-31 | 2021-02-07 | 추가 API: <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/ios-sdk-reference-appsflyerlib#setpartnerdata">setPartnerData</Anchor> |
| 6.1.4  <br />지원 종료: 2024-08-31 | 2021-01-12 | SDK 유지 관리 |
| 6.1.3  <br />지원 종료: 2024-08-31 | 2020-12-24 | <ul><li>추가 API: <Anchor target="_blank" href="/marketers/ko/docs/additional-sdk-integration-guide#record-push-notifications">`addPushNotificationDeepLinkPath`</Anchor> (Movable Ink 지원)</li><li><Anchor target="_blank" href="https://developer.apple.com/documentation/adservices">Apple AdServices 프레임워크</Anchor> 지원</li></ul> |
| 6.1.2  <br />지원 종료: 2024-08-31 | 2020-12-03 | SDK 유지 관리 |
| 6.1.1  <br />지원 종료: 2024-08-31 | 2020-11-17 | 도입: <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/install-ios-sdk#strict-mode-sdk">Strict mode SDK</Anchor> |
| 6.1.0  <br />지원 종료: 2024-08-31 | 2020-11-09 | 지원: <Anchor target="_blank" href="https://dev.appsflyer.com/docs/ios-unified-deep-linking">Unified deep linking API</Anchor> |
| 6.0.8  <br />지원 종료: 2024-08-31 | 2020-10-28 | 지원: <Anchor target="_blank" href="/marketers/ko/docs/apple-app-clips-integration-guide">Apple App Clips</Anchor> 어트리뷰션 |
| 6.0.7  <br />지원 종료: 2024-08-31 | 2020-10-21 | SDK 유지 관리 |
| 6.0.6  <br />지원 종료: 2024-08-31 | 2020-10-20 | SDK 유지 관리 |
| 6.0.5  <br />지원 종료: 2024-08-31 | 2020-10-08 | SDK 유지 관리 |
| 6.0.4  <br />지원 종료: 2024-08-31 | 2020-09-30 | ESP(이메일 서비스 제공업체)의 다중 리디렉션을 지원합니다. |
| 6.0.3  <br />지원 종료: 2024-08-31 | 2020-09-06 | <ul><li>API 명칭 변경:<br />waitForAdvertisingIdentifier --> waitForATTUserAuthorization</li><li>SDK는 이전 iOS 버전과 마찬가지로 iOS 14에서도 기본적으로 IDFA를 수집합니다.</li></ul> |
| 6.0.2   <br />지원 종료: 2024-08-31 | 2020-08-27 | <ul><li>API 명칭 변경:<br />deviceLoggingDisabled --> anonymizeUser</li><li>iOS 14에서 IDFA를 수집하려면 AppTrackingTransparency(ATT) 팝업 다이얼로그가 필수적입니다.</li><li>IDFV 기반 크로스 프로모션 어트리뷰션 지원을 추가했습니다.</li></ul> |
| 6.0.1 beta  <br />지원 종료: 2024-08-31 | 2020-08-06 | <ul><li>광고주가 사용자 프라이버시를 보호하면서도 캠페인 성과를 측정할 수 있도록 <Anchor target="_blank" href="/marketers/ko/docs/skadnetwork-skan-solution-guide">SKAdNetwork 어트리뷰션</Anchor> 지원을 추가했습니다.</li></ul> |
| 6.0.0 beta  <br />지원 종료: 2024-08-31 | 2020-08-04 | <ul><li>확장된 디버깅 기능</li><li>SDK 기능 및 API 주요 변경 사항. [더 알아보기](/docs/appsflyer-ios-sdk-release-notes#ios-v600-release-notes)</li></ul> |

<div id="see-also" />

> 📄 **참고 자료**
>
> * <Anchor target="_blank" href="/marketers/ko/docs/about-att-and-skan">iOS 14, ATT 및 SKAdNetwork 빠른 시작 가이드</Anchor>

<div data-zendesk-anchors="h_01JVHFG6PN34YFWNZKX2CYHJV8=%EC%A4%91%EC%9A%94 end-of-support-vs-deprecated=%EC%A7%80%EC%9B%90-%EC%A2%85%EB%A3%8Cend-of-support%EC%99%80-%EC%A7%80%EC%9B%90-%EC%A4%91%EB%8B%A8-%EC%98%88%EC%A0%95deprecated%EC%9D%98-%EC%B0%A8%EC%9D%B4%EC%A0%90 h_01JVHEKR4MTFV0FDHMTQW00BCS=%EC%A7%80%EC%9B%90-%EC%A2%85%EB%A3%8Cend-of-support%EC%99%80-%EC%A7%80%EC%9B%90-%EC%A4%91%EB%8B%A8-%EC%98%88%EC%A0%95deprecated%EC%9D%98-%EC%B0%A8%EC%9D%B4%EC%A0%90 ios-sdk-v6=ios-sdk-%EB%A6%B4%EB%A6%AC%EC%8A%A4-%EB%85%B8%ED%8A%B8 01H8W3DDM1BYRSPMFTA3TCY8EQ=ios-sdk-%EB%A6%B4%EB%A6%AC%EC%8A%A4-%EB%85%B8%ED%8A%B8 unsupported-sdk-versions=%EC%A7%80%EC%9B%90-%EC%A2%85%EB%A3%8C%EB%90%9C-%EB%B2%84%EC%A0%84 h_01JVHGN5NVRMGN9SJ5DWEAJYN3=%EC%A7%80%EC%9B%90-%EC%A2%85%EB%A3%8C%EB%90%9C-%EB%B2%84%EC%A0%84 h_01HE7RE2EPQX872DKNDBJ2G2QE=%EC%B0%B8%EA%B3%A0-%EC%9E%90%EB%A3%8C" />
