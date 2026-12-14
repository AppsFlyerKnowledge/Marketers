---
title: Propiedades de campaña en los reportes de Cost ETL
metadata:
  keywords:
    - cost
    - Advertisers
    - Xpend
    - Marketers
    - ROI360
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-maytav-avnat
    - Marketers
    - ROI360
  created_at: '2021-06-02T17:21:22Z'
  edited_at: '2026-12-10T13:53:26Z'
  id: 360020994977
  locale: es
  section: Cost aggregation
  section_id: 6551029483281
  url: https://support.appsflyer.com/hc/es/articles/360020994977
---
> **En resumen:** Descubre qué son las propiedades de campaña y cómo se muestran en los datos de Cost ETL de AppsFlyer.

<div id="about-campaign-properties" />

## Acerca de las propiedades de campaña

Las propiedades de campaña son un grupo especial de dimensiones que representan distintos ajustes de una campaña publicitaria, como el objetivo de la campaña, el tipo de oferta y el importe de la oferta. Normalmente, consultas y editas estos ajustes en el dashboard de tu ad network, pero AppsFlyer extrae las dimensiones de propiedades de campaña y pone los datos a tu disposición en Cost ETL, para que los veas igual que el resto de dimensiones.

Con los datos de propiedades de campaña, puedes:

* Ver todos los cambios de oferta que ha hecho tu equipo de UA.
* Medir y analizar la eficacia de un cambio de oferta y si tuvo el efecto deseado.

Los datos de propiedades de campaña de AppsFlyer están disponibles para Meta ads y Google. En las siguientes secciones, puedes ver qué datos extrae AppsFlyer y cómo se normalizan y mapean para cada ad network.

<div id="facebook" />

<Accordion title="Meta ads">

En la siguiente tabla, puedes ver qué datos extrae AppsFlyer y cómo se estandarizan y mapean para Meta ads.

<Table>
  <thead>
    <tr>
      <th>
        Dimensión
      </th>
      <th>
        Descripción
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Objetivo de la campaña
      </td>
      <td>
        Se extrae de: [campaign.objective](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign-group/insights)
      </td>
    </tr>
    <tr>
      <td>
        Modelo de costo
      </td>
      <td>
        Se extrae de: <Anchor target="_blank" href="https://developers.facebook.com/docs/marketing-api/bidding/overview#opt">adset.optimization\_goal</Anchor>
      </td>
    </tr>
    <tr>
      <td>
        Mapeo del modelo de costo normalizado de AppsFlyer
      </td>
      <td>
        | Modelo de costo | Modelo de costo normalizado |
        | --- | --- |
        | * {"LINK_CLICKS"}<br />* {"POST_ENGAGEMENT"}<br />* REPLIES<br />* {"LANDING_PAGE_VIEWS"} | CPC |
        | * {"OFFSITE_"} CONVERSIONS<br />* {"DERIVED_EVENTS"}<br />* {"LEAD_GENERATION"} | CPA |
        | APP\_INSTALLS | CPI |
        | VALUE | ROI |
        | * REACH<br />* IMPRESSIONS<br />* SOCIAL\_IMPRESSIONS | CPM |
        | * THRUPLAY<br />* VIDEO\_VIEWS<br />* TWO\_SECOND\_CONTINUOUS\_VIDEO\_VIEWS | CPCV |
      </td>
    </tr>
    <tr>
      <td>
        Estrategia de la oferta
      </td>
      <td>
        Se extrae de: <Anchor target="_blank" href="https://developers.facebook.com/docs/marketing-api/bidding/overview/bid-strategy">adset.bid\_strategy</Anchor>

        Si no hay bid\_strategy a nivel de conjunto de anuncios: <Anchor target="_blank" href="https://developers.facebook.com/docs/marketing-api/bidding/overview/bid-strategy">campaign.bid\_strategy</Anchor>
      </td>
    </tr>
    <tr>
      <td>
        Estrategia de la oferta normalizada de AppsFlyer
      </td>
      <td>
        | Estrategia de la oferta | Estrategia de la oferta normalizada |
        | --- | --- |
        | * {"LOWEST_COST_"} {"WITHOUT_CAP"}<br />* {"COST_CAP"}<br />* {"LOWEST_COST_"} {"WITH_MIN_ROAS"} | Oferta automática |
        | TARGET\_COST | Oferta objetivo |
        | Cualquier otro valor | Desconocido |
      </td>
    </tr>
    <tr>
      <td>
        Importe de la oferta
      </td>
      <td>
        Importe de la oferta en la moneda del anunciante
      </td>
    </tr>
    <tr>
      <td>
        Importe original de la oferta
      </td>
      <td>
        Se extrae de: adset.bid\_amount
      </td>
    </tr>
  </tbody>
</Table>

</Accordion>

<div id="google" />

<Accordion title="Google">

En la siguiente tabla, puedes ver qué datos extrae AppsFlyer y cómo se estandarizan y mapean para Google.

<Table>
  <thead>
    <tr>
      <th>
        Dimensión
      </th>
      <th>
        Descripción
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Objetivo de la campaña
      </td>
      <td>
        Se extrae de: <Anchor target="_blank" href="https://developers.google.com/google-ads/api/fields/v5/campaign#campaign.advertising_channel_sub_type">campaign.advertising\_channel\_sub\_type</Anchor>

        Nota: El contenido de los siguientes campos depende del valor de channel\_sub\_type:

        * AC: APP\_CAMPAIGN o APP\_CAMPAIGN\_FOR\_ENGAGEMENT
        * No AC: cualquier otro valor de channel\_sub\_type
      </td>
    </tr>
    <tr>
      <td>
        Modelo de costo
      </td>
      <td>
        * En las campañas AC, se extrae de: <Anchor target="_blank" href="https://developers.google.com/google-ads/api/fields/v5/campaign#campaign.app_campaign_setting.bidding_strategy_goal_type">campaign.app\_campaign\_setting.bidding\_strategy\_goal\_type</Anchor>
        * En las campañas no AC, se extrae de: <Anchor target="_blank" href="https://developers.google.com/google-ads/api/fields/v5/campaign#campaign.bidding_strategy_type">campaign.bidding\_strategy\_type</Anchor>
      </td>
    </tr>
    <tr>
      <td>
        Mapeo del modelo de costo normalizado de AppsFlyer
      </td>
      <td>
        <table><thead><tr><th colspan="2">Modelo de costo</th><th>Modelo de costo normalizado</th></tr></thead><tbody><tr><td rowspan="4"> <span>AC</span><span></span><br/> </td><td><ul><li>OPTIMIZE_INSTALLS_TARGET_INSTALL_COST</li><li>OPTIMIZE_IN_APP_CONVERSIONS_TARGET_INSTALL_COST</li></ul></td><td><span>CPI</span></td></tr><tr><td><p>OPTIMIZE_IN_APP_CONVERSIONS_TARGET_CONVERSION_COST</p></td><td><span>CPA</span></td></tr><tr><td>OPTIMIZE_RETURN_ON_ADVERTISING_SPEND</td><td><span>ROI</span></td></tr><tr><td><ul><li>UNKNOWN</li><li>UNSPECIFIED</li></ul></td><td><span>Otro</span></td></tr><tr><td>Non-AC</td><td><ul><li>REACH</li><li>ENHANCED_CPC</li><li>MANUAL_CPC</li><li>PERCENT_CPC</li><li>TARGET_SPEND</li></ul></td><td><span>CPC</span></td></tr><tr><td> </td><td><ul><li>MANUAL_CPM</li><li>TARGET_CPM</li><li>TARGET_IMPRESSION_SHARE</li></ul></td><td><span>CPM</span></td></tr><tr><td> </td><td>MANUAL_CPV</td><td><span>CPCV</span></td></tr><tr><td> </td><td><ul><li>MAXIMIZE_CONVERSIONS</li><li>TARGET_CPA</li></ul></td><td><span>CPA</span></td></tr><tr><td> </td><td><ul><li>MAXIMIZE_CONVERSION_VALUE</li><li>TARGET_ROAS</li></ul></td><td><span>ROI</span></td></tr><tr><td><span> </span></td><td><ul><li>COMMISSION</li><li>PAGE_ONE_PROMOTED</li><li>TARGET_OUTRANK_SHARE</li><li>UNKNOWN</li><li>UNSPECIFIED</li></ul></td><td><span>Otro</span></td></tr></tbody></table>
      </td>
    </tr>
    <tr>
      <td>
        Estrategia de la oferta
      </td>
      <td>
        * En las campañas AC, se extrae de: <Anchor target="_blank" href="https://developers.google.com/google-ads/api/fields/v5/campaign#campaign.app_campaign_setting.bidding_strategy_goal_type">campaign.app\_campaign\_setting.bidding\_strategy\_goal\_type</Anchor>
        * En las campañas no AC, se extrae de: <Anchor target="_blank" href="https://developers.google.com/google-ads/api/fields/v5/campaign#campaign.bidding_strategy_type">campaign.bidding\_strategy\_type</Anchor>
      </td>
    </tr>
    <tr>
      <td>
        Estrategia de la oferta normalizada de AppsFlyer
      </td>
      <td>
        <table><thead><tr><th colspan="2"><font> <span>Estrategia de la oferta</span> </font></th><th><font> <span>Estrategia de la oferta normalizada</span> </font></th></tr></thead><tbody><tr><td rowspan="3"><font> <span>AC</span> </font></td><td><ul><li><font> <span>OPTIMIZE_INSTALLS_TARGET_INSTALL_COST</span> </font></li><li><font> <span>OPTIMIZE_IN_APP_CONVERSIONS_TARGET_CONVERSION_COST</span> </font></li></ul></td><td><font> <span>Oferta máxima</span> </font></td></tr><tr><td><ul><li><font> <span>OPTIMIZE_IN_APP_CONVERSIONS_TARGET_INSTALL_COST</span> </font></li><li><font> <span>OPTIMIZE_RETURN_ON_ADVERTISING_SPEND</span> </font></li></ul></td><td><font> <span>Oferta objetivo</span> </font></td></tr><tr><td><ul><li><font> <span>UNKNOWN</span> </font></li><li><font> <span>UNSPECIFIED</span> </font></li></ul></td><td><font> <span>Otro</span> </font></td></tr><tr><td rowspan="5"><font> <span>Non-AC</span> </font></td><td><ul><li><font> <span>ENHANCED_CPC</span> </font></li><li><font> <span>MANUAL_CPC</span> </font></li><li><font> <span>MANUAL_CPM</span> </font></li><li><font> <span>MANUAL_CPV</span> </font></li></ul></td><td><font> <span>Oferta manual</span> </font></td></tr><tr><td><ul><li><font> <span>MAXIMIZE_CONVERSIONS</span> </font></li><li><font> <span>MAXIMIZE_CONVERSION_VALUE</span> </font></li><li><font> <span>PAGE_ONE_PROMOTED</span> </font></li><li><font> <span>TARGET_IMPRESSION_SHARE</span> </font></li><li><font> <span>TARGET_OUTRANK_SHARE</span> </font></li><li><font> <span>TARGET_SPEND</span> </font></li></ul></td><td><font> <span>Oferta automática</span> </font></td></tr><tr><td><ul><li><font> <span>PERCENT_CPC</span> </font></li><li><font> <span>TARGET_CPA</span> </font></li><li><font> <span>TARGET_CPM</span> </font></li><li><font> <span>TARGET_ROAS</span> </font></li></ul></td><td><font> <span>Oferta objetivo</span> </font></td></tr><tr><td><ul><li><font> <span>COMMISSION</span> </font></li><li><font> <span>UNKNOWN</span> </font></li><li><font> <span>UNSPECIFIED</span> </font></li></ul></td><td><font> <span>Otro</span> </font></td></tr><tr><td><font> <span>Cualquier otro valor</span> </font></td><td><font> <span>Desconocido</span> </font></td></tr></tbody></table>
      </td>
    </tr>
    <tr>
      <td>
        Importe de la oferta
      </td>
      <td>
        Importe de la oferta en la moneda del anunciante
      </td>
    </tr>
    <tr>
      <td>
        Importe original de la oferta
      </td>
      <td>
        Se extrae de: campaign.target\_cpa.target\_cpa\_micros
      </td>
    </tr>
  </tbody>
</Table>

</Accordion>

<div id="snap" />

<Accordion title="Snap">

<Table>
  <thead>
    <tr>
      <th>
        Dimensión
      </th>
      <th>
        Descripción
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Objetivo de la campaña
      </td>
      <td>
        Se extrae de: campaign.objective
      </td>
    </tr>
    <tr>
      <td>
        Modelo de costo
      </td>
      <td>
        Se extrae de: <Anchor target="_blank" href="https://developers.snapchat.com/api/docs/#squad-optimization-goals">adsquad.optimization\_goal</Anchor>
      </td>
    </tr>
    <tr>
      <td>
        Mapeo del modelo de costo normalizado de AppsFlyer
      </td>
      <td>
        | Modelo de costo | Modelo de costo normalizado |
        | --- | --- |
        | * SWIPES<br />* STORY\_OPENS | CPC |
        | * USES<br />* {"PIXEL_ADD_TO_CART"}<br />* {"PIXEL_PURCHASE"}<br />* {"PIXEL_SIGNUP"}<br />* {"APP_ADD_TO_CART"}<br />* {"APP_PURCHASE"}<br />* {"APP_SIGNUP"} | CPA |
        | APP\_INSTALLS | CPI |
        | * IMPRESSIONS | CPM |
        | * VIDEO\_VIEWS<br />* VIDEO\_VIEWS\_15\_SEC | CPCV |
      </td>
    </tr>
    <tr>
      <td>
        Estrategia de la oferta
      </td>
      <td>
        Se extrae de: <Anchor target="_blank" href="https://developers.snapchat.com/api/docs/#bid-strategy">adsquad.bid\_strategy</Anchor>
      </td>
    </tr>
    <tr>
      <td>
        Estrategia de la oferta normalizada de AppsFlyer
      </td>
      <td>
        | Estrategia de la oferta | Estrategia de la oferta normalizada |
        | --- | --- |
        | * MIN\_ROAS<br />* AUTO\_BID | Oferta automática |
        | {"LOWEST_COST_"} {"WITH_MAX_BID"} | Oferta máxima |
        | TARGET\_COST | Oferta objetivo |
      </td>
    </tr>
    <tr>
      <td>
        Importe de la oferta
      </td>
      <td>
        Importe de la oferta en la moneda del anunciante
      </td>
    </tr>
    <tr>
      <td>
        Importe original de la oferta
      </td>
      <td>
        Se extrae de: adsquad.bid\_micro
      </td>
    </tr>
  </tbody>
</Table>

</Accordion>

<div data-zendesk-anchors="about-campaign-properties=acerca-de-las-propiedades-de-campa%C3%B1a h_01J1PX98QNCZG9Y9PRZQ4ZEEFK=acerca-de-las-propiedades-de-campa%C3%B1a h_01J1PX98QNX2T408GB2WV0RFZH=facebook h_01J1PX98QP22PPG9V84DD5WEM1=google h_01J1PXNDS4V16NQQQGMBND9PAF=snap" />
