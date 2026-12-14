---
title: 비용 데이터 측정을 위한 ROI360 Cost API 설정
metadata:
  keywords:
    - ROI
    - cost
    - Advertisers
    - Agencies
    - Marketers
    - ROI360
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-maytav-avnat
    - Marketers
    - Agencies
    - ROI360
  created_at: '2020-05-19T12:50:13Z'
  edited_at: '2026-11-13T12:30:33Z'
  id: 360008850257
  locale: ko
  section: Cost aggregation
  section_id: 6551029483281
  url: https://support.appsflyer.com/hc/ko/articles/360008850257
---
> **At a glance:** Cost API를 사용하여 앱 또는 미디어 소스 계정 단위로 집계된 마케팅 비용 데이터(비용 관련 LTV(Lifetime Value) 성과 지표 포함)를 조회하세요.

<div id="overview" />

## 개요

ROI360은 앱 및 계정 단위 모두에서 비용 측정을 제공하여 이해관계자가 개별 애플리케이션별 또는 전체 미디어 소스 계정 전반의 지출 세부 정보를 분석할 수 있도록 지원합니다.

비용 연동은 미디어 소스에 따라 두 가지 서로 다른 위치에서 관리됩니다:

* **계정 수준 연동은** **비용 설정**에서 관리됩니다. 이 연동은 광고 계정 수준에서 구성됩니다. [지원되는 광고 네트워크 목록](#h_01KQ7V7Q6MAEMXKKJ7TV8GC1YR)을 확인하세요.
* **앱 수준 연동**은 **비용** 탭에서 관리됩니다. 이러한 연동은 각 앱별로 개별 설정됩니다. 미디어 소스를 **비용 설정**에서 찾을 수 없는 경우, 앱 레벨의 **비용** 탭에서 비용 연동을 설정하세요.

<div id="additional-steps-specific-media-sources-only" />

<div id="h_01M43Y9WQ8HK1N0GJNW5BH4MPZ" />

<div id="h_01M43Y9WQ8WCXWQ0S9ZAT59CWW" />

<div id="map-apps-to-package-names-or-bundle-ids" />

<div id="create-a-new-api-cost-integration" />

> 📘 **Note**
>
> 비용 설정에 대한 액세스는 역할 권한에 의해 제어됩니다. **비용 설정**을 열 수 없는 경우, 관리자에게 **사용자 관리** 페이지에서 역할 권한을 업데이트해 달라고 요청하세요. 관련 기능은**비용 연결**입니다.

## Cost API 활성화:

비용 연동을 활성화하는 방법은 앱 수준과 계정 수준의 두 가지가 있습니다.

<Accordion title="앱 수준에서 비용 연동 활성화(비용 탭)">

개별 앱에 대해 특정 미디어 소스와 전용 비용 연동을 설정하려면 다음 단계를 따르세요.

1. 앱스플라이어의 사이드 메뉴에서 **협업**> **파트너 연동** > **활성 연동**을 선택하고 파트너를 선택하세요.
2. **연동 관리**를 클릭합니다.
3. 연동 파트너 **비용** 탭을 엽니다.
4. **비용 데이터 가져오기**를 켭니다. 파트너 연동에 필요한 요구 사항이 표시됩니다.
5. 파트너와의 연동을 설정하고 인증합니다. 인증 방법은 미디어 소스에 따라 다릅니다. 아래에서 [비용 연동 방법](#비용-연동-방법)을 참조하세요.
6. 파트너의 비용 설정에 **사이트 ID 매핑**이 있는 경우 드롭다운에서 필요한 사이트 ID 구성을 선택하세요. 아래에서 [사이트 ID 매핑](#사이트-id-매핑)을 참조하십시오.
7. **비용 저장**을 클릭합니다.
   * 비용 데이터는 5&#126;6시간 이내에 대시보드에 표시되기 시작합니다.
   * 앱스플라이어는 파트너로부터 하루 평균 6회, 대략 4시간마다 한 번씩 데이터를 수집합니다.
   * **비용 설정** 섹션의 미디어 소스 계정은 앱 레벨의 **비용** 탭에서 작업한 내용에 따라 업데이트됩니다.

</Accordion>

<Accordion title="계정 레벨(비용 설정 페이지)에서 비용 연동 활성화">

앱스플라이어 계정 내 여러 앱 또는 모든 앱에 대해 비용 데이터를 활성화하려면 각 미디어 소스 계정을 한 번만 연동하면 됩니다.

계정 수준에서 비용 연동을 활성화하려면 다음 단계를 따르세요.

1. 앱스플라이어의 사이드 메뉴에서 **설정** > **ROI360** > **비용 설정**을 엽니다.
2. 비용 데이터를 검색할 미디어 소스를 선택한 후 **다음**을 클릭합니다.
3. 미디어 소스에 대한 비용 연동을 구성하고 인증하세요. 인증 방법은 미디어 소스에 따라 다릅니다. 아래의 [비용 연동 방법](#비용-연동-방법)을 참조하세요.
4. 비용 연동 이름을 입력(또는 사용자 정의)합니다.
5. 이 비용 연동에 포함할 앱을 선택합니다.
6. **연동 저장**을 클릭합니다.
   * 비용 데이터는 5-6시간 이내에 대시보드에 표시되기 시작합니다.
   * 앱스플라이어는 미디어 소스로부터 하루 평균 6회, 4시간마다 한 번씩 데이터를 수집합니다.
   * **비용 설정**에서 계정 수준에서 반영된 업데이트 사항은 관련 앱 및 미디어 소스의 **활성 연동** 내 **비용** 탭에 자동으로 적용됩니다.

</Accordion>

<div id="select-ad-accounts-for-google-meta-and-tiktok---beta-phase" />

> 📘 **Note**
>
> 광고주가 대행사를 통해 캠페인을 집행하는 경우, 광고주가 아닌 대행사가 직접 관련 파트너와 연동을 진행하는 것을 권장합니다. 그렇지 않고 광고주와 대행사가 동일한 앱에 대해 동일한 자격 증명을 사용하여 미디어 소스와 연동할 경우, 비용 데이터가 중복 발생합니다.

## 비용 연동 방법

비용 연동을 활성화하는 방식은 해당 미디어 소스가 앱스플라이어와 연동된 모드에 따라 달라집니다. 다음 중 하나일 수 있습니다.

* **로그인**: **에 로그인**을 클릭하여 미디어 소스 로그인 창을 엽니다. 그런 다음 미디어 소스의 로그인 안내를 따르세요.
* **자격 증명**: 미디어 소스별 파라미터 값(예: **API Key**)을 입력합니다.
* **없음:** [상단에서](#cost-api-활성화) 설명한 것처럼 **Get Cost Data**를 활성화하는 것 이외의 추가 연동 설정은 요구되지 않습니다.

특정 미디어 소스가 어떤 방식을 사용하는지 확인하려면 <Anchor target="_blank" href="/marketers/ko/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">미디어 소스 비용 연동 표</Anchor>의 **연동 방법** 열을 참조하세요.

<div id="map-apps-to-site-ids" />

## 사이트 ID 매핑

<Anchor target="_blank" href="/marketers/ko/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">일부 미디어 소스 연동</Anchor>의 경우 비용 데이터를 리포팅할 때 <Anchor target="_blank" href="/marketers/ko/docs/raw-data-field-dictionary#attribution::e9b53459">사이트 ID</Anchor> 필드가 채워지는 방식을 선택할 수 있습니다. 이를 통해 앱스플라이어 어트리뷰션 링크의 `site-id` 매크로가 미디어 소스에서 요구하는 값과 정확히 일치하도록 보장합니다.

* 기본적으로 사이트 ID 매핑은 어트리뷰션 링크의 앱스플라이어 매크로와 일치하도록 설정되어 있습니다.
* 어트리뷰션 링크에서 사이트 ID 매핑 옵션과 다른 매크로를 사용하는 경우, 사이트 ID 데이터가 올바르게 입력되지 않습니다.

앱 수준에서 사이트 ID 매핑을 설정하려면 다음 단계를 따르세요.

1. 연동 파트너 **비용** 탭에서 **사이트 ID 매핑**으로 이동하고 드롭다운 메뉴에서 설정을 선택합니다.
2. **비용 저장**을 클릭합니다. 변경 사항은 다음 날(UTC)부터 적용됩니다.

<div id="h_01M43Y9WQ804YMN8TZ7HGYSQH7" />

<div id="notes" />

<div id="ad-account-with-removed-status" />

<div id="edit-ad-accounts-list-relevant-only-for-google-ads-meta-and-tiktok" />

<div id="edit-and-delete-an-integration" />

## 비용 연동 삭제

비용 연동은 앱 레벨이나 계정 레벨 중 원하는 위치에서 삭제할 수 있습니다. 삭제하고 나면 앱스플라이어는 더 이상 해당 계정에서 비용 데이터를 가져올 수 없습니다. 연동을 삭제해도 이전 데이터에는 영향이 없습니다.

<Accordion title="앱 수준(비용 탭)에서 비용 연동을 삭제하십시오.">

언제든지 연동을 삭제할 수 있습니다.

앱 수준에서 비용 연동을 삭제하려면 다음 단계를 따르세요.

1. 앱스플라이어의 사이드 메뉴에서 **협업** > **파트너 연동** > **활동 연동**으로 이동하세요.
2. 연동 파트너(예: Meta Ads)를 선택합니다.
3. **연동 관리**를 클릭합니다.
4. **비용** 탭을 엽니다. 연결된 계정 목록이 표시됩니다.
5. **작업** 열에서 삭제를 원하는 계정에 마우스 커서를 이동하고 **연결 삭제**를 클릭합니다.
6. 확인 프롬프트에 **예, 삭제합니다**를 클릭하여 응답합니다.

이전에 앱 레벨에서 구성된 비용 연동이 앱 레벨과 계정 레벨 모두에서 삭제되었습니다. 그 결과, 비용 데이터 수집이 즉시 중단됩니다. 이 변경 사항은 이미 수집된 과거 비용 데이터에는 영향을 미치지 않습니다.

</Accordion>

<Accordion title="계정 수준에서 비용 연동을 삭제하세요(비용 설정 페이지).">

계정 수준에서 비용 연동을 삭제하려면 다음 단계를 따르세요:

1. 앱스플라이어 사이드 메뉴에서 **설정** > **ROI360 > 비용 설정**을 선택하고 연동을 삭제할 미디어 소스를 선택합니다.
2. 미디어 소스의 연동 목록에서 연동 레코드를 클릭합니다.
3. 확인 프롬프트 **예, 삭제합니다**를 클릭하여 응답합니다.

이전에 계정 레벨에서 구성된 비용 연동이 앱 레벨과 계정 레벨 모두에서 삭제되었습니다. 그 결과, 비용 데이터 수집이 즉시 중단됩니다. 이 변경 사항은 이미 수집된 모든 역사적 비용 데이터에 영향을 미치지 않습니다.

</Accordion>

## Cost API 비활성화 하기

Cost API 비활성화는 앱 수준에서만 가능합니다.

Cost API를 끄려면 다음 단계를 따르세요:

1. **활성 연동**으로 이동하여 미디어 소스를 선택합니다.
2. **비용** 탭으로 이동합니다.
3. **비용 데이터 가져오기**를 끕니다.
4. **비용 저장**을 클릭합니다.

> 📘 **Note**
>
> 광고주가 대행사와의 협업을 중단하고 앱 레벨에서 대행사 권한을 해제하더라도, 대행사가 해당 앱에 대해 비용 연동을 설정해 두었다면 비용 데이터는 계속해서 수집됩니다. 이러한 데이터 수집을 중단하려면 광고주는 대행사에 비용 연동을 해제해 달라고 요청해야 합니다.

## Cost API 상태

비용 연동의 운영 상태는 다음과 같습니다.

* <Anchor target="_blank" href="/marketers/ko/docs/dashboard-cost-and-ad-revenue-status">비용(및 광고 수익) 연동 현황 대시보드</Anchor>: 계정에 등록된 하나 이상의 앱에 대해 비용 연동이 활성화된 미디어 소스들을 한곳에 모아 보여주는 목록입니다.
* 연동 파트너: 개별 앱 기준으로 연동 현황 및 상태를 확인할 수 있습니다.
* 비용 설정: **비용 설정** 페이지에서는 계정 및 앱 수준 모두에서 Cost API 상태를 볼 수 있습니다. 자세한 내용은 아래의 "[미디어 소스 집계 비용 연동 현황 확인하기"](#h_01K3DGA6SKBPXEY18VJBCBNCJS) 항목을 참조하세요.

<Accordion title="미디어 소스 비용 연동 현황 보기(비용 탭)">

미디어 소스 **비용** 탭의 **활성 연동** 페이지(비용 데이터를 API를 통해 가져오는 미디어 소스에 해당)에는 다음이 표시됩니다.

* 선택한 앱의 비용 연동 상태입니다.
* 앱스플라이어가 해당 앱에 대해 일치하는 비용 데이터를 성공적으로 가져온 최근 시점입니다.

선택한 앱에 대한 개별 미디어 소스의 비용 연동 현황을 확인하려면 다음 단계를 따르세요:

1. 앱스플라이어 사이드 메뉴에서 **협업** > **파트너 연동** > **활성 연동**으로 이동하세요.
2. 미디어 소스를 선택합니다.
3. 미디어 소스의 **활성 연동** 페이지에서 탭 메뉴 위에 있는 앱 목록을 통해 비용 현황을 확인하려는 앱을 선택하세요.
4. **비용** 탭을 클릭합니다. 상태와 마지막 동기화 시간이 표시됩니다.

</Accordion>

<Accordion title="미디어 소스 집계 비용 연동 현황 확인하기(비용 설정 페이지)">

미디어 소스 집계 비용 연동 상태를 보려면 다음 단계를 따르세요.

1. 앱스플라이어 사이드 메뉴에서 **설정** > **ROI360 > 비용 설정**을 선택합니다.
2. 관련 미디어 소스를 선택합니다.
3. 미디어 소스 페이지의 **상태** 열에서 미디어 소스 계정 상태를 확인할 수 있습니다. 계정에 연결된 모든 앱의 상태가 동일한 경우, 해당 상태가 표시됩니다. 앱 상태가 서로 다른 경우에는 **혼합 상태**로 표시됩니다.
4. 미디어 소스 계정에 연결된 특정 앱의 상태를 확인하려면, 해당 미디어 소스 계정 행을 클릭하여 **비용 연동** 페이지를 여세요.
5. 미디어 소스에 연결된 앱 목록에서 해당 앱의 상태를 확인하세요.

</Accordion>

<Accordion title="상태 테이블">

| 상태 표시기 | 주의/필요한 조치 |
| --- | --- |
| 활성화 | 연동이 활성화되었으며 미디어 소스에 성공적으로 연결되었습니다. |
| API가 일치하는 비용 데이터를 반환하지 않음 | 이런 일이 발생할 수 있는 이유는 다음과 같습니다.  <br /> • 캠페인 ID가 제공되지 않아 비용을 캠페인과 매칭할 수 없습니다.  <br />  <br />• 앱스플라이어를 통해 파트너에 로그인할 때 다른 파트너 광고 계정을 연동했습니다(예: 다른 Meta 광고 계정). 올바른 파트너 광고 계정을 연결했는지 확인하세요.  <br />  <br />파트너 비용 연동의 자격 증명 필드 중 하나가 잘못 입력되었습니다. (예: 번들 ID) 연동 자격 증명을 검토하고 수정하세요.  <br />  <br />• 캠페인이 일시 중지되어 데이터가 없습니다. |
| 파트너 API가 응답하지 않습니다. | • 연동된 파트너의 서버가 앱스플라이어에 응답하지 않고 있습니다.  <br />• 6시간 동안 기다리세요. 상태 메시지가 계속 표시되면 앱스플라이어 지원팀에 문의하세요. |
| 잘못된 자격 증명 | • 자격 증명이 유효하지 않아 앱스플라이어가 API를 통해 데이터를 가져올 수 없습니다.  <br />• 올바른 자격 증명을 사용하여 다시 연결하세요. |
| 해당 광고 네트워크의 계정 관리자(담당자)에게 문의하여 리포팅 API에 대한 접근 권한을 요청하세요. | 파트너 계정 관리자(담당자)와 협력하여 파트너 측 시스템에서 비용 연동 기능을 활성화하세요. |
| 파트너 API가 데이터를 반환하지 않습니다. 연동을 검토하세요. | 이는 다음과 같은 이유로 발생합니다.  <br /> • 캠페인이 일시 중지되어 데이터가 없습니다. |
| 파트너 시스템에서 비용 데이터를 가져오도록 계정이 활성화되지 않았습니다. | 파트너에게 문의하세요. |
| 혼합 상태 | 상태는 연결된 앱들의 상태가 서로 다를 때에만 비용 설정 > **미디어 소스** 페이지에 표시됩니다. **미디어 소스** 페이지에서 **연동** 페이지를 열어 개별 앱의 상태를 확인하세요. 이 상태는 상태 대시보드에 표시되지 않습니다. |

</Accordion>

## 계정 수준 비용 설정을 지원하는 미디어 소스

ROI360 고객은 **비용 설정** 및 **비용** 탭에서 계정 레벨로 비용 연동을 생성하고 편집할 수 있습니다. 다음 미디어 소스는 계정 수준 비용 설정을 지원합니다.

<Accordion title="지원되는 미디어 소스">

| 표시 이름 | 연동 ID |
| --- | --- |
| AdAction3 | `adaction5_int` |
| Adbloom | `adbloom_int` |
| AdColony | `adcolony_int` |
| AdGate Media | `adgatemedia_int` |
| adjoe GmbH | `adjoe_int` |
| Adikteev Retargeting | `trademob_int` |
| Apple Search Ads | `iossearchads_int` |
| AppLift | `applift_int` |
| AppLovin | `applovin_int` |
| Aura | `aura_int` |
| Blind Ferret Agency | `blindferret_int` |
| Bluestacks | `bluestacks_int` |
| ByteDance | `bytedance_int` |
| Chartboost | `chartboost_int` |
| Dataseat | `dataseat_int` |
| Digital Turbine Legacy | `appia_int` |
| Digital Turbine On Device | `digitalturbine_int` |
| Domob | `domobc_int` |
| DV360 | `dv360_int` |
| GlobalWide Media | `globalwide_int` |
| Google Ads | `googleadwords_int` |
| InMobi | `inmobi_int` |
| InMobi DSP | `inmobidsp_int` |
| Liftoff Influence | `jetfuelit_int` |
| Mediaforce | `mediaforce_int` |
| Meta ads | `facebook` |
| Mintegral | `mintegral_int` |
| Mobupps | `mobupps_int` |
| Moloco | `moloco_int` |
| MoPub Acquire | `crossinstall_int` |
| Opera Mobile | `operaevent_int` |
| Persona.ly RTB | `personalyrtb_int` |
| Pinterest | `pinterest_int` |
| Pinsight | `pinsight_int` |
| Point2Web | `point2web_int` |
| Reddit | `reddit_int` |
| Smadex | `smadex_int` |
| Snapchat | `snapchat_int` |
| Tapjoy | `tapjoy_int` |
| Taptica | `taptica_int` |
| TikTok | `tiktokglobal_int` |
| TUNE | `hasoffers_int` |
| Unity Ads | `unityads_int` |
| X (Twitter) | `twitter` |

<div id="h_01M43Y9WQ8H8ANPDEGYCH0T0MF" />

<div id="view-status-in-cost-tab" />

<div id="view-status-in-cost-settings" />

<div id="h_01M43Y9WQ8ANZY2KNHKMV67YNY" />

<div id="h_01M43Y9WQ89XKB2CN2EY4TG2AD" />

<div id="cost-integration-and-agencies" />

<div id="view-cost-api-status" />

<div id="note-4" />

> 📘 **Note**
>
> InCost 광고 네트워크를 통해서도 추가 미디어 소스를 이용할 수 있습니다. 지원되는 InCost 광고 네트워크의 전체 목록을 확인하려면 담당 고객 성공 매니저(CSM)에게 문의하세요.

</Accordion>

<div id="traits-and-limitations" />

## 특징 및 제한 사항

| 항목 | 설명 |
| --- | --- |
| 대행사 | 대행사는 Cost settings를 사용하여 여러 앱에 대한 비용 연동을 동시에 진행할 수 없습니다. |
| 향후 추가되는 앱은 계정 레벨 비용 설정에서 비용 설정 기능을 자동으로 상속받습니다. | 현재 지원되지 않음 |
| 광고주와 대행사가 동일한 광고 네트워크에 연결될 때 비용 데이터 동작 | 동일한 광고 네트워크 계정(예: Google Ads)에 대해 **광고주와 대행사 모두 비용 연동을 연결한 경우**, 비용 데이터는 **어트리뷰션을 수신하는 계정**에서 가져옵니다.<br /><br />**예제 시나리오:**<ul><li>광고주는 광고주 본인의 자격 증명을 사용하여 비용 연동에 연결합니다.</li><li>대행사는 대행사 자격 증명을 사용하여 비용 연동에 연결합니다.</li><li>어트리뷰션이 대행사 계정에 할당됩니다.</li></ul>**결과:**<ul><li>ROI360은 **대행사 연결에서 비용 데이터를 가져옵니다**.</li><li>**광고주 연동(연결)** 상태가 데이터 없음으로 표시됩니다.</li></ul> |
| Google 비용 연동 자동 연결 해제 | 365일 이상 연속으로 **데이터 없음** 또는 **유효하지 않은 자격 증명** 상태를 보이는 비용 연동은 자동으로 연결이 해제됩니다. Google 연동에만 적용됩니다. |
| TikTok 광고주 ID 목록 설정 | 광고 네트워크의 TikTok 사용자와 연결된 광고주 ID만을 사용하여 계정 레벨에서 광고주 ID 목록을 구성하세요.<br /><br />목록에 추가되었더라도 광고 네트워크의 해당 사용자와 일치하지 않는 광고주 ID는 비용 데이터를 반환하지 않습니다. |

<div data-zendesk-anchors="overview=%EA%B0%9C%EC%9A%94 h_01K3DGA6SJ82CGNT0R422CF7RY=%EA%B0%9C%EC%9A%94 enabling-cost-api=cost-api-%ED%99%9C%EC%84%B1%ED%99%94 h_01K3DGA6SJB0R7G9EKH1G76R8K=cost-api-%ED%99%9C%EC%84%B1%ED%99%94 cost-integration-methods=%EB%B9%84%EC%9A%A9-%EC%97%B0%EB%8F%99-%EB%B0%A9%EB%B2%95 h_01K3DGA6SK18MHM5FR6ZDR8Y2G=%EB%B9%84%EC%9A%A9-%EC%97%B0%EB%8F%99-%EB%B0%A9%EB%B2%95 site-id-mapping=%EC%82%AC%EC%9D%B4%ED%8A%B8-id-%EB%A7%A4%ED%95%91 h_01K3DGA6SKDTTPY8Q1JBTCTY7H=%EC%82%AC%EC%9D%B4%ED%8A%B8-id-%EB%A7%A4%ED%95%91 deleting-cost-integrations=%EB%B9%84%EC%9A%A9-%EC%97%B0%EB%8F%99-%EC%82%AD%EC%A0%9C h_01K3DGA6SKF8ZA5M9AW6DA0V3J=%EB%B9%84%EC%9A%A9-%EC%97%B0%EB%8F%99-%EC%82%AD%EC%A0%9C disabling-cost-api=cost-api-%EB%B9%84%ED%99%9C%EC%84%B1%ED%99%94-%ED%95%98%EA%B8%B0 h_01K3DGA6SK93AZ8MNMS0VB87YK=cost-api-%EB%B9%84%ED%99%9C%EC%84%B1%ED%99%94-%ED%95%98%EA%B8%B0 cost-api-status=cost-api-%EC%83%81%ED%83%9C h_01K3DGA6SKCZYP5AX29PW7JQ1T=cost-api-%EC%83%81%ED%83%9C account-level-cost-configuration-supporting-media-sources=%EA%B3%84%EC%A0%95-%EC%88%98%EC%A4%80-%EB%B9%84%EC%9A%A9-%EC%84%A4%EC%A0%95%EC%9D%84-%EC%A7%80%EC%9B%90%ED%95%98%EB%8A%94-%EB%AF%B8%EB%94%94%EC%96%B4-%EC%86%8C%EC%8A%A4 h_01KQ7V7Q6M2SZX4KWNEM1MQEJV=%EA%B3%84%EC%A0%95-%EC%88%98%EC%A4%80-%EB%B9%84%EC%9A%A9-%EC%84%A4%EC%A0%95%EC%9D%84-%EC%A7%80%EC%9B%90%ED%95%98%EB%8A%94-%EB%AF%B8%EB%94%94%EC%96%B4-%EC%86%8C%EC%8A%A4 specification-and-limitation=%ED%8A%B9%EC%A7%95-%EB%B0%8F-%EC%A0%9C%ED%95%9C-%EC%82%AC%ED%95%AD h_01K3DGA6SKVZ347ZDY599S0Y7Y=%ED%8A%B9%EC%A7%95-%EB%B0%8F-%EC%A0%9C%ED%95%9C-%EC%82%AC%ED%95%AD" />
