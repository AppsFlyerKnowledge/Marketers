---
title: 재설치 측정
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-moran-davida
    - Marketers
    - Mobile Attribution
  created_at: '2022-10-27T07:37:21Z'
  edited_at: '2026-12-03T10:38:26Z'
  id: 10164066030737
  locale: ko
  section: Attribution concepts
  section_id: 6551394235409
  url: https://support.appsflyer.com/hc/ko/articles/10164066030737
---
> **한눈에 보기**: 사용자가 앱을 설치한 후 앱을 삭제했다가 다시 설치하면 재설치가 발생합니다. 재설치는 다음 어트리뷰션 유형 중 하나로 분류됩니다. 논오가닉 재설치, 오가닉 재설치 또는 리어트리뷰션(리타겟팅)입니다. 재설치를 식별하면 앱을 삭제했다가 다시 설치한 사용자에게 요금이 중복 청구되는 것을 방지할 수 있습니다.

<div id="what-is-a-reinstall" />

## 재설치란

앱 사용자가 앱을 삭제한 뒤 <Anchor target="_blank" href="/marketers/ko/docs/set-up-re-attribution-window#re-attribution-window">리어트리뷰션 윈도우</Anchor> 내에 다시 설치하면 재설치가 발생합니다.

재설치는 리타겟팅 캠페인(리어트리뷰션), 오가닉 소스 또는 논오가닉 소스에서 발생할 수 있습니다.

오가닉 소스 또는 논오가닉 소스에서 발생하고 <Anchor target="_blank" href="/marketers/ko/docs/set-up-re-attribution-window#re-attribution-window">리어트리뷰션 윈도우</Anchor> 내에 발생하는 재설치를 재설치라고 합니다.

리타겟팅 캠페인에서 발생한 재설치는 리어트리뷰션이라고 합니다.

재설치와 인앱 이벤트가 어트리뷰션되는 방식이 다릅니다.

<Anchor target="_blank" href="/marketers/ko/docs/set-up-re-attribution-window#re-attribution-window">리어트리뷰션 윈도우</Anchor>가 지난 후 설치가 발생하면 해당 재설치는 <Anchor target="_blank" href="/marketers/ko/docs/set-up-re-attribution-window#new-install">신규 설치</Anchor>라고 합니다. 신규 설치는 미디어 소스(또는 인게이지먼트가 기록되지 않은 경우 오가닉)에 어트리뷰션되며, 이후 새로운 리어트리뷰션 윈도우가 시작됩니다.

아래 표는 재설치 유형에 따른 앱스플라이어의 분류 명칭을 보여줍니다

| 재설치 소스 | 리어트리뷰션 윈도우가 유효한가요? | 사용자가 재설치 전에 리타겟팅 캠페인과 상호작용했나요? | 사용자가 재설치 전에 UA 캠페인과 상호작용했나요? | 명칭 |
| --- | --- | --- | --- | --- |
| 리타겟팅 캠페인에서 | 네 | 네 | 아니요 | 리어트리뷰션 |
| 오가닉 또는 논오가닉 소스에서 | 네 | 아니요 | 예 또는 아니요 | 재설치 |
| 오가닉 또는 논오가닉 소스에서 | 아니요 | 아니요 | 예 또는 아니요 | 신규 설치 |

<div id="why-are-reinstalls-important" />

## 재설치가 중요한 이유

정확한 재설치 어트리뷰션은 사용자가 앱으로 다시 돌아오고 있으며 캠페인이 효과를 거두고 있음을 보여주는 좋은 지표일 뿐만 아니라, <Anchor target="_blank" href="/marketers/ko/docs/set-up-re-attribution-window#re-attribution-window">리어트리뷰션 윈도우</Anchor> 내에 앱을 삭제하고 다시 설치하는 사용자에 대해 중복 비용이 청구되는 것을 방지하는 데에도 중요합니다.

마찬가지로, 재설치 후 발생하는 인앱 이벤트를 최초 미디어 소스(첫 설치)에 어트리뷰션하면 광고주가 사용자의 인게이지먼트 양상을 더욱 명확하게 파악할 수 있습니다. UA 캠페인과 리타겟팅 광고의 효과도 확인할 수 있습니다. 자세한 내용은 아래의 [인앱 이벤트](#재설치-후-인앱-이벤트)를 참조하세요.

<div id="reinstall-flow-and-outcome" />

## 재설치 흐름 및 결과

<div id="reinstall" />

<Accordion title="재설치">

사용자가 앱을 처음 설치한 후 삭제하고 <Anchor target="_blank" href="/marketers/ko/docs/set-up-re-attribution-window#re-attribution-window">리어트리뷰션 윈도우</Anchor> 내에 다시 설치합니다. 재설치는 오가닉 또는 UA 캠페인을 통해 발생할 수 있습니다([예시](/docs/measure-reinstalls#examples) 참조).

다음과 같은 일이 발생합니다.

* 설치는 어트리뷰션되지 않으며 대시보드나 데이터에 표시되지 않습니다
* 파트너는 이 기능을 지원하고 앱스플라이어로부터 명시적인 권한을 부여받은 경우에만 재설치 포스트백을 수신할 수 있습니다. 광고주는 파트너의 **활성 연동** 페이지에 있는 *설치* 포스트백 섹션에서 재설치 포스트백을 해당 파트너에게만 보낼지, 오가닉을 포함한 모든 미디어 소스에 보낼지 선택할 수 있습니다.
* 인앱 이벤트가 어트리뷰션되는 방식에 대한 자세한 내용은 [인앱 이벤트](/docs/measure-reinstalls#재설치-후-인앱-이벤트)를 참조하세요

</Accordion>

<div id="reattribution" />

<Accordion title="리어트리뷰션">

첫 번째 앱 설치 후 사용자가 앱을 삭제했다가 리타겟팅 캠페인에 반응하여 <Anchor target="_blank" href="/marketers/ko/docs/set-up-re-attribution-window#re-attribution-window">리어트리뷰션 윈도우</Anchor> 기간 내에 앱을 재설치합니다.

다음과 같은 일이 발생합니다.

* 해당 설치는 개요 대시보드의 리타겟팅 보기 및 통합 보기에서 리타겟팅 미디어 소스에 어트리뷰션됩니다.
  * 신규 사용자 유입 보기에는 리어트리뷰션이 포함되지 않습니다
* 이후 발생하는 모든 인앱 이벤트는 리타겟팅 미디어 소스에 어트리뷰션됩니다(자세한 내용은 [인앱 이벤트](/docs/measure-reinstalls#재설치-후-인앱-이벤트) 참조).
* 설치 포스트백이 리타겟팅 미디어소스로 전송됩니다

리타겟팅 어트리뷰션에 대한 자세한 내용은 <Anchor target="_blank" href="/marketers/ko/docs/retargeting-attribution-guide">여기</Anchor>를 클릭하세요.

</Accordion>

<div id="post-reinstall-in-app-events" />

## 재설치 후 인앱 이벤트

재설치 후 사용자가 수행하는 인앱 이벤트는 **재설치 후 이벤트 어트리뷰션** 상태에 따라 어트리뷰션된 오가닉, 어트리뷰션된 논오가닉 또는 미어트리뷰션 오가닉으로 분류됩니다(아래 순서도 참조). 인앱 이벤트의 예로는 앱을 재설치한 후 인앱 구매를 진행하는 사용자를 들 수 있습니다.

<Image align="center" alt="" src="https://files.readme.io/2376efb764026f9cb3c585e8145ae6cf361c3e887c8478ec82709caea63feb1a-10485524792337.jpg" />

<div id="postreinstall-events-attribution-state" />

<Accordion title="재설치 후 이벤트 어트리뷰션 상태">

<table><thead><tr><th>재설치 후 이벤트 어트리뷰션 상태</th><th>재설치 후</th><th>리어트리뷰션 후</th></tr></thead><tbody><tr><td><strong>오가닉 인앱으로 어트리뷰트됨</strong></td><td>미기여 오가닉</td><td>리타겟팅</td></tr><tr><td> <strong>첫 번째 설치에 어트리뷰트됨</strong><span>(1)</span> </td><td>첫 설치 미디어 소스</td><td>리타겟팅 <span>(2)</span> </td></tr><tr><td colspan="3"><p><span>(1) 아래 제한 사항 참조</span></p><p><span>(2) 기본 소스 필드에 표시됩니다. 첫 설치 미디어 소스는 보조 소스 필드에 표시됩니다(<span>로우 데이터에서만 확인할 수 있습니다).</span></span></p></td></tr></tbody></table>

</Accordion>

<div id="unattributed-organic-inapps" />

<Accordion title="미기여 오가닉 인앱">

재설치

* 모든 인앱 이벤트는 <Anchor target="_blank" href="/marketers/ko/docs/aggregated-and-analytics-reporting-overview#toolapi-comparison">리포팅 방식에 따라</Anchor> 오가닉으로 집계되거나 완전히 제외됩니다.
* 인앱 이벤트는 conversion\_type과 campaign\_type이 "unknown"으로 표시된 상태로 리포트됩니다.
* 데이터를 집계하는 데 사용되는 날짜는 이벤트에 따라 다릅니다:
  * 대부분의 SDK 기반 인앱 이벤트는 재설치 날짜가 아닌 앱 다운로드 날짜를 사용해 데이터를 집계합니다.
  * SDK 커넥터에서 전송한 광고 수익 이벤트(af\_ad\_revenue)는 재설치 날짜를 사용해 데이터를 집계합니다.

리어트리뷰션

* 모든 인앱 이벤트는 리타겟팅 미디어 소스에 어트리뷰션됩니다

</Accordion>

<div id="attributed-to-the-first-install" />

<Accordion title="첫 번째 설치에 어트리뷰션됨(첫 설치 모드)">

<div id="note" />

> 📘 **참고**
>
> 첫 설치 모드는 2024년 7월 31일 이후 앱스플라이어에 추가된 앱에 자동으로 적용됩니다. 이 날짜 이전에 추가된 앱의 경우, 기존 앱을 첫 설치 모드로 마이그레이션하기 위해 앱스플라이어에 문의하시는 것을 권장합니다.

첫 설치 모드를 사용하면 광고주가 사용자 인게이지먼트를 더 정확하게 파악할 수 있습니다. 인앱 이벤트를 오가닉이 아닌 최초 소스에 어트리뷰션함으로써 UA 캠페인과 리타겟팅 광고가 얼마나 효과적인지 보여줍니다.

* **첫 설치 모드에서의 재설치:** 재설치로 인해 발생한 모든 인앱 이벤트는 최초 설치에 어트리뷰션됩니다 (1). 어트리뷰션된 인앱 이벤트의 설치 시간은 재설치 시간이 아닌 첫 설치 시간으로 기록됩니다. 예를 들어, 3월 1일에 설치가 발생하고 3월 5일에 재설치가 이루어졌을 때 '재설치 후 이벤트 어트리뷰션' 옵션이 활성화되어 있다면, 재설치 이후에 발생한 모든 구매는 3월 1일의 설치 시간에 어트리뷰션됩니다.
* **첫 설치 모드에서의 리어트리뷰션:** 모든 인앱 이벤트는 기본 소스의 리타겟팅 광고와 보조 소스의 원래 설치에 어트리뷰션됩니다. (2)

(1) 아래 [제한 사항을 참조하세요.](/docs/measure-reinstalls#limitations)

(2) 로우 데이터에서만 확인할 수 있습니다.

<div id="note-1" />

> 📘 **참고**
>
> 을 **첫 설치에 어트리뷰션**으로 설정하면 기존 오가닉 수치의 일부가 논오가닉 미디어 소스에 어트리뷰션될 수 있으므로 대시보드의 오가닉 KPI 데이터가 더 낮게 표시될 수 있습니다.

<div id="examples-for-first-install-mode-attribution" />

#### 첫 설치 모드 어트리뷰션 예시.

**예 1**

사용자가 앱을 설치하고(D0) 10달러 상당의 상품을 구매한 다음 앱을 삭제합니다.

다음 날(D1), 사용자가 앱을 재설치하고 5달러 상당의 상품을 구매합니다.

<Image align="center" alt="Reinstall_1.jpg" src="https://files.readme.io/7e8eccb3a6873b42a1d8503c0f027386728adb2eecbe457451d2e37c0a7b6774-10225445609873.jpg" />

사용자가 재설치하기 전에 이미 구매했으므로 고유 사용자 수는 추가로 증가하지 않습니다.

| 미디어 소스 | 사용자 | Af\_purchase:<br /><br />고유 유저<br /><br />D0 | Af\_purchase:<br /><br />고유 유저<br /><br />D1(누적) | 수익<br /><br />D0 | 수익<br /><br />D1(누적) |
| --- | --- | --- | --- | --- | --- |
| Media\_source\_A | 1 | 1 | 1 | $10 | $15 |

동일한 `device_identifier`에서 수익이 증가한 것을 확인할 수 있습니다.

| Appsflyer\_id | 기기 식별자 | 미디어 소스 | 이벤트 이름 | 이벤트 날짜 |
| --- | --- | --- | --- | --- |
| 111 | XXX | media\_source\_A | install | D0 |
| 111 | XXX | media\_source\_A | af\_purchase | D0 |
| 222 | XXX | organic | reinstall | D1 |
| 222 | XXX | media\_source\_A | af\_purchase | D1 |

**예 2**

사용자가 앱을 설치하고(D0) 구매한 다음 앱을 삭제합니다.

다음 날(D1) 사용자가 UA 캠페인을 통해 앱을 재설치하고 구매합니다.

| 미디어 소스 | 이벤트 이름 | 이벤트 날짜 | 재설치 어트리뷰션 | 인앱 이벤트 어트리뷰션 |
| --- | --- | --- | --- | --- |
| media\_source\_A | install | D0 | media\_source\_A |  |
| media\_source\_A | af\_purchase | D0 |  | media\_source\_A |
| media\_source\_B | reinstall | D1 | media\_source\_B |  |
| media\_source\_B | af\_purchase | D1 |  | media\_source\_A |

</Accordion>

<div id="confirm-inapps-are-attributed-to-the-original-install" />

<Accordion title="인앱 이벤트가 최초 설치에 어트리뷰션되었는지 확인">

다음 단계에 따라 로우 데이터 리포트에서 재설치 후 인앱 이벤트가 첫 설치 모드로 처리되고 있는지 확인할 수 있습니다.

* 인앱 이벤트의 `install_time` 필드를 확인하세요. 재설치 시간이 아닌 최초 설치 시간이 표시된다면 해당 이벤트는 첫 설치에 어트리뷰션된 것입니다.
* `device_id`(GAID 또는 IDFA)를 확인하세요. 설치 및 재설치 과정 전반에 걸쳐 동일하게 유지되므로, 이를 활용하여 이벤트를 최초 설치와 연결해 참조할 수 있습니다.
* 인앱 이벤트의 `appsflyer_id`가 최초 설치 값과 다르다는 점에 유의하세요. 앱스플라이어는 재설치할 때마다 새로운 앱스플라이어 ID를 생성합니다.

</Accordion>

<div id="limitations" />

<Accordion title="제한 사항">

* 설치와 재설치 모두에서 기기 식별자(IDFA 또는 GAID 등)를 앱과 공유하는 데 동의한 사용자에 한해서만 인앱 이벤트가 최초 설치에 어트리뷰션됩니다.
  * 첫 번째 설치와 재설치에서 기기 식별자가 일치해야 합니다
* 재설치는 마지막으로 기록된 설치의 <Anchor target="_blank" href="/marketers/ko/docs/retargeting-attribution-guide#reengagement-rules-and-windows">리어트리뷰션 윈도우</Anchor> 이내에 발생해야 합니다.
* 각 설치 및 재설치에는 여전히 고유한 `appsflyer_id`가 부여됩니다.
* 대시보드는 설치 후 발생한 인앱 이벤트와 재설치 후 발생한 인앱 이벤트를 구분하지 않습니다.
  * 로우 데이터를 통해 확인할 수 있습니다
* 앱스플라이어 Windows SDK에서는 재설치를 측정하지 않습니다.

</Accordion>

<div id="how-does-the-data-appear-in-the-appsflyer-dashboards" />

## 앱스플라이어 대시보드에 데이터가 표시되는 방식

<table><thead><tr><th colspan="2"> </th><th>논오가닉 재설치</th><th>오가닉 재설치 </th><th>리어트리뷰션</th></tr></thead><tbody><tr><td colspan="2">재설치 자체</td><td>표시되지 않음</td><td>표시되지 않음</td><td>리타겟팅 미디어 소스\*</td></tr><tr><td rowspan="2">향후 인앱 이벤트 어트리뷰션</td><td> <strong>오가닉 인앱으로 어트리뷰션</strong>으로 설정된 재설치 후 이벤트 </td><td>미기여 오가닉</td><td>미기여 오가닉</td><td>리타겟팅 미디어 소스</td></tr><tr><td> <strong>첫 설치로 어트리뷰션</strong>으로 설정된 재설치 후 이벤트 </td><td>첫 번째 미디어 소스</td><td>첫 번째 미디어 소스</td><td>리타겟팅 캠페인</td></tr><tr><td colspan="5">\*개요 대시보드에서만 가능합니다.</td></tr></tbody></table>

<div id="reinstalls-raw-data-reports" />

## 재설치 로우 데이터 리포트

<div id="prerequisites" />

> 🚧 **선행 조건**
>
> 활성화해야 합니다. 이와 관련하여 논의하려면 귀사의 CSM에 문의하세요.

* <Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vQtlerXtCVImurv-JyuG7JMPvLN6p2w79pmbMNBx6WBnLwnYq5bUqXiUuoy2l_UTzEjIr8UkDdclRxf/pub?output=csv">예제 리포트를 CSV 파일로 재설치</Anchor>

<div id="how-the-install-and-in-app-events-are-attributed" />

#### 설치 및 인앱 이벤트의 어트리뷰션 방식

<table><thead><tr><th colspan="2"> </th><th>논오가닉 재설치</th><th>오가닉 재설치 </th><th>리어트리뷰션</th><th>논오가닉 설치</th><th>오가닉 설치</th></tr></thead><tbody><tr><td colspan="2">어트리뷰트 대상 </td><td>UA 캠페인</td><td>오가닉</td><td>리타겟팅 캠페인</td><td>UA 캠페인</td><td>오가닉</td></tr><tr><td rowspan="2">향후 이벤트 어트리뷰션</td><td> <strong>오가닉 인앱으로 어트리뷰션</strong>으로 설정된 재설치 후 이벤트 </td><td>오가닉</td><td>오가닉</td><td>리타겟팅 캠페인</td><td>UA 캠페인</td><td>오가닉</td></tr><tr><td> <strong>최초 설치로 어트리뷰션</strong>으로 설정된 재설치 후 이벤트 </td><td>최초 설치</td><td>최초 설치</td><td>리타겟팅 캠페인</td><td>UA 캠페인</td><td>오가닉</td></tr></tbody></table>

<div id="availability-of-reinstall-reports" />

### 재설치 리포트의 가용성

* 재설치 로우 데이터 리포트는 다음 표에 설명된 전달 도구를 사용해 확인할 수 있습니다.
* 리포트는 설치 리포트와 동일한 구조를 가지며, 데이터도 다음과 같이 유사한 방식으로 채워집니다:
  * **미디어소스** 필드는 재설치 또는 오가닉 유입을 발생시킨 미디어소스로 채워집니다.
  * **설치 시간**: 재설치 후 앱을 처음 실행한 시간인 재설치 시간으로 해석합니다
  * **이벤트 이름:** *재설치*

| 리포트 전달 방법 | 논오가닉 재설치 | 오가닉 재설치 |
| --- | --- | --- |
| <Anchor target="_blank" href="/marketers/ko/docs/raw-data-reporting-overview">데이터 내보내기</Anchor> | ✓ | ✓ |
| <Anchor target="_blank" href="/marketers/ko/docs/pull-api-aggregate-data">Pull API</Anchor> | ✓ | ✓ |
| <Anchor target="_blank" href="/marketers/ko/docs/data-locker-for-marketers">Data Locker</Anchor> | ✓ | ✓ |
| Push API | ✓ | ✓ |

<div data-zendesk-anchors="what-is-a-reinstall=%EC%9E%AC%EC%84%A4%EC%B9%98%EB%9E%80 01H7SZVZPGHBQ7VM8TMWRD3CE4=%EC%9E%AC%EC%84%A4%EC%B9%98%EB%9E%80 why-are-reinstalls-important=%EC%9E%AC%EC%84%A4%EC%B9%98%EA%B0%80-%EC%A4%91%EC%9A%94%ED%95%9C-%EC%9D%B4%EC%9C%A0 01H7SZVZPG6T2AW9B3EMT29AQQ=%EC%9E%AC%EC%84%A4%EC%B9%98%EA%B0%80-%EC%A4%91%EC%9A%94%ED%95%9C-%EC%9D%B4%EC%9C%A0 reinstall-flow-and-outcome=%EC%9E%AC%EC%84%A4%EC%B9%98-%ED%9D%90%EB%A6%84-%EB%B0%8F-%EA%B2%B0%EA%B3%BC 01H7SZVZPGVQCNCQ7TCZMYM33T=%EC%9E%AC%EC%84%A4%EC%B9%98-%ED%9D%90%EB%A6%84-%EB%B0%8F-%EA%B2%B0%EA%B3%BC 01H7SZVZPGCDP3GRK1BWZ04MR6=reinstall 01H7SZVZPG8WNTK30YXNZ44VTS=reattribution inapp-events=%EC%9E%AC%EC%84%A4%EC%B9%98-%ED%9B%84-%EC%9D%B8%EC%95%B1-%EC%9D%B4%EB%B2%A4%ED%8A%B8 01H7SZVZPGBYRWZGAZRT36EFGH=%EC%9E%AC%EC%84%A4%EC%B9%98-%ED%9B%84-%EC%9D%B8%EC%95%B1-%EC%9D%B4%EB%B2%A4%ED%8A%B8 h_01K47GSZ90CKBGPCZFGQBD1PMK=postreinstall-events-attribution-state 01H7SZVZPH4AE1PZK8V5JG6C6X=unattributed-organic-inapps 01H7SZVZPH7KPM7T42GHZ7N69S=attributed-to-the-first-install h_01KHJV7J6H5KKMZVZN8XPW4CEZ=%EC%B0%B8%EA%B3%A0 01H7SZVZPH5YGSMPGW7NPKXJAF=%EC%B0%B8%EA%B3%A0-1 with-attributed-to-the-first-install-enabled=%EC%B2%AB-%EC%84%A4%EC%B9%98-%EB%AA%A8%EB%93%9C-%EC%96%B4%ED%8A%B8%EB%A6%AC%EB%B7%B0%EC%85%98-%EC%98%88%EC%8B%9C 01H7SZVZPHH3DS9J4VRD70VTX6=%EC%B2%AB-%EC%84%A4%EC%B9%98-%EB%AA%A8%EB%93%9C-%EC%96%B4%ED%8A%B8%EB%A6%AC%EB%B7%B0%EC%85%98-%EC%98%88%EC%8B%9C h_01K47KBXE2NXXQFMS4RPJ0RA4T=confirm-inapps-are-attributed-to-the-original-install 01H7SZVZPH8MSBQ92XWFK0HWGQ=limitations how-does-the-data-appear-in-the-appsflyer-dashboards=%EC%95%B1%EC%8A%A4%ED%94%8C%EB%9D%BC%EC%9D%B4%EC%96%B4-%EB%8C%80%EC%8B%9C%EB%B3%B4%EB%93%9C%EC%97%90-%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B0%80-%ED%91%9C%EC%8B%9C%EB%90%98%EB%8A%94-%EB%B0%A9%EC%8B%9D 01H7SZVZPHHQS4NHEDATD7ZP9V=%EC%95%B1%EC%8A%A4%ED%94%8C%EB%9D%BC%EC%9D%B4%EC%96%B4-%EB%8C%80%EC%8B%9C%EB%B3%B4%EB%93%9C%EC%97%90-%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B0%80-%ED%91%9C%EC%8B%9C%EB%90%98%EB%8A%94-%EB%B0%A9%EC%8B%9D reinstalls-raw-data-reports=%EC%9E%AC%EC%84%A4%EC%B9%98-%EB%A1%9C%EC%9A%B0-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%A6%AC%ED%8F%AC%ED%8A%B8 01H7SZVZPHPWN8REBQ5CWVFNJT=%EC%9E%AC%EC%84%A4%EC%B9%98-%EB%A1%9C%EC%9A%B0-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%A6%AC%ED%8F%AC%ED%8A%B8 01H7SZVZPHCVDPDDYD6HHNFMMK=%EC%84%A0%ED%96%89-%EC%A1%B0%EA%B1%B4 how-the-install-and-inapp-events-are-attributed=%EC%84%A4%EC%B9%98-%EB%B0%8F-%EC%9D%B8%EC%95%B1-%EC%9D%B4%EB%B2%A4%ED%8A%B8%EC%9D%98-%EC%96%B4%ED%8A%B8%EB%A6%AC%EB%B7%B0%EC%85%98-%EB%B0%A9%EC%8B%9D 01H7SZVZPHQT8XS3ZBA4W682GB=%EC%84%A4%EC%B9%98-%EB%B0%8F-%EC%9D%B8%EC%95%B1-%EC%9D%B4%EB%B2%A4%ED%8A%B8%EC%9D%98-%EC%96%B4%ED%8A%B8%EB%A6%AC%EB%B7%B0%EC%85%98-%EB%B0%A9%EC%8B%9D availability-of-reinstall-reports=%EC%9E%AC%EC%84%A4%EC%B9%98-%EB%A6%AC%ED%8F%AC%ED%8A%B8%EC%9D%98-%EA%B0%80%EC%9A%A9%EC%84%B1 01H7SZVZPH6NY7FMG9YHDBB95R=%EC%9E%AC%EC%84%A4%EC%B9%98-%EB%A6%AC%ED%8F%AC%ED%8A%B8%EC%9D%98-%EA%B0%80%EC%9A%A9%EC%84%B1" />
