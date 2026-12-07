---
title: PBA에서 웹 성과 측정으로 마이그레이션
metadata:
  keywords:
    - Developers
    - Marketers
    - Web Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Web Attribution
  created_at: '2026-07-26T11:53:06Z'
  edited_at: '2026-12-02T10:23:08Z'
  id: 49156441281425
  locale: ko
  section: AppsFlyer Web Attribution
  section_id: 43560690387729
  url: https://support.appsflyer.com/hc/ko/articles/49156441281425
---
> **At a glance:** 사용자 기반 어트리뷰션(PBA)은 앱스플라이어의 업그레이드된 웹 측정 솔루션인 웹 성과 측정으로 대체되고 있습니다. 이 문서에서는 변경 사항과 마이그레이션 단계, 리포트 및 서버 측 연동에 필요한 전체 필드 매핑을 안내합니다.

<div id="why-were-upgrading-your-web-measurement" />

## 웹 측정을 업그레이드하는 이유

웹 측정의 중요성이 그 어느 때보다 커졌습니다. 많은 사용자가 웹사이트에서 전환하며, 모바일 앱으로 이어지는 여정도 웹사이트에서 시작됩니다. 웹사이트는 단순한 랜딩 페이지가 아닙니다. 퀴즈 흐름, 개인화된 온보딩, 페이월, 웹 스토어를 아우르는 유입 퍼널로, 유입 비용을 낮추면서 전환 의사가 높은 사용자를 확보하는 경우가 많습니다.

앱스플라이어는 웹 측정을 모바일과 동일한 수준으로 끌어올리고 있습니다. 기존 웹 제품인 사용자 기반 어트리뷰션 (PBA)은 앱스플라이어의 핵심 어트리뷰션 엔진과 통합 데이터 모델을 기반으로 구축된 웹 성과 측정으로 대체되고 있습니다. 웹 성과 측정은 현재 PBA의 모든 기능을 제공하며 다음 기능이 추가됩니다:

* **One source of truth**, 비용 집계, 최적화 포스트백, 크리에이티브 최적화와 함께 한 곳에서 웹 및 모바일 앱 측정을 제공합니다.
* **더 나은 예산 의사결정**, 비즈니스 로직에 맞는 유연한 어트리뷰션을 통해 실제로 효과가 있는 캠페인에 집중할 수 있습니다.
* **ROAS 개선**, 애드 네트워크로의 최적화 포스트백 데이터 고도화, 그리고 더 많은 전환을 측정해 네트워크가 양질의 시그널로 캠페인을 최적화할 수 있도록 지원하는 완벽한 서버 측 연동까지 경험해 보세요.
* **진정한 크로스 플랫폼 ROI**, 웹, 앱, 기타 모든 플랫폼에서 모든 사용자 여정을 측정합니다.
* **간편한 통합 리포팅**, 모든 플랫폼의 데이터를 하나의 대시보드와 리포트 세트에서 확인할 수 있으며, 데이터는 매시간 갱신됩니다.

> 📘 **Note**
>
> Web SDK를 교체할 필요가 없습니다. 웹 성과 측정은 기존과 동일한 SDK를 사용하므로 웹사이트 코드를 변경할 필요가 없습니다. 나머지 전환 작업에 필요한 리소스는 현재 데이터를 수신하는 방식, 즉 대시보드, Data Locker 또는 Server-to-server (S2S) API 중 어떤 경로를 이용하는지에 따라 달라집니다.

<div id="comparing-pba-and-web-performance-measurement" />

## PBA와 웹 성과 측정 비교

이 섹션에서는 전반적인 기능과 트래픽 소스 식별이라는 두 가지 측면에서 PBA와 웹 성과 측정을 비교합니다.

<div id="web-performance-measurement-vs-pba" />

### 웹 성과 측정 vs PBA

아래 표에서는 데이터, 리포팅, 어트리뷰션 측면에서 PBA와 웹 성과 측정의 기능을 비교합니다.

<table><tbody><tr><td>기능</td><td>설명</td><td>PBA</td><td>웹 성과 측정</td></tr><tr><td colspan="4"><strong>데이터</strong></td></tr><tr><td>데이터 최신성</td><td>리포팅에 데이터를 얼마나 빨리 사용할 수 있는지</td><td> <span>✗</span> 매일</td><td> <span>✓</span> 시간별 리포트, 약 2시간의 데이터 최신성</td></tr><tr><td>데이터 모델</td><td>모바일 어트리뷰션 데이터와의 스키마 일치 여부</td><td> <span>✗</span> 모바일과 다름</td><td> <span>✓</span> 모바일과 일치하여 데이터 결합 및 분석이 쉬움</td></tr><tr><td colspan="4"><strong>보고서</strong></td></tr><tr><td>액티비티 대시보드</td><td>이벤트 발생 시간을 기준으로 하는 대시보드</td><td> <span>✓</span> 지원됨</td><td> <span>✓</span> 지원됨</td></tr><tr><td>코호트 대시보드</td><td>시간 경과에 따른 유입 코호트별 성과 분석</td><td> <span>✗</span> 지원되지 않음</td><td> <span>✓</span> 지원됨</td></tr><tr><td>Data Locker 로우 데이터</td><td>Data Locker 내보내기를 통한 로우 어트리뷰션 데이터 액세스</td><td> <span>✓</span> 지원됨</td><td> <span>✓</span> 지원됨</td></tr><tr><td>광고 수준 세분화</td><td>캠페인부터 광고 수준까지 리포트 세분화</td><td> <span>✗</span> 대시보드에서만 제공, 로우 데이터에서는 미제공</td><td> <span>✓</span> 대시보드와 로우 데이터 모두에서 전체 캠페인 세분화 지원</td></tr><tr><td>크로스 플랫폼 LTV</td><td>웹과 모바일 사용자 여정을 연결해 통합 LTV 산출</td><td> <span>✗</span> 지원되지 않음</td><td> <span>✓</span> 지원됨</td></tr><tr><td colspan="4"><strong>비용 및 신호</strong></td></tr><tr><td>웹 비용</td><td>웹 캠페인의 광고 지출 데이터를 수집하고 리포트로 제공</td><td> <span>✗</span> 지원되지 않음</td><td> <span>✓</span> 지원됨</td></tr><tr><td>최적화 포스트백</td><td>광고 네트워크에 최적화 신호 전송</td><td> <span>✗</span> 지원되지 않음</td><td> <span>✓</span> 지원됨</td></tr><tr><td colspan="4"><strong>구현</strong></td></tr><tr><td>웹 SDK</td><td>웹 방문 및 이벤트 측정용 클라이언트 측 SDK</td><td> <span>✓</span> 지원됨</td><td> <span>✓</span> 동일한 SDK, 코드 변경 불필요</td></tr><tr><td>S2S 지원</td><td>방문 및 이벤트에 대한 전체 서버 측 측정</td><td> <span>✗</span> 이벤트만</td><td> <span>✓</span> 이벤트 및 방문 완전한 서버 측 구현 지원</td></tr><tr><td colspan="4"><strong>어트리뷰션 엔진</strong></td></tr><tr><td>어트리뷰션 윈도우</td><td>설정 가능한 룩백, 어트리뷰션, 리인게이지먼트 및 비활성화 기간</td><td> <span>✗</span> 클릭 룩백 윈도우만</td><td> <span>✓</span> 설정 가능한 윈도우 5개(완전한 제어)</td></tr><tr><td>사용자 지정 UA 이벤트</td><td>최초 방문 외에 어떤 이벤트를 사용자 유입(UA) 이벤트로 간주할지 정의</td><td> <span>✗</span> 최초 방문만</td><td> <span>✓</span> 모든 사용자 지정 이벤트(예: 가입, 구매)</td></tr><tr><td>UA vs. 리타겟팅</td><td>신규 사용자 유입과 리인게이지먼트에 각각 기여도 부여</td><td> <span>✗</span> UA 개념이 없으며, 이벤트는 마지막 터치에 어트리뷰션</td><td> <span>✓</span> 이중 어트리뷰션 기여도가 적용되는 UA 및 리타겟팅 전용 보기</td></tr></tbody></table>

<div id="traffic-source-resolution-pba-vs-web-performance-measurement" />

### 트래픽 소스 식별: PBA vs. 웹 성과 측정

미디어 소스, 채널 또는 캠페인 값이 PBA 리포트에 표시된 것과 다르다면 다음과 같은 이유 때문입니다. 두 방식 모두 같은 원리를 사용합니다. 웹 방문 시 수집한 URL 파라미터와 리퍼러를 우선순위에 따라 확인하고, 처음 일치하는 항목을 미디어소스로 결정합니다. 하지만 <Anchor target="_blank" href="/marketers/ko/docs/pba-media-source-attribution-rules">PBA 미디어소스 어트리뷰션 규칙</Anchor>과 <Anchor target="_blank" href="/marketers/ko/docs/about-traffic-source-resolution">트래픽 소스 식별 정보</Anchor>에 따라 몇 가지 규칙이 변경되었으며, 이러한 변경으로 리포팅에 표시되는 값이 달라집니다.

<Accordion title="미디어 소스 값 이름 변경">

| 트리거 | PBA 값 | 새 가치 |
| --- | --- | --- |
| Google 디스플레이/동영상 (utm\_source=Google + utm\_medium= cpm / display/banner/video/listing) | `doubleclick_int` | `dv360_int` |
| UTM을 통한 트위터(twitter + cpc) | X Ads | Twitter |

또한 Web Performance Measurement는 더 많은 PID 값을 표시 이름으로 재매핑합니다. 예를 들어 `iossearchads_int`는 Apple Search Ads로, `metweb_int`는 Facebook Ads로, `twitterweb_int`는 Twitter로, `tiktokweb_int`는 `tiktokglobal_int`로, `snapweb_int`는 `snapchat_int`로 매핑됩니다. 기존 원시 값을 기반으로 작성된 리포트에서는 새로운 값을 고려해야 합니다.

웹 성과 측정에서는 일반 웹사이트 리퍼럴의 도메인 접미사가 유지됩니다. 예를 들어 `m.facebook.com`에서 유입된 리퍼럴은 `facebook.com`으로, `shop.example.co.uk`에서 유입된 리퍼럴은 `example.co.uk`으로 식별됩니다. 특정 검색, AI 답변, 이메일, 광고 리퍼러 매핑이 우선 적용됩니다.

</Accordion>

<Accordion title="클릭 ID 적용 범위 확대 및 dclid 제외">

기존 PBA에서는 세 종류의 클릭 ID를 식별하여 `gclid`를 `googleadwords_int`로, `dclid`를 `doubleclick_int`로, `msclkid`를 `bingsearch_int`로 각각 변환했습니다.

반면 Web Performance Measurement는 보다 많은 클릭 ID를 분석해 `gclid`/`wbraid`/`gbraid`를 `googleadwords_int`로, `msclkid`를 `bingsearch_int`로, `twclid`를 Twitter로, `vmcid`를 `yahoogemini_int`로, `sccid`를 `snapchat_int`로, `li_fat_id`를 `linkedin_int`로, `ttclid`를 `tiktokglobal_int`로, `tbclid`를 `taboola_int`로, `ob_click_id`/`dicbo`를 `outbrain_int`로, `yclid`를 `yandex_int`로, `rdt_cid`를 `reddit_int`로 각각 변환합니다.

> 🚧 **Important**
>
> 두 가지 동작이 변경되었습니다. dclid은(는) 더 이상 단독으로 식별에 사용되지 않으며 PBA에서 doubleclick\_int로 식별되었고 fbclid은(는) 명시적으로 사용되지 않습니다.

</Accordion>

<Accordion title="UTM 사용자 지정 규칙 확대">

웹 성과 측정에서는 사용자 지정 `utm_source` + `utm_medium` 매핑의 적용 범위가 더 넓습니다. 더 다양한 유료 미디어 유형 값(paid, paid\_search, paid-search 등)을 지원하며, PBA의 제한적인 단일 미디어 유형 규칙과 달리 TikTok, 스냅챗, Pinterest까지 지원합니다. 일치하는 사용자 지정 규칙이 없으면 두 제품 모두 원래 `utm_source` 값을 사용합니다.

</Accordion>

<Accordion title="채널">

웹 성과 측정은 소셜 플랫폼과 AI 어시스턴트에서 유입되는 유료 트래픽과 오가닉 트래픽을 별도의 채널로 구분하여 제공합니다. 기타 카테고리에는 이메일, 메시징, 오가닉 검색, 동영상, 리퍼럴, 직접 트래픽, 유료 광고가 포함됩니다.

미디어 소스가 식별된 경우 캠페인 링크에 `af_channel`을 추가하여 원하는 채널 이름을 사용할 수도 있습니다. <Anchor target="_blank" href="/marketers/ko/docs/about-traffic-source-resolution#4단계-채널-분류">전체 채널 목록과 사용자 지정 채널 설정 방법</Anchor>을 확인하세요.

</Accordion>

<div id="migrate-to-web-performance-measurement" />

## 웹 성과 측정으로 이전

마이그레이션에는 모든 사용자가 반드시 수행해야 하는 단계가 하나 있습니다. 이후 PBA 설정에 해당하는 단계를 수행하세요.

> 📘 **Note**
>
> **수치 차이가 발생할 수 있습니다(모든 사용자)**
>
> PBA의 수치는 마이그레이션 후 확인되는 수치와 정확히 일치하지 않습니다. 웹 성과 측정의 어트리뷰션 로직은 더 정교하고 유연합니다. PBA는 자체 미디어 소스 어트리뷰션 규칙을 적용했지만, 웹 성과 측정은 개선된 트래픽 소스 식별 방식을 사용합니다. 예상되는 값을 확인하려면 아래의 ‘트래픽 소스 식별, PBA vs. 웹 성과 측정’을 참조하세요. 세션 기록 로직 자체는 변경되지 않았으며, 세션은 업계 표준에 따라 액티비티가 발생한 시점부터 30분간 유지됩니다.

<div id="step-1-create-a-web-app-required-everyone" />

### 1 단계. 웹 앱 만들기(모든 사용자에게 필수)

1. <Anchor target="_blank" href="/marketers/ko/docs/adding-an-app-to-appsflyer#web">새 웹 앱을 생성</Anchor>할 때 **Web SDK ID** 필드에서 기존 웹 Dev Key를 선택하세요. 코드를 변경하지 않아도 현재 웹사이트 코드가 그대로 작동합니다.
2. 새 앱에서 <Anchor target="_blank" href="/marketers/ko/docs/configure-web-performance-measurement-settings">어트리뷰션 설정을 구성하세요</Anchor>.

<div id="step-2-if-you-send-events-through-the-s2s-api" />

### 2 단계. S2S API를 통해 이벤트를 전송하는 경우

새 S2S API로 마이그레이션하세요:

1. [PBA 웹-S2S에서 새 S2S API로 마이그레이션](#pba-web-s2s에서-새로운-s2s-api로-마이그레이션)을 검토하여 현재 PBA S2S 연동과 엔드포인트, 인증, 페이로드 필드에서 무엇이 달라지는지 확인하세요.
2. 웹 성과 측정을 위한 <Anchor target="_blank" href="/marketers/ko/docs/server-to-server-s2s-api-for-web-performance-measurement">새 S2S API</Anchor>를 설정하세요.
3. 새 엔드포인트로 데이터를 전송하도록 서버 측 연동을 업데이트하세요.

<div id="step-3-if-you-consume-pbas-raw-data-reports" />

### 3 단계. PBA 로우 데이터 리포트를 사용하는 경우

새 Data Locker 리포트로 이동하세요. 최종 사용자 이벤트 리포트가 <Anchor target="_blank" href="/marketers/ko/docs/pba-raw-data-reports">PBA의 웹사이트 방문 리포트와 웹사이트 이벤트 리포트</Anchor>를 대체합니다.

1. Data Locker를 사용할 수 있는지 확인하세요. 사용할 수 없다면 계정에 추가하거나 구매해야 합니다.
2. [로우 데이터 필드 매핑](#로우-데이터-필드-매핑)을 검토하여 전체 필드별 매핑과 이름이나 정의가 변경되었거나 사용 중단된 필드를 확인하세요.
3. <Anchor target="_blank" href="/marketers/ko/docs/export-web-performance-measurement-report-data-from-data-locker">Data Locker에서 앱스플라이어 웹 어트리뷰션 리포트 데이터 내보내기</Anchor>를 사용하여 새 리포트를 활성화하세요.
4. BI/ETL을 새 리포트 위치와 필드를 참조하도록 설정하세요. 이벤트가 SDK와 S2S 중 어느 경로로 수신되든 동일한 로우 데이터 리포트에 포함됩니다.

<div id="step-4-if-you-use-the-pba-brand-bundle-for-cross-platform-reporting" />

### 4 단계. 크로스 플랫폼 리포팅에 PBA 브랜드 번들을 사용하는 경우

1. <Anchor target="_blank" href="/marketers/ko/docs/product-line-group-apps-for-cross-platform-attribution">프로덕트 라인을 만드세요.</Anchor>
2. <Anchor target="_blank" href="/marketers/ko/docs/beta-user-based-cross-platform-attribution">크로스 플랫폼 사용자 LTV 리포팅</Anchor>을 이용하려면 해당 프로덕트 라인에 웹 앱과 다른 앱을 함께 그룹화하세요.

<div id="capabilities-being-discontinued" />

## 제공이 중단되는 기능

| 기능 | 변경 내용 | 세부사항 |
| --- | --- | --- |
| 전환 경로 | 이미 사용 중지되었습니다. | N/A |
| 웹 어시스트 설치 (추후 모바일 설치를 유도하는 데 기여한 웹 캠페인에 성과를 배분하는 방식) | 전용 '웹 어시스트 설치' 뷰는 제공되지 않습니다. | Smart Script와 Smart Banner로 웹-to-앱 여정을 측정합니다. 크로스 플랫폼 리포트는 완전히 동일하지는 않지만 이와 유사한 분석을 제공합니다. PBA와 마찬가지로 고객 사용자 식별자(CUID)를 기준으로 합니다:<ul><li>이전에는 오가닉으로 리포트되던 설치에 기여한 웹 캠페인이 이제 논오가닉 사용자 획득으로 표시됩니다. 이는 어시스트가 아닙니다. 웹 캠페인이 유입 소스입니다.</li><li>논오가닉 설치에 기여한 웹 캠페인의 경우, 해당 웹 캠페인은 사용자 획득으로, 모바일 설치는 크로스 플랫폼 리타겟팅으로 집계됩니다.</li></ul> |
| 소급 재계산 | 기본 설정인 30분 지연 시간을 초과하는 소급 재계산은 지원하지 않습니다. | 사용자가 그 시간 동안 본인을 식별할 수 있도록 30분 지연 후 어트리뷰션이 확정됩니다. |
| 로우 데이터 필드 | 웹에서는 모바일 관련 필드의 사용이 중지됩니다. 일부 필드의 이름이 바뀌고 일부 값이 변경됩니다. | 전체 필드 매핑은 [로우 데이터 필드 매핑](#로우-데이터-필드-매핑)을 참조하세요. |
| 지연된 S2S 이벤트 | UTC 기준 이벤트가 발생한 날짜가 끝난 후 30분이 지나 도착한 이벤트도 승인되지만, 이벤트 시간은 앱스플라이어가 수신한 시간으로 대체됩니다. | 이벤트를 하루에 한 번 일괄 업로드하지 말고, 발생 후 가급적 30분 이내에 실시간으로 전송하세요. 정확한 어트리뷰션을 위해서는 이벤트 발생 시점과 가까운 시간에 이벤트를 수신해야 합니다. 웹에서도 기존 모바일과 동일하게 작동합니다. |

<div id="raw-data-field-mapping" />

## 로우 데이터 필드 매핑

이미 PBA의 웹사이트 방문 및 웹사이트 이벤트 로우 데이터 리포트를 사용 중이라면 다음 변경 사항을 확인하세요. 리포트 자체는 Data Locker로 이전되며, <Anchor target="_blank" href="/marketers/ko/docs/pba-raw-data-reports">PBA 로우 데이터 리포트</Anchor>를 기반으로 구성된 신규 End User Events 리포트의 전체 필드별 매핑은 다음과 같습니다.

> 📘 **Note**
>
> 모든 플랫폼의 로우 데이터와 크로스 플랫폼 리포팅은 Data Locker에서만 이용할 수 있습니다. 아직 Data Locker를 사용하지 않는다면 위의 3 단계 또는 4 단계를 참조하세요.

* **변경 없음**, 필드 이름과 데이터가 동일합니다.
* **이름 변경됨**, 데이터는 동일하지만 열 이름이 변경되었습니다.
* **재정의됨** — 필드명은 같거나 유사하지만 데이터 또는 값의 형식이 변경되었습니다. 재사용 전 주의가 필요합니다.
* **지원 중단됨** — 새 리포트에 대응하는 필드가 없습니다.

| 필드 이름 | 설명 | 상태 | 새 필드/노트 |
| --- | --- | --- | --- |
| `advertising_id` | 광고 ID(GAID) | 지원 중단됨 | PBA에서 플랫폼 간에 연결된 모바일/기기 광고 ID. 크로스 플랫폼 LTV 및 사용자 여정 리포트는 CUID를 기반으로 하며 이 필드를 사용하지 않습니다. |
| `af_web_id` | 웹 SDK에서 전송된 쿠키 ID | 이름 변경됨 | `appsflyer_id_value`, 동일한 웹 쿠키입니다. |
| `amazon_aid` | Amazon Fire TV 광고 ID | 지원 중단됨 | 모바일/디바이스 ID이며, 웹에는 해당하지 않습니다. |
| `android_id` | Android 디바이스 ID | 지원 중단됨 | 모바일/디바이스 ID이며, 웹에는 해당하지 않습니다. |
| `app_id` | 가장 최근에 설치된 앱 ID | 지원 중단됨 | 모바일 크로스 플랫폼 필드입니다. 새 리포트의 웹 앱 식별자는 `unified_app_id`("website-`{domain}`")로, 다른 개념입니다. |
| `app_name` | 가장 최근 앱 이름 | 변경되지 않음 | `app_name`. |
| `app_version` | 가장 최근 앱 버전 | 지원 중단됨 | 모바일 크로스 플랫폼 필드이며, 웹에는 해당하지 않습니다. |
| `appsflyer_id` | 앱스플라이어 (설치) ID | 지원 중단됨 | 모바일 설치 ID 새 `appsflyer_id_value`는 웹 쿠키(`af_web_id`)로, 별개의 식별자입니다. |
| `attributed_touch_time` | (어트리뷰션된) 웹 방문의 타임스탬프입니다 | 이름이 변경됨 | `event_time__attribution`, 어트리뷰션된 터치(인게이지먼트) 시간 |
| `attributed_touch_type` | 터치 포인트 유형, 항상 "web visit" | 지원 중단됨 | PBA의 고정값. 방문과 이벤트의 구분은 이제 `end_user_event_type` (SESSION / IN\_APP) 필드에 기록됩니다. |
| `bundle_id` | PBA 번들 ID | 지원 중단됨 | 크로스 플랫폼 리포트의 Product Line 그룹화(웹 + 모바일 앱)로 대체됨. |
| `campaign` | 웹사이트 방문에 어트리뷰션됨 | 이름 변경됨 | `campaign_name`. |
| `campaign_id` | 웹사이트 방문에 어트리뷰션됨 | 변경되지 않음 | `campaign_id`. |
| `city` | IP 주소를 사용하여 해결됨 | 변경되지 않음 | `city`. |
| `country_code` | IP 주소를 사용하여 해결됨 | 변경되지 않음 | `country_code`. |
| `customer_user_id` | 고객 사용자 식별자(CUID) | 변경되지 않음 | `customer_user_id`. |
| `device_type` | 기기 유형 | 이름 변경됨 | `device_category`, 값이 다름("Desktop"와 "MOBILE\_PHONE" / "TV"). |
| `dma` | IP 주소를 사용하여 해결됨 | 변경되지 않음 | `dma`. |
| `event_name` | 방문: 항상 "website visit". 이벤트: 전송된 이벤트 이름입니다 | 재정의됨 | 방문 시 비어 있음(PBA에서는 "website visit"으로 기록됨). 이벤트의 경우 변경되지 않음. |
| `event_revenue` | 구매 통화로 표시된 이벤트 수익 금액 | 이름 변경됨 | `revenue_value_original`. |
| `event_revenue_currency` | `event_revenue`의 3자리 통화 코드 | 이름 변경됨 | `revenue_currency_original`. |
| `event_revenue_usd` | USD로 환산된 `event_revenue` | 이름 변경됨 | `revenue_usd`. |
| `event_source` | 웹 SDK 또는 서버 간 연결 중 하나 | 변경되지 않음 | `event_source`. |
| `event_time` | 방문: 방문 시간. 이벤트: 이벤트 발생 시간 | 변경되지 않음 | `event_time`. |
| `event_type` | 표준 이벤트/전환 이벤트/웹사이트 방문 | 재정의됨 | 전환 이벤트 표시는 더 이상 존재하지 않습니다. 방문과 이벤트의 구분은 `end_user_event_type` (SESSION / IN\_APP) 필드에 기록됩니다. |
| `event_url` | 이벤트가 발생한 웹페이지의 URL(방문 시 원본 URL과 동일) | 변경되지 않음 | `event_url`. 이제 URL 쿼리 매개변수(UTM 등)를 확인하는 주요 필드이기도 합니다. |
| `event_value` | 이벤트: JSON 형식의 이벤트 세부 정보. 방문: null | 변경되지 않음 | `event_value`. |
| `idfa` | 광고 식별자 | 지원 중단됨 | 모바일/디바이스 ID, 웹에는 해당하지 않습니다. |
| `idfv` | 광고 식별자 | 지원 중단됨 | 모바일/디바이스 ID이며, 웹에는 해당하지 않습니다. |
| `imei` | 기기 식별자 | 지원 중단됨 | 모바일/디바이스 ID이며, 웹에는 해당하지 않습니다. |
| `install_time` | 가장 최근의 앱 설치 시각 | 지원 중단됨 | 모바일 크로스 플랫폼 필드. 웹 사용자 유입(전환) 시각은 별도 개념인 `event_time__conversion`입니다. |
| `ip` | 방문자 IP 주소 | 이름 변경됨 | `ip_address_value`와 동일한 값이며, 해싱 방식은 `ip_address_type`에 표시됩니다. |
| `language` | 사용자 에이전트가 보고한 언어(예: "English") | 재정의됨 | `language`의 값 형식이 ISO 639-1 및 국가 코드로 변경됩니다. |
| `media_channel` | 웹사이트 방문에 기여한 채널("광고") | 이름 변경됨 | `채널`, 값이 다름 |
| `media_source` | 웹사이트 방문으로 어트리뷰션된 항목 | 변경되지 않음 | `media_source`. |
| `media_type` | 웹사이트 방문으로 어트리뷰션된 항목("Paid") | 지원 중단됨 | 웹의 경우 공란. 오가닉/유료 여부는 이제 `is_organic` 불리언 값으로 구분합니다. |
| `oaid` | 광고 식별자 | 지원 중단됨 | 모바일/디바이스 ID로, 웹에는 해당하지 않습니다. |
| `original_url` | 어트리뷰션된 방문에서 사용자를 리디렉션한 URL | 이름 변경됨 | `event_url`로 통합되었습니다(방문 시 `event_url`은 원래 URL과 같습니다). 독립된 열은 제거되었습니다. |
| `platform` | 플랫폼("macOS", "Windows") | 재정의됨 | 플랫폼 값은 항상 "WEBSITE"입니다. OS는 `os_version` / `user_agent`로 이동했습니다. |
| `postal_code` | IP 주소를 사용하여 해결됨 | 변경되지 않음 | `postal_code`. |
| `query_params` | 리디렉션 URL의 쿼리 매개 변수를 JSON 형식으로 제공 | 지원 중단됨 | 원본 쿼리 스트링은 `event_url`에 저장됩니다. 파싱된 JSON 열은 삭제되었습니다. |
| `referrer` | 어트리뷰션된 웹사이트 방문의 HTTP 리퍼러 | 이름 변경됨 | `http_referrer`. |
| `지역` | IP 주소를 사용해 확인됨("NA") | 이름 변경됨 | `continent`, 대륙 코드(예: "NA"). |
| `상태` | IP 주소를 사용해 확인됨 | 변경되지 않음 | `state`. |

<Accordion title="Data Locker ETL 마이그레이션을 위한 즉시 사용 가능한 코딩 에이전트 프롬프트">

전환을 돕기 위해 AI 코딩 에이전트(Claude Code, Cursor 등)에 바로 사용할 수 있는 프롬프트를 준비했습니다. 에이전트에 기존 ETL 코드에 대한 액세스 권한을 부여하고 아래 프롬프트를 붙여넣으세요. 프롬프트에는 전체 필드 매핑과 모든 동작 차이점이 포함되어 있습니다. 에이전트는 프롬프트에 따라 현재 파이프라인을 파악하고 새 리포트에 맞게 다시 구축합니다.

```
귀하는 앱스플라이어의 기존 PBA Data Locker 로우 데이터 리포트(Website visits + Website events)에서 앱스플라이어의 Web Performance Measurement Data Locker 리포트(End User Events)로 ETL 파이프라인을 마이그레이션하는 작업을 수행하고 있습니다. 필요한 모든 정보가 프롬프트에 포함되어 있습니다. 구조 변경 사항, 전체 필드별 매핑, 유효성 검증 단계를 확인할 수 있습니다. 여기에 적힌 내용 외에는 추측하지 마세요. 모호한 부분이 있으면 질문하세요.

## 1 단계: 현재 파이프라인 파악

코드를 작성하기 전에 기존 코드베이스를 살펴보고 다음 항목을 정리하세요.
1. 어떤 PBA 리포트(Website visits, Website events 또는 둘 다)를 사용하고 있는지와 해당 리포트가 수집되는 위치
 읽어 오는 모든 PBA 필드와 각 필드의 후속 사용처(변환, 조인, 대시보드, 알림, 내보내기).
 데이터 적재 주기와 일정에 관한 가정(PBA 데이터는 매일 제공됨).
 방문 행과 이벤트 행을 분리하거나 조인하는 모든 로직.
 PBA 필드 값(예: media_source 이름, 채널 라벨, event_type, 플랫폼 값)을 기준으로 설정된 모든 필터, 그룹화 조건 또는 하드코딩된 값

이 목록을 제시하고, 진행하기 전에 확인을 기다리세요.

## 2 단계: 다음 질문을 하세요

1. 새 최종 사용자 이벤트 리포트가 Data Locker에서 이미 활성화되어 있나요(앱스플라이어 UI에서 활성화)? 활성화되어 있지 않다면 먼저 활성화해야 합니다.
 새 웹 앱의 Unified App ID는 무엇인가요? 형식: "website-{domain}"(예: website-www.example.com). 모른다면 진행하기 전에 앱스플라이어 대시보드에서 확인하겠습니다.
 병렬 운영 기간(기존 파이프라인과 신규 파이프라인을 나란히 두고 출력 결과를 비교하는 방식)을 원하십니까, 아니면 직접 전환(컷오버)을 원하십니까? 병행 운영을 권장하세요.
 신규 파이프라인이 전환 리포트(중복 행이 없는 고유 어트리뷰션 인스턴스) 또는 크로스 플랫폼 최종 사용자 이벤트 리포트(CUID 기준으로 중복 제거된 웹+모바일 사용자 수준 데이터)도 함께 수집해야 합니까? 기본 범위는 PBA 리포트를 직접 대체하는 플랫폼 수준 최종 사용자 이벤트 리포트입니다.

## 설계에 반영할 구조적 변경 사항

1. **리포트 두 개를 하나로 통합.** PBA는 방문과 이벤트를 두 개의 리포트로 나누었습니다. 새 최종 사용자 이벤트 리포트에는 두 데이터가 모두 포함됩니다. 방문은 end_user_event_type = 'SESSION'인 행이며, 이벤트는 end_user_event_type = 'IN_APP'인 행입니다. 오직 IN_APP 행에만 유효한 event_name이 포함되며, SESSION 행의 event_name은 비어 있습니다(기존 PBA에서는 해당 항목에 "website visit"이 기록되었습니다).
 **모든 플랫폼에 단일 스키마 적용.** 이 리포트는 웹사이트, 모바일, CTV, PC에서 공통으로 사용됩니다. 웹 데이터를 분리하려면 항상 platform = 'WEBSITE' 조건으로 필터링하세요.
 **이중 어트리뷰션 기여도, 중복 제거.** 동일한 액션이 기본 기여도 행과 보조 기여도 행(UA 관점의 LTV 분석을 위한 최초 UA 소스)으로 두 번 나타날 수 있습니다. 중복 집계를 방지하려면 기본적으로 is_primary_attribution = true로 필터링하세요. conversion_type을 사용하여 UA 뷰와 리타겟팅 뷰를 별도로 비교 분석할 때만 해당 필터를 해제하세요.
 **매일에서 매시간으로 변경.** 새로운 리포트는 약 2시간의 데이터 최신성을 유지하며 시간 단위로 데이터를 제공합니다. 일별 일괄 적재 방식 대신 시간별 배치를 중심으로 증분 로드를 재설계하세요.
 **오가닉과 유료.** PBA의 media_type("Paid") 필드는 더 이상 제공되지 않습니다. is_organic 불리언 값을 사용하세요. media_source를 근거로 오가닉/유료 여부를 추정하지 마세요.
 **사용자 수 집계.** COALESCE(customer_user_id, appsflyer_id_value)를 사용해 사용자를 집계하고 연결하세요. 안정적인 고객 사용자 ID를 우선 사용하고, 없으면 쿠키 기반 ID를 사용하세요.
 **빈 값.** STRING 필드는 '', NUMERIC 필드는 NULL입니다.

## 필드별 매핑(PBA → End User Events)

상태 범례: 변경 없음 = 이름과 데이터가 동일합니다. 이름 변경됨 = 데이터는 동일하지만 열 이름이 변경되었습니다. 재정의됨 = 데이터 또는 값 형식이 변경되었습니다(주의해서 처리하세요). 지원 중단됨 = 대응하는 필드가 없습니다.

| PBA 필드 | 상태 | 새 필드 / 처리 방법 |
|---|---|---|
| advertising_id | 지원 중단됨 | 모바일/디바이스 ID. 크로스 플랫폼 리포트는 CUID를 기준으로 하므로 이 필드는 제외하세요. |
| af_web_id | 이름 변경됨 | appsflyer_id_value, 동일한 웹 쿠키. |
| amazon_aid | 지원 중단됨 | 모바일/디바이스 ID로, 웹에는 해당하지 않습니다. |
| android_id | 지원 중단됨 | 모바일/디바이스 ID로, 웹에는 해당하지 않습니다. |
| app_id | 지원 중단됨 | 모바일 크로스 플랫폼 필드. 새 웹 앱 식별자인 unified_app_id ("website-{domain}")는 이름만 바뀐 필드가 아니라 다른 개념입니다. |
| app_name | 변경 없음 | app_name. |
| app_version | 지원 중단됨 | 모바일 크로스 플랫폼 필드. |
| appsflyer_id | 지원 중단됨 | 모바일 설치 ID. 참고: 새로운 appsflyer_id_value는 웹 쿠키(PBA의 af_web_id)이며, 이 필드가 아닙니다. |
| attributed_touch_time | 이름 변경됨 | event_time__attribution. |
| attributed_touch_type | 지원 중단됨 | 상수였던 필드. 방문과 이벤트의 구분은 이제 end_user_event_type에 표시됩니다. |
| bundle_id | 지원 중단됨 | 크로스 플랫폼 리포트의 제품군 그룹화로 대체되었습니다. |
| campaign | 이름 변경됨 | campaign_name. |
| campaign_id | 변경 없음 | campaign_id. |
| city | 변경 없음 | city. |
| country_code | 변경 없음 | country_code. |
| customer_user_id | 변경 없음 | customer_user_id. |
| device_type | 이름 및 값 변경됨 | device_category, 값이 달라집니다(예: "Desktop" → "MOBILE_PHONE" / "TV" 형식의 값). 값을 기준으로 처리하는 모든 로직을 업데이트하세요. |
| dma | 변경 없음 | dma. |
| event_name | 재정의됨 | 이벤트: 변경 없음. 방문: 이제 비어 있습니다(PBA에서는 "website visit"으로 기록됨). 방문을 식별하려면 end_user_event_type = 'SESSION' 조건을 사용하세요. |
| event_revenue | 이름 변경됨 | revenue_value_original. |
| event_revenue_currency | 이름 변경됨 | revenue_currency_original. |
| event_revenue_usd | 이름 변경됨 | revenue_usd. |
| event_source | 변경 없음 | event_source. |
| event_time | 변경 없음 | event_time. |
| event_type | 재정의됨 | "전환 이벤트" 표시는 더 이상 존재하지 않습니다. 방문과 이벤트의 구분은 end_user_event_type (SESSION / IN_APP) 필드에 기록됩니다. |
| event_url | 변경 없음 | event_url, 이제 URL 쿼리 매개변수(UTM 등)를 확인하는 주요 필드이기도 합니다. |
| event_value | 변경 없음 | event_value. |
| idfa / idfv / imei / oaid | 지원 중단됨 | 웹과 관련 없는 모바일/기기 ID. |
| install_time | 지원 중단됨 | 모바일 필드. 웹 사용자 유입 시점은 별개의 개념인 event_time__conversion으로 나타냅니다. |
| ip | 이름 변경됨 | ip_address_value(해싱 방식은 ip_address_type에 표시). |
| language | 재정의됨 | language, 형식이 ISO 639-1 + 국가 코드로 변경됩니다(기존 예: "English"). |
| media_channel | 이름 변경 + 값 변경 | 채널, 값이 다름(아래 "기여 값 변경" 참조). |
| media_source | 변경 없음 | media_source(단, 아래의 값 이름 변경 참조). |
| media_type | 지원 중단됨 | 대신 is_organic 불리언을 사용하세요. |
| original_url | 이름 변경됨 | event_url로 통합되었습니다(방문의 경우 event_url은 원본 URL과 동일). 독립된 열은 더 이상 존재하지 않습니다. |
| platform | 재정의됨 | platform은 항상 "WEBSITE"입니다. OS 정보는 os_version / user_agent로 이동했습니다. |
| postal_code | 변경 없음 | postal_code. |
| query_params | 지원 중단됨 | 원시 쿼리 문자열은 event_url에 기록되며, 파싱된 JSON 컬럼은 사라졌습니다. 필요한 경우 event_url에서 파싱을 다시 구현하세요. |
| referrer | 이름 변경됨| http_referrer. |
| region | 이름 변경됨 | continent, 대륙 코드(예: "NA"). |
| state | 변경 없음 | state. |

## 어트리뷰션 값 변경(필터 및 그룹화 업데이트)

어트리뷰션 엔진이 트래픽 소스를 식별하는 방식이 달라져 필드 이름이 같아도 일부 값이 변경됩니다.
- media_source 이름 변경: doubleclick_int → dv360_int(UTM을 통한 Google 디스플레이/비디오), "X Ads" → "Twitter"(UTM을 통한 Twitter). 이제 더 많은 PID 값이 표시 이름으로 매핑됩니다(예: iossearchads_int → Apple Search Ads, metweb_int → Facebook Ads, tiktokweb_int → tiktokglobal_int, snapweb_int → snapchat_int).
- 채널 값 변경: PBA의 레이블(Direct, Organic search, Social media, Email, Ad, Referral, Other)이 웹 성과 측정의 채널(paid_ai, paid_social, paid, email, messaging, aeo, seo, organic_video, organic_social, referral, direct, other)로 대체됩니다. 미디어 소스가 식별되면 af_channel 값을 사용합니다.
- Click-ID 커버리지가 확장되었습니다(클릭 ID로 식별할 수 있는 네트워크가 더 많아짐). dclid만으로는 더 이상 식별되지 않으며, fbclid는 사용되지 않습니다.

코드 베이스에서 기존 값을 기준으로 하는 필터, CASE, 조인 키 또는 대시보드 그룹화를 찾아 업데이트하세요.

## 3 단계: 빌드

1. 새 ETL 설계안을 제안하세요(데이터 수집, 스키마, 시간별 증분 처리 로직, "Structural changes"에 명시된 필수 필터).
 승인을 받은 후 기존 규칙과 인프라를 활용하여 구현하세요.
 인벤토리 조사 결과 다운스트림에서 사용 중인 것으로 확인된 모든 지원 중단된 필드에 대해, 해당 데이터를 소비하는 대상과 함께 해결 방안(제거, 권장 대체 필드로 교체, 또는 비즈니스 담당자에게 검토 요청)을 정리하세요.

## 4 단계: 검증

1. 두 파이프라인을 동일한 날짜 범위에서 실행하고 방문 수(SESSION 행)와 PBA 웹사이트 방문 수, 이벤트 수(IN_APP 행)와 PBA 웹사이트 이벤트 수, 총수익을 비교하세요.
 결과가 같지 않고 차이가 나는 것이 정상입니다. 새로운 어트리뷰션 로직이 더 정교하므로 어트리뷰션된 차원(media_source, campaign)은 PBA와 정확히 일치하지 않습니다. 세션 집계 로직은 변경되지 않았으므로(30분간의 액티비티) 방문 수는 기존과 비슷한 수준을 유지할 것으로 예상됩니다.
 is_primary_attribution 필터가 모든 곳에 적용되었는지 확인하세요. 필터가 누락되면 이벤트 수가 실제보다 많게 집계됩니다.
 매핑한 항목, 삭제한 항목, 값이 변경된 항목, 비즈니스 담당자의 미해결 항목을 담은 간단한 마이그레이션 리포트를 작성하세요.
```

</Accordion>

<div id="pba-web-s2s-to-new-s2s-api-migration" />

## PBA Web-S2S에서 새로운 S2S API로 마이그레이션

<Anchor target="_blank" href="/marketers/ko/docs/web-server-to-server-events-api-for-pba-web-s2s">웹 서버 투 서버 이벤트 API(Web-S2S)</Anchor>를 통해 PBA에 이벤트를 리포트하고 있다면 <Anchor target="_blank" href="/marketers/ko/docs/server-to-server-s2s-api-for-web-performance-measurement">새 S2S API</Anchor>로 전환하세요. 새 API는 방문과 이벤트를 모두 지원하므로 웹사이트를 서버 측에서만 운영할 수 있습니다. PBA의 S2S는 이벤트만 허용합니다.

<Accordion title="엔드포인트 및 인증">

|  | PBA Web-S2S | 새 S2S API |
| --- | --- | --- |
| 기본 URL |  |  |
| 이벤트 호출 | `POST /v1/{bundleId}/event` | `POST /v2.0/s2s/inapps/app/web/{appId}` |
| 방문 호출 | 사용할 수 없음(방문은 Web SDK를 통해서만 수집됨) | `POST /v2.0/s2s/visits/app/web/{appId}` |
| 식별 호출 | `POST /v1/{bundleId}/setcuid` (웹 사용자와 CUID를 연결하기 위한 별도 호출) | 없음, 모든 이벤트/방문에서 ID가 `user_id` 객체에 인라인으로 전송됩니다 |
| 앱 식별자 | 경로상의 `bundleId`(브랜드 번들 ID) | 경로의 `appId` = 웹 `unified_app_id`("website-`{domain}`") |
| 인증 | 모든 호출의 JSON 본문에 포함된 `webDevKey` | S2S API 키가 포함된 Authorization 헤더 |
| 콘텐츠 타입 | `application/json` | `application/json` |
| 성공 응답 | 200 OK | 202 Accepted |

</Accordion>

<Accordion title="페이로드 필드 매핑">

| PBA Web-S2S 필드 | 새로운 S2S 필드 | 참고 |
| --- | --- | --- |
| `customerUserId` | `user_id.customer_user_id` | 이제 `user_id` 객체 내에 중첩됩니다. |
| `afUserId` | `user_id.appsflyer_id` | 이제 `user_id` 객체에 포함됩니다. `customer_user_id` 또는 `appsflyer_id` 중 하나 이상을 전송하세요. 사용자를 식별할 수 있는 경우 두 값 모두 전송하세요. |
| `webDevKey` | 해당 사항 없음 | 본문에서 제거되었습니다. 인증은 Authorization 헤더로 이동했으며, 앱은 경로의 `appId`로 식별됩니다. |
| `eventType`(항상 EVENT) | 해당 사항 없음 | 제거되었습니다. 엔드포인트(/inapps vs. /visits)에 따라 유형이 결정됩니다. |
| `eventName` | `event_name` | 1&#126;64자이며 `@ = + -`는 포함할 수 없습니다. |
| `timestamp`(Unix 밀리초, 13자리) | `timestamp`(Unix 밀리초) | 형식은 동일합니다. 모든 호출에 포함하는 것이 좋습니다. 생략하면 앱스플라이어가 수신 시간을 사용합니다. |
| `eventValue` | `event_value` | 형식에 제한이 없으며 `custom_parameters` 하위 객체를 지원합니다. |
| `eventRevenue` | `event_revenue` | 이제 선택 사항입니다(PBA에서는 대시보드에 필수였습니다). |
| `eventRevenueCurrency` | `event_revenue_currency` | 이제 선택 사항입니다(PBA에서는 대시보드에 필수였습니다). |
| `referrer` | `http_referrer` | 이름 변경됨 |
| `userAgent` | `user_agent` | 이름 변경됨 |
| `ip` | `ip` | 변경 없음 |
| N/A | `event_url` | New. 방문에는 필수, 이벤트에는 선택 사항입니다. |
| N/A | `customer_dedup_id` | New. 다른 소스(예: 웹 SDK)에서 수신한 동일한 이벤트를 중복 제거합니다. |
| 해당 사항 없음 | `email_hashed`, `phone_number_hashed`, `phone_number_e164_hashed`, `first_name_hashed`, `last_name_hashed` | New. 식별 정보 보강을 위한 정규화된 값의 SHA256 (소문자 64자 16진수). |

</Accordion>

<Accordion title="S2S API 참고 사항">

* **이제 방문 데이터도 서버 측에서 처리됩니다.** PBA의 S2S에서는 이벤트만 수신할 수 있었으며, 방문 데이터는 Web SDK를 통해 전송해야 했습니다. 새로운 /visits 엔드포인트를 사용하면 웹사이트를 완전히 서버 측에서 운영할 수 있습니다.
* **더 이상 setcuid 호출이 필요하지 않습니다.** PBA에는 Web SDK가 필요했으므로 CUID를 웹 사용자와 연결하려면 별도의 호출이 필요했습니다. 새 API는 모든 요청에 식별 정보를 함께 전달하므로 해당 단계가 필요하지 않습니다.
* **지연 데이터 기간.** 이벤트와 방문 데이터를 하루에 한 번 모아서 업로드하지 말고 실시간으로 전송하세요. 가능하면 이벤트 발생 후 30분 이내에 전송하세요. 이벤트가 발생한 UTC 날짜가 끝난 후 30분이 지나 도착한 데이터도 수락되지만, 이벤트 시간은 앱스플라이어가 데이터를 수신한 시간으로 대체됩니다.

</Accordion>

<Accordion title="S2S 서비스 마이그레이션: 바로 사용할 수 있는 코딩 에이전트 프롬프트">

PBA 서버 간 API를 통해 이벤트를 리포팅하는 경우, AI 코딩 에이전트(Claude Code, Cursor 등)에서 바로 사용할 수 있는 프롬프트를 준비했습니다. 에이전트에 앱스플라이어로 이벤트를 전송하는 서비스의 액세스 권한을 부여하고 아래 프롬프트를 붙여넣으세요. 프롬프트에는 전체 엔드포인트와 페이로드 매핑이 포함되어 있습니다. 프롬프트는 에이전트가 현재 구현 방식을 파악하고 업데이트된 구현을 구축하도록 안내합니다.

```
앱스플라이어의 기존 PBA Web S2S 이벤트 API(webs2s.appsflyer.com)에서 새로운 웹 성과 측정용 S2S API(events.appsflyer.com)로 서버 측 연동을 마이그레이션하고 있습니다. 이 프롬프트에는 엔드포인트, 인증, 전체 페이로드 매핑, 동작 변경 사항 등 필요한 정보가 모두 담겨 있습니다. 여기에 적힌 내용 외에는 추측하지 마세요. 모호한 부분이 있으면 저에게 질문하세요.

## 0 단계: 코드를 수정하기 전에 다음 질문을 하세요

1. 기존 서비스를 직접 수정할까요, 아니면 병렬 운영과 원활한 전환이 가능하도록 별도의 서비스나 모듈을 만들까요(병렬 운영 후 깔끔하게 전환할 수 있도록)? 기존 서비스와 별도로 새 모듈을 만드는 방식을 권장합니다.
 새 웹 앱의 Unified 앱 ID를 알고 있나요? 형식: "website-{domain}"(예: website-www.example.com). URL 경로에서 PBA의 번들 ID를 대체합니다. 모른다면 계속 진행하기 전에 앱스플라이어 대시보드에서 확인하겠습니다.
 새 S2S API 키가 있나요? 인증 방식이 요청 본문의 webDevKey를 사용하는 방식에서 해당 키를 전달하는 Authorization 헤더를 사용하는 방식으로 변경되었습니다. 키가 없다면 앱스플라이어 대시보드에서 확인하겠습니다.
 PBA 같은 이벤트만 전송할까요(예: PBA), 아니면 새로운 방문 엔드포인트도 도입할까요? 새 API는 서버 측 방문을 지원하므로 웹사이트를 완전히 서버 측에서 운영할 수 있습니다. PBA는 이벤트만 수락했습니다.
 사이트에서 앱스플라이어 Web SDK가 아직 실행 중인가요? (방문 데이터가 SDK에서 전송되는지, SDK와 S2S 간에 이벤트 중복 제거가 필요한지 판단하기 위한 질문입니다.)

## 1 단계: 현재 서비스 파악

코드 베이스를 살펴보고 다음 항목의 목록을 작성하세요.
1. webs2s.appsflyer.com을 호출하는 모든 위치, /event 호출 및 /setcuid 호출.
 각 호출 시 채워지는 필드(customerUserId, afUserId, eventName, eventValue, eventRevenue, timestamp, referrer, userAgent, ip 등)와 해당 값의 출처
 200 OK 응답을 기준으로 작동하는 오류 처리 및 모니터링.
 재시도, 배치 처리 및 대기열 처리 방식.

이 인벤토리 목록을 먼저 제시해 주시고, 확인한 후에 다음 단계를 진행해 주세요.

## 변경 사항: 엔드포인트 및 인증

|  | PBA Web-S2S (기존) | 신규 S2S API |
|---|---|---|
| Base URL | https://webs2s.appsflyer.com | https://events.appsflyer.com |
| 이벤트 호출 | POST /v1/{bundleId}/event | POST /v2.0/s2s/inapps/app/web/{appId} |
| 방문 호출 | 지원 안 함 | POST /v2.0/s2s/visits/app/web/{appId} |
| 식별 호출 | POST /v1/{bundleId}/setcuid | 없음, 모든 호출의 user_id 객체 내에 식별 정보가 인라인으로 포함됨 |
| 경로 내 앱 식별자 | bundleId (브랜드 번들 ID) | appId = 웹 통합 앱 ID ("website-{domain}") |
| 인증 | JSON 본문 내 webDevKey 포함 | S2S API 키가 포함된 Authorization 헤더 |
| 콘텐츠 유형 | application/json | application/json (누락 시 415 반환) |
| 성공 응답 | 200 OK | 202 Accepted |

## 페이로드 필드 매핑

| PBA 필드 | 신규 필드 | 비고 |
|---|---|---|
| customerUserId | user_id.customer_user_id | user_id 객체 내에 중첩됨. |
| afUserId | user_id.appsflyer_id | user_id 객체에 중첩됩니다. customer_user_id 또는 appsflyer_id 중 하나 이상을 전송하세요. 사용자가 식별된 경우에는 항상 둘 다 전송하세요. |
| webDevKey | (제거됨) | 인증은 Authorization 헤더로 이동했으며, 경로의 appId로 앱을 식별합니다. |
| eventType(항상 "EVENT") | (제거됨) | 엔드포인트(/inapps 또는 /visits)에 따라 유형이 결정됩니다. |
| eventName | event_name | 1~64자. @ = + - 문자를 포함할 수 없습니다. |
| timestamp (Unix ms) | timestamp (Unix ms) | 형식이 동일합니다. 모든 호출에 포함하는 것이 좋습니다. 생략하면 앱스플라이어가 수신 시간을 사용합니다. |
| eventValue | event_value | 형식 제한이 없으며 custom_parameters 하위 객체를 지원합니다. |
| eventRevenue | event_revenue | 현재는 선택 사항입니다(PBA에서는 대시보드에 필수였습니다). |
| eventRevenueCurrency | event_revenue_currency | 현재는 선택 사항입니다(PBA에서는 대시보드에 필수였습니다). |
| referrer | http_referrer | 이름 변경됨 |
| userAgent | user_agent | 이름 변경됨 |
| ip | ip | 변경 사항이 없습니다. |
| (신규) | event_url | 방문 호출에는 필수, 이벤트 호출에는 선택 사항입니다. |
| (신규) | customer_dedup_id | 다른 소스(예: 웹 SDK)에서 수신한 동일한 이벤트를 중복 제거합니다. | (신규) | email_hashed, phone_number_hashed, phone_number_e164_hashed, first_name_hashed, last_name_hashed | 식별 정보 보강을 위한 정규화된 값의 SHA256(64자 소문자 16진수). |

## 동작 변경 사항 및 주의할 점

1. **appId는 "웹 SDK ID"가 아닌 통합 App ID입니다.** 앱스플라이어 앱 설정 페이지에는 "웹 SDK ID" UUID(이전 Web Dev Key, SDK 연속성을 위해 유지됨)가 표시됩니다. S2S 경로에는 해당 UUID가 아닌 통합 App ID("website-{domain}")를 반드시 사용해야 합니다. 401 "앱 찾을 수 없음" 오류는 대개 경로의 appId가 잘못되었거나 Authorization 헤더가 누락되거나 유효하지 않을 때 발생합니다.
 **성공 응답은 200이 아닌 202 입니다.** 이에 맞춰 상태 확인, 재시도 및 알림 설정을 업데이트하세요.
 **기존 엔드포인트를 기준으로 검증하지 마세요.** 레거시 엔드포인트가 여전히 200 응답을 반환할 수 있지만, 해당 응답이 웹 성과 측정에 데이터가 도달했다는 증거는 아닙니다. 이벤트가 새 웹 앱의 데이터에 실제로 표시되는지 반드시 확인하세요.
 **setcuid 흐름을 완전히 제거하세요.** Identity는 모든 이벤트와 방문에서 user_id 객체에 인라인으로 전달됩니다.
 **이벤트 발생 전 방문 기록 필수.** 시스템은 사용자의 이벤트가 발생하기 전에 방문 기록이 먼저 존재해야 정상적으로 처리하며, 이전 방문 기록이 없는 사용자의 이벤트는 오가닉으로 분류됩니다. 방문은 Web SDK 또는 새 /visits 엔드포인트에서 발생합니다.
 **일괄 전송하지 말고 실시간으로 전송하세요.** 각 이벤트와 방문이 발생할 때마다 전송하고, 가능하면 이벤트 발생 후 30분 이내에 전송하세요. 이벤트가 발생한 UTC 날짜가 끝난 후 30분이 지나 도착한 데이터도 수락되지만, 이벤트 시간이 수신 시간으로 대체되어 어트리뷰션이 왜곡됩니다. 항상 타임스탬프를 전송하세요. 참고로 관련 문서에서 접하실 수 있는 약 30분의 어트리뷰션 지연은 앱스플라이어 서버 측에서 별도로 대기 처리하는 과정이므로, 당사에서 따로 구현할 사항은 없습니다.
 **전체 서버 측 구현 옵션(방문 호출 도입 시).** Web SDK가 없는 환경에서는 당사 서버가 웹 사용자 식별자를 직접 관리합니다. 최초 방문자에게 고유한 고정 ID를 생성하고, JavaScript가 아닌 서버 설정 퍼스트 파티 HTTP 쿠키(Set-Cookie 헤더)로 저장한 뒤(JS 쿠키는 Safari에서 약 7일로 만료가 제한됨), 모든 요청에서 해당 ID를 재사용하여 user_id.appsflyer_id로 전송합니다. 방문 페이로드에는 event_url이 반드시 포함되어야 하며, 어트리뷰션 정확도 향상을 위해 ip, user_agent, http_referrer도 함께 포함할 것을 권장합니다.
 **SDK + S2S 병행 사용.** 양쪽에서 동일한 이벤트를 전송하는 경우, 앱스플라이어가 중복 데이터를 제거하고 한 건만 유지할 수 있도록 customer_dedup_id를 입력하세요.

## 2 단계: 구현

1. 신규 클라이언트/모듈, 설정(기본 URL, appId, 시크릿 매니저 내 API 키 보관 및 하드코딩 절대 금지), 이벤트(및 범위 내 포함 시 방문)용 페이로드 빌더, 202 응답 및 재시도 처리 로직을 포함한 아키텍처 설계안을 제안해 주세요.
 승인을 받은 후 기존 규칙에 따라 구현하세요.
 인벤토리의 모든 필드를 위의 페이로드 매핑에 따라 대응시키고, 현재 전송 중인 필드 중 새롭게 대응하는 항목이 없는 필드는 별도로 표시해 주세요.

## 3단계: 검증

1. 테스트 이벤트를 전송하고(범위에 포함된다면 방문 데이터도 전송), 202 응답을 확인하세요.
 앱스플라이어의 신규 웹 앱(대시보드 또는 Data Locker)에 테스트 데이터가 정상적으로 표시되는지 확인하세요. 단순한 HTTP 응답이 아닌, 실제 데이터 적재 여부가 진정한 연동 성공의 지표입니다.
 이벤트 이름이 새 제약 조건(1~64자, @ = + - 사용 불가)을 준수하는지 확인하세요.
 기존 서비스와 병행 운영하는 경우, 전환 전 며칠 동안 구버전과 신버전 간의 이벤트 볼륨을 비교한 뒤 setcuid를 포함한 기존 호출을 모두 중단하세요.
```

</Accordion>

<div data-zendesk-anchors="why-were-upgrading-your-web-measurement=%EC%9B%B9-%EC%B8%A1%EC%A0%95%EC%9D%84-%EC%97%85%EA%B7%B8%EB%A0%88%EC%9D%B4%EB%93%9C%ED%95%98%EB%8A%94-%EC%9D%B4%EC%9C%A0 h_01KYM7JM37WVTV7XHEHVTPKWM9=%EC%9B%B9-%EC%B8%A1%EC%A0%95%EC%9D%84-%EC%97%85%EA%B7%B8%EB%A0%88%EC%9D%B4%EB%93%9C%ED%95%98%EB%8A%94-%EC%9D%B4%EC%9C%A0 comparing-pba-and-web-performance-measurement=pba%EC%99%80-%EC%9B%B9-%EC%84%B1%EA%B3%BC-%EC%B8%A1%EC%A0%95-%EB%B9%84%EA%B5%90 h_01KYM7JM3711FXC132MSC3B4A9=pba%EC%99%80-%EC%9B%B9-%EC%84%B1%EA%B3%BC-%EC%B8%A1%EC%A0%95-%EB%B9%84%EA%B5%90 web-performance-measurement-vs-pba=%EC%9B%B9-%EC%84%B1%EA%B3%BC-%EC%B8%A1%EC%A0%95-vs-pba h_01KYM7JM3711FXC132MSC3B4A8=%EC%9B%B9-%EC%84%B1%EA%B3%BC-%EC%B8%A1%EC%A0%95-vs-pba traffic-source-resolution-pba-vs-web-performance-measurement=%ED%8A%B8%EB%9E%98%ED%94%BD-%EC%86%8C%EC%8A%A4-%EC%8B%9D%EB%B3%84-pba-vs-%EC%9B%B9-%EC%84%B1%EA%B3%BC-%EC%B8%A1%EC%A0%95 h_01KYM7JM387R5YEYJK9CD0AQJ0=%ED%8A%B8%EB%9E%98%ED%94%BD-%EC%86%8C%EC%8A%A4-%EC%8B%9D%EB%B3%84-pba-vs-%EC%9B%B9-%EC%84%B1%EA%B3%BC-%EC%B8%A1%EC%A0%95 migrate-to-web-performance-measurement=%EC%9B%B9-%EC%84%B1%EA%B3%BC-%EC%B8%A1%EC%A0%95%EC%9C%BC%EB%A1%9C-%EC%9D%B4%EC%A0%84 h_01KYM7JM37HG8YAX02XMSKBTPP=%EC%9B%B9-%EC%84%B1%EA%B3%BC-%EC%B8%A1%EC%A0%95%EC%9C%BC%EB%A1%9C-%EC%9D%B4%EC%A0%84 h_01KYM7JM37HG8YAX02XMSKBTPP01=1-%EB%8B%A8%EA%B3%84-%EC%9B%B9-%EC%95%B1-%EB%A7%8C%EB%93%A4%EA%B8%B0%EB%AA%A8%EB%93%A0-%EC%82%AC%EC%9A%A9%EC%9E%90%EC%97%90%EA%B2%8C-%ED%95%84%EC%88%98 create-a-web-app=1-%EB%8B%A8%EA%B3%84-%EC%9B%B9-%EC%95%B1-%EB%A7%8C%EB%93%A4%EA%B8%B0%EB%AA%A8%EB%93%A0-%EC%82%AC%EC%9A%A9%EC%9E%90%EC%97%90%EA%B2%8C-%ED%95%84%EC%88%98 h_01KYM7JM37HG8YAX02XMSKBTPP02=2-%EB%8B%A8%EA%B3%84-s2s-api%EB%A5%BC-%ED%86%B5%ED%95%B4-%EC%9D%B4%EB%B2%A4%ED%8A%B8%EB%A5%BC-%EC%A0%84%EC%86%A1%ED%95%98%EB%8A%94-%EA%B2%BD%EC%9A%B0 if-you-send-events-through-the-s2s-api=2-%EB%8B%A8%EA%B3%84-s2s-api%EB%A5%BC-%ED%86%B5%ED%95%B4-%EC%9D%B4%EB%B2%A4%ED%8A%B8%EB%A5%BC-%EC%A0%84%EC%86%A1%ED%95%98%EB%8A%94-%EA%B2%BD%EC%9A%B0 h_01KYM7JM37HG8YAX02XMSKBTPP03=3-%EB%8B%A8%EA%B3%84-pba-%EB%A1%9C%EC%9A%B0-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%A6%AC%ED%8F%AC%ED%8A%B8%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94-%EA%B2%BD%EC%9A%B0 if-you-consume-pbas-raw-data-reports=3-%EB%8B%A8%EA%B3%84-pba-%EB%A1%9C%EC%9A%B0-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%A6%AC%ED%8F%AC%ED%8A%B8%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94-%EA%B2%BD%EC%9A%B0 h_01KYM7JM37HG8YAX02XMSKBTPP04=4-%EB%8B%A8%EA%B3%84-%ED%81%AC%EB%A1%9C%EC%8A%A4-%ED%94%8C%EB%9E%AB%ED%8F%BC-%EB%A6%AC%ED%8F%AC%ED%8C%85%EC%97%90-pba-%EB%B8%8C%EB%9E%9C%EB%93%9C-%EB%B2%88%EB%93%A4%EC%9D%84-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94-%EA%B2%BD%EC%9A%B0 if-you-use-pba-brand-bundle-for-cross-platform-reporting=4-%EB%8B%A8%EA%B3%84-%ED%81%AC%EB%A1%9C%EC%8A%A4-%ED%94%8C%EB%9E%AB%ED%8F%BC-%EB%A6%AC%ED%8F%AC%ED%8C%85%EC%97%90-pba-%EB%B8%8C%EB%9E%9C%EB%93%9C-%EB%B2%88%EB%93%A4%EC%9D%84-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94-%EA%B2%BD%EC%9A%B0 capabilities-being-discontinued=%EC%A0%9C%EA%B3%B5%EC%9D%B4-%EC%A4%91%EB%8B%A8%EB%90%98%EB%8A%94-%EA%B8%B0%EB%8A%A5 h_01KYM7JM37JJ25D3RFE2V7BM4D=%EC%A0%9C%EA%B3%B5%EC%9D%B4-%EC%A4%91%EB%8B%A8%EB%90%98%EB%8A%94-%EA%B8%B0%EB%8A%A5 raw-data-field-mapping=%EB%A1%9C%EC%9A%B0-%EB%8D%B0%EC%9D%B4%ED%84%B0-%ED%95%84%EB%93%9C-%EB%A7%A4%ED%95%91 h_01KYM7JM37Z7Z21FJ2G83T2WPG=%EB%A1%9C%EC%9A%B0-%EB%8D%B0%EC%9D%B4%ED%84%B0-%ED%95%84%EB%93%9C-%EB%A7%A4%ED%95%91 pba-web-s2s-to-new-s2s-api-migration=pba-web-s2s%EC%97%90%EC%84%9C-%EC%83%88%EB%A1%9C%EC%9A%B4-s2s-api%EB%A1%9C-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98 h_01KYM7JM38K9C01XDZY99KZVTX=pba-web-s2s%EC%97%90%EC%84%9C-%EC%83%88%EB%A1%9C%EC%9A%B4-s2s-api%EB%A1%9C-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98" />
