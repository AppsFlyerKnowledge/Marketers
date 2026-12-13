---
title: 리타겟팅 어트리뷰션 가이드
metadata:
  keywords:
    - Attribution
    - Re-targeting
    - retargeting
    - Advertisers
    - reatribution
    - re-atribution
    - Developers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-moran-davida
    - Marketers
    - Mobile Attribution
  created_at: '2015-09-30T13:18:26Z'
  edited_at: '2026-11-25T09:46:09Z'
  id: 207033786
  locale: ko
  section: Retargeting attribution
  section_id: 6551326229265
  url: https://support.appsflyer.com/hc/ko/articles/207033786
---
> **한눈에 보기:** 리타겟팅(리마케팅) 캠페인은 사용자가 앱을 열고 다시 참여하도록 하거나, 앱을 삭제한 사용자가 앱을 재설치하도록 유도합니다.

<div id="retargeting-fundamentals" />

## 리타겟팅 기초

사용자가 [리타겟팅 어트리뷰션 링크](/docs/retargeting-attribution-guide#retargeting-attribution-links) 또는 <Anchor target="_blank" href="/marketers/ko/docs/create-a-onelink-template">딥링크</Anchor>를 클릭하여 리타겟팅 캠페인에 참여하면 리타겟팅 어트리뷰션이 발생합니다. 이로 인해 다음 어트리뷰션 이벤트 중 하나가 발생합니다.

* **리인게이지먼트:** 기기에 앱이 있으면 사용자가 앱을 열도록 유도한 미디어소 스에 리인게이지먼트가 부여됩니다.
* **리어트리뷰션(일명 리타겟팅 재설치)**: 사용자 기기에 앱이 없는 경우(즉, 사용자가 앱을 삭제한 경우), 사용자가 앱을 재설치하고 열면 리타겟팅 캠페인에 참여하게 됩니다. 앱 재설치가 <Anchor target="_blank" href="/marketers/ko/docs/set-up-re-attribution-window">리어트리뷰션 윈도우</Anchor> 내에 발생하면 리타겟팅 미디어 소스에 리어트리뷰션이 인정됩니다. 관련 자료: <Anchor target="_blank" href="/marketers/ko/docs/appsflyer-attribution-model#reinstalls">재설치.</Anchor>

<Image align="center" alt="" src="https://files.readme.io/64b8d9f5040daa281ae13f0855749ab4a88a2e7e8616d6ada37975899db92c80-31937591646097.png" />

리타겟팅 캠페인을 운영하기 전에 다음 섹션의 리인게이지먼트 규칙과 사례를 확인한 후, 리타겟팅 절차 섹션에 설명된 대로 리타겟팅을 설정하세요. 이해를 돕기 위해 앱스플라이어  <Anchor target="_blank" href="/marketers/ko/docs/appsflyer-attribution-model">어트리뷰션 모델</Anchor>과 관련 어트리뷰션 윈도우를 숙지해야 합니다.

<div id="tip" />

> 👍 **팁**
>
> 리타겟팅에 대해 더 알고 싶으신가요? 짧고 유익한 <Anchor target="_blank" href="https://elevate.appsflyer.com/pages/142/remarketing">앱스플라이어 학습 포털 강좌</Anchor>를 확인하세요.

<div id="reengagement-rules-and-windows" />

<Accordion title="리인게이지먼트 규칙 및 윈도우">

* 리타겟팅 어트리뷰션 규칙은 이벤트가 리타겟팅 이벤트인지, 그리고 리타겟팅 미디어 소스에 어트리뷰션되는지를 결정합니다.
* 사용자 유입 어트리뷰션 캠페인과 마찬가지로 SRN의 리타겟팅 리인게이지먼트는 API로 보고되고 비SRN의 리타겟팅 리인게이지먼트는 어트리뷰션 링크로 보고됩니다.
* 사용자 여정에 기반해 규칙은 다음을 포함합니다.
  * [포함 윈도우](/docs/retargeting-attribution-guide#포함-윈도우)은 리인게이지먼트가 발생할 수 있는 기간입니다.
  * [제외 윈도우](/docs/retargeting-attribution-guide#제외-윈도우)은 리인게이지먼트가 발생할 수 없는 기간입니다.
* 리인게이지먼트가 어트리뷰션되면 리인게이지먼트 윈도우 동안의 인앱 이벤트는 <Anchor target="_blank" href="/marketers/ko/docs/resolve-retargeting-double-attribution">이중 어트리뷰션됩니다.</Anchor> 즉, 리타겟팅 미디어 소스와 기존 UA 미디어 소스(확인 가능한 경우) 모두에 어트리뷰션됩니다.

다음 도표에 리인게이지먼트 규칙이 나와 있습니다. 리타겟팅 캠페인과의 상호작용이 리인게이지먼트로 어트리뷰션되는지 판단할 때 참고 가이드로 활용하세요.

**리인게이지먼트 규칙**

![](https://files.readme.io/e6643112f3e9969242c0dd394f6401406fbc837a9494cc4bb3825cff6365f36d-33563511578513.png) **참조—포함 및 제외 윈도우**

다음 표에는 리타겟팅 어트리뷰션 윈도우와 관련된 참조 정보가 나와 있습니다.

<div id="inclusion-windows" />

#### 포함 윈도우

| 윈도우 유형 | 설명 |
| --- | --- |
| 뷰-쓰루 | 사용자가 광고를 본 시점부터 앱을 열 때까지의 최대 기간입니다.<br /><br />**설정 위치:** 어트리뷰션 링크<br /><br />**기간**:<ul><li>기본값: 1일</li><li>범위: 1-23시간/1-7일</li></ul> |
| 클릭 룩백 | 사용자가 광고를 클릭한 시점부터 앱을 열 때까지의 최대 기간입니다.<br /><br />**설정 위치:** 어트리뷰션 링크<br /><br />**기간** :<ul><li>기본값: 7일</li><li>범위: 1-23시간/1-30일</li></ul>**SRN 참고 사항:** 해당 SRN의 룩백 윈도우 정책을 확인하세요. |
| 리인게이지먼트 | 리인게이지먼트 윈도우에 대해서는 다음 사항을 고려하세요.<ul><li>사용자가 리타겟팅 미디어 소스와 상호 작용한 후 앱을 처음 열면 윈도우가 시작됩니다.</li><li>인앱 이벤트는 이 윈도우 동안 리타겟팅 및 신규 사용자 유입 미디어 소스에 <Anchor target="_blank" href="/marketers/ko/docs/resolve-retargeting-double-attribution">이중 어트리뷰션</Anchor>됩니다</li><li>윈도우 기간은 앱 설정 또는 SRN에 따라 결정됩니다.</li><li>리인게이지먼트 윈도우 중 사용자가 제외 윈도우에 차단되지 않은 다른 리타겟팅 캠페인과 상호작용하면 현재 리인게이지먼트 윈도우가 즉시 종료되고 새 리인게이지먼트 윈도우가 시작됩니다.</li><li>리어트리뷰션의 경우: **어트리뷰션 윈도우** 기간은 시간 제한 없이 적용됩니다 (설치와 유사). 하지만 새로 설치하거나 재설치하는 경우 또는 데이터 잔존율 제한으로 인해 해당 윈도우가 종료됩니다.</li></ul>**설정 위치:** 어트리뷰션 링크<ul><li>기본값: 30일</li><li>범위: 1&#126;23시간/1&#126;90일/평생</li></ul>**SRN 비고**: SRN에 대해 설정할 수 있습니다<br /><br />윈도우 설정을 변경하면 이후 발생하는 리인게이지먼트에 영향을 미칩니다. 기존 리인게이지먼트에는 영향을 미치지 않습니다. |

<div id="exclusion-windows" />

#### 제외 윈도우

| 윈도우 유형 | 설명 |
| --- | --- |
| 리인게이지먼트 전환 간 최소 시간 | 제외 윈도우 동안 리인게이지먼트를 기록하지 마세요.<br /><br />**리인게이지먼트 전환 간 최소 시간**<ul><li>리인게이지먼트가 발생하면 인앱 이벤트가 리타겟팅 캠페인(기본)과 UA 캠페인(비기본) 모두에 어트리뷰션되는 윈도우가 시작됩니다.</li><li>이를 통해 리타겟팅 캠페인 성과를 측정할 수 있습니다.</li><li>이 윈도우 중 다른 네트워크나 캠페인이 리인게이지먼트를 유도하면:<ul><li>[기본값] 기존 리인게이지먼트 윈도우가 종료되고 새로운 리인게이지먼트가 기록되며, 이후 발생하는 인앱 이벤트는 가장 최근의 리인게이지먼트에 어트리뷰션됩니다.</li><li>이를 방지하려면 리인게이지먼트 전환 간 최소 시간을 설정하세요. 이 경우 최소 시간이 경과한 후에만 추가 리인게이지먼트를 기록할 수 있습니다.</li></ul></li><li>리인게이지먼트 윈도우가 이 설정의 기간보다 짧으면 이 설정은 영향을 미치지 않습니다. 예: 리인게이지먼트 윈도우가 1일이고 이 설정이 4일이면 이 설정은 아무런 영향을 미치지 않습니다.</li><li>이러한 설정은 설치와 리인게이지먼트 사이의 기간에 영향을 미치지 않습니다.</li></ul>**설정 위치**: 앱 설정 페이지<br /><br />**기간**:<ul><li>기본값: 없음</li><li>범위: 1-23시간/1-30일</li></ul> |
| <Anchor target="_blank" href="/marketers/ko/docs/set-retargeting-inactivity-window">최소 비활성 기간</Anchor> | 제외 윈도우 동안 리인게이지먼트 또는 리어트리뷰션을 기록하지 마세요.<br /><br />**설정 위치:** 연동 탭의 통합 파트너 설정 페이지.<br /><br />**기간**:<ul><li>기본값: 없음</li><li>0-30일</li></ul>**SRN 비고**: SRN에는 일반적으로 자체 비활성 기간 규칙이 있다는 점을 고려하세요. 귀사의 설정이 SRN의 설정과 다르면 불일치가 발생할 수 있습니다. |
| <Anchor target="_blank" href="/marketers/ko/docs/set-up-re-attribution-window">리어트리뷰션</Anchor> | 리어트리뷰션 윈도우는 리어트리뷰션에 영향을 미치지만 리인게이지먼트에는 영향을 미치지 않습니다.<br /><br />리타겟팅 캠페인에 참여한 후 리어트리뷰션 윈도우 동안 재설치한 사용자는 리타겟팅 미디어 소스에 어트리뷰션됩니다. 리어트리뷰션 전환을 기록하려면 파트너의 **리타겟팅 재설치 어트리뷰션(리어트리뷰션)** 토글을 켜야 합니다. 관련 자료: <Anchor target="_blank" href="/marketers/ko/docs/appsflyer-attribution-model#reinstalls">재설치</Anchor><br /><br />**설정 위치:** 앱 설정 |

<div id="example-flow-implementing-the-rules" />

#### **규칙 구현 예시 흐름**

<Image align="center" alt="" src="https://files.readme.io/f4b53c27319370434863c156bf29051db9c2c12fda2128d0faf0f8a6ca6b7002-33563511579537.png" />

클릭-쓰루 및 뷰-쓰루 어트리뷰션을 위한 리인게이지먼트 규칙 체크리스트:

| 규칙 | 규칙 |
| --- | --- |
| A | 사용자가 리타겟팅 캠페인에 참여했다는 것은 리타겟팅 광고로 정의된 광고를 보거나 클릭한 것입니다. 파트너의 **리인게이지먼트 어트리뷰션** 토글과 **앱 설정**의 **리인게이지먼트 어트리뷰션**을 모두 켜야 합니다. |
| B | 인게이지먼트는 클릭 룩백 또는 뷰-쓰루 윈도우 **동안** 발생했습니다. |
| C | 사용자는 최소 비활성 기간보다 오래 비활성 상태였습니다. |
| D | 인앱 이벤트의 경우 리인게이지먼트 윈도우 동안 이벤트가 발생합니다. |
| E | 이전 리인게이지먼트 이후 경과한 기간이 리인게이지먼트 간 최소 기간보다 깁니다. |

</Accordion>

<div id="example-retargeting-scenarios" />

<Accordion title="리타겟팅 예시 시나리오">

| **시나리오 1: 리인게이지먼트 윈도우 전, 윈도우 기간 동안, 윈도우 종료 후 구매**<br /><br />사용자 여정:<ul><li>네트워크 Z의 광고를 보고 앱을 설치한 후 구매합니다(A).</li><li>네트워크 Y의 리타겟팅 광고를 보고 앱을 연 후 구매합니다(B).</li><li>구매(C).</li></ul>![](https://files.readme.io/f4b53c27319370434863c156bf29051db9c2c12fda2128d0faf0f8a6ca6b7002-33563511579537.png)<br /><br />P/S 열: <Anchor target="_blank" href="/marketers/ko/docs/resolve-retargeting-double-attribution">리타겟팅 이벤트의 이중 어트리뷰션</Anchor>에 설명된 기본 또는 보조 |
| --- |
| **시나리오 2: 리인게이지먼트 어트리뷰션 윈도우 동안의 다중 전환**<br /><br />사용자 여정:<ul><li>네트워크 Z의 광고를 보고 앱을 설치한 후 구매합니다(A).</li><li>네트워크 Y의 리타겟팅 광고를 보고 앱을 연 후 구매합니다(B).</li><li>추가 구매(C).</li></ul>![](https://files.readme.io/bf57f8a9597bd56a89bb3f1be3700195e1b153b548cb11ee3d37c65d5382e711-33563474530321.png)<br /><br />P/S 열: <Anchor target="_blank" href="/marketers/ko/docs/resolve-retargeting-double-attribution">리타겟팅 이벤트의 이중 어트리뷰션</Anchor>에 설명된 기본 또는 보조 |

</Accordion>

<div id="retargeting-operations" />

## 리타겟팅 작업

<div id="retargeting-settings" />

<Accordion title="리타겟팅 캠페인 설정">

시나리오에 따라 다음 설정이 필요합니다.

| 전환 유형 | SRN | 비SRN |
| --- | --- | --- |
| 리인게이지먼트 | <ol><li>앱스플라이어의 사이드 메뉴에서 **설정** > **앱 설정**을 선택하세요.</li><li>**리인게이지먼트 어트리뷰션** 이 켜져 있는지 확인하세요.</li><li>SRN의 경우:</li><li>사이드 메뉴에서 **협업** > **활성 연동**을 선택한 다음 SRN을 선택합니다.</li><li>**리인게이지먼트 어트리뷰션**을 켭니다.</li></ol> | <ol><li>앱스플라이어의 사이드 메뉴에서 **설정** > **앱 설정**을 선택합니다.</li><li>**리인게이지먼트 어트리뷰션** 이 켜져 있는지 확인하세요.</li><li>사이드 메뉴에서 **협업** > **활성 연동**을 선택한 다음 연동된 파트너를 선택하세요. **리인게이지먼트 어트리뷰션**을 켭니다.</li><li>비 SRN의 경우: 이 섹션에 설명된 대로 어트리뷰션 링크에 리타겟팅 파라미터를 추가합니다</li></ol> |
| 리어트리뷰션 | <ol><li>사이드 메뉴에서 **협업** > **활성 연동**을 선택하고 SRN을 선택합니다.</li><li>**리타겟팅 재설치 어트리뷰션(리어트리뷰션)** 을 켭니다.</li></ol> | <ol><li>사이드 메뉴에서 **협업** > **활성 연동**을 선택한 다음 연동된 파트너를 선택하세요.</li><li>**리타겟팅 재설치 어트리뷰션(리어트리뷰션)** 을 켭니다.</li><li>이 섹션에 설명된 대로 어트리뷰션 링크에 리타겟팅 파라미터를 추가합니다.</li></ol> |

**참고**: 토글은 리타겟팅을 지원하는 파트너에게만 표시됩니다.

<div id="non-srn-settings" />

#### **비 SRN 설정**

**비 SRN 애드 네트워크(non-SRN) 리타겟팅 파트너 설정 방법**:

1. 사이드 메뉴에서 **협업** > **활성 연동**을 선택합니다.
2. 광고 네트워크를 선택합니다.
3. **리타게팅 설정** **활성화**를 켜세요. 링크에 `is_retargeting=true`를 추가하여 어트리뷰션 링크를 리타겟팅 URL로 변경합니다.

   <Image align="center" alt="" src="https://files.readme.io/68b8939885439a4f0e6d1ec6601552185905d1afc817da9fb88ccfe043a83364-33563511582609.png" />
4. 원하는 어트리뷰션 유형에 따라 **리인게이지먼트 어트리뷰션**, **리타겟팅 재설치 어트리뷰션(리어트리뷰션)** 토글 중 하나 또는 둘 다 켜세요.
5. 다음 중 하나를 선택하세요.
   * 단일 플랫폼(앱별) 링크에는 **표준 어트리뷰션 링크를 사용하세요**.
   * **OneLink 사용**
     * 필요한 경우 **딥 링크 URL**을 입력하세요(<Anchor target="_blank" href="/marketers/ko/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink">딥링킹</Anchor> 가이드 참조).
6. 생성된 URL을 복사하여 리타겟팅 캠페인에 사용할 수 있도록 애드 네트워크에 전달하세요.  
   **참고**: URL은 유지되지 않으며 저장할 수 없습니다.

</Accordion>

<div id="partner-level-retargeting-toggles" />

<Accordion title="파트너 수준 리타겟팅 토글">

리타겟팅을 지원하는 파트너의 경우, 연동된 파트너별로 리타겟팅 어트리뷰션을 설정할 수 있습니다. SRN에는 지원하는 어트리뷰션 유형의 토글만 표시됩니다.

다음 토글을 사용할 수 있습니다.

* **리타겟팅 재설치 어트리뷰션(리어트리뷰션):** 파트너에 리어트리뷰션이 할당되도록 합니다. 이 토글은 앱 설정과 관계없이 작동합니다.
* **리인게이지먼트 어트리뷰션:** 파트너가 리인게이지먼트 성과로 인정받을 수 있습니다. **앱 설정**에서 **리인게이지먼트 어트리뷰션**을 켜야 합니다.

**리인게이지먼트 어트리뷰션** 토글의 상태는 앱 수준 설정에 따라 달라집니다:

| 앱 설정 | 파트너 토글 | 표시 상태 |
| --- | --- | --- |
| 켜짐 | 켜짐 | 리인게이지먼트 섹션이 표시되며 수정할 수 있습니다. |
| 켜짐 | 꺼짐 | 토글을 변경할 수 있습니다. 리인게이지먼트 섹션이 닫혀 있습니다. |
| 꺼짐 | 켜짐 | 리인게이지먼트 섹션이 회색으로 표시되어 수정할 수 없으며, 켜진 상태로 표시되고 경고가 함께 나타납니다. 파트너 설정은 저장되지만 앱 설정을 켜기 전까지는 활성화되지 않습니다. |
| 꺼짐 | 꺼짐 | 토글이 꺼진 상태로 회색 표시됩니다. 리인게이지먼트 섹션이 숨겨지고 경고가 표시됩니다. |

**참고**: 앱 설정을 꺼도 파트너 수준 설정은 유지됩니다. 앱 설정을 다시 켜면 파트너 수준 설정이 다시 활성화됩니다. **리타겟팅 재설치 어트리뷰션(리어트리뷰션)** 토글은 회색으로 표시되지 않습니다.

</Accordion>

<div id="retargeting-dashboard" />

<Accordion title="리타겟팅 대시보드">

개요 대시보드에는 리타겟팅 측정 항목과 사용자 유입 측정 항목이 포함되어 있습니다. 측정 항목은 LTV를 기반으로 하며 리타겟팅 캠페인에 참여한 사용자를 대상으로 합니다.

**리타겟팅 데이터를 보려면**:

1. 사이드 메뉴에서 **분석** > **개요**를 선택합니다.
2. **보기 유형**을 클릭한 다음 **리타겟팅**을 선택하세요.  
   리타겟팅 데이터가 표시  
   **참고**: 통합 뷰에서도 리타겟팅 데이터를 확인할 수 있습니다. 대시보드 보기 유형을 참조하세요.

</Accordion>

<div id="retargeting-attribution-links" />

<Accordion title="리타겟팅 어트리뷰션 링크">

* 리타겟팅 링크는 일반 사용자 유입 링크와 유사합니다.
* 생성 목적:
  * 리타겟팅을 지원하는 비SRN.
  * <Anchor target="_blank" href="/marketers/ko/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#general-settings">링크 관리</Anchor> 페이지를 사용하는 온드 미디어.

연동 파트너의 경우, 해당 연동에서 일치 토글이 켜져 있을 때만 앱스플라이어가 리타겟팅 링크를 리인게이지먼트 또는 리어트리뷰션으로 어트리뷰션합니다.

리타겟팅 어트리뷰션 링크 파라미터

| 파라미터 | 설명 | 필수 |
| --- | --- | --- |
| `is_retargeting` | 설정: `is_retargeting=true` | 네 |
| 광고 ID | 가능하면 IDFA, OAID, IDFV 등의 광고 ID를 전송하세요. <Anchor target="_blank" href="/marketers/ko/docs/appsflyer-attribution-model#probabilistic-modeling">iOS 앱의 확률론적 모델링 제한 사항.</Anchor> | 아니요 |
| 리타겟팅 클릭 룩백 윈도우 | <ul><li>리타겟팅 <Anchor target="_blank" href="/marketers/ko/docs/set-up-lookback-windows">클릭 룩백 윈도우</Anchor>는 사용자 유입 캠페인과 동일한 방식으로 작동합니다.</li><li>사용자가 광고를 클릭한 후 어트리뷰션되기까지의 최대 기간을 정의합니다.</li><li>룩백 윈도우는 `&af_click_lookback` 파라미터를 사용하여 설정됩니다.</li><li>기본 설정은 7일입니다.</li></ul>**<span id="01ECF12NKTFH6Q2NH4B1WKSYF9"></span>예**<br />14일 클릭-쓰루 룩백 윈도우를 설정하려면, 리타겟팅 캠페인의 어트리뷰션 링크에 다음을 추가하세요: `&af_click_lookback=14d` | 아니요 |
| 리타겟팅 뷰-쓰루 룩백 타이머 | <ul><li>리타겟팅 <Anchor target="_blank" href="/marketers/ko/docs/set-up-lookback-windows">뷰-쓰루 룩백 윈도우</Anchor>는 사용자 유입 캠페인과 유사하게 작동합니다.</li><li>사용자가 광고를 본 시점부터 해당 사용자에게 어트리뷰션이 적용되기까지의 최대 기간을 정의합니다.</li><li>기본값은 1일입니다.</li><li>룩백 윈도우는 다음을 사용하여 설정합니다.</li></ul>`af_viewthrough_lookback={time}`<br /><br /><br /><br />**<span id="01ECF12NKTE8W4K72VATN9RM2X"></span>예시**<br />5시간의 뷰-쓰루 룩백 윈도우를 설정하려면 리타겟팅 캠페인의 어트리뷰션 링크에 다음을 추가하세요. `&af_viewthrough_lookback=5h` | 아니요 |
| 리인게이지먼트 윈도우 | <ul><li>어트리뷰션 링크 사용자 인터페이스에서 **리인게이지먼트 윈도우**를 설정할 수 있습니다. 이 설정은 어트리뷰션 링크에 **af\_reengagement\_window** 파라미터를 추가합니다. 파라미터는 수동으로 추가할 수 있습니다.</li><li>기본값은 30일입니다.</li><li>사용 가능한 리인게이지먼트 윈도우 값은 다음과 같습니다.</li><li>시간: 1-23시간</li><li>일수: 1-90일</li><li>생애: 사용자가 앱을 삭제하거나 또 다른 리인게이지먼트를 수행할 때까지 지속됩니다. 예: af\_reengagement\_window=lifetime</li></ul>예를 들어, **af\_reengagement\_window=60d**는 리인게이지먼트 후 60일 이내에 보고된 이벤트가 리타겟팅 미디어 소스에 어트리뷰션된다는 뜻입니다. | 아니요 |

<div id="retargeting-view-through-lookback-period" />

#### 리타겟팅 뷰-쓰루 룩백 기간

```http
https://app.appsflyer.com/id123456789?pid=remerge_int&af_dp=mydeeplink%3A%2F%2F&
clickid={clickid}&af_siteid={publisher}&idfa={device_id_raw}&sha1_idfa={device_id}
&af_sub1={creative_name}&is_retargeting=true&af_reengagement_window=60d
```

</Accordion>

<div id="retargeting-reports-and-raw-data" />

<Accordion title="리타겟팅 리포트 및 로우 데이터">

* UA <Anchor target="_blank" href="/marketers/ko/docs/aggregated-and-analytics-reporting-overview">집계</Anchor> 및 <Anchor target="_blank" href="/marketers/ko/docs/raw-data-reporting-overview">로우 데이터</Anchor> 리포트와 마찬가지로 리타겟팅 리포트도 리포팅 도구에서 확인할 수 있습니다.
* 리타겟팅 인앱 이벤트와 세션은 <Anchor target="_blank" href="/marketers/ko/docs/resolve-retargeting-double-attribution">이중 어트리뷰션됩니다.</Anchor>

**리타겟팅 전환 보고서**

* 리타겟팅 전환 리포트에는 리인게이지먼트와 리어트리뷰션의 로우 데이터가 포함됩니다.
* 일부 필드는 리타겟팅에서 사용자 유입 리포트와 다른 의미로 사용됩니다.

리타겟팅 컨텍스트에서의 로우 데이터 리포트 해석

| 열 | **설명** |
| --- | --- |
| 이벤트 이름 | <ul><li>필드에 입력되는 값은 리포트 유형에 따라 다릅니다.</li><li>인앱 이벤트 리포트: 인앱 이벤트 이름.</li><li>리타겟팅 전환 리포트: 리인게이지먼트 또는 리어트리뷰션. **참고**! Data Locker의 경우 값은 다음과 같습니다.<ul><li>설치는 리어트리뷰션을 의미합니다</li><li>리타겟팅은 리인게이지먼트를 의미합니다</li></ul></li></ul> |
| 어트리뷰션된 터치 유형 | 인게이지먼트 유형:<ul><li>클릭</li><li>임프레션</li></ul> |
| 측정된 터치 시간 | 리타겟팅 인게이지먼트 시간 |
| 설치 시간 | 리인게이지먼트 또는 리어트리뷰션 이후 앱 첫 실행. |
| 이벤트 시간 | 이벤트가 발생한 시간 |
| 앱스플라이어 ID | <ul><li>리어트리뷰션: 새로운 앱스플라이어 ID</li><li>리인게이지먼트: 변경 없이 유지</li></ul> |
| Is retargeting | 리타겟팅 전환 및 이벤트의 경우 TRUE |
| Is primary attribution | 리타겟팅 전환 및 이벤트의 경우 TRUE |
| 리타게팅 전환 유형 | <ul><li>리인게이지먼트</li><li>리어트리뷰션</li></ul> |
| 전환 유형 | 전환 유형:<ul><li>설치</li><li>재설치 (1)</li><li>리인게이지먼트</li><li>알 수 없음(2)</li></ul>(1) conversion\_type= reinstall 및 campaign\_type=retargeting이 retargeting\_conversion\_type=re-attribution과 동등한 경우<br /><br />(2) 어떤 미디어 소스에도 어트리뷰션되지 않은 인앱 이벤트/세션. |
| 캠페인 유형 | 사용자 유입 소스:<ul><li>UA</li><li>오가닉</li><li>리타겟팅</li><li>알 수 없음</li></ul> |
| 어트리뷰션 룩백 | 리타겟팅 클릭-쓰루 룩백 윈도우 |
| 원본 URL | 다음 중 하나를 포함:<ul><li>리타겟팅 링크</li><li>딥링킹 데이터</li><li>SRN의 경우 공란</li></ul> |
| 기여자 필드 | 리인게이지먼트에 사용 불가 |

</Accordion>

<div id="additional-information" />

## 추가 정보

<div id="app-requirements" />

<Accordion title="앱 요구 사항">

리타겟팅 캠페인을 실행하려면 앱이 다음 최소 요구 사항을 충족해야 합니다.

* iOS
  * 표준 앱스플라이어 SDK 연동 외에도 app delegate에 추가 코드를 삽입해야 합니다. 자세한 내용은 <Anchor target="_blank" href="/marketers/ko/docs/basic-sdk-integration-guide#원링크를-사용한-딥링킹">SDK 연동</Anchor> 문서의 어트리뷰션 링크 섹션을 참조하세요.
  * iOS 9에서는 Universal Link App 오픈 코드를 구현해야 합니다. <Anchor target="_blank" href="/marketers/ko/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#general-settings">iOS 9의 Universal Link</Anchor>.
* Android:
  * 딥링크가 메인 액티비티가 아닌 다른 액티비티를 실행하는 경우, <Anchor target="_blank" href="/marketers/ko/docs/basic-sdk-integration-guide#deep-linking">SDK 연동</Anchor> 문서의 어트리뷰션 링크 섹션을 참조하세요.

</Accordion>

<div id="retargeting-limitations" />

<Accordion title="리타겟팅 제한 사항">

* 2021년 2월 17일부터 리타겟팅에서 확률론적 모델링을 지원합니다.
* 리타겟팅 캠페인 비용 데이터는 통합 보기의 개요 및 코호트 대시보드와 리포트에서 확인할 수 있습니다.

</Accordion>

<div id="faq" />

<Accordion title="FAQ">

| **리타겟팅 클릭에는 무엇이 포함되나요?**<ul><li>리타겟팅 클릭에는 앱스플라이어 어트리뷰션 링크와 상호작용하는 리타겟팅 사용자가 포함됩니다.</li><li>SRN 또는 <Anchor target="_blank" href="/marketers/ko/docs/measuring-push-notification-re-engagement-campaigns">푸시 알림</Anchor>에서 발생한 클릭은 클릭 수에 포함되지 않습니다.</li><li>일부 클릭은 신규 설치로 이어지며, 이는 사용자 획득으로 어트리뷰션됩니다. 이는 비사용자 또는 <Anchor target="_blank" href="/marketers/ko/docs/set-up-re-attribution-window">리어트리뷰션 윈도우</Anchor>가 만료된 이전 사용자가 리타겟팅 링크에 참여하고 앱을 설치할 때 발생합니다.</li><li>리타겟팅 클릭이 Universal Links 또는 Android App Links를 통해 앱 실행으로 이어졌더라도, 비활성 기간 등의 사유로 리인게이지먼트가 집계되지 않으면 해당 클릭은 측정되지 않습니다.</li></ul> |
| --- |
| **어트리뷰션된 터치 시점이 설치 시점과 동일하게 기록되는 경우는 언제인가요?**<ul><li>Universal Links 또는 Android App Links 사용자가 딥링킹을 실행할 때, 앱스플라이어를 먼저 거치지 않고 앱으로 바로 연결됩니다.</li><li>앱이 실행되고 SDK가 새로운 리인게이지먼트를 보고하면, 앱스플라이어는 앱 실행 시점과 동일한 타임스탬프를 사용하여 클릭 데이터를 재구성합니다. 따라서 인게이지먼트 시간과 앱 실행 시간이 동일해집니다.</li></ul> |
| **리인게이지먼트 토글이 회색으로 표시되는 이유는 무엇인가요?**<br /><br />**앱 설정**에서 **리인게이지먼트 어트리뷰션**이 꺼져 있기 때문입니다.<ul><li>광고주: 사이드 메뉴에서 **설정** > **앱 설정**을 선택한 다음 **리인게이지먼트 어트리뷰션**을 켜세요.</li><li>대행사: 앱 소유자가 해당 설정을 관리합니다.</li></ul> |
| **리인게이지먼트 토글이 켜진 것으로 표시되지만 활성화되지 않는 이유는 무엇인가요?**<br /><br />파트너 수준 토글은 켜져 있지만 **앱 설정**에서 **리인게이지먼트 어트리뷰션**이 꺼져 있습니다. 앱 설정을 켜기 전까지는 파트너 토글이 적용되지 않습니다. |
| **파트너에 토글이 표시되지 않는 이유는 무엇인가요?**<br /><br />토글은 리타겟팅을 지원하는 파트너에게만 제공됩니다. |

</Accordion>

<div id="see-also" />

> 📄 **참고 자료**
>
> * <Anchor target="_blank" href="/marketers/ko/docs/appsflyer-attribution-model">앱스플라이어의 어트리뷰션 모델</Anchor>
> * <Anchor target="_blank" href="/marketers/ko/docs/audiences-guide">오디언스 가이드</Anchor>

<div data-zendesk-anchors="retargeting-fundamentals=%EB%A6%AC%ED%83%80%EA%B2%9F%ED%8C%85-%EA%B8%B0%EC%B4%88 h_01HCFJHC85VK0A05X5F69E2WKT=%EB%A6%AC%ED%83%80%EA%B2%9F%ED%8C%85-%EA%B8%B0%EC%B4%88 h_01HCFJHC851PV0VR42H07VQAXF=%ED%8C%81 h_01HCFJHC85EW8MBQ8MBXBVPF03=reengagement-rules-and-windows inclusion-windows=%ED%8F%AC%ED%95%A8-%EC%9C%88%EB%8F%84%EC%9A%B0 h_01HCFJHC85FRFJ531Y08DW03Y2=%ED%8F%AC%ED%95%A8-%EC%9C%88%EB%8F%84%EC%9A%B0 exclusion-windows=%EC%A0%9C%EC%99%B8-%EC%9C%88%EB%8F%84%EC%9A%B0 h_01HCFJHC85ECS3PJV80D943TVY=%EC%A0%9C%EC%99%B8-%EC%9C%88%EB%8F%84%EC%9A%B0 example-flow-implementing-the-rules=%EA%B7%9C%EC%B9%99-%EA%B5%AC%ED%98%84-%EC%98%88%EC%8B%9C-%ED%9D%90%EB%A6%84 h_01HCFJHC8529NW0ABMQ0RB3E8R=%EA%B7%9C%EC%B9%99-%EA%B5%AC%ED%98%84-%EC%98%88%EC%8B%9C-%ED%9D%90%EB%A6%84 h_01HCFJHC85E1SWGYN0BH603BV9=example-retargeting-scenarios retargeting-operations=%EB%A6%AC%ED%83%80%EA%B2%9F%ED%8C%85-%EC%9E%91%EC%97%85 h_01HCFJHC863XPHNWRHJ60JPSRF=%EB%A6%AC%ED%83%80%EA%B2%9F%ED%8C%85-%EC%9E%91%EC%97%85 h_01HCFJHC86XNCT5AQP48R9ZDC4=retargeting-settings nonsrn-settings=%EB%B9%84-srn-%EC%84%A4%EC%A0%95 h_01HCFJHC865V36R3H58D5PWXYY=%EB%B9%84-srn-%EC%84%A4%EC%A0%95 h_01M706PH4TMCR8MWC8XTFG79WK=partner-level-retargeting-toggles h_01HCFJHC860BS9YJM99G437G24=retargeting-dashboard h_01HCFJHC860Y5HZN66DRNN2Q89=retargeting-attribution-links retargeting-viewthrough-lookback-period=%EB%A6%AC%ED%83%80%EA%B2%9F%ED%8C%85-%EB%B7%B0-%EC%93%B0%EB%A3%A8-%EB%A3%A9%EB%B0%B1-%EA%B8%B0%EA%B0%84 h_01HCFJHC863CSP03AYBXFSNC37=%EB%A6%AC%ED%83%80%EA%B2%9F%ED%8C%85-%EB%B7%B0-%EC%93%B0%EB%A3%A8-%EB%A3%A9%EB%B0%B1-%EA%B8%B0%EA%B0%84 h_01HCFJHC86MNFRGYMN776FYHJV=retargeting-reports-and-raw-data additional-information=%EC%B6%94%EA%B0%80-%EC%A0%95%EB%B3%B4 h_01HCFJHC86RKKPPMBYEZV4Q3X9=%EC%B6%94%EA%B0%80-%EC%A0%95%EB%B3%B4 h_01HCFJHC862E6C46Q7645VJ6CZ=app-requirements h_01HCFJHC86SMKZ1HT5KHQNQS1N=retargeting-limitations h_01HCFJHC86BVSVRNAGJEKZFCJP=faq h_01HE7TPR7928SF2W8ZJS55Y5BG=%EC%B0%B8%EA%B3%A0-%EC%9E%90%EB%A3%8C" />
