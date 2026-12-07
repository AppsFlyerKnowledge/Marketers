---
title: 캠페인 링크의 파라미터와 동작을 확인하세요
metadata:
  keywords:
    - Marketers
    - discover
    - Social-to-App
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-asaf-mashiah
    - Marketers
    - Social-to-App
  created_at: '2023-07-03T11:56:14Z'
  edited_at: '2026-12-04T12:07:28Z'
  id: 16678138044689
  locale: ko
  section: Deep linking using OneLink
  section_id: 6551203111057
  url: https://support.appsflyer.com/hc/ko/articles/16678138044689
---
> **한눈에 보기:** 앱스플라이어 캠페인 링크에 포함된 파라미터를 확인하고, 예상되는 사용자 경험과 링크 동작을 이해합니다.

<div id="about-link-discovery" />

## 링크 검색

링크 검색 기능을 통해 링크 파라미터와 링크가 의도한 예상 사용자 경험을 비롯해 앱스플라이어 캠페인 링크에 관한 정보를 확인할 수 있습니다.

<div id="benefits" />

### 장점

링크 검색은 광고주에게 다음과 같은 도움을 줍니다.

* 링크의 의미와 동작에 대한 더 깊은 이해.
* 링크 생성을 담당하는 팀과 소통.
* 캠페인에 링크를 게시하기 전에 링크 세부 정보 확인.
* 예기치 않은 동작 해결.
* 어트리뷰션 파라미터를 확인하여 대시보드에서 무엇을 살펴봐야 하는지 파악.

<div id="information-available-via-link-discovery" />

### 링크 검색을 통해 얻을 수 있는 정보

링크 검색에서는 URL에 관한 다음 정보를 확인할 수 있습니다.

* **일반 세부 정보**: 링크의 대상 앱, 생성 소스(예: OneLink 관리 페이지 또는 API), 링크의 기반이 되는 OneLink 템플릿, 링크 만료일 및 갱신 기간에 대한 정보.   
  **참고:** 생성 소스가 'Unknown'인 경우, UI(OneLink 관리)를 통해 생성된 레거시 링크이거나 소스 호출자 저장 이전에 다른 방식(Bulk/API/SDK)으로 생성된 오래된 링크일 가능성이 높습니다.
* **파라미터**: 범주별로 표시되는 링크에 포함된 모든 파라미터와 해당 값.   
  **참고:** <Anchor target="_blank" href="/marketers/ko/docs/set-up-your-domain-redirect-allowlist">리디렉션 허용 목록</Anchor>에 없는 도메인으로 리디렉션되는 경우 알림이 표시됩니다.
* **기능**: 리타겟팅, 딥링킹, 소셜 미디어 미리보기, 소셜 미디어 랜딩 페이지 등 링크에 활성화된 다양한 기능.
* **리디렉션**: 사용자의 기기와 플랫폼, 앱 설치 여부에 따라 링크가 사용자를 어디로 리디렉션하도록 설정되어 있는지에 관한 요약.

<div id="using-link-discovery" />

## 링크 검색 사용하기

**링크 검색을 사용하여 URL에 대한 정보를 확인하려면**:

1. 앱스플라이어 사이드 메뉴에서 **참여** > **링크 검색**을 선택하세요.
2. URL을 입력하고 **검색**을 클릭하세요.

<div id="specifications-and-limitations" />

## 사양 및 제한 사항

| 사양 | 설명 |
| --- | --- |
| 링크 검색에서 지원하는 링크 | <ul><li>앱스플라이어를 통해 생성된 숏 또는 롱 URL. 단일 플랫폼 링크이든 원링크를 통해 생성된 다중 플랫폼 링크이든 무관.</li><li>앱스플라이어 UI에서 API, SDK 및 대량 생성을 통해 생성된 링크.</li><li>브랜드 도메인이 적용된 링크.</li></ul> |
| 대행사 | 지원되지 않음 |
| 광고 네트워크 | 지원되지 않음 |
| 노출 URL | 지원되지 않음 |
| 크로스 플랫폼 링크 | 지원되지 않음 |

<div data-zendesk-anchors="what-is-app-attribution=%EB%A7%81%ED%81%AC-%EA%B2%80%EC%83%89 h_01HKW0CMGXXFKEY7W0NCN1SH76=%EB%A7%81%ED%81%AC-%EA%B2%80%EC%83%89 benefits=%EC%9E%A5%EC%A0%90 h_01HKW0CMGXEAYPDFMR4QCS9F52=%EC%9E%A5%EC%A0%90 information-available-via-link-discovery=%EB%A7%81%ED%81%AC-%EA%B2%80%EC%83%89%EC%9D%84-%ED%86%B5%ED%95%B4-%EC%96%BB%EC%9D%84-%EC%88%98-%EC%9E%88%EB%8A%94-%EC%A0%95%EB%B3%B4 h_01HKW0CMGXHZ2NYP6YVPW6QNX3=%EB%A7%81%ED%81%AC-%EA%B2%80%EC%83%89%EC%9D%84-%ED%86%B5%ED%95%B4-%EC%96%BB%EC%9D%84-%EC%88%98-%EC%9E%88%EB%8A%94-%EC%A0%95%EB%B3%B4 using-link-discovery=%EB%A7%81%ED%81%AC-%EA%B2%80%EC%83%89-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0 h_01HKW0CMGXD4Z0J7CCKJFZNVCG=%EB%A7%81%ED%81%AC-%EA%B2%80%EC%83%89-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0 specifications-and-limitations=%EC%82%AC%EC%96%91-%EB%B0%8F-%EC%A0%9C%ED%95%9C-%EC%82%AC%ED%95%AD h_01HKW0CMGXX4VXBHFGG3TGGPRV=%EC%82%AC%EC%96%91-%EB%B0%8F-%EC%A0%9C%ED%95%9C-%EC%82%AC%ED%95%AD" />
