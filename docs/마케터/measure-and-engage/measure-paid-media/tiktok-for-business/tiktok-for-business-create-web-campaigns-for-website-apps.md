---
title: TikTok for Business—웹사이트 앱용 웹 캠페인 생성하기
metadata:
  keywords:
    - Web Attribution
    - Web Attribution SDK
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2026-04-29T07:09:07Z'
  edited_at: '2026-11-25T11:54:07Z'
  id: 46191822292113
  locale: ko
  section: TikTok for Business
  section_id: 12192554266385
  url: https://support.appsflyer.com/hc/ko/articles/46191822292113
---
> **한눈에 보기:** 웹사이트 앱에 대해 TikTok Web Ads 연동을 설정하여 Events API를 통해 TikTok으로 웹 전환 시그널을 전송합니다.

<div id="overview" />

## 개요

앱스플라이어는 웹사이트 앱 캠페인을 위해 TikTok Web Ads(`tiktokweb_int`) 연동을 지원하며, 이를 통해 TikTok의 Events API로 어트리뷰션 및 전환 데이터를 직접 전송할 수 있습니다. 그러면 TikTok은 이 데이터를 활용하여 광고 타겟팅을 최적화하고, 성과를 측정하며, 맞춤 타겟을 구축할 수 있습니다.

작동 방식은 다음과 같습니다. 사용자가 TikTok 광고를 클릭하여 웹사이트에 방문한 후 구매 또는 가입 등의 웹사이트 이벤트를 완료하면, 앱스플라이어가 Events API를 통해 해당 전환 시그널을 TikTok으로 전송합니다. TikTok은 이 데이터를 사용하여 광고 타겟팅을 최적화하고 캠페인 성과를 측정합니다.

<div id="see-also" />

> 📄 **참고 문서**
>
> * <Anchor target="_blank" href="/marketers/ko/docs/web-performance-measurement-overview">웹 성과 측정 - 개요</Anchor>

<div id="important" />

> 🚧 **중요 정보!**
>
> 현재 이 연동 기능은 Events API를 통한 리인게이지먼트 포스트백 전송을 지원하지 않습니다.

<div id="prerequisites" />

### 필수 조건

웹사이트 앱용 TikTok Web Ads 연동을 활성화하기 전에 다음 사항을 미리 준비해야 합니다.

* 앱스플라이어에 설정된 웹사이트 앱
* <Anchor target="_blank" href="https://getstarted.tiktok.com/grow-your-business-gb">TikTok Ads Manager</Anchor>의 비즈니스 계정

<div id="how-to-set-up-tiktok-web-ads-for-your-website-app" />

### 웹사이트 앱용 TikTok Web Ads 설정 방법

설정 과정에는 TikTok Web Ads와 앱스플라이어 간의 연동을 정의하고, TikTok Ads Manager에서 캠페인을 구성하는 작업이 포함됩니다. 여기에는 다음 단계들이 포함됩니다.

* [파트 1: 앱스플라이어에서 TikTok Web Ads 연동 설정하기](#파트-1-앱스플라이어에서-tiktok-web-ads-연동-설정하기) (필수)
* [파트 2: TikTok Web Ads에서 앱스플라이어 연동 설정하기](#파트-2-tiktok-web-ads에서-앱스플라이어-연동-설정하기) (필수)

<div id="part-1-set-up-tiktok-web-ads-integration-in-appsflyer" />

## 파트 1: 앱스플라이어에서 TikTok Web Ads 연동 설정하기

먼저 TikTok Web Ads 연동을 활성화하고, 앱스플라이어가 Events API로 전송하는 포스트백을 설정합니다.

<div id="1-activate-the-tiktok-ads-integration" />

<Accordion title="1. TikTok Web Ads 연동 활성화하기">

TikTok Web Ads 연동을 활성화하려면:

1. 앱스플라이어의 사이드 메뉴에서 **협업** > **파트너 마켓플레이스**로 이동합니다.
2. **TikTok For Business - Advanced SRN**(또는 `tiktokweb_int`)을 검색하여 선택합니다.
3. **연동 설정**을 클릭합니다. **활성 연동** 설정 페이지로 이동합니다.
4. **연동** 탭에서 **파트너 활성화**를 켭니다. 파트너와 함께 작업하는 동안 토글은 계속 켜져 있어야 합니다.
5. **Pixel ID:** Pixel ID를 입력합니다. <Anchor target="_blank" href="https://business-api.tiktok.com/portal/docs?id=1771100865818625">TikTok 문서</Anchor>의 안내에 따라 TikTok Ads Manager에서 직접 생성하거나 조회할 수 있습니다.
6. **액세스 토큰:** 액세스 토큰을 입력합니다. 생성하거나 조회하려면 동일한 <Anchor target="_blank" href="https://business-api.tiktok.com/portal/docs?id=1771100865818625">TikTok 문서</Anchor>의 안내를 따르세요.
7. **TikTok Web Ads의 사용자 개인정보 사용 제한(CCPA):** <Anchor target="_blank" href="/marketers/ko/docs/send-opendsr-api-requests">개인정보 보호법</Anchor>을 준수하려면 이 토글을 켜세요.

> 📘 **참고사항**
>
> CCPA 준수를 활성화하면 미국 캘리포니아 또는 기타 민감한 주에 거주하는 TikTok Web Ads 사용자로부터 수집되는 데이터가 제한됩니다.

</Accordion>

<div id="2-set-inapp-event-postbacks" />

<Accordion title="2. 인앱 이벤트 포스트백 설정">

앱스플라이어 이벤트를 TikTok Web Ads 이벤트에 매핑하여, 앱스플라이어가 TikTok Ads로 전송할 웹 전환 이벤트를 정의할 수 있습니다. 이러한 포스트백은 TikTok Ads Manager에서 확인할 수 있으며, TikTok은 매핑된 이벤트를 캠페인 최적화 및 리포팅에 활용합니다.

<div id="note-1" />

> 📘 **참고 사항**
>
> 어트리뷰션이 완료되면 앱스플라이어가 TikTok Web Ads로 인앱 이벤트 포스트백을 전송합니다. 어트리뷰션에는 평균 1시간 40분에서 2시간 40분 정도가 소요됩니다.

인앱 이벤트 포스트백을 설정하려면:

1. **인앱 이벤트 포스트백**을 켜세요.
2. 필요한 경우 인앱 이벤트 포스트백 기간을 설정하세요. 인앱 이벤트 포스트백 윈도우 설정에 대한 자세한 내용은 <Anchor target="_blank" href="/marketers/ko/docs/in-app-event-postback-configuration#인앱-이벤트-포스트백-기간">인앱 이벤트 포스트백 설정</Anchor>에서 확인하세요.
3. 목록에 이벤트를 추가하려면 **이벤트 추가**를 클릭합니다.
4. **앱스플라이어 이벤트** 열의 드롭다운 목록에서 이벤트 이름을 선택합니다. 앱스플라이어는 웹사이트에 연동된 Web SDK 또는 사용자가 앱스플라이어로 전송하는 S2S(server-to-server) 이벤트를 통해 해당 이벤트 이름을 수신합니다.
5. **파트너 이벤트에 매핑됨** 열에서 가장 적합한 사전 정의된 파트너 이벤트를 선택합니다.
6. **사용자 대상** 열에서 적절한 옵션을 선택합니다.
   * **해당 파트너 전용**: TikTok Web Ads에 귀속된(어트리뷰션된) 이벤트만 전달하도록 설정합니다.
   * **오가닉을 포함한 모든 미디어 소스**: 어트리뷰션 소스와 관계없이 모든 이벤트를 전송합니다.
7. **포함** 열에서 이벤트를 매출 값과 함께 전송할지 여부를 선택합니다. <Anchor target="_blank" href="/marketers/ko/docs/in-app-event-postback-configuration#포스트백에-포함할-데이터">포스트백에 포함할 데이터</Anchor>를 참조하세요.

   <div id="note-2" />

   > 📘 **참고 사항**
   >
   > * 구매 이벤트를 설정하는 경우 **포함** 열을 **값 및 매출**로 지정하세요. 다른 옵션을 선택하면 포스트백 전송에 실패하게 됩니다.
   > * 현재는 구매 이벤트에만 매출 포함 설정을 적용할 수 있습니다.

8. [선택 사항] **조건 추가** 아이콘을 클릭하여 이벤트에 대한 <Anchor target="_blank" href="/marketers/ko/docs/in-app-event-postback-configuration#조건부-인앱-이벤트-포스트백">조건을 설정</Anchor>합니다.
9. 연동 저장을 클릭합니다.

<div id="note-3" />

> 📘 **Note**
>
> 웹사이트에서 TikTok Pixel도 함께 실행 중인 경우, 앱스플라이어가 이벤트를 중복 제거할 수 있도록 동일한 이벤트 ID를 앱스플라이어와 TikTok 양쪽 모두에 전송하세요.
>
> * 앱스플라이어로 전송하는 이벤트 페이로드에 `af_customer_event_id`를 포함하되, Web SDK의 경우 `eventValue` 내에, S2S(server-to-server) API의 경우 `event_value` 내에 삽입합니다.
> * 해당하는 Pixel 이벤트에도 동일한 값을 전송하세요.
>
> 앱스플라이어는 이 값을 이벤트 ID로 TikTok에 전달합니다. 그런 다음 TikTok은 이 값을 사용하여 앱스플라이어로부터 수신한 서버 측 이벤트와 Pixel 이벤트를 중복 제거하므로, 앱스플라이어가 전환을 한 번만 집계하도록 합니다.
>
> `af_customer_event_id`를 전송하지 않으면 앱스플라이어가 이벤트 ID를 자동으로 생성합니다. 이 ID는 귀사의 Pixel 이벤트와 일치하지 않습니다.
>
> 자세한 내용은 <Anchor target="_blank" href="/marketers/ko/docs/integrate-appsflyer-web-sdk">[베타] 앱스플라이어 Web SDK 연동</Anchor>을 참조하세요.

</Accordion>

<div id="part-2-set-up-appsflyer-integration-in-tiktok-web-ads" />

## 파트 2: TikTok Web Ads에서 앱스플라이어 연동 설정하기

TikTok Ads Manager에서 다음 단계를 완료하세요.

<div id="1-set-the-campaign-type-objective-and-goals" />

<Accordion title="1. 캠페인 유형, 목표, 목표를 설정합니다">

앱스플라이어에서 전송되는 사전 정의된 인앱 이벤트 중 원하는 항목을 캠페인 목표로 선택할 수 있습니다. 웹사이트 전환 목표에 부합하는 캠페인 목표를 선택하세요(예: 웹사이트 트래픽 유도 또는 온사이트 전환 최적화).

</Accordion>

<div id="2-set-destination-url" />

<Accordion title="2. 목적지 URL 설정">

1. **도착 페이지** 아래의 **웹사이트 URL** 필드에 웹사이트 URL을 입력하세요. 이는 사용자가 광고를 클릭한 후 랜딩하는 페이지입니다.

   **웹사이트 URL**이 기본 도착 페이지 옵션입니다. 사용자가 광고를 클릭하면 웹사이트로 직접 랜딩하여 전환 이벤트를 완료합니다.
2. **[대안] AF 어트리뷰션 링크(OneLink):** 사용자를 모바일 앱으로 리디렉션하되 앱이 없는 경우 웹사이트로 폴백하도록 하려면, 도착 페이지 URL 대신 AF 어트리뷰션 링크(OneLink)를 사용할 수 있습니다.
3. **URL 매개변수 만들기**를 클릭하여 도착 페이지 URL에 URL 매개변수를 추가합니다.
4. **사용자 지정 매개변수** 아래에서 **매개변수 추가**를 클릭합니다.
5. 앱스플라이어 매개변수를 해당 TikTok 값에 매핑합니다:

| AF 매개변수 | TikTok 값에 매핑 |
| --- | --- |
| `pid` | `tiktokweb_int` |
| `C` | `__campaign_name__` |
| `af_c_id` | `__campaign_id__` |
| `af_adset` | `__aid_name__` |
| `af_adset_id` | `__aid__` |
| `af_ad` | `__cid_name__` |
| `af_ad_id` | `__cid__` |

   <div id="note-4" />

   > 📘 **참고 사항**
   >
   > 캠페인 분석을 간소화하려면 캠페인 이름의 접두사 또는 접미사로 캠페인 유형(웹 또는 모바일)을 포함하세요(예: `campaign-name_web`).


   URL 매개변수 구성 및 트래픽 소스 확인에 대한 모범 사례는 <Anchor target="_blank" href="/marketers/ko/docs/about-traffic-source-resolution">트래픽 소스 확인 정보</Anchor>를 참조하세요.

   생성된 URL의 예시는 다음과 같습니다:

   ```http
   https://www.example.com?pid=tiktokweb_int&c=__campaign_name__&af_c_id=__campaign_id__&af_adset=__aid_name__&af_adset_id=__aid__&af_ad=__cid_name__&af_ad_id=__cid__
   ```

   <div id="note-5" />

   > 📘 **참고**
   >
   > 광고가 클릭되면 TikTok이 도착 페이지 URL에 `ttclid={{ttclid}}`을 자동으로 추가합니다.


</Accordion>

<div id="view-web-attribution-data" />

## 웹 어트리뷰션 데이터 보기

웹 전환 이벤트는 `media_source` 필드의 `tiktokweb_int` PID 아래에 리포트됩니다. 웹 어트리뷰션 데이터를 보려면 로데이터 리포트를 사용하고 `media_source = tiktokweb_int`으로 필터링하여 TikTok 웹사이트 앱 전환을 분리하세요.

웹사이트 앱 캠페인에 대한 대시보드 리포팅은 아직 지원되지 않습니다. 웹 캠페인 성과를 다른 채널과 함께 분석할 수 있는 통합 리포팅 보기는 향후 릴리스에서 제공될 예정입니다.

<div id="measure-cost-clicks-and-impressions" />

## 비용, 클릭수 및 노출수 측정

대시보드 및 Cost ETL 리포트에서 웹 어트리뷰션 데이터와 함께 TikTok 비용, 클릭수 및 노출수를 측정하세요(ROI360 고객 전용).

1. **웹 앱에서 TikTok을 비용 연동으로 연결:** **비용** 탭 또는 **비용 설정** 페이지로 이동하여 `tiktokglobal_int`을 통해 연결하세요. 단계별 지침은 <Anchor target="_blank" href="/marketers/ko/docs/set-up-roi360-cost-api-to-measure-cost-data">비용 데이터 측정을 위한 ROI360 비용 API 설정</Anchor>을 참조하세요.
2. **랜딩 페이지 URL에 캠페인 ID 추가:** 랜딩 페이지 URL에 전체 캠페인 계층 구조와 함께 `af_c_id`를 포함하세요. 이를 통해 비용, 클릭수 및 노출수가 가장 세분화된 수준에서 웹 어트리뷰션 데이터와 매칭됩니다.

<div id="traits-and-limitations" />

## 특징과 제한 사항

| 항목 | 참고 |
| --- | --- |
| 리인게이지먼트 | Events API를 통한 리인게이지먼트 포스트백은 현재 지원되지 않습니다. |
| 포스트백 전송 시점 | 어트리뷰션이 완료되면 앱스플라이어가 TikTok Web Ads로 포스트백을 전송합니다. 어트리뷰션에는 평균 1시간 40분에서 2시간 40분 정도가 소요됩니다. |

<div data-zendesk-anchors="overview=%EA%B0%9C%EC%9A%94 h_01KQC152Q49R7P96BPMMZGVZWS=%EA%B0%9C%EC%9A%94 h_01KQC25PY3PPRTQBJ7K8NV3JWQ=%EC%B0%B8%EA%B3%A0-%EB%AC%B8%EC%84%9C h_01KQC152Q42VT7XKTGCEJV7V7S=%EC%A4%91%EC%9A%94-%EC%A0%95%EB%B3%B4 prerequisites=%ED%95%84%EC%88%98-%EC%A1%B0%EA%B1%B4 h_01KQC152Q4A31VJ1JTXWJG6CN0=%ED%95%84%EC%88%98-%EC%A1%B0%EA%B1%B4 how-to-set-up-tiktok-ads-for-your-website-app=%EC%9B%B9%EC%82%AC%EC%9D%B4%ED%8A%B8-%EC%95%B1%EC%9A%A9-tiktok-web-ads-%EC%84%A4%EC%A0%95-%EB%B0%A9%EB%B2%95 h_01KQC152Q4S1VTK7BGWPHHD27W=%EC%9B%B9%EC%82%AC%EC%9D%B4%ED%8A%B8-%EC%95%B1%EC%9A%A9-tiktok-web-ads-%EC%84%A4%EC%A0%95-%EB%B0%A9%EB%B2%95 part-1-set-up-tiktok-ads-integration-in-appsflyer=%ED%8C%8C%ED%8A%B8-1-%EC%95%B1%EC%8A%A4%ED%94%8C%EB%9D%BC%EC%9D%B4%EC%96%B4%EC%97%90%EC%84%9C-tiktok-web-ads-%EC%97%B0%EB%8F%99-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0 h_01KQC152Q4J5ZCSFVM8EZ8ZBTZ=%ED%8C%8C%ED%8A%B8-1-%EC%95%B1%EC%8A%A4%ED%94%8C%EB%9D%BC%EC%9D%B4%EC%96%B4%EC%97%90%EC%84%9C-tiktok-web-ads-%EC%97%B0%EB%8F%99-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0 h_01KQC152Q4WDH8W6AVV679JPGS=1-activate-the-tiktok-ads-integration h_01KQC152Q492SBJMJ3J10B1R84=%EC%B0%B8%EA%B3%A0%EC%82%AC%ED%95%AD h_01KQC152Q4QWF2996MBS0BYCK7=2-set-inapp-event-postbacks h_01KQC152Q4POSTBKDELAY1=%EC%B0%B8%EA%B3%A0-%EC%82%AC%ED%95%AD h_01KQC152Q4561EWHVKB7A1AWDX=%EC%B0%B8%EA%B3%A0-%EC%82%AC%ED%95%AD-1 part-2-set-up-appsflyer-integration-in-tiktok-ads=%ED%8C%8C%ED%8A%B8-2-tiktok-web-ads%EC%97%90%EC%84%9C-%EC%95%B1%EC%8A%A4%ED%94%8C%EB%9D%BC%EC%9D%B4%EC%96%B4-%EC%97%B0%EB%8F%99-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0 h_01KQC152Q4NKQHF75Y14XCCFNH=%ED%8C%8C%ED%8A%B8-2-tiktok-web-ads%EC%97%90%EC%84%9C-%EC%95%B1%EC%8A%A4%ED%94%8C%EB%9D%BC%EC%9D%B4%EC%96%B4-%EC%97%B0%EB%8F%99-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0 h_01KQC152Q4TMJ0F09Q1PZYV71A=1-set-the-campaign-type-objective-and-goals h_01KQC152Q414XNHHR0Q2B8ZCST=2-set-destination-url h_01KQC152Q4F3WQKETR34WRHACT=%EC%B0%B8%EA%B3%A0-%EC%82%AC%ED%95%AD-2 h_01KQC152Q4BYHRW52BYBJHBGJ4=%EC%B0%B8%EA%B3%A0 view-web-attribution-data=%EC%9B%B9-%EC%96%B4%ED%8A%B8%EB%A6%AC%EB%B7%B0%EC%85%98-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%B3%B4%EA%B8%B0 h_01KQC152Q45QE5M5BGD4RJNFR9=%EC%9B%B9-%EC%96%B4%ED%8A%B8%EB%A6%AC%EB%B7%B0%EC%85%98-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%B3%B4%EA%B8%B0 h_01KQD9Z1XY7AB3CDE4FGHTKLM=%EB%B9%84%EC%9A%A9-%ED%81%B4%EB%A6%AD%EC%88%98-%EB%B0%8F-%EB%85%B8%EC%B6%9C%EC%88%98-%EC%B8%A1%EC%A0%95 measure-cost-clicks-and-impressions=%EB%B9%84%EC%9A%A9-%ED%81%B4%EB%A6%AD%EC%88%98-%EB%B0%8F-%EB%85%B8%EC%B6%9C%EC%88%98-%EC%B8%A1%EC%A0%95 traits-and-limitations=%ED%8A%B9%EC%A7%95%EA%B3%BC-%EC%A0%9C%ED%95%9C-%EC%82%AC%ED%95%AD h_01KQC152Q45WC7HNZ64T98JJ6Y=%ED%8A%B9%EC%A7%95%EA%B3%BC-%EC%A0%9C%ED%95%9C-%EC%82%AC%ED%95%AD" />
