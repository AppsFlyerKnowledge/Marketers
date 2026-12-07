---
title: TikTok for Business - Advanced SRN 연동 설정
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
  created_at: '2022-06-09T16:49:57Z'
  edited_at: '2026-11-30T11:07:35Z'
  id: 6722785184913
  locale: ko
  section: TikTok for Business
  section_id: 12192554266385
  url: https://support.appsflyer.com/hc/ko/articles/6722785184913
---
> **At a glance:** TikTok for Business(tiktokglobal\_int)는 앱 소유자가 앱스플라이어를 통해 클릭 및 조회 기반 모바일 어트리뷰션을 측정할 수 있도록 지원하는 고급 자체 리포팅 네트워크(SRN)입니다. 여기에는 앱 및 비모바일 TikTok 캠페인에서 발생한 앱 설치가 포함됩니다.

> 📘 **Note**
>
> 2023년 1월 30일에 새로운 TikTok for Business (Advanced SRN) 연동 `tiktokglobal_int`가 추가되었습니다. [기존] TikTok for Business 연동 `bytedanceglobal_int`는 단계적으로 중단되었으며, 2024년 3월 20일에 공식적으로 지원 종료되었습니다. 전환은 TikTok에서 처리하며, 기존 연동을 삭제할 수 있게 되면 TikTok에서 알려드립니다. 데이터 손실을 방지하려면 전환 기간 동안 두 연동을 모두 활성 상태로 유지하세요. <Anchor target="_blank" href="/marketers/ko/docs/bulletin-tiktok-for-business-advanced-srn">공지사항</Anchor>에서 자세히 알아보세요.
>
> 앱스플라이어는 [비앱 캠페인](#웹-투-앱-비앱-캠페인의-앱-액티비티-측정)에 대한 앱 액티비티 측정을 지원합니다.

<Image align="center" alt="TTFB_logo__4C_stacked_black_1.png" src="https://files.readme.io/f876dca1810a33266ad93de7822354d3a9aeb41a1e064a1f85f7120f713e699d-23689976309905.png" width="218px" />

<div id="overview" />

## 개요

Advanced SRN 연동은 광고 ID가 포함된 모든 트래픽이 일반 SRN 트래픽으로 어트리뷰션되고 리포트됩니다. 광고 ID를 사용할 수 없는 경우, 앱스플라이어는 개인정보 보호 제한 사항에 따라 TikTok의 클릭과 노출을 기반으로 어트리뷰션을 측정합니다.

<div id="set-up-tiktok-for-business" />

## TikTok for Business 설정

**전제 조건:** 연동을 설정하기 전에 <Anchor target="_blank" href="/marketers/ko/docs/partner-integrations#contact-details">파트너에게 연락</Anchor>하여 계정을 개설하세요.

**연동을 활성화하거나 편집하려면:**

1. **활성화 방법:** 앱스플라이어의 측면 메뉴에서 **협업** > **파트너 마켓플레이스**를 선택하세요.  
   **편집 방법:** 앱스플라이어의 측면 메뉴에서 **협업** > **활성화된 연동**을 선택하세요.
2. **TikTok for Business**를 검색하여 선택하세요.
3. **연동 설정**을 클릭하세요. 연동 설정 페이지로 이동합니다.
4. **연동** 탭에서 연동할 앱을 선택하고 **파트너 활성화**를 켜세요.  
   **참고:** 파트너와 협력하는 동안에는 토글을 켜서 <Anchor target="_blank" href="/marketers/ko/docs/partner-activation-deactivation">(활성화됨)</Anchor> 상태로 유지해야 합니다.
5. 아래 설명에 따라 해당 탭에서 설정을 완료하세요.

설정 창에는 다음 탭이 있습니다: 연동, 어트리뷰션 링크, 비용, 광고 수익, 권한. TikTok for Business에서는 **어트리뷰션 링크** 탭을 사용할 수 없으며, 나머지 탭은 선택 사항입니다.

> 📘 **Note**
>
> 일부 설정은 iOS 기기와 Android 기기에서 다릅니다.
>
> 캠페인을 설정할 때 캠페인 이름의 앞이나 뒤에 공백을 넣지 마세요. 공백이 있으면 대시보드와 리포트의 데이터에 차이가 발생할 수 있습니다. <Anchor target="_blank" href="https://ads.tiktok.com/help/article?aid=9535">TikTok에서 캠페인을 설정하는 방법</Anchor>에 대해 자세히 알아보세요.
>
> <Anchor target="_blank" href="https://www.tiktok.com/business/en/blog/introducing-tiktok-search-ads-toggle">TikTok 검색 광고 토글</Anchor>을 통해 게재된 광고도 모든 TikTok 어트리뷰션에 포함됩니다. 앱스플라이어는 특정 검색어나 키워드에 관한 데이터를 수신하지 않습니다.

<Accordion title="연동 탭">

**연동** 탭은 아래에 설명된 여러 섹션으로 구성됩니다.

<div id="activate-partner" />

#### 파트너 활성화

연동을 설정하려면 먼저 **파트너 활성화** 토글을 켜야 합니다. <Anchor target="_blank" href="/marketers/ko/docs/partner-activation-deactivation#파트너-연동-활성화">파트너 활성화 및 비활성화</Anchor>에 대한 자세한 내용은 연동에서 확인하세요.

<div id="advanced-data-sharing" />

#### 고급 데이터 공유

iOS 앱에만 해당: **고급 데이터 공유**(ADS)를 사용해 앱스플라이어가 TikTok과 설치, 재설치 및 포스트백 데이터를 공유하는 방식을 제어하세요. 포스트백 및 <Anchor target="_blank" href="/marketers/ko/docs/about-raw-data-identifier-restrictions">리포트</Anchor>를 통해 파트너와 공유되는 데이터를 제어할 수 있는 범위는 고급 데이터 공유(iOS 14.5 이상) 토글 상태에 따라 달라집니다:

| 고급 데이터 공유: 켜짐 | 고급 데이터 공유: 꺼짐 |
| --- | --- |
| 앱스플라이어는 모든 설치 및 재설치를 TikTok과 공유합니다. | 앱스플라이어는 동의한 사용자의 설치 및 재설치만 TikTok과 공유합니다. |
| 포스트백은 설정에 따라 전송됩니다:<ul><li>**오가닉을 포함한 모든 미디어 소스**</li><li>**해당 파트너만**</li></ul> | 포스트백은 다음 템플릿에 따라 전송됩니다:<ul><li>**동의한 사용자:** 포스트백은 일반 템플릿을 따릅니다.</li><li>**수신 거부한 사용자:** 포스트백은 <Anchor target="_blank" href="/partners/ko/docs/advanced-privacy-guide-postback-macros-for-ad-networks">고급 개인정보 보호 템플릿</Anchor>에 따라 전송됩니다.</li></ul> |

> 📘 **Note**
>
> 연동(`tiktokglobal_int`)을 활성화할 때 **고급 데이터 공유** 토글은 기본적으로 꺼져 있습니다.

<div id="advanced-matching-data-sharing" />

#### 고급 매칭 데이터 공유

**고급 매칭 데이터 공유**를 켜면 앱스플라이어로 전송되는 이벤트 정보에 해쉬된 이메일, 전화번호, 이름, 성 등의 고급 매칭 필드가 포함된 경우 해당 필드가 TikTok과 공유됩니다. 자세한 내용은 <Anchor target="_blank" href="/marketers/ko/docs/advanced-matching-data-sharing">고급 매칭 데이터 공유</Anchor>를 참조하세요.

<div id="general-settings" />

#### 일반 설정

**TikTok 앱 ID**

TikTok Ads Manager에서 생성된 고유 코드로, TikTok에서 광고주의 앱 소유권을 확인하는 데 사용됩니다. 필수는 아니지만 각 앱에 앱 ID를 입력하는 것이 좋습니다. TikTok for Business에서 데이터를 더 효과적으로 관리하고 추가 제품을 이용하는 데 도움이 됩니다.

**앱 ID 추가 방법:**

1. [선택 사항] TikTok Ads 대시보드에서 확인할 수 있는 <Anchor target="_blank" href="https://ads.tiktok.com/help/article?aid=10001060">TikTok 앱 ID</Anchor>를 입력하세요.
2. [선택 사항] 더 많은 앱 ID를 추가하는 방법:
   1. 첫 번째 앱 ID를 입력한 후 Enter 키를 누릅니다.
   2. 다음 TikTok 앱 ID를 입력합니다.

> 📘 **Note**
>
> TikTok 앱 ID를 설정해도 앱스플라이어의 데이터에는 영향을 주지 않습니다.
>
> 새 연동(`tiktokglobal_int`)으로 마이그레이션하면 레거시 연동(`bytedanceglobal_int`)의 값이 이 필드에 자동으로 입력됩니다.
>
> <Anchor target="_blank" href="https://ads.tiktok.com/help/article?aid=10001070">iOS 14용 TikTok 앱 ID 요구 사항에 대해 자세히 알아보기</Anchor>.

<div id="default-postbacks" />

#### 포스트백 기본값

앱 **설치**의 포스트백의 전송 방법을 설정하세요. **거부된 설치**와 **리인게이지먼트**의 경우, 포스트백은 TikTok for Business에만 전송됩니다.

* **이 파트너만** [기본값]: 이벤트가 이 파트너에 어트리뷰션된 경우에만 포스트백을 전송합니다. 즉, 이벤트를 수행한 사용자가 이 파트너를 통해 유입된 경우입니다.
* **오가닉을 포함한 모든 미디어 소스**: 모든 파트너에 어트리뷰션된 이벤트와 오가닉 이벤트에 대한 포스트백을 전송합니다. 즉, 이벤트를 수행한 사용자가 어느 미디어 소스에서 유입되었든 전송합니다. TikTok for Business는 최적화 효과를 높이기 위해 **오가닉을 포함한 모든 미디어 소스**를 선택할 것을 권장합니다.

> 📘 **Note**
>
> iOS 앱만 해당: 포스트백과 <Anchor target="_blank" href="/marketers/ko/docs/about-raw-data-identifier-restrictions">리포트</Anchor>를 통해 파트너와 공유되는 데이터를 어느 범위까지 제어할 수 있는지는 **고급 데이터 공유 토글(iOS 14.5 이상)** 상태에 따라 달라집니다.
>
> 레거시 연동(`bytedanceglobal_int`)에서 마이그레이션하여 새 연동(`tiktokglobal_int`)을 활성화하면, 마이그레이션 전 설정과 관계없이 설치 포스트백의 기본 선택 상태는 "**이 파트너만**"입니다.

<div id="share-organicnon-organic-indication" />

#### 오가닉/논오가닉 여부 공유

**오가닉/논오가닉 여부 공유** 토글을 켜고 오가닉을 포함한 모든 미디어 소스의 설치 포스트백을 전송하면 TikTok에 각 설치의 오가닉/논오가닉 여부가 전달됩니다. 토글은 기본적으로 꺼져 있으며, 기본 포스트백이 **이 파트너만**으로 설정된 경우에는 영향을 미치지 않습니다.

<div id="install-attribution" />

#### 설치 어트리뷰션

광고를 보거나 클릭하거나 광고에 참여한 사용자의 신규 설치(첫 실행)를 어트리뷰션할 수 있도록 각 어트리뷰션 윈도우를 설정하세요. 룩백 윈도우 내에 발생한 설치만 TikTok for Business에 어트리뷰션될 수 있습니다.

1. **클릭-쓰루 룩백 윈도우 설치**를 1&#126;23시간 또는 1&#126;30일로 설정하세요. **참고:** TikTok for Business에서는 설정을 일치시키기 위해 설치 클릭-쓰루 룩백 윈도우를 7일로 설정할 것을 권장합니다.

> 📘 **Note**
>
> 클릭-쓰루 룩백 윈도우를 설정하면 참여 조회와 참여 클릭의 룩백 윈도우도 결정됩니다.

1. [선택 사항] **뷰-쓰루 어트리뷰션 설치**를 켜고 룩백 윈도우를 설정하세요:
   * **뷰-쓰루 룩백 윈도우 설치**를 1&#126;24시간으로 설정하세요. **참고:** TikTok for Business는 설정을 일치시키기 위해 설치 뷰-쓰루 룩백 윈도우를 1일로 설정할 것을 권장합니다.

> 📘 **Note**
>
> TikTok for Business는 서비스 사용자를 보호하기 위해 고급 데이터 개인정보 보호 조치를 시행하고 있습니다. October 23, 2021부터 TikTok for Business는 광고주에게 디바이스 수준의 제한된 뷰-쓰루 어트리뷰션 데이터를 제공합니다. 로우 데이터 리포트, 푸시 API 메시지, 풀 API 리포트, 데이터 내보내기 페이지, 데이터 락커와 같은 사용자 수준 소스의 경우 다음 필드에만 값이 채워집니다:
>
> * 미디어 소스 (bytedanceglobal\_int)
> * 채널
> * 어트리뷰션된 터치 유형(노출)
> * 어트리뷰션된 터치 시간(날짜만 "dd/mm/yyyy" 형식으로 보고됨)
> * 캠페인은 "제한됨"으로 보고됩니다. 해당 데이터는 GCD에서 사용할 수 없습니다. 집약형 데이터 리포트는 뷰-쓰루 전환을 계속 표시합니다.
>
> 레거시 연동(`bytedanceglobal_int`에서 마이그레이션 하고 새 연동(`tiktokglobal_int`)을 활성화 할 때, 마이그레이션 이전 상태와 관계없이 룩백 윈도우 설정(클릭-쓰루 및 뷰-쓰루)이 **기본값**으로 재설정됩니다. 설정을 업데이트할 수 있습니다.

<div id="reinstall-attribution" />

#### 재설치 어트리뷰션

재설치 어트리뷰션을 사용하면 리어트리뷰션 윈도우 내에 앱을 재설치한 사용자를 측정하고, 조건에 부합하는 TikTok 클릭 및 노출에 어트리뷰션할 수 있습니다.

이 기능을 켜면 재설치가 TikTok 캠페인에서 신규 전환으로 집계되며, 기존 설치 어트리뷰션 설정과 일관된 방식으로 리포트에 반영됩니다. 재설치에 대한 자세한 내용은 <Anchor target="_blank" href="/marketers/ko/docs/measure-reinstalls">재설치 측정</Anchor>을 참조하세요.

* 새 연동에서는 **재설치 어트리뷰션** 토글이 기본적으로 켜져 있습니다.

> 📘 **Note**
>
> 재설치를 위한 별도의 룩백 윈도우 설정은 필요하지 않습니다. 재설치 어트리뷰션은 설치 어트리뷰션 설정과 동일한 클릭-쓰루 및 뷰-쓰루 활성화 상태와 룩백 윈도우를 적용합니다.
>
> 활성화하면 조건에 부합하는 재설치 포스트백이 TikTok으로 전송됩니다.

<div id="re-engagement-attribution" />

#### 리인게이지먼트 어트리뷰션

광고를 조회하거나 클릭하거나 광고와 상호작용한 기존 사용자의 리인게이지먼트를 어트리뷰션할 수 있도록 각기 다른 어트리뷰션 윈도우를 설정하세요. 룩백 윈도우 내에서 발생한 리인게이지먼트만 TikTok for Business에 어트리뷰션될 수 있습니다.

1. **리인게이지먼트 클릭-쓰루 룩백 윈도우**를 1&#126;23시간 또는 1&#126;30일로 설정하세요. **참고:** TikTok for Business는 리인게이지먼트 클릭-쓰루 룩백 윈도우를 7일로 설정해 자사 설정과 일치시키는 것을 권장합니다.

> 📘 **Note**
>
> 리인게이지먼트 클릭-쓰루 룩백 윈도우를 설정하면 참여한 조회수 및 참여한 클릭 수에 대한 리인게이지먼트 룩백 윈도우도 결정됩니다.

1. [선택 사항] **리인게이지먼트 뷰-쓰루 어트리뷰션**을 활성화하고 룩백 윈도우를 설정하세요:
   * **리인게이지먼트 뷰-쓰루 룩백 윈도우**를 1&#126;24시간으로 설정하세요. **참고:** TikTok for Business에서는 리인게이지먼트 뷰-쓰루 룩백 윈도우를 1일로 설정할 것을 권장합니다.
2. **리인게이지먼트 윈도우**를 1&#126;23시간, 1&#126;90일 또는 **평생**으로 설정하세요.

> ❗️ **Warning**
>
> 기존 연동(`bytedanceglobal_int`)에서 마이그레이션하고 새로운 연동(`tiktokglobal_int`)을 활성화하면, 마이그레이션 이전 상태와 관계없이 **리인게이지먼트** 토글이 기본적으로 비활성화됩니다. 기존 연동에서 <Anchor target="_blank" href="/marketers/ko/docs/retargeting-attribution-guide">리타겟팅 캠페인</Anchor>을 사용 중이라면 캠페인이 중단되지 않도록 새로운 연동에서도 활성화하세요.

<Anchor target="_blank" href="/marketers/ko/docs/retargeting-attribution-guide#reengagement-rules-and-windows">리인게이지먼트 규칙 및 윈도우</Anchor>에 대해 자세히 알아보세요.

<div id="ignore-active-users-for-retargeting" />

#### 리타겟팅에서 활성 사용자 제외

앱을 실행한 사용자의 <Anchor target="_blank" href="/marketers/ko/docs/set-retargeting-inactivity-window#비활성-기간">리인게이지먼트 및 리어트리뷰션을 무시할</Anchor> 기간을 설정하세요. 이는 지정된 기간 동안의 사용자 액티비티가 앱스플라이어에 기록되지 않는다는 의미입니다.

> 📘 **Note**
>
> 설정한 기간에 **활동하지 않았던** 사용자의 리인게이지먼트 및 리어트리뷰션 전환은 **기록됩니다**.

1. **리타겟팅에서 활성 사용자 제외**를 켜세요.
2. 비활성 기간을 설정하세요.

<div id="in-app-event-postbacks" />

#### 인앱 이벤트 포스트백

포스트백을 통해 전송되는 인앱 이벤트를 TikTok for Business 이벤트에 매핑하도록 구성하세요.

1. **인앱 이벤트 포스트백**을 켜세요.
2. **이벤트 추가**를 클릭하여 목록에 SDK 또는 서버-투-서버 이벤트를 추가하세요. 다음 표에서는 입력해야 할 필드를 설명합니다.

| 파라미터 이름 | 설명 |
| --- | --- |
| **앱스플라이어 이벤트** | 앱스플라이어가 수신하는 이벤트 이름은 앱에 연동된 SDK 또는 서버 간 이벤트에서 전달됩니다.<br />**팁**: 찾고 있는 이벤트가 보이지 않나요?<ul><li>논오가닉 설치가 이루어진 기기에서 이벤트를 활성화한 후 다시 확인하세요.</li><li>**앱스플라이어 이벤트**에 이름을 입력한 다음 **사용자 지정 생성**을 클릭하세요. <Anchor target="_blank" href="/marketers/ko/docs/in-app-event-postback-configuration#커스텀-이벤트">사용자 지정 이벤트 매핑</Anchor>에 대해 자세히 알아보세요.</li></ul> |
| **파트너 이벤트에 매핑** | 파트너 측에 정의된 각 이벤트의 고유 이름 또는 ID입니다. 사용할 수 있는 매핑 설정은 다음과 같습니다.<ul><li>**드롭다운 상자:** 사전에 정의된 TikTok 이벤트 목록 중 가장 알맞은 이벤트를 지정하세요.</li><li>**변경 없이**: 드롭다운에서 **사용자 지정**을 선택하면 앱스플라이어는 이벤트를 TikTok의 사전 정의 이벤트에 매핑하지 않고 그대로 전송합니다. TikTok은 사용자 지정 이벤트를 최적화가 아닌 리포팅 목적으로만 사용하므로 이 설정을 권장하지 않습니다. TikTok의 표준 이벤트와 사용자 지정 이벤트에 대한 자세한 내용은 <Anchor target="_blank" href="https://ads.tiktok.com/help/article/standard-events-parameters">TikTok 문서</Anchor>를 참조하세요.</li></ul> |
| **다음 출처의 사용자에 대해** | 이벤트 발송 옵션을 선택하세요:<ul><li>**이 파트너만**(기본값): 이 이벤트가 이 파트너에 어트리뷰션된 경우에만 포스트백을 발송합니다.</li><li>**오가닉을 포함한 모든 미디어 소스:** 모든 파트너에 어트리뷰션된 이벤트와 오가닉 이벤트에 대해 포스트백을 발송합니다. TikTok for Business는 최적화를 개선하기 위해 **오가닉을 포함한 모든 미디어 소스**를 선택할 것을 권장합니다.</li></ul> |
| **포함** | <ul><li>**값 없음 & 수익 없음** (기본 설정): 이벤트 값 없이 이벤트 자체만 발송합니다.</li><li>**값 있음 & 수익 없음**: 수익 값을 제외한 모든 파라미터를 전송합니다.</li><li>**값 있음 & 수익 있음**: 이벤트에 수익 값이 있는 경우(이벤트에 존재하는 경우) 이를 포함한 모든 이벤트 파라미터를 전송합니다. TikTok for Business에서는 더 나은 최적화를 위해 **값 있음 & 수익 있음**을 선택할 것을 권장합니다.</li></ul> |

3. [선택 사항] **조건 추가** <Image alt="conditional-iae-postbacks-icon.png" src="https://files.readme.io/575c9ab0dd82a125319591072b17604a7f9d1b71fff6baff4124d99edc1a7fc7-16570673855121.png" width="30px" /> 아이콘을 클릭하여 이벤트에 대한 <Anchor target="_blank" href="/marketers/ko/docs/in-app-event-postback-configuration#조건부-인앱-이벤트-포스트백">조건을 설정</Anchor>하세요.
4. **연동 저장**을 클릭하세요.
5. [선택 사항] 연동을 저장한 후 구성 페이지에 그대로 머무르면서 더 많은 앱을 파트너와 연동할 수 있습니다:
   1. 왼쪽 상단의 파트너 이름 아래에서 앱 이름을 클릭하여 앱 목록을 여세요.
   2. 드롭다운 목록에서 다른 앱을 선택하세요.
   3. 선택한 앱에 대해 연동 단계를 반복합니다.

> 📘 **Note**
>
> iOS 앱에만 해당: 포스트백 및 <Anchor target="_blank" href="/marketers/ko/docs/about-raw-data-identifier-restrictions">리포트</Anchor>를 통해 파트너와 공유되는 데이터에 대한 컨트롤은 **고급 데이터 공유(iOS 14.5 이상)** [토글](#고급-데이터-공유) 설정에 따라 달라집니다.
>
> 새 연동(`tiktokglobal_int`)으로 마이그레이션하면 기존 연동(`bytedanceglobal_int`)에 설정된 모든 포스트백 이벤트에 동일한 설정이 자동으로 적용됩니다.
>
> * 이벤트가 [Legacy] TikTok for Business **Pay** 이벤트에 매핑되어 있다면 새 연동으로 마이그레이션할 때 자동으로 Purchase로 이름이 변경됩니다.

</Accordion>

<Accordion title="어트리뷰션 링크 탭">

어트리뷰션 링크는 <Anchor target="_blank" href="/marketers/ko/docs/self-reporting-networks-srns">SRN</Anchor> 또는 Advanced SRN에는 적용되지 않습니다.

SRN은 자체 플랫폼에서 어트리뷰션을 수행합니다. Advanced SRN의 어트리뷰션은 [연동 탭](#integration-tab)에서 정의한 어트리뷰션 설정을 사용해 인게이지먼트 데이터와 앱스플라이어 데이터를 결합하여 수행됩니다.

</Accordion>

<Accordion title="비용 탭(비용, 클릭 수, 노출 수)">

이 연동은 캠페인, 광고 세트, 광고, 지역/국가의 비용, 클릭 수, 노출 수에 대해 집계된 데이터를 제공합니다. 지원되는 기준, 지표 및 기능에 대한 자세한 내용은 <Anchor target="_blank" href="/marketers/ko/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">광고 네트워크 비용 연동 표</Anchor>를 참조하세요.

**참고:** 클릭 및 노출 수에 대한 데이터가 연동에 포함됩니다. 하지만 **비용 데이터를 이용하려면** <Anchor target="_blank" href="/marketers/ko/docs/roi360-cost-aggregation-overview?query=xpend">**ROI360**</Anchor> **구독이 필요합니다**.

**TikTok for Business의 비용, 클릭 수, 노출 수에 대한 API 연결을 활성화하는 방법:**

1. **비용** 탭으로 이동하여 **비용 데이터 가져오기**를 켜세요.
2. **TikTok Ads에 로그인**을 클릭하세요.
3. TikTok 창이 열리면 TikTok 계정에 로그인하고 필요한 권한을 확인하세요.
4. TikTok 창에 성공 메시지가 표시되면 창을 닫으세요. 이제 TikTok 계정 세부 정보가 **연결된 계정**에 표시됩니다.
5. **광고주 계정 ID** > **광고주 ID**에서 TikTok 광고주 계정 ID를 입력하고 **추가**를 클릭하세요.

> 📘 **Note**
>
> 귀사의 TikTok 비즈니스 계정에서 **광고주 ID**를 가져오려면: **사용자** > **회원**으로 이동한 후 광고주 계정 아래에서 ID를 확인할 수 있습니다.
>
> 데이터는 2단계에서 연결한 **TikTok 계정**에서 수집됩니다. 추가하는 **광고주 ID**가 해당 계정과 연결되어 있는지 확인하세요.
>
> 최소한 하나의 **광고주 ID**를 연결하세요. 최대 30개까지 추가할 수 있습니다.

1. **비용 저장**을 클릭하세요.

<div id="for-roi360-subscribers" />

#### ROI360 구독자용

* 기존 `bytedanceglobal_int` 연동과 현재 `tiktokglobal_int` 연동 모두에서 비용 API를 활성화한 광고주와 에이전시에게는 비용 데이터가 중복 표시될 수 있습니다. 중복 표시를 방지하려면 `bytedanceglobal_int` 연동 > **비용** 탭으로 이동해 토글을 끄세요. 그러나 새 비용 연동을 활성화하면 전환일 이전 5일 동안의 비용 데이터가 자동으로 수집됩니다. 따라서 새 연동에는 해당 5일 동안의 비용 데이터가 중복 표시될 것으로 예상됩니다. 예를 들어, 기존 비용 연동이 1월 15일에 비활성화되고 새 비용 연동이 같은 날에 활성화된 경우, 새 비용 연동은 1월 15일에만 활성화되었더라도 1월 10일부터 14일까지 새 비용 연동에 중복 비용 데이터가 표시됩니다.
* 지원되는 기준, 지표 및 기능에 대한 자세한 내용은 <Anchor target="_blank" href="/marketers/ko/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">애드 네트워크 비용 연동 표</Anchor>를 참조하세요.
* 비용(및 광고 수익) 연동 상태 대시보드 또는 개별 광고 네트워크 대시보드에서 <Anchor target="_blank" href="/marketers/ko/docs/set-up-roi360-cost-api-to-measure-cost-data#cost-api-상태">비용 API 상태 보기</Anchor> 와 앱스플라이어가 일치하는 비용 데이터를 마지막으로 가져온 시간을 확인하세요.
* <Anchor target="_blank" href="/marketers/ko/docs/set-up-roi360-cost-api-to-measure-cost-data#enable-cost-api">비용 API 활성화</Anchor>에 대해 자세히 알아보세요.

</Accordion>

<Accordion title="광고 수익 탭">

사용자 유입(UA) 최적화를 위해 광고 수익 데이터를 TikTok에 전송하려면 <Anchor target="_blank" href="/marketers/ko/docs/share-ad-revenue-data-with-partners">광고 수익 포스트백 또는 UA 신호</Anchor>를 설정할 수 있습니다.

Pangle에서 광고 수익 데이터를 가져오려면 Pangle(광고 수익) 파트너 연동을 사용하세요.

</Accordion>

<Accordion title="권한 탭">

이 섹션에서는 TikTok for Business에 귀사의 데이터에 대한 액세스 권한과 다양한 작업을 수행할 권한을 부여할 수 있습니다.

연동이 <Anchor target="_blank" href="/marketers/ko/docs/partner-activation-deactivation">비활성화</Anchor>된 후에도 **TikTok for Business 권한** 토글을 통해 권한이 계속 부여된다는 점에 유의하세요.

<Anchor target="_blank" href="/marketers/ko/docs/set-up-an-integrated-partner#permissions-tab">권한 부여</Anchor>에 대해 자세히 알아보세요.

</Accordion>

<div id="deep-linking-with-tiktok-for-business" />

## TikTok for Business와의 딥링킹

<Anchor target="_blank" href="https://ads.tiktok.com/help/article/understanding-deeplinks-and-deferred-deeplinks?lang=en">TikTok은 캠페인, 광고 그룹, 광고를 생성할 때 광고 수준에서 여러 캠페인 목표에 대해 딥링킹과 디퍼드 딥링킹을 지원합니다</Anchor>. 사용자를 특정 콘텐츠로 안내하는 딥링크를 만들면 TikTok 광고에 대한 사용자의 인게이지먼트에 따라 사용자 지정 콘텐츠를 제공할 수 있습니다.

<div id="access-tiktok-conversion-data-via-appsflyers-gcd-api-for-deep-linking" />

### 앱스플라이어의 GCD API를 통해 딥링킹용 TikTok 전환 데이터에 액세스

앱스플라이어는 디퍼드 딥링크에 다양한 솔루션을 제공합니다.

* <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/dl_work_flow#implement-unified-deep-linking-udl">**UDL (Unified deep linking)**</Anchor>: TikTok 클릭에는 <Anchor target="_blank" href="/marketers/ko/docs/about-link-structure-and-parameters#deep_link_value">deep\_link\_value</Anchor> 필드가 포함되며(광고에 딥링크가 설정된 경우), UDL 솔루션에서 지원됩니다.
* <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/dl_work_flow#recommended-implement-extended-deferred-deep-linking">**GCD(전환 데이터 가져오기) API**</Anchor>: SDK 수준에서 TikTok 사용자 전환 데이터에 직접 실시간으로 액세스할 때 권장하는 옵션입니다. GCD API에서 반환되는 데이터에는 실제 딥링크 목적지(앱 내 사용자의 목적지)를 담고 있는 <Anchor target="_blank" href="/marketers/ko/docs/about-link-structure-and-parameters#af_dp">`af_dp`</Anchor> 파라미터가 포함됩니다.
* **전환 데이터 파라미터를 사용하면** 캠페인 이름, 광고 세트 이름 또는 TikTok 설치에 대한 어트리뷰션 데이터에 반환되는 다른 필드와 같은 다른 파라미터를 사용하여 사용자를 콘텐츠로 안내하는 사용자 지정 로직을 만들 수 있습니다.

<div id="web-to-app-measure-app-activity-for-non-app-campaigns" />

## 웹-투-앱: 비앱 캠페인의 앱 액티비티 측정

앱스플라이어와 TikTok의 연동을 통해 TikTok for Business에 어트리뷰션된 비앱 캠페인의 설치, 리인게이지먼트, 인앱 이벤트 등 앱 액티비티를 종합적으로 측정할 수 있습니다.

예를 들어 광고 목적지가 웹 랜딩 페이지인 경우에도 앱 설치를 측정할 수 있으므로 웹-투-앱(W2A) 사용자 여정을 측정할 수 있습니다.

TikTok Ads Manager에서 아래 단계를 따르면 TikTok 비앱 캠페인에서 발생한 앱 액티비티를 효과적으로 측정하고 사용자 행동에 대한 유용한 인사이트를 얻을 수 있습니다. <Anchor target="_blank" href="https://ads.tiktok.com/help/article/how-to-measure-app-activity-for-non-app-promotion-campaigns?lang=en">TikTok 문서</Anchor>도 참조하세요.

1. TikTok 광고 캠페인 페이지로 이동하여 **광고 수정**을 선택하세요.
2. **트래킹** > **앱 이벤트**에서 앱을 선택하세요.
3. **저장**을 클릭하세요.
4. 캠페인의 모든 관련 광고에 대해 이 단계를 반복하세요.

<div id="set-up-tiktok-for-business-for-agencies" />

## 에이전시용 TikTok for Business 설정

광고주를 대신해 일하는 에이전시는 TikTok for Business 연동을 활성화하고 캠페인 어트리뷰션 데이터를 받을 수 있습니다. 그러나 에이전시가 이 연동을 사용할 때는 몇 가지 제한 사항이 있습니다.

<div id="agency-limitations" />

### 에이전시 제한 사항

에이전시가 이 연동을 사용할 때 적용되는 제한 사항은 다음과 같습니다:

| 항목 | 설명 |
| --- | --- |
| 광고주에 따라 액세스 권한이 달라짐 | 에이전시는 함께 일하는 광고주가 TikTok for Business 연동을 활성화한 후에만 해당 연동에 액세스할 수 있습니다. |
| 읽기 전용 어트리뷰션 파라미터 | 2024년 1월 1일부터 에이전시의 연동 페이지에 표시되는 어트리뷰션 파라미터는 **보기 전용** 모드의 광고주 연동에서 상속됩니다. 에이전시는 광고주가 어트리뷰션 룩백 윈도우를 어떻게 설정했는지 확인할 수 있지만, 직접 설정할 수는 없습니다. |
| 고급 데이터 공유 제어 권한 없음 | 에이전시는 권한을 부여받더라도 고급 데이터 공유 설정을 켤 수 없습니다. 이 설정은 광고주에게만 제한됩니다. |
| 인앱 이벤트 포스트백 설정 | 광고주의 <Anchor target="_blank" href="/marketers/ko/docs/set-up-an-integrated-partner#configure-inapp-event-postbacks::8743ba60">허가</Anchor>를 받으면 에이전시가 인앱 이벤트 포스트백을 설정할 수 있습니다. |
| 매핑 정렬 권장 | 인앱 이벤트 포스트백을 매핑할 때는 에이전시와 마케터의 매핑 설정이 동일한지 확인하는 것이 좋습니다. |

**에이전시를 위한 TikTok for Business 설정 방법:**

1. 앱스플라이어의 **구성**에서 **파트너 마켓플레이스**로 이동하세요.
2. **TikTok for Business**를 찾아 선택하세요.
3. **TikTok 앱 ID**를 입력하세요.
4. 에이전시 **TikTok 계정 ID**를 입력하세요. 이를 통해 에이전시 트래픽을 식별하고 광고주 트래픽과 구별할 수 있습니다.
5. **연동 저장**을 클릭하세요.

   <Image align="center" alt="tiktok.png" src="https://files.readme.io/b13ee9cd005b97c37019154a0caa10e03b846e7405777d9fc0e3db11bfb233b4-33379202036369.png" width="664px" />

> 🚧 **Important**
>
> 광고주와 에이전시는 TikTok for Business 계정 ID를 공유해서는 안 됩니다. 공유된 경우 모든 광고주의 설치가 에이전시 대시보드에서 자동으로 어트리뷰션됩니다.

<div id="send-complex-in-app-events-to-tiktok" />

## 복합 인앱 이벤트를 TikTok으로 보내기

여러 항목이 포함된 복합 인앱 이벤트를 TikTok으로 전송하려면 새로운 `af_order_info` 이벤트 객체를 사용하는 것이 좋습니다. 자세한 내용은 <Anchor target="_blank" href="/marketers/ko/docs/item-level-order-data-for-ad-networks-af-order-info">광고 네트워크용 항목 수준 주문 데이터(af\_order\_info)</Anchor>를 참조하세요.

TikTok은 이 객체에서 최대 7개 필드를 지원하므로 광고주는 이벤트에 포함된 각 항목에 관한 여러 데이터 포인트를 공유할 수 있습니다.

<div id="smart-plus-campaigns-reporting" />

## Smart Plus 캠페인 리포트

Smart Plus는 광고주가 동일한 광고 단위 내에서 여러 크리에이티브를 테스트할 수 있는 새로운 TikTok 캠페인 유형입니다. 자동 크리에이티브 테스트를 통해 성과 최적화를 돕습니다.

<Anchor target="_blank" href="https://ads.tiktok.com/help/article/about-smart-plus-campaign?lang=en">Smart Plus 캠페인에 대해 자세히 알아보기</Anchor> .

<div id="how-smart-plus-campaigns-are-structured" />

### Smart Plus 캠페인 구성 방식

캠페인, 광고 그룹, 광고 등 세 가지 수준(campaign, ad group, and ad)으로 구성된 표준 TikTok 캠페인과 달리 Smart Plus 캠페인에는 네 번째 레이어인 크리에이티브가 추가됩니다.

1. 캠페인
2. 광고세트
3. 광고
4. 크리에이티브

<div id="how-smart-plus-data-is-reported-in-appsflyer" />

### Smart Plus 데이터가 앱스플라이어에 리포트되는 방식

앱스플라이어에서 TikTok Smart Plus 캠페인 데이터를 다음과 같이 매핑합니다:

| TikTok 수준 | 앱스플라이어 대응 항목 | 참고 사항 |
| --- | --- | --- |
| 캠페인 | 캠페인 | 직접 매핑됨 |
| 광고 그룹 | 광고세트 | 직접 매핑됨 |
| 광고 | 해당 사항 없음 | 앱스플라이어에 매핑되지 않음 |
| 크리에이티브 | 광고 | 앱스플라이어 광고 수준에 매핑됨 |

> 📘 **Note**
>
> Smart Plus 캠페인에 대한 앱스플라이어의 매핑 구조는 TikTok Ads Manager와 다릅니다. TikTok Ads Manager에서는 크리에이티브 데이터를 별도로 구분하지 않고 광고 수준까지만 리포트에 표시합니다. 반면 앱스플라이어는 TikTok의 크리에이티브 데이터를 광고 수준에 직접 매핑합니다. 따라서 앱스플라이어와 TikTok의 성과 데이터를 비교할 때 수치 차이가 발생할 수 있습니다.

> 📘 **Note**
>
> **상세 인게이지먼트 유형:**
>
> * TikTok 연동의 일환으로, TikTok은 참여 조회와 참여 클릭을 앱스플라이어에 리포팅합니다.
> * 참여 조회와 참여 클릭은 클릭과 동일한 우선순위를 가지며 클릭 룩백 윈도우를 사용합니다.
> * <Anchor target="_blank" href="/marketers/ko/docs/about-enriched-engagement-types">여기</Anchor>에서 자세히 알아보기

<div data-zendesk-anchors="overview=%EA%B0%9C%EC%9A%94 01H8VVCC8G3ZXZJMHSMJ67GMG4=%EA%B0%9C%EC%9A%94 set-up-tiktok-for-business-integration=tiktok-for-business-%EC%84%A4%EC%A0%95 01H8VVCC8GPY4SEFGK30Q1BJZ6=tiktok-for-business-%EC%84%A4%EC%A0%95 activate-partner=%ED%8C%8C%ED%8A%B8%EB%84%88-%ED%99%9C%EC%84%B1%ED%99%94 01H8VVCC8G0KR4AA2HD9S8QBKD=%ED%8C%8C%ED%8A%B8%EB%84%88-%ED%99%9C%EC%84%B1%ED%99%94 advanced-data-sharing=%EA%B3%A0%EA%B8%89-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EA%B3%B5%EC%9C%A0 01H8VVCC8G0Z6ZHC10KVY9CGGQ=%EA%B3%A0%EA%B8%89-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EA%B3%B5%EC%9C%A0 h_01_advanced-matching-data-sharing=%EA%B3%A0%EA%B8%89-%EB%A7%A4%EC%B9%AD-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EA%B3%B5%EC%9C%A0 advanced-matching-data-sharing=%EA%B3%A0%EA%B8%89-%EB%A7%A4%EC%B9%AD-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EA%B3%B5%EC%9C%A0 general-settings=%EC%9D%BC%EB%B0%98-%EC%84%A4%EC%A0%95 01H8VVCC8GSDPSNN0AJPVZPR8P=%EC%9D%BC%EB%B0%98-%EC%84%A4%EC%A0%95 default-postbacks=%ED%8F%AC%EC%8A%A4%ED%8A%B8%EB%B0%B1-%EA%B8%B0%EB%B3%B8%EA%B0%92 01H8VVCC8GW677RN6R6CV35KGG=%ED%8F%AC%EC%8A%A4%ED%8A%B8%EB%B0%B1-%EA%B8%B0%EB%B3%B8%EA%B0%92 h_NEW_ID=%EC%98%A4%EA%B0%80%EB%8B%89%EB%85%BC%EC%98%A4%EA%B0%80%EB%8B%89-%EC%97%AC%EB%B6%80-%EA%B3%B5%EC%9C%A0 share-organic-non-organic-indication=%EC%98%A4%EA%B0%80%EB%8B%89%EB%85%BC%EC%98%A4%EA%B0%80%EB%8B%89-%EC%97%AC%EB%B6%80-%EA%B3%B5%EC%9C%A0 install-attribution=%EC%84%A4%EC%B9%98-%EC%96%B4%ED%8A%B8%EB%A6%AC%EB%B7%B0%EC%85%98 01H8VVCC8GK8VFPBEPAMVHCAWM=%EC%84%A4%EC%B9%98-%EC%96%B4%ED%8A%B8%EB%A6%AC%EB%B7%B0%EC%85%98 reinstall-attribution=%EC%9E%AC%EC%84%A4%EC%B9%98-%EC%96%B4%ED%8A%B8%EB%A6%AC%EB%B7%B0%EC%85%98 h_01K6D37PG96P2MG99BETK25GYA=%EC%9E%AC%EC%84%A4%EC%B9%98-%EC%96%B4%ED%8A%B8%EB%A6%AC%EB%B7%B0%EC%85%98 reengagement-attribution=%EB%A6%AC%EC%9D%B8%EA%B2%8C%EC%9D%B4%EC%A7%80%EB%A8%BC%ED%8A%B8-%EC%96%B4%ED%8A%B8%EB%A6%AC%EB%B7%B0%EC%85%98 01H8VVCC8HHG5290PYF0BT29QA=%EB%A6%AC%EC%9D%B8%EA%B2%8C%EC%9D%B4%EC%A7%80%EB%A8%BC%ED%8A%B8-%EC%96%B4%ED%8A%B8%EB%A6%AC%EB%B7%B0%EC%85%98 ignore-active-users-for-retargeting=%EB%A6%AC%ED%83%80%EA%B2%9F%ED%8C%85%EC%97%90%EC%84%9C-%ED%99%9C%EC%84%B1-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%A0%9C%EC%99%B8 h_01HNWSTJZPFQVQ5C8M0JA1J0T5=%EB%A6%AC%ED%83%80%EA%B2%9F%ED%8C%85%EC%97%90%EC%84%9C-%ED%99%9C%EC%84%B1-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%A0%9C%EC%99%B8 inapp-event-postbacks=%EC%9D%B8%EC%95%B1-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%ED%8F%AC%EC%8A%A4%ED%8A%B8%EB%B0%B1 01H8VVCC8HHZRFQ2T1X478YZMP=%EC%9D%B8%EC%95%B1-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%ED%8F%AC%EC%8A%A4%ED%8A%B8%EB%B0%B1 for-roi360-subscribers=roi360-%EA%B5%AC%EB%8F%85%EC%9E%90%EC%9A%A9 01H8VVCC8HWDC9A03FRY5BC87Y=roi360-%EA%B5%AC%EB%8F%85%EC%9E%90%EC%9A%A9 deep-linking-with-tiktok-for-business=tiktok-for-business%EC%99%80%EC%9D%98-%EB%94%A5%EB%A7%81%ED%82%B9 h_01JJM8MPX2X37WVR86S7786S06=tiktok-for-business%EC%99%80%EC%9D%98-%EB%94%A5%EB%A7%81%ED%82%B9 access-tiktok-conversion-data-via-appsflyers-gcd-api-for-deep-linking=%EC%95%B1%EC%8A%A4%ED%94%8C%EB%9D%BC%EC%9D%B4%EC%96%B4%EC%9D%98-gcd-api%EB%A5%BC-%ED%86%B5%ED%95%B4-%EB%94%A5%EB%A7%81%ED%82%B9%EC%9A%A9-tiktok-%EC%A0%84%ED%99%98-%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%97%90-%EC%95%A1%EC%84%B8%EC%8A%A4 h_01HVQR1TC5WVRDS24R9ZKD2HW2=%EC%95%B1%EC%8A%A4%ED%94%8C%EB%9D%BC%EC%9D%B4%EC%96%B4%EC%9D%98-gcd-api%EB%A5%BC-%ED%86%B5%ED%95%B4-%EB%94%A5%EB%A7%81%ED%82%B9%EC%9A%A9-tiktok-%EC%A0%84%ED%99%98-%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%97%90-%EC%95%A1%EC%84%B8%EC%8A%A4 measure-app-activity-for-nonapp-campaigns=%EC%9B%B9-%ED%88%AC-%EC%95%B1-%EB%B9%84%EC%95%B1-%EC%BA%A0%ED%8E%98%EC%9D%B8%EC%9D%98-%EC%95%B1-%EC%95%A1%ED%8B%B0%EB%B9%84%ED%8B%B0-%EC%B8%A1%EC%A0%95 h_01J7MYAMBQ8M0JN005FSXQDZNS=%EC%9B%B9-%ED%88%AC-%EC%95%B1-%EB%B9%84%EC%95%B1-%EC%BA%A0%ED%8E%98%EC%9D%B8%EC%9D%98-%EC%95%B1-%EC%95%A1%ED%8B%B0%EB%B9%84%ED%8B%B0-%EC%B8%A1%EC%A0%95 set-up-tiktok-for-business-for-agencies=%EC%97%90%EC%9D%B4%EC%A0%84%EC%8B%9C%EC%9A%A9-tiktok-for-business-%EC%84%A4%EC%A0%95 01H8VVCC8HVNNQ9PJS4ZQCVDNS=%EC%97%90%EC%9D%B4%EC%A0%84%EC%8B%9C%EC%9A%A9-tiktok-for-business-%EC%84%A4%EC%A0%95 agency-limitations=%EC%97%90%EC%9D%B4%EC%A0%84%EC%8B%9C-%EC%A0%9C%ED%95%9C-%EC%82%AC%ED%95%AD h_01HHVGS94CB9XC0T63VFDZ18JS=%EC%97%90%EC%9D%B4%EC%A0%84%EC%8B%9C-%EC%A0%9C%ED%95%9C-%EC%82%AC%ED%95%AD send-complex-in-app-events-to-tiktok=%EB%B3%B5%ED%95%A9-%EC%9D%B8%EC%95%B1-%EC%9D%B4%EB%B2%A4%ED%8A%B8%EB%A5%BC-tiktok%EC%9C%BC%EB%A1%9C-%EB%B3%B4%EB%82%B4%EA%B8%B0 h_01M22GT5M1VJ691TX74VN18SYX=%EB%B3%B5%ED%95%A9-%EC%9D%B8%EC%95%B1-%EC%9D%B4%EB%B2%A4%ED%8A%B8%EB%A5%BC-tiktok%EC%9C%BC%EB%A1%9C-%EB%B3%B4%EB%82%B4%EA%B8%B0 smart-plus-campaigns-reporting=smart-plus-%EC%BA%A0%ED%8E%98%EC%9D%B8-%EB%A6%AC%ED%8F%AC%ED%8A%B8 h_01K9AGYS6XCDS3193ZAK7Z208F=smart-plus-%EC%BA%A0%ED%8E%98%EC%9D%B8-%EB%A6%AC%ED%8F%AC%ED%8A%B8 how-smart-plus-campaigns-are-structured=smart-plus-%EC%BA%A0%ED%8E%98%EC%9D%B8-%EA%B5%AC%EC%84%B1-%EB%B0%A9%EC%8B%9D h_01K9AGYS6XSXJ9DD6XYDHVYMYK=smart-plus-%EC%BA%A0%ED%8E%98%EC%9D%B8-%EA%B5%AC%EC%84%B1-%EB%B0%A9%EC%8B%9D how-smart-plus-data-is-reported-in-appsflyer=smart-plus-%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B0%80-%EC%95%B1%EC%8A%A4%ED%94%8C%EB%9D%BC%EC%9D%B4%EC%96%B4%EC%97%90-%EB%A6%AC%ED%8F%AC%ED%8A%B8%EB%90%98%EB%8A%94-%EB%B0%A9%EC%8B%9D h_01K9AGYS6XYT763ST1H1T4SXT8=smart-plus-%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B0%80-%EC%95%B1%EC%8A%A4%ED%94%8C%EB%9D%BC%EC%9D%B4%EC%96%B4%EC%97%90-%EB%A6%AC%ED%8F%AC%ED%8A%B8%EB%90%98%EB%8A%94-%EB%B0%A9%EC%8B%9D" />
