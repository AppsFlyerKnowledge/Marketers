---
title: Data Locker 광고주 리포트
metadata:
  keywords:
    - Advertisers
    - Premium Feature
    - Marketers
    - Data Locker
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-rona-einat
    - Marketers
    - Data Locker
  created_at: '2021-11-11T09:48:51Z'
  edited_at: '2026-12-10T13:27:28Z'
  id: 4410643856657
  locale: ko
  section: Data Locker
  section_id: 6550945728657
  url: https://support.appsflyer.com/hc/ko/articles/4410643856657
---
> **한눈에 보기:** Data Locker를 통해 이용할 수 있는 집계 데이터 및 로우 데이터 리포트

<div id="reports-available-via-data-locker-for-advertisers" />

## 광고주용 Data Locker를 통해 이용할 수 있는 리포트

<table><colgroup><col/><col/><col/></colgroup><thead><tr><th>데이터 유형</th><th>리포트 그룹</th><th>Data Locker 구독 필수</th></tr></thead><tbody><tr><td>로우</td><td>사용자 여정—로우 데이터</td><td>예 (2)</td></tr><tr><td>로우</td><td>Protect360</td><td>예</td></tr><tr><td>로우</td><td>사용자 기반 어트리뷰션(PBA) </td><td>아니요 </td></tr><tr><td>로우</td><td>증분성</td><td>아니요 </td></tr><tr><td>로우</td><td>SKAdNetwork</td><td>아니요 (1)</td></tr><tr><td>로우</td><td>수익</td><td><p>광고 수익 단일 버전 리포트를 이용하려면 Data Locker를 구독해야 합니다.</p><p>그 외 모든 리포트를 이용하려면 ROI360 고급 패키지를 구독해야 합니다.</p></td></tr><tr><td>로우</td><td>CTV, PC, 콘솔 앱</td><td>예</td></tr><tr><td>집계</td><td>코호트 분석</td><td>아니요(1)</td></tr><tr><td>고급 집계 데이터</td><td>코호트 분석</td><td>아니요 (3)</td></tr><tr><td>집계</td><td>크리에이티브 최적화</td><td><p>아니요(1)</p><p>크리에이티브 최적화 프리미엄 플랜을 구독해야 합니다.</p></td></tr><tr><td>집계</td><td>SSOT</td><td>아니요(1)</td></tr><tr><td colspan="3"><p>(1) Data Locker를 구독하지 않는 경우 <a href="./data-locker-for-marketers#storage-options" target="_blank">직접 소유한 스토리지</a>를 제공해야 합니다.</p><p>(2) 크로스 플랫폼 인게이지먼트는 제외됩니다.</p><p>(3) Data Locker 구독 또는 분석 API 제품군을 통해 이용할 수 있습니다.</p></td></tr></tbody></table>

<div id="data-freshness-explanations" />

<Accordion title="데이터 최신성">

Data Locker에서 제공되는 리포트는 리포트 유형에 따라 다릅니다. 리포트에 따라 시간별, 일별 또는 버전별 최신성 모델을 사용해 데이터가 제공됩니다. 최신성 주기와 Data Locker의 폴더 계층 구조가 어떻게 연관되는지 자세히 알아보려면 <Anchor target="_blank" href="/marketers/ko/docs/data-locker-for-marketers#folder-structure">폴더 구조</Anchor>를 참조하세요.

| 데이터 최신성 | 상세 내용 | 리포트 예시 |
| --- | --- | --- |
| 시간별 | 하루 동안 계속 업데이트되며, 앱스플라이어가 데이터를 수신한 시간을 기준으로 시간별 `h` 폴더에 기록되는 리포트입니다. | <Anchor target="_blank" href="/marketers/ko/docs/in-app-events-overview">인앱 이벤트 리포트</Anchor> |
| 매일 | 하루 종일 지속적으로 업데이트되는 대신 하루에 한 번 생성되는 리포트입니다. | <Anchor target="_blank" href="/marketers/ko/docs/measure-uninstalls">앱삭제 리포트</Anchor> |
| 버전 관리 | 새롭거나 더 완전한 데이터를 사용할 수 있게 되면 동일한 날짜의 데이터가 여러 번 게시될 수 있으며, 최신 버전이 가장 정확합니다. | <Anchor target="_blank" href="/marketers/ko/docs/revenue-etl-reports#ad-revenue-versioned">어트리뷰션된 광고 수익 리포트</Anchor> |

</Accordion>

<div id="raw-data-reports" />

## 로우 데이터 리포트

<div id="user-journey" />

<Accordion title="사용자 여정">

리포트 유형에 대한 설명은 <Anchor target="_blank" href="/marketers/ko/docs/raw-data-reporting-overview">사용자 여정 리포트</Anchor>를 참조하세요.

| 카테고리 | 리포트 유형 (주제) | 데이터 최신성 | 오가닉/논오가닉 | Data Locker만 가능 |
| --- | --- | --- | --- | --- |
| 사용자 유입 | 클릭 | 1-3시간 | N\/A | ✓ |
| 리타겟팅 | 클릭 | 1-3시간 | N\A | ✓ |
| 사용자 유입 | 노출 | 1-3시간 | N\/A | ✓ |
| 리타겟팅 | 노출 | 1-3시간 | N\A | ✓ |
| 사용자 유입 | 설치 | 1-3시간 | Both |  |
| 사용자 유입 | 인앱 이벤트 | 1-3시간 | Both |  |
| 사용자 유입 | 어트리뷰션된 광고 수익 | 매일+1 | Non-organic |  |
| 사용자 유입 | Organic ad revenue | 매일+1 | Organic |  |
| 리타겟팅 | Retargeting ad revenue | 매일+1 | Non-organic |  |
| 리타겟팅 | 전환 수 | 1-3시간 | Non-organic |  |
| 리타겟팅 | 인앱 이벤트 | 1-3시간 | Non-organic |  |
| 리타겟팅 | 세션 | 1-3시간 | Both | ✓ |
| 사용자 유입 | 세션 | 1-3시간 | Both | ✓ |
| 사용자 유입 | 앱삭제 | 매일 - 앱삭제 | Non-organic |  |
| 사용자 유입 | 오가닉 앱삭제 | 매일 - 앱삭제 | Organic |  |
| 재설치 | 재설치 | 1-3시간 | Non-organic |  |
| 재설치 | 오가닉 재설치 | 1-3시간 | Organic |  |
| 사용자 유입 | 크로스 플랫폼 인게이지먼트 | Hourly | Both | ✓ |

</Accordion>

<div id="protect360" />

<Accordion title="Protect360">

<Anchor target="_blank" href="/marketers/ko/docs/protect360-raw-data-reports">Protect360 리포트 소개</Anchor>를 참조하세요

| 리포트 유형 (주제) | 데이터 최신성 |
| --- | --- |
| 차단된 설치 | 1-3시간 |
| 차단된 인앱 이벤트 | 1-3시간 |
| 차단된 클릭 | 1-3시간 |
| 포스트 어트리뷰션 인스톨 | 일별<br /><br />각 날짜의 리포트에는 전날 보고된 어트리뷰션 이후 설치가 포함됩니다. 예를 들어 월요일에 생성된 데이터에 대한 리포트는 화요일 리포트에 포함됩니다. |

</Accordion>

<div id="peoplebased-attribution" />

<Accordion title="People-Based Attribution">

**데이터 최신성**

전날 UTC 종료 후 10-12시간이 지나면 일별 데이터를 사용할 수 있습니다. 예를 들어, 월요일에 수신한 데이터는 하루가 끝난 후에 처리되며 월요일 h=23 폴더에서 사용할 수 있습니다. 데이터는 화요일 12:00 UTC까지 이용할 수 있습니다

**Considerations**

* 앱 필터 설정과 관계없이 계정에 있는 모든 PBA 브랜드 번들의 데이터가 제공됩니다.
* 앱별로 데이터를 분리할 수 없습니다.

| 리포트 유형 (주제) |
| --- |
| <Anchor target="_blank" href="/marketers/ko/docs/pba-raw-data-reports#website-visits-and-website-events">웹 사이트 방문</Anchor> |
| <Anchor target="_blank" href="/marketers/ko/docs/pba-raw-data-reports#website-visits-and-website-events">웹사이트 이벤트</Anchor> |
| <Anchor target="_blank" href="/marketers/ko/docs/pba-raw-data-reports#websiteassisted-installs::7e12586d">웹사이트 어시스트 설치</Anchor> |
| <Anchor target="_blank" href="/marketers/ko/docs/pba-raw-data-reports#conversion-paths">전환 경로</Anchor> |

</Accordion>

<div id="incrementality" />

<Accordion title="증분성">

<Anchor target="_blank" href="/marketers/ko/docs/incrementality-for-remarketing-overview#available-reports">증분성 리포트</Anchor>를 참조하세요

</Accordion>

<div id="skan" />

<Accordion title="SKAdNetwork">

<Anchor target="_blank" href="/marketers/ko/docs/skan-raw-data-reports">SKAN 로우 데이터 리포트</Anchor> 소개

**데이터 최신성**

* 앱스플라이어가 포스트백을 수신하거나 API를 통해 앱스플라이어에 리포트된 데이터는 다음 날에 이용할 수 있습니다
* 데이터는 앱스플라이어가 데이터를 수신한 날짜의 h=23 폴더에 포함됩니다. 예를 들어 월요일에 수신한 포스트백은 그날이 끝난 후 처리됩니다. 화요일 12:00 UTC까지 처리가 완료되면 월요일 h=23 폴더에서 데이터를 이용할 수 있습니다.

| 리포트 유형 (주제) |
| --- |
| 포스트백 |
| 포스트백 복사(iOS에서 앱스플라이어로 직접 전송) |
| 설치 |
| 재다운로드 |
| 인앱 이벤트 |
| SRN 광고 디멘션 |

</Accordion>

<div id="ad-revenue" />

<Accordion title="광고 수익">

<Anchor target="_blank" href="/marketers/ko/docs/revenue-etl-reports">수익 ETL Data Locker 리포트</Anchor>를 참조하세요

<Anchor target="_blank" href="/marketers/ko/docs/roi360-guide-ad-revenue-attribution#ad-revenue-raw-data">광고 수익 로우 데이터</Anchor>를 참조하세요

</Accordion>

<div id="ctv" />

<Accordion title="CTV, PC 및 콘솔 플랫폼 데이터">

<Anchor target="_blank" href="/marketers/ko/docs/ctv-pc-and-console-data-via-data-locker">Data Locker를 통한 CTV, PC 및 콘솔 플랫폼 데이터</Anchor>를 참조하세요

</Accordion>

<div id="advanced-raw-data-reports-beta" />

## 고급 로우 데이터 리포트(베타)

고급 리포트는 구조화되고 검증된 **AI에 바로 활용할 수 있는 데이터 세트**를 제공하는 차세대 로우 데이터 리포트입니다. **단 세 가지 리포트만으로 첫 인게이지먼트부터 전환, 설치 후 액티비티까지 이어지는 사용자 여정 전체**의 데이터를 수집하고 분석할 수 있습니다.   
모든 데이터세트에 걸쳐 **유형이 지정된 필드**, **정교화된 필드 명명 규칙**, 일관된 스키마를 기반으로 구축된 이 리포트는 명확성, 정확성 및 사용 편의성을 보장합니다. 통합된 구조는 데이터세트 간의 조인을 간소화하고 **ETL 및 다운스트림 처리의 복잡성을 줄여주며**, 고급 분석을 지원하는 데이터를 제공해 필요에 따라 유연하게 데이터를 활용할 수 있도록 합니다. 자세한 내용은 <Anchor target="_blank" href="/marketers/ko/docs/about-data-locker-advanced-reports">Data Locker 고급 리포트 소개</Anchor>를 참조하세요.

<div id="advanced-reports" />

<Accordion title="인게이지먼트 로우 데이터 리포트">

인게이지먼트 로우 데이터 리포트는 모바일과 커넥티드 TV(CTV) 플랫폼의 신규 사용자 유입 및 리타겟팅 활동 전반에 걸친 클릭 및 노출 데이터를 통합합니다. 광고에 대한 사용자 상호작용을 통합된 뷰로 제공함으로써, 이 리포트는 퍼널 상단 성과에 대한 심층 분석을 가능하게 하고 마케터가 유의미한 인게이지먼트를 유도하는 크리에이티브와 채널을 파악할 수 있도록 돕습니다. 또한 인게이지먼트 수준에서의 비용 및 도달률 최적화를 지원하여 마케팅 노출과 트래픽 품질을 평가할 수 있는 견고한 기반을 제공합니다. 자세한 내용은 Data Locker 고급 리포트 소개의 <Anchor target="_blank" href="/marketers/ko/docs/about-data-locker-advanced-reports#engagements">인게이지먼트 로우 데이터 리포트</Anchor>를 참조하세요.

| 카테고리 | 리포트 유형 (주제) | 데이터 최신성 | Data Locker만 가능 |
| --- | --- | --- | --- |
| 사용자 유입 및 리타겟팅 | 클릭 수와 노출 수 | 1–3시간 | ✅ |

</Accordion>

<div id="conversion-report" />

<Accordion title="전환 리포트">

전환 리포트는 모바일 및 커넥티드 TV(CTV) 플랫폼 전반의 오가닉 및 논오가닉 소스를 포함한 모든 앱 설치에 대한 포괄적인 뷰를 제공합니다. 전환 데이터를 중앙 집중화함으로써 마케터는 단일하고 간소화된 데이터세트를 사용하여 포괄적인 성장 분석을 수행할 수 있습니다. 이 리포트를 사용하여 마케팅 성과를 정확하게 측정하고 최적화하세요. 자세한 내용은 Data Locker 고급 리포트 소개의 <Anchor target="_blank" href="/marketers/ko/docs/about-data-locker-advanced-reports#conversions">전환 리포트</Anchor>를 참조하세요.

| 카테고리 | 리포트 유형(토픽) | 데이터 최신성 | Data Locker만 가능 |
| --- | --- | --- | --- |
| 사용자 유입 및 리타겟팅 | 전환 수 | 1-3 hours | ✅ |

<div id="note" />

> 📘 **참고**
>
> * 재설치는 이 리포트에 포함되지 않습니다.
> * CTV, PC, 콘솔을 비롯한 확장 플랫폼 앱의 리타겟팅 전환 이벤트는 포함되지 않습니다.

</Accordion>

<div id="h_01K9CROSSPLATFORMREPORT" />

<Accordion title="최종 사용자 이벤트 리포트">

최종 사용자 이벤트 리포트는 모바일 및 CTV 플랫폼 전반에서 세션, 구매, 등록, 레벨 완료를 포함한 상세 인앱 이벤트 데이터를 기록합니다. 각 이벤트에는 전체 어트리뷰션 컨텍스트가 보강되어 있어, 완벽한 어트리뷰션 추적성을 보장하는 동시에 사용자 행동, 리텐션 및 생애 가치에 대한 상세한 분석이 가능합니다. 자세한 내용은 Data Locker 고급 리포트 소개의 [최종 사용자 이벤트 리포트](#enduser-events)를 참조하세요.

| 카테고리 | 리포트 유형 (주제) | 데이터 최신성 | Data Locker만 가능 |
| --- | --- | --- | --- |
| 사용자 유입 및 리타겟팅 | 최종 사용자 이벤트 | 1-3시간 | ✅ |

<div id="note-1" />

> 📘 **참고**
>
> CTV, PC, 콘솔을 비롯한 확장 플랫폼 앱의 리타겟팅 최종 사용자 이벤트는 포함되지 않습니다.

</Accordion>

<div id="aggregated-reports" />

## 집약형 데이터 리포트

<div id="cohort-analytics" />

<Accordion title="코호트 분석">

**데이터 최신성**

리포트는 일반적으로 전날 폴더에서 12:00 UTC까지 확인할 수 있습니다. 예를 들어 화요일 UTC 기준 12:00까지 처리가 완료되면 데이터는 월요일 폴더에서 사용할 수 있습니다.

| 리포트 유형 (주제) |
| --- |
| <Anchor target="_blank" href="/marketers/ko/docs/cohort-analytics-via-data-locker">코호트 통합</Anchor> |
| <Anchor target="_blank" href="/marketers/ko/docs/cohort-analytics-via-data-locker">코호트 사용자 유입</Anchor> |
| <Anchor target="_blank" href="/marketers/ko/docs/cohort-analytics-via-data-locker">코호트 리타게팅</Anchor> |

</Accordion>

<div id="advanced-aggregated-reports" />

<Accordion title="고급 집약형 데이터 리포트">

Data Locker의 고급 집약형 데이터 리포트에는 최적의 데이터 최신성, 정확성, 세분성과 함께 용량 제한 없는 집약 데이터가 포함됩니다. <Anchor target="_blank" href="/marketers/ko/docs/advanced-aggregated-reports-in-data-locker">자세히 알아보기</Anchor>

</Accordion>

<div id="creative-optimization-etl" />

<Accordion title="크리에이티브 최적화 ETL">

크리에이티브 최적화 ETL 리포트는 데이터 분석가에게 크리에이티브 성과 분석에 필요한 모든 정보를 제공합니다. 모든 핵심 성과 지표(KPI), 상위 및 하위 퍼널 KPI, 어트리뷰션 데이터, 크리에이티브 자산 데이터를 포함한 전체 자산 수준 성과 리포팅이 제공됩니다. <Anchor target="_blank" href="/marketers/ko/docs/creative-optimization-etl-reporting">자세히 알아보기</Anchor>

</Accordion>

<div data-zendesk-anchors="reports-available-via-data-locker-for-advertisers=%EA%B4%91%EA%B3%A0%EC%A3%BC%EC%9A%A9-data-locker%EB%A5%BC-%ED%86%B5%ED%95%B4-%EC%9D%B4%EC%9A%A9%ED%95%A0-%EC%88%98-%EC%9E%88%EB%8A%94-%EB%A6%AC%ED%8F%AC%ED%8A%B8 01H7WFZN6P1S49NYX8Q0W55P0B=%EA%B4%91%EA%B3%A0%EC%A3%BC%EC%9A%A9-data-locker%EB%A5%BC-%ED%86%B5%ED%95%B4-%EC%9D%B4%EC%9A%A9%ED%95%A0-%EC%88%98-%EC%9E%88%EB%8A%94-%EB%A6%AC%ED%8F%AC%ED%8A%B8 01H7WFZN6PQWASTMXM9V72QZER=data-freshness-explanations raw-data-reports=%EB%A1%9C%EC%9A%B0-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%A6%AC%ED%8F%AC%ED%8A%B8 01H7WFZN6P94YW1V79NT3HV5G4=%EB%A1%9C%EC%9A%B0-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%A6%AC%ED%8F%AC%ED%8A%B8 01H7WFZN6PD75S557PDB5PSFFR=user-journey 01H7WFZN6QY2GV69N464EE196M=protect360 01H7WFZN6QW72FDBTMW2ZD7NZQ=peoplebased-attribution 01H7WFZN6QZ1B7BS6E59RVAF30=incrementality 01H7WFZN6Q0P99DCFA7MZQTVSX=skan 01H7WFZN6Q717F9Z1HG38JVBG3=ad-revenue 01H7WFZN6QMJGSAJR00MHYJB6Z=ctv Unified%20raw-data-reports=%EA%B3%A0%EA%B8%89-%EB%A1%9C%EC%9A%B0-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%A6%AC%ED%8F%AC%ED%8A%B8%EB%B2%A0%ED%83%80 h_01JX9T0PGE93JNJ3S4NDP0C2YW=%EA%B3%A0%EA%B8%89-%EB%A1%9C%EC%9A%B0-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%A6%AC%ED%8F%AC%ED%8A%B8%EB%B2%A0%ED%83%80 h_01K85EE8DA4E8D4SVHYV2PE42E=conversion-report h_01K85EE8DAWY52B7RJQ33MJ59B=%EC%B0%B8%EA%B3%A0 cross-platform-end-user-events-report=h_01K9CROSSPLATFORMREPORT h_01KMD3WY9MQABBWFCTJYVWG66S=%EC%B0%B8%EA%B3%A0-1 aggregated-reports=%EC%A7%91%EC%95%BD%ED%98%95-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%A6%AC%ED%8F%AC%ED%8A%B8 01H7WFZN6Q90AT8N0VY5PKQ407=%EC%A7%91%EC%95%BD%ED%98%95-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%A6%AC%ED%8F%AC%ED%8A%B8 01H7WFZN6QNKXTRM7G6VFANSZ7=cohort-analytics h_01J0K1MEKEEAQBXF1YRZTG8V0X=advanced-aggregated-reports h_01J0TQ88VNSFZJ27T3E2P3MVE6=creative-optimization-etl" />
