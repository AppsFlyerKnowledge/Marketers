---
title: 앱스플라이어 Android SDK 릴리스 정보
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
  created_at: '2017-03-09T20:17:19Z'
  edited_at: '2026-11-09T14:49:11Z'
  id: 115001256006
  locale: ko
  section: Android platform
  section_id: 6551190827921
  url: https://support.appsflyer.com/hc/ko/articles/115001256006
---
> **한눈에 보기:** Android SDK의 최신 변경 사항에 대한 간략한 개요를 보려면 SDK 릴리스 정보를 확인하세요. 더 자세한 내용을 확인하려는 개발자는 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-release-notes">Dev Hub의 Android 릴리스 노트</Anchor>를 검토해야 합니다.

**iOS 및 Android용 레거시 SDK 버전은 6개월 주기로 지원이 중단됩니다.** 이러한 주기는 사전 공지를 제공하여 각 팀이 미리 계획을 세우고 중단 없이 앱의 모든 기능을 원활하게 유지할 수 있도록 설계되었습니다. 최신 SDK로 업그레이드하면 최신 기능 사용, 향상된 안정성, 지속적인 지원 혜택을 온전히 누릴 수 있습니다.

<div id="important" />

> 🚧 **중요!**
>
> 원활한 전환을 위해 앱 개발자는 지원 종료일 이전에 최신 SDK 버전으로 업데이트하는 것을 권장합니다.

<div id="end-of-support-vs-deprecated" />

## 지원 종료(End of support) vs 지원 중단 예정(Deprecated)

앱스플라이어는 지원 수준과 데이터 측정에 미치는 영향을 명확히 안내하기 위해 **지원 중단 예정(Deprecated)** 버전과 **지원 종료(End-of-Support)** SDK 버전을 구분합니다.

* **지원 중단 예정 버전:** 심각한 버그와 같이 이미 알려진 문제로 인해 더 이상 사용을 권장하지 않는 SDK 버전입니다. 이 버전들은 여전히 앱스플라이어로 데이터를 전송할 수 있지만, 계속 사용하는 것은 권장하지 않습니다. 지원되는 버전으로 업그레이드할 것을 강력히 권장합니다.
* **지원 종료 버전:** 모든 플랫폼에서 측정이 완전히 중단된 SDK 버전입니다. Android와 iOS 모두에서 설치, 세션 및 인앱 이벤트가 측정되지 않습니다. 해당 버전에서 발생하는 모든 트래픽은(제품 팀이 별도로 예외 처리하지 않는 한) 400 상태 코드를 수신하게 됩니다. 즉, SDK는 평소처럼 API 호출을 시도하지만 앱스플라이어 서버에서 이를 거부하므로 데이터가 처리되지 않습니다.

<div id="android-sdk-releases" />

## Android SDK 릴리스

아래 표는 지원되는 Android SDK 버전의 릴리스 노트로, 릴리스 날짜와 개발자를 위한 주요 업데이트 내용을 제공합니다. 개발자를 위한 자세한 내용은 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk">Android SDK 연동 가이드</Anchor>를 참조하세요.

| 버전 | 출시일 | 참고 사항 |
| --- | --- | --- |
| 7.0.4 | 2026-10-26 | <ul><li>`setUserEmail` API 내 Gmail 이메일 주소 처리 방식 개선</li></ul> |
| 7.0.2 | 2026-10-19 | <ul><li>신규 광고 미디에이션 파트너 2곳(Google Ad Manager 및 CloudX)에 대한 광고 수익 리포팅 지원 추가</li><li>순매출 리포팅을 위한 신규 이벤트 파라미터 추가</li><li>안정성 및 성능 개선</li></ul> |
| 7.0.1 | 2026-07-22 | <ul><li>이제 앱에서 해시 처리된 고객 이메일, 전화번호, 이름 및 Facebook 로그인 ID를 SDK에 전달하여 광고 네트워크 파트너와 공유할 수 있습니다. SDK는 해당 정보를 직접 수집하지 않습니다. 해당 데이터는 앱에서 제공하며, 일반 텍스트가 아닌 해시 처리된 값만 전송됩니다.</li><li>`setUserEmails` 및 `setPhoneNumber` 메서드가 제거되었습니다. 해당 메서드를 사용하는 개발사는 `setUserEmail` 및 `setUserPhone`으로 전환해야 합니다</li></ul> |
| 6.18.1 | 2026-05-25 | <ul><li>연결 문제로 실패한 구매 유효성 검증 요청이 캐시된 후 재시도되지 않아 구매 데이터가 누락될 수 있던 Purchase Connector 문제를 수정했습니다.</li></ul> |
| 6.18.0 | 2026-03-17 | <ul><li>안정성 개선 및 수정</li></ul> |
| 6.17.6 | 2026-03-11 | <ul><li>앱에서 설정한 AF\_STORE 값이 SDK를 통해 전송되지 않던 문제를 해결했습니다.</li></ul> |
| 6.17.5 | 2025-11-26 | <ul><li>안정성 개선 및 수정</li><li>새로운 구매 유효성 검증 API(구매 검증 및 기록)가 정식 출시되었습니다.</li></ul> |
| 6.17.4 | 2025-10-15 | <ul><li>SDK와 고급 보안 모듈 간 연동을 업데이트했습니다. 이 버전은 보안 모듈 v2.0.0 이상과 호환됩니다.</li><li>고급 보안 모듈을 사용 중이고 SDK를 v6.17.4로 업데이트하려면 보안 모듈도 v2.0.0으로 업데이트해야 합니다.</li></ul> |
| 6.17.3 | 2025-08-18 | <ul><li>기술 업데이트: 안정성 및 성능 개선</li></ul> |
| 6.17.2 | 2025-08-05 | <ul><li>기술 업데이트: targetSDKVersion 35로 업데이트됨</li></ul> |
| 6.17.1 | 2025-07-28 | <ul><li>인앱 구매 검증 API용 `validateAndLogInAppPurchase` API 업데이트(현재 베타 버전)</li><li>Google Play를 통한 기기 무결성 검증을 활성화하기 위해 Google Play Integrity API 연동 추가</li></ul> |
| 6.17.0 | 2025-04-24 | <ul><li>AppSet ID 수집 기능 지원 추가 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/install-android-sdk#collecting-appset-id">개발자 가이드</Anchor> 보기</li></ul> |
| 6.16.2 | 2025-03-02 | <ul><li>SDK 연동 시 빌드 오류를 유발할 수 있는 문제를 수정했습니다.</li></ul> |
| 6.16.1 | 2025-02-17 | <ul><li>앱스플라이어로 DMA 동의 데이터를 수동 전송하는 API 업데이트</li></ul> |
| 6.16.0 | 2024-12-17 | <ul><li>삼성 프리로드 어트리뷰션 지원 추가 <Anchor target="_blank" href="/marketers/ko/docs/set-up-appsflyer-preload-referrer-attribution#특징-및-제약-사항">더 알아보기</Anchor>.</li><li>개인정보 보호 샌드박스 어트리뷰션 API 내 매출 측정 지원 추가(비공개 베타)</li><li>안정성 문제를 해결하고 보안을 강화하기 위해 Dexguard를 v9.8.12로 업데이트했습니다.</li></ul> |
| 6.15.2 | 2024-10-10 | <ul><li>안정성 개선 및 수정 사항</li><li>개인정보 보호 샌드박스 어트리뷰션 API 관련 내부 업데이트</li></ul> |
| 6.15.1 | 2024-08-28 | 버전 업그레이드:<ul><li>targetSDKVersion: v34</li><li>Gradle: v8.7</li><li>Java: v17</li></ul> |
| 6.15.0 | 2024-07-31 | <ul><li>앱스플라이어로 광고 수익 데이터를 전송하기 위한 `logAdRevenue` 메서드 추가 **참고:** 이번 버전부터는 AdRevenue Connector를 더 이상 사용할 수 없으며, 반드시 `logAdRevenue` 메서드로 대체해야 합니다. <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/ad-revenue-1">더 보기</Anchor></li></ul> |
| 6.14.2  <br />지원 종료:  <br />2027-03-08 | 2024-06-10 | <ul><li>Unity 기반으로 빌드된 앱에서 Meta 설치 리퍼러(Meta Install Referrer)를 가져오지 못하던 문제를 해결했습니다.</li></ul> |
| 6.14.1  <br />지원 종료:  <br />2027-03-08 | 2024-05-29 | SDK 유지 관리 |
| 6.14.0  <br />지원 종료:  <br />2027-03-08 | 2024-04-18 | <ul><li>업데이트된 구매 검증 흐름에 대한 지원이 추가되었습니다. 이 기능은 현재 비공개 베타 버전입니다. 더 알아보기.</li><li>Huawei Referrer 연동이 업데이트되었습니다. <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/install-android-sdk#huawei-install-referrer">더 알아보기</Anchor>.</li></ul> |
| 6.13.1  <br />지원 종료:  <br />2027-03-08 | 2024-04-03 | SDK 유지 관리 |
| 6.13.0  <br />지원 종료:  <br />2027-03-08 | 2024-02-08 | <ul><li>Google의 신규 EU 동의 정책(DMA)에 대한 지원을 추가했습니다.</li></ul> |

<div id="unsupported-sdk-versions" />

## 지원 종료된 SDK 버전

다음 SDK 버전은 **지원 종료** 상태입니다. 해당 버전은 더 이상 앱스플라이어로 데이터를 전송할 수 없으며, 해당 버전에서 발생하는 모든 트래픽은 거부됩니다.

| 버전 | 출시일 | 참고 사항 |
| --- | --- | --- |
| 6.12.6 | 2024-01-29 | SDK 유지 관리 |
| 6.12.5 | 2023-12-18 | <ul><li>ESP 확인 흐름의 딥링크 콜백에 `original_link` 파라미터를 추가했습니다.</li></ul> |
| 6.12.4 | 2023-10-25 | <ul><li>SDK 안정성을 개선하기 위해 Dexguard를 버전 9.4.16으로 업데이트했습니다.</li></ul> |
| 6.12.3 | 2023-08-31 | SDK 유지 관리 |
| 6.12.2 | 2023-08-02 | <ul><li>Android 8.1.0 및 Android 11의 일부 기기에서 앱이 충돌할 수 있는 버그를 수정했습니다.</li></ul> |
| 6.12.1 | 2023-06-29 | <ul><li>크로스 프로모션에서 Play Store 출시가 지연되는 문제를 수정했습니다.</li><li>일부 기기에서 앱이 충돌하는 버그를 수정했습니다.</li></ul> |
| 6.12.0 | 2023-06-28 | <ul><li>지원 중단 예정 - 버전 6.12.1을 사용하세요.</li></ul> |
| 6.11.2 | 2023-06-29 | <ul><li>일부 기기에서 앱이 충돌하는 버그를 수정했습니다.</li></ul> |
| 6.11.1 | 2023-06-6 | <ul><li>지원 중단 예정 - 버전 6.12.1을 사용하세요.</li><li>SDK 초기화 후 앱이 간헐적으로 비정상 종료되던 버그를 수정했습니다.</li></ul> |
| 6.11.0 | 2023-05-16 | <ul><li>SDK가 Google Play Referrer를 가져오는 과정에서 일부 기기의 앱이 간헐적으로 멈추던 문제를 해결했습니다.</li></ul> |
| 6.10.3 | 2023-04-25 | SDK 유지 관리 |
| 6.10.2 (지원 중단 예정) |  | 지원 중단 예정 |
| 6.10.1 | 2023-03-01 | <ul><li>SDK 초기화 시 삼성 기기에서 앱이 간헐적으로 종료되던 문제를 해결했습니다. 이 문제는 SDK V6.6.0 이상을 사용하는 앱에 영향을 미쳤습니다.</li></ul> |
| 6.10.0 | 2023-02-13 | <ul><li>SDK와 앱스플라이어 서버 간의 통신을 위한 신규 앱스플라이어 도메인입니다.</li><li>빈 값이나 null 값이 전송될 때 setHost API가 변경되었습니다. <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#sethost">더 보기</Anchor></li></ul> |
| 6.9.4  <br />지원 종료:  <br />2025-09-08 | 2022-12-6 | <ul><li>광고 수익 SDK 커넥터에서 광고 수익 이벤트를 전송할 때 전환 리스너가 호출되던 문제를 해결했습니다.</li><li>광고 수익 SDK 커넥터에서 광고 수익 이벤트를 전송할 때 앱이 간헐적으로 멈추던 문제를 해결했습니다.</li></ul> |
| 6.9.3  <br />지원 종료:  <br />2025-09-08 | 2022-11-28 | <ul><li>Get Conversion Data (GCD)의 내부 요청 구조를 업데이트했습니다. **참고**: 응답 데이터는 동일하게 유지됩니다.</li><li>앱에서 ConversionListener가 null로 설정되어 있을 때도 SDK가 GCD 요청을 전송하던 문제를 해결했습니다.</li></ul> |
| 6.9.2  <br />지원 종료:  <br />2025-09-08 | 2022-10-02 | <ul><li>validateAndLogInAppPurchase API를 사용한 구매 유효성 검증 요청 시 발생하던 지연 문제를 해결했습니다.</li></ul> |
| 6.9.1  <br />지원 종료:  <br />2025-09-08 | 2022-09-19 | SDK 유지 관리 |
| 6.9.0  <br />지원 종료:  <br />2025-09-08 | 2022-09-12 | <ul><li>Xiaomi GetApps Store Referrer에 대한 지원이 추가되었습니다.</li><li>광고 수익 리포트를 위한 내부 API가 업데이트되었습니다. 이 버전부터는 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/ad-revenue-1">일반 광고 수익 SDK 커넥터</Anchor>만 지원됩니다.</li></ul> |
| 6.8.2  <br />지원 종료:  <br />2025-09-08 | 2022-08-29 | <ul><li>V6.7.0에 도입된 SDK의 캐싱 메커니즘에서 발생하여 캐시된 이벤트가 중복 전송되던 중대한 문제를 해결했습니다.</li></ul> |
| 6.8.1  <br />(지원 중단 예정)  <br />지원 종료:  <br />2025-09-08 | 2022-08-24 | <ul><li>**지원 중단 예정** V6.8.2를 사용하세요.</li></ul> |
| 6.8.0  <br />(지원 중단 예정)  <br />지원 종료:  <br />2025-09-08 | 2022-07-18 | <ul><li>**지원 중단 예정** V6.8.2를 사용하세요.</li><li>SDK에서 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#enablelocationcollection">`enableLocationCollection`</Anchor> API를 제거했습니다. 앱은 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#loglocation">`logLocation`</Anchor> API를 통해 사용자의 위치 데이터를 SDK에 직접 전달하여 계속 보고할 수 있습니다.</li><li>SDK의 `AndroidManifest.xml`에 `com.google.android.gms.permission.AD_ID` 권한을 추가했습니다. 자세한 내용은 <Anchor target="_blank" href="/marketers/ko/docs/bulletin-the-android-sdk-adds-the-ad-id-permission">여기</Anchor>를 참조하세요.</li><li>R8을 사용한 최적화 및 난독화와 관련된 문제를 수정했습니다.</li></ul> |
| 6.7.0  <br />(지원 중단 예정)  <br />지원 종료:  <br />2025-09-08 | 2022-06-19 | <ul><li>**지원 중단 예정** V6.8.2를 사용하세요.</li><li>SDK가 앱스플라이어 서버에 대한 요청을 처리하는 방법을 변경했습니다. 이번 변경에 따라 최초 앱 실행(전환) 보고 요청이 인앱 이벤트 및 다른 유형의 요청보다 우선적으로 처리됩니다. 자세한 내용은 <Anchor target="_blank" href="/marketers/ko/docs/bulletin-adding-a-priority-queue-to-the-android-sdk">여기</Anchor>를 참조하세요.</li><li>**신규 API:** <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#setdisablenetworkdata">`setDisableNetworkData`</Anchor>: 셀룰러 네트워크 정보(통신사명, 통신망 사업자명) 수집을 거부(opt-out)합니다.</li></ul> |
| 6.6.1  <br />지원 종료:  <br />2025-03-03 | 2022-05-16 | SDK 유지 관리 |
| 6.6.0  <br />지원 종료:  <br />2025-03-03 | 2022-05-01 | <ul><li>기존 사용자를 위한 다이렉트 딥링킹 흐름에서 UDL의 `onDeepLinking` 콜백에 추가 파라미터를 적용했습니다. <Anchor target="_blank" href="/marketers/ko/docs/bulletin-additional-parameters-available-for-deep-linking-existing-users">더 알아보기</Anchor>.</li></ul> |
| 6.5.4  <br />지원 종료:  <br />2025-03-03 | 2022-03-23 | SDK 유지 관리 |
| 6.5.3  <br />지원 종료:  <br />2025-03-03 | 2022-03-09 | <ul><li>**버그 수정:** 영문 외 문자가 포함된 사용자 초대 링크 생성 시 발생하던 문제를 해결했습니다.</li></ul> |
| 6.5.2  <br />지원 종료:  <br />2025-03-03 | 2022-01-26 | <ul><li>UDL에서 디퍼드 딥링크 URL을 확인하는 과정에서 발생하던 문제를 해결했습니다.</li><li>DexGuard 9.2로 업데이트했습니다.</li><li>리팩터링 및 내부 변경 사항.</li></ul> |
| 6.5.1  <br />지원 종료:  <br />2025-03-03 | 2021-12-29 | <ul><li><Anchor target="_blank" href="/marketers/ko/docs/set-up-multi-store-android-attribution#channel-name">out-of-Store with Channel 옵션</Anchor>을 사용하는 앱을 위한 UDL 기반 딥링크 처리 기능을 추가했습니다.</li></ul> |
| 6.5.0  <br />지원 종료:  <br />2025-03-03 | 2021-12-07 | <ul><li>리팩터링 및 내부 변경 사항.</li></ul> |
| 6.4.3  <br />지원 종료:  <br />2025-03-03 | 2021-11-14 | <ul><li>`V6.4.2`에서 도입된 `LinkGenerator`의 버그로 인해 URL 파라미터가 누락된 링크가 생성되던 문제를 해결했습니다.</li></ul> |
| 6.4.2  <br />지원 종료:  <br />2025-03-03 | 2021-10-24 | 다음 문제가 해결되었습니다.<ul><li>`LinkGenerator`로 생성된 커스텀 URL에 `pid` 파라미터가 두 번 추가되던 문제를 해결했습니다.</li><li>`LinkGenerator`를 사용하여 커스텀 URI 스킴을 생성할 때 `af_dp` 값에 불필요한 `/`가 추가되던 문제를 해결했습니다.</li><li>앱에서 IMEI 또는 AndroidID 중 하나만 수집하도록 트리거한 경우에도 두 정보가 모두 수집되던 문제를 해결했습니다.</li></ul> |
| 6.4.1  <br />지원 종료:  <br />2025-03-03 | 2021-10-17 | V3.5.4 이전 버전의 Gradle을 사용할 때 발생하는 컴파일 오류를 해결했습니다. |
| 6.4.0  <br />지원 종료:  <br />2025-03-03 | 2021-09-12 | **신규 API:** <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#setsharingfilterforpartners">`setSharingFilterForPartners`</Anchor>를 사용하면 SDK의 데이터 공유 대상에서 제외할 파트너를 설정할 수 있습니다.<br /><br />이번 버전부터 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#setsharingfilter">`setSharingFilter`</Anchor> 및 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#setsharingfilterforallpartners">`setSharingFilterForAllPartners`</Anchor> 지원 중단 예정(deprecated)입니다. |
| 6.3.2<br /><br />지원 종료: 2024-08-31 | 2021-06-06 | **새 API**: [`setDisableAdvertisingIdentifiers`](https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#setdisableadvertisingidentifiers) |
| 6.3.1  <br />지원 중단: 2024-08-31 | 2021-05-26 | <ul><li>**새 API**: [`performOnDeepLinking`](https://dev.appsflyer.com/hc/docs/conversion-data)</li><li>`start` 호출 전 또는 `stop` 호출 후에도 <Anchor target="_blank" href="/marketers/ko/docs/user-invite-attribution#절차">User Invite API</Anchor>를 트리거할 수 있는 기능을 추가했습니다.</li><li>**버그 수정**: `setCustomerUserId`를 호출한 후에도 `waitForCustomerUserId` 대기 상태가 해제되지 않던 문제를 해결했습니다.</li></ul> |
| 6.3.0  <br />지원 종료: 2024-08-31 | 2021-04-29 | <ul><li>**버그 수정**: 인앱 이벤트 전송 요청이 실패했을 때 `onConversionDataFail`이 잘못 호출되던 문제를 해결했습니다.</li><li>**버그 수정**: (프로드 감지를 위한) 모션 센서 지표 수집 관련 오류를 수정했습니다.</li><li>**버그 수정**: 난독화와 관련된 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/unified-deep-linking-udl">UDL</Anchor> 오류를 수정했습니다.</li><li>OneLink API에 기술 업데이트</li></ul> |
| 6.2.3  <br />지원 종료: 2024-08-31 | 2021-03-04 | SDK 유지보수 |
| 6.2.0  <br />지원 종료: 2024-08-31 | 2021-02-07 | <ul><li>**새 API**: <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#setpartnerdata">`setPartnerData`</Anchor></li></ul> |
| 6.1.4  <br />지원 종료: 2024-08-31 | 2021-01-12 | <ul><li>DexGuard V9 지원이 추가되었습니다.</li></ul> |
| 6.1.3  <br />지원 종료: 2024-08-31 | 2020-12-24 | <ul><li>**새 API**: <Anchor target="_blank" href="/marketers/ko/docs/additional-sdk-integration-guide#record-push-notifications">`addPushNotificationDeepLinkPath`</Anchor> (Movable Ink 지원)</li></ul> |
| 6.1.1  <br />지원 종료: 2024-08-31 | 2020-12-03 | <ul><li>Samsung Galaxy Store 리퍼러 지원이 추가되었습니다.</li><li>사소한 버그를 수정하고 전반적인 성능을 개선했습니다.</li></ul> |
| 6.1.0  <br />지원 종료: 2024-08-31 | 2020-11-09 | <ul><li><Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/unified-deep-linking-udl">Unified deep linking API</Anchor> 지원을 추가했습니다.</li></ul> |
| 6.0.1  <br />지원 종료: 2024-08-31 | 2020-10-28 | SDK 유지 보수 |
| 6.0.0  <br />지원 종료: 2024-08-31 | 2020-10-14 | <ul><li>지원 중단 예정(deprecation) 및 메서드명 변경을 포함한 SDK 기능과 API 전반의 주요 변경 사항이 적용되었습니다. [Learn more](/docs/appsflyer-android-sdk-release-notes#android-v600-release-notes)</li></ul> |

<div id="see-also" />

> 📄 **참고 자료**
>
> * <Anchor target="_blank" href="/marketers/ko/docs/appsflyer-sdk-version-control-policy">앱스플라이어 SDK 버전 관리 정책</Anchor>

<div data-zendesk-anchors="h_01JVHFG6PN34YFWNZKX2CYHJV8=%EC%A4%91%EC%9A%94 end-of-support-vs-deprecated=%EC%A7%80%EC%9B%90-%EC%A2%85%EB%A3%8Cend-of-support-vs-%EC%A7%80%EC%9B%90-%EC%A4%91%EB%8B%A8-%EC%98%88%EC%A0%95deprecated h_01JVHEKR4MTFV0FDHMTQW00BCS=%EC%A7%80%EC%9B%90-%EC%A2%85%EB%A3%8Cend-of-support-vs-%EC%A7%80%EC%9B%90-%EC%A4%91%EB%8B%A8-%EC%98%88%EC%A0%95deprecated android-sdk-v6=android-sdk-%EB%A6%B4%EB%A6%AC%EC%8A%A4 h_01H9ZPCP8RWF24WAZ6YYMA1GS0=android-sdk-%EB%A6%B4%EB%A6%AC%EC%8A%A4 deprecated-versions=%EC%A7%80%EC%9B%90-%EC%A2%85%EB%A3%8C%EB%90%9C-sdk-%EB%B2%84%EC%A0%84 01JHFAXXV51DHADQ7P2Q6RHFX0=%EC%A7%80%EC%9B%90-%EC%A2%85%EB%A3%8C%EB%90%9C-sdk-%EB%B2%84%EC%A0%84 h_01HDNZ774ME3SVT89JS7R4MSKE=%EC%B0%B8%EA%B3%A0-%EC%9E%90%EB%A3%8C" />
