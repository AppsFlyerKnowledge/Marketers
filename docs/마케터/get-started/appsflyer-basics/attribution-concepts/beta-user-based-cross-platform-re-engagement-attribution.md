---
title: '[베타] 사용자 기반 크로스 플랫폼 리인게이지먼트 어트리뷰션'
metadata:
  keywords:
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-moran-davida
    - Marketers
    - Cross-Platform Measurement
  created_at: '2026-04-05T12:40:10Z'
  edited_at: '2026-11-22T11:50:31Z'
  id: 45444294953361
  locale: ko
  section: Attribution concepts
  section_id: 6551394235409
  url: https://support.appsflyer.com/hc/ko/articles/45444294953361
---
> **한눈에 보기:** 크로스 플랫폼 리인게이지먼트 어트리뷰션이 플랫폼 전반에서 기존 사용자를 제품으로 다시 유입시킨 미디어 소스에 기여도를 부여하는 방식을 알아보세요.

<div id="about-cross-platform-re-engagement-attribution" />

## 크로스 플랫폼 리인게이지먼트 어트리뷰션 개요

크로스 플랫폼 리인게이지먼트 어트리뷰션은 기존 유입 소스뿐 아니라 최근 광고 인게이지먼트를 기준으로 사용자 코호트도 측정할 수 있도록 <Anchor target="_blank" href="/marketers/ko/docs/beta-user-based-cross-platform-attribution">사용자 기반 크로스 플랫폼 어트리뷰션</Anchor> 모델을 확장합니다.

크로스 플랫폼 사용자 유입 어트리뷰션에서는 지속적으로 유지되는 Customer User ID (CUID)를 사용해 기기와 플랫폼 전반의 이벤트를 연결하고, 특정 사용자의 모든 활동에 대한 기여도를 첫 전환을 유도한 최초 미디어 소스에 부여합니다. 따라서 사용자 여정이 어디에서 발생하든 통합된 관점에서 살펴볼 수 있습니다.

크로스 플랫폼 리인게이지먼트 어트리뷰션은 이 모델에 레이어를 추가합니다. 최초 유입 소스에만 기여도를 부여하는 대신, 일정 기간 활동이 없던 기존 사용자를 제품으로 다시 유입시킨 미디어 소스에도 기여도를 부여합니다. 이를 통해 캠페인이 실행된 기기나 플랫폼뿐 아니라 전체 제품 라인에 미친 실제 영향을 측정할 수 있습니다.

두 모델의 관계는 다음과 같습니다:

|  | 크로스 플랫폼 사용자 유입 어트리뷰션 | 크로스 플랫폼 리인게이지먼트 어트리뷰션 |
| --- | --- | --- |
| **측정 대상** | 첫 전환 및 이후의 모든 활동 | 비활성 기간 이후 기존 사용자의 재활성화 |
| **기여도 부여 대상** | 최초 유입 소스 | 리인게이지먼트 미디어 소스(예: Meta) |
| **범위** | 비활성 복원 윈도우 내의 모든 이벤트 | 리인게이지먼트 윈도우 내의 이벤트만 해당 |
| **설정** | 제품 라인 수준에서 설정됨 | 옵트인 방식으로, 제품군 수준에서 기존 사용자 획득 설정 위에 추가로 구성됨 |

리인게이지먼트 어트리뷰션은 사용자 유입 어트리뷰션과 함께 작동하므로, 사용자를 처음 유입시킨 소스와 다시 유입시킨 소스를 동일한 리포팅 화면에서 확인할 수 있습니다.

<div id="how-does-re-engagement-attribution-work" />

## 리인게이지먼트 어트리뷰션은 어떻게 작동하나요

인앱 이벤트가 리인게이지먼트를 유도한 미디어 소스에 어트리뷰션되려면 다음 조건을 모두 충족해야 합니다:

* **크로스 플랫폼 리인게이지먼트 활성화:** 앱스플라이어 설정에서 해당 제품군의 리인게이지먼트 어트리뷰션을 활성화해야 합니다.
* **CUID가 존재함:** 이벤트에는 동일한 제품군에서 이전에 확인된 CUID와 일치하는 유효한 Customer User ID (CUID)가 포함되어야 합니다. 앱스플라이어는 이를 통해 신규 사용자가 아닌 재방문 사용자를 식별합니다.
* **리타겟팅 비활성 기간이 경과함:** 마지막으로 확인된 시점 이후 리인게이지먼트를 위한 최소 비활성 기간 동안 해당 CUID가 감지되지 않아야 합니다. 이 기간에 이벤트가 발생하면 리인게이지먼트로 집계되지 않고 원래 유입 소스에 어트리뷰션됩니다.
* **리인게이지먼트 기간 내 이벤트 발생:** 조건을 충족하는 리인게이지먼트 어트리뷰션이 감지되면 리인게이지먼트 기간이 시작됩니다. 이 기간에 발생한 인앱 이벤트만 리인게이지먼트를 유도한 미디어 소스에 어트리뷰션됩니다. 기간이 종료된 후 발생한 이벤트는 원래 유입 소스에 어트리뷰션됩니다.

<div id="cross-platform-re-engagement-user-journey-example" />

## 크로스 플랫폼 리인게이지먼트 사용자 여정 예시

다음 예시는 동일한 사용자 여정을 두 가지 방식으로 보여줍니다. 첫 번째는 크로스 플랫폼 리인게이지먼트가 적용되지 않은 경우이며, 두 번째는 리인게이지먼트를 옵트인하여 활성화한 경우입니다. 두 가지를 비교하면 리인게이지먼트가 어트리뷰션을 어떻게 변화시키는지 명확하게 알 수 있습니다.

<div id="user-journey-without-re-engagement" />

<Accordion title="리인게이지먼트가 없는 사용자 여정">

세 가지 플랫폼을 거치는 사용자 여정을 살펴보겠습니다. Google 광고를 통해 사용자가 모바일 앱을 설치하고, Customer User ID를 사용하여 가입합니다. 이후 Meta 광고를 통해 동일한 사용자가 웹 플랫폼을 방문하여 똑같은 고객 사용자 ID로 로그인합니다. 로그인한 후 사용자는 모바일에서 $100 및 $50 상당의 구매 두 건을 진행합니다.

<Image align="center" alt="" src="https://files.readme.io/0cd29d386c9b8b83811aa048174ba38b25a551e060c64409b27b1735bb4051eb-45444733164945.png" />

이 예시에서는 리인게이지먼트가 활성화되지 않았으므로 모든 활동이 원래 유입 소스인 Google Ads에 어트리뷰션됩니다. $100 및 $50 구매와 두 플랫폼 활성화(모바일 및 웹)는 모두 Google에 귀속됩니다. Meta 광고가 웹 설치를 유도했지만, 크로스 플랫폼 어트리뷰션에서는 Meta의 성과로 인정되지 않습니다.

| 미디어 소스 | 총 어트리뷰션 | 신규 사용자 유입 | 재참여 | 플랫폼 활성화 | 모바일 | 웹 | LTV |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Google | 1 | 1 | 0 | 2 | 1 | 1 | $150 |
| Meta | 0 | 0 | 0 | 0 | 0 | 0 | $0 |

</Accordion>

<div id="user-journey-with-re-engagement" />

<Accordion title="리인게이지먼트가 포함된 사용자 여정">

사용자 여정은 위의 여정과 동일합니다. 차이점은 제품군에서 리인게이지먼트를 사용하도록 설정했다는 것입니다.

<Image align="center" alt="" src="https://files.readme.io/9981d9d9ffc20841778f390941f7759d9ff0c3e630e14e4578dc001c9d692cbf-45444733163409.png" />

이 사례에서는 리타겟팅 비활성화 기간에 따라 Meta가 유도한 웹 로그인이 리인게이지먼트 이벤트로 인정되는지가 결정됩니다. 비활성화 기간은 고객의 사용자 ID가 마지막으로 확인된 모바일 가입 시점부터 시작됩니다. 웹 로그인 전에 충분한 시간이 경과하여 로그인이 리인게이지먼트 비활성 기간 이후에 발생하면, Meta가 리인게이지먼트 성과로 인정받습니다.

Meta가 리인게이지먼트 성과로 인정되면 리인게이지먼트 기간이 시작됩니다. 이 기간 내에 발생하는 모든 인앱 이벤트는 Meta에 어트리뷰션됩니다. 이 예시에서 $100 상당의 구매는 리인게이지먼트 기간 내에 발생했으므로 Meta에 어트리뷰션됩니다. $50 상당의 구매는 리인게이지먼트 기간이 끝난 후 발생했으므로 Google에 다시 어트리뷰션됩니다.

| 미디어 소스 | 총 어트리뷰션 | 신규 사용자 유입 | 재참여 | 플랫폼 활성화 | 모바일 | 웹 | LTV |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 구글 | 1 | 1 | 0 | 1 | 1 | 0 | $50 |
| Meta | 1 | 0 | 1 | 1 | 0 | 1 | $100 |

</Accordion>

<div id="set-up-cross-platform-re-engagement-attribution" />

## 크로스 플랫폼 리인게이지먼트 어트리뷰션 설정하기

크로스 플랫폼 리인게이지먼트 어트리뷰션을 설정하려면 제품 라인 설정에 더해 앱스플라이어에서 리인게이지먼트 관련 설정 몇 가지를 적용해야 합니다. 자세한 내용은 <Anchor target="_blank" href="/marketers/ko/docs/product-line-group-apps-for-cross-platform-attribution#how-to-create-a-product-line">제품 라인 생성 방법</Anchor>을 참조하십시오.

<div id="view-cross-platform-attribution-results" />

## 크로스 플랫폼 어트리뷰션 결과 보기

<div id="see-also" />

> 📄 **참고 자료**
>
> * <Anchor target="_blank" href="/marketers/ko/docs/end-user-events-cross-platform-report-in-data-locker">Data Locker 최종 사용자 이벤트 크로스 플랫폼 보고서</Anchor>
> * <Anchor target="_blank" href="/marketers/ko/docs/my-dashboards#crossplatform-dashboard">크로스 플랫폼 대시보드</Anchor>

<div data-zendesk-anchors="about-cross-platform-re-engagement-attribution=%ED%81%AC%EB%A1%9C%EC%8A%A4-%ED%94%8C%EB%9E%AB%ED%8F%BC-%EB%A6%AC%EC%9D%B8%EA%B2%8C%EC%9D%B4%EC%A7%80%EB%A8%BC%ED%8A%B8-%EC%96%B4%ED%8A%B8%EB%A6%AC%EB%B7%B0%EC%85%98-%EA%B0%9C%EC%9A%94 h_01KNEVA6TAJZRZYS11Z0Q59AQJ=%ED%81%AC%EB%A1%9C%EC%8A%A4-%ED%94%8C%EB%9E%AB%ED%8F%BC-%EB%A6%AC%EC%9D%B8%EA%B2%8C%EC%9D%B4%EC%A7%80%EB%A8%BC%ED%8A%B8-%EC%96%B4%ED%8A%B8%EB%A6%AC%EB%B7%B0%EC%85%98-%EA%B0%9C%EC%9A%94 how-does-re-engagement-attribution-work=%EB%A6%AC%EC%9D%B8%EA%B2%8C%EC%9D%B4%EC%A7%80%EB%A8%BC%ED%8A%B8-%EC%96%B4%ED%8A%B8%EB%A6%AC%EB%B7%B0%EC%85%98%EC%9D%80-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%9E%91%EB%8F%99%ED%95%98%EB%82%98%EC%9A%94 h_01KNEVA6TASWZ0S6HH5QT0ZZF0=%EB%A6%AC%EC%9D%B8%EA%B2%8C%EC%9D%B4%EC%A7%80%EB%A8%BC%ED%8A%B8-%EC%96%B4%ED%8A%B8%EB%A6%AC%EB%B7%B0%EC%85%98%EC%9D%80-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%9E%91%EB%8F%99%ED%95%98%EB%82%98%EC%9A%94 a-cross-platform-re-engagement-user-journey-example=%ED%81%AC%EB%A1%9C%EC%8A%A4-%ED%94%8C%EB%9E%AB%ED%8F%BC-%EB%A6%AC%EC%9D%B8%EA%B2%8C%EC%9D%B4%EC%A7%80%EB%A8%BC%ED%8A%B8-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%97%AC%EC%A0%95-%EC%98%88%EC%8B%9C h_01KNEVA6TA5PVF5E8YWFE13QAQ=%ED%81%AC%EB%A1%9C%EC%8A%A4-%ED%94%8C%EB%9E%AB%ED%8F%BC-%EB%A6%AC%EC%9D%B8%EA%B2%8C%EC%9D%B4%EC%A7%80%EB%A8%BC%ED%8A%B8-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%97%AC%EC%A0%95-%EC%98%88%EC%8B%9C h_01KNEVA6TAPFZ48SHNN1F8Y8P5=user-journey-without-re-engagement h_01KNEVA6TA0ZRG6Z6A38JGEFAQ=user-journey-with-re-engagement set-up-cross-platform-re-engagement-attribution=%ED%81%AC%EB%A1%9C%EC%8A%A4-%ED%94%8C%EB%9E%AB%ED%8F%BC-%EB%A6%AC%EC%9D%B8%EA%B2%8C%EC%9D%B4%EC%A7%80%EB%A8%BC%ED%8A%B8-%EC%96%B4%ED%8A%B8%EB%A6%AC%EB%B7%B0%EC%85%98-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0 h_01KNEVH8QZ2K59BJX0HZ908FXR=%ED%81%AC%EB%A1%9C%EC%8A%A4-%ED%94%8C%EB%9E%AB%ED%8F%BC-%EB%A6%AC%EC%9D%B8%EA%B2%8C%EC%9D%B4%EC%A7%80%EB%A8%BC%ED%8A%B8-%EC%96%B4%ED%8A%B8%EB%A6%AC%EB%B7%B0%EC%85%98-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0 view-cross-platform-attribution-results=%ED%81%AC%EB%A1%9C%EC%8A%A4-%ED%94%8C%EB%9E%AB%ED%8F%BC-%EC%96%B4%ED%8A%B8%EB%A6%AC%EB%B7%B0%EC%85%98-%EA%B2%B0%EA%B3%BC-%EB%B3%B4%EA%B8%B0 h_01KNEVH8QZNV046JAF9PRADK4E=%ED%81%AC%EB%A1%9C%EC%8A%A4-%ED%94%8C%EB%9E%AB%ED%8F%BC-%EC%96%B4%ED%8A%B8%EB%A6%AC%EB%B7%B0%EC%85%98-%EA%B2%B0%EA%B3%BC-%EB%B3%B4%EA%B8%B0 h_01KNEVH8QZK4J276D8RPBH15JY=%EC%B0%B8%EA%B3%A0-%EC%9E%90%EB%A3%8C" />
