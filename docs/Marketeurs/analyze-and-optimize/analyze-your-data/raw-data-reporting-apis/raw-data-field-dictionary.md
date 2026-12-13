---
title: Dictionnaire des champs de données brutes
metadata:
  keywords:
    - raw reports
    - facebook rawdata
    - facebook raw data
    - Developers
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-rona-einat
    - Marketers
    - Raw Reports
  created_at: '2016-03-10T14:37:44Z'
  edited_at: '2023-11-22T17:40:33Z'
  id: 208387843
  locale: fr
  section: Raw data reporting/APIs
  section_id: 6550930711057
  url: https://support.appsflyer.com/hc/fr/articles/208387843
---
> **En bref** : le dictionnaire de champs de données (données brutes spécifiquement) décrit le contenu des champs. Il vous permet de comprendre ce que les champs signifient, comment ils sont formatés et quand ils sont disponibles. <Anchor target="_blank" href="/marketers/fr/docs/raw-data-reporting-overview">Rapports sur les données brutes, outils et API.</Anchor>

<div id="overview" />

## Dictionnaire des champs de données brutes

Le tableau suivant est un dictionnaire qui répertorie les champs de données brutes disponibles dans divers rapports AppsFlyer. Le tableau est régulièrement mis à jour au fur et à mesure que de nouveaux champs de données brutes sont ajoutés dans AppsFlyer.

Les colonnes du tableau du dictionnaire sont les suivantes :

* **Groupe du champ :** regroupement en fonction de l'utilisation du champ **Remarque :** Les champs du groupe de revenus publicitaires s'affichent dans les rapports de données brutes, soit sous forme de colonnes distinctes, soit en tant que valeur de l'événement. .
* **Nom du champ** :
  * Nom du champ tel qu'utilisé dans les rapports issus de la page d'exportation et l'API Pull.
  * Le signe [n] signifie qu'il y a plusieurs instances du même champ, la différence étant le numéro d'instance. Par exemple, Sub Param [n] signifie Sub Param 1, Sub Param 2, ..., Sub Param 5. La plage de n valeurs est inscrite sous la forme (n=1-5).
* **Nom de l'API :**
  * Nom du champ tel qu'il apparaît dans les rapports Data Locker et Push API.
  * Le signe [n] signifie qu'il y a plusieurs instances du même champ, la différence étant le numéro d'instance. Par exemple, Sub Param [n] signifie Sub Param 1, Sub Param 2, ..., Sub Param 5. La plage de n valeurs est inscrite sous la forme (n=1-5).
* **Source** : l'emplacement de la source d'origine du contenu du champ, par exemple :
  * **Lien** : liens d'attribution (consulter <Anchor target="_blank" href="/marketers/fr/docs/about-link-structure-and-parameters">Structure et paramètres des liens d'attribution AppsFlyer</Anchor>) ou par l'API des SRN le cas échéant.
  * **SDK**: collecté par le SDK dans l'app.
  * **AF** : généré par AppsFlyer.
  * et bien plus encore.
* **Description**
  * Certains champs ont des significations différentes en fonction du contexte de l'événement, par exemple une UA ou une campagne de retargeting.
* **Format :** type et longueur du champ.
  * **Chaîne** : la longueur maximale de la chaîne. En général nous ne limitons pas la longueur des champs à réception des données, mais les données peuvent être tronquées par la suite. **Veuillez ne pas dépasser la longueur de champ spécifiée.**
  * **Date Heure :**
    * Chaîne au format, `aaaa-mm-jj hh:mm:ss`. Exemple : `2019-09-17 00:09:25` Le fuseau horaire utilisé pour afficher les données dépend de l'outil qui transporte des données, voir ci-dessous :
      * Page des données d'exportation : fuseau horaire sélectionné par l'app.
      * API Push : les champs horaires proposent l'option *selected\_time\_zone* qui induit un fuseau horaire spécifique à l'app et qui n'est pas en UTC.
      * API Mater : la valeur par défaut est le fuseau horaire sélectionnable par l'app.
      * Data Locker : UTC
    * Les champs de date dans les fichiers CSV sont au format aaaa-mm-jj. Lorsque vous ouvrez un fichier CSV dans Excel, les champs de date sont formatés en fonction des paramètres de date et d'heure de votre ordinateur. Assurez-vous de sélectionner le format de date approprié dans [Excel.](https://support.office.com/en-us/article/format-a-date-the-way-you-want-8e10019e-d5d8-47a1-ba95-db95123d273e#ID0EAACAAA=Windows) Pour afficher la valeur non formatée, ouvrez le fichier à l'aide d'un éditeur.
    * API push :
      * Pour les champs horodatés en UTC : format `aaaa-mm-jj hh:mm:ss.sss`.Exemple : `2019-09-17 00:09:25.123`
      * Pour les champs horodateur dans le fuseau horaire sélectionné : format `aaaa-mm-jj hh:mm:ss.sss±th:tm`. Exemple : `2019-01-20 04:51:16.000+0000`
  * **Enum n char** : les champs Enum ne peuvent contenir que des valeurs spécifiques. Par exemple, la devise de coût a 3 caractères et peut contenir que les codes de devise spécifiés
  * **Enum 5 char boolean :** la valeur du champ peut être `TRUE` ou `FALSE`

<div id="pba-event::c1d28dd1" />

<div id="device-info::x8471310d" />

<div id="attribution::32f28e6f" />

<div id="xapp" />

<div id="attribution::a543f19e" />

<div id="time::tzcc0001" />

<div id="time::tzc00001" />

<div id="protect360::c64c1afb" />

<div id="protect360::d46f7957" />

<div id="protect360::3b89b7c1" />

<div id="attribution::x9fdff16d" />

<div id="attribution::subp5" />

<div id="attribution::subp4" />

<div id="attribution::ef045054" />

<div id="attribution::b75cae23" />

<div id="device-location::stc00001" />

<div id="attribution::b09cbd8f" />

<div id="attribution::xe9b53459" />

<div id="monetary::rvo00001" />

<div id="monetary::nrusd" />

<div id="monetary::nrvcust" />

<div id="monetary::1248941c" />

<div id="monetary::cf660373" />

<div id="device-info::195c85df" />

<div id="product-line::d5e0225b" />

<div id="product-line" />

<div id="device-info::bbda346b" />

<div id="device-info::3d0f4698" />

<div id="app::1f608704" />

<div id="device-info::ovc00001" />

<div id="attribution::rlw00001" />

<div id="attribution::owu00001" />

<div id="attribution::929e716c" />

<div id="attribution::41d00e54" />

<div id="attribution::80f36786" />

<div id="attribution::x9dd48973" />

<div id="protect360::1e7f166b" />

<div id="event::ife00001" />

<div id="event::isa00001" />

<div id="device-location::xf8003308" />

<div id="attribution::869dd814" />

<div id="attribution::instappdl" />

<div id="attribution::6bcef26e" />

<div id="attribution::fe9e4cb0" />

<div id="device-info::e7bb2cb9" />

<div id="event::evtorder" />

<div id="time" />

<div id="event::55b76d8f" />

<div id="event::556034db" />

<div id="event::origevttime" />

<div id="event::devevttime" />

<div id="event::isattributed" />

<div id="event::isfirstevent" />

<div id="event-2" />

<div id="attribution::18bbe871" />

<div id="attribution::f7713604" />

<div id="attribution::8cea583a" />

<div id="attribution::isintegrated" />

<div id="attribution::engcat" />

<div id="attribution::8aab1f4d" />

<div id="lifetime-value-events" />

<div id="device-location::dmac0001" />

<div id="protect360::detstate" />

<div id="device-info::40b02bb7" />

<div id="monetary::rco00001" />

<div id="monetary" />

<div id="device-location::ccc00001" />

<div id="attribution::x5647f309" />

<div id="attribution::x8733a05b" />

<div id="attribution::x8c179e3b" />

<div id="attribution::942d31ab" />

<div id="attribution::afacec40" />

<div id="attribution::860c6c0d-2" />

<div id="device-location::11aea02f" />

<div id="attribution::civ00001" />

<div id="attribution::cit00001" />

<div id="device-location::ctc00001" />

<div id="attribution::760ee8ed" />

<div id="attribution::x1d1e08b5" />

<div id="attribution::76ae00fe" />

<div id="attribution::d8d5132b" />

<div id="attribution::64d77c36" />

<div id="attribution::x274e74d5" />

<div id="attribution::f8b1a2e" />

<div id="attribution::x75430560" />

<div id="device-info::63466612" />

<div id="device-info::5aed5231" />

<div id="device-info::b482a05" />

<div id="app::avc00001" />

<div id="attribution::b4bcbe76" />

<div id="attribution::fbb2666c" />

<div id="attribution::ba8e1da9" />

<div id="attribution::x9067a60e" />

<div id="iapsubscription::a49872e9" />

<div id="iapsubscription::a56bb9e9" />

<div id="attribution::4c444ee7" />

<div id="attribution::reqloopback" />

<div id="attribution::be9cb893" />

<div id="attribution::929faa8" />

<div id="device-info-advertising-id" />

<div id="attribution::f348c026" />

<div id="attribution::x5209dd66" />

<div id="attribution::9964905a" />

<div id="attribution::x9b2f9ab6" />

<div id="device-info::ce4bb08e" />

<div id="attribution::x5954755967" />

<div id="ad-revenue::e2b62d09" />

<div id="ad-revenue::a77b252f" />

<div id="device-info::e7dfb109" />

<div id="attribution::ce2d519c" />

<div id="xattribution" />

<div id="attribution::b19119e4" />

<div id="attribution::xde448d77" />

<div id="field-dictionary" />

<div id="tip" />

> 👍 **Astuce**
>
> * Pour trier le tableau, cliquez sur le nom d'une colonne.
> * <Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vRDdd2FKVQ0eISEwGVYyTeF4JD0rlOLnrepz8Nf1R3Kc6o7AESDwXQLOuSB41xN6wIuhmIFlb5b9Gvp/pub?output=xlsx">Vous pouvez également télécharger le tableau</Anchor>.
> * Le fichier CSV téléchargé contient des champs en plus de ceux mentionnés ci-dessus :
>   * **Fait partie du schéma principal du rapport AppsFlyer** :
>     * La majorité des rapports AppsFlyer sont construits à partir du même schéma et contiennent les mêmes champs.
>     * Certains champs peuvent être remplis avec des valeurs nulles ou vides, selon le rapport et en fonction de la collecte des données (auprès de réseaux publicitaires, d'annonceurs, de plateformes d'appareils, etc.).
>     * Lors de la configuration de vos systèmes de BI, il est préférable de configurer tous les champs principaux du schéma AppsFlyer, même si un rapport donné les renvoie toujours comme des valeurs nulles ou vides. Cela vous permet d'ingérer facilement les données dès qu'elles sont disponibles.
>     * Si un champ ne fait pas partie du schéma principal des rapports AppsFlyer, il uniquement présent dans des rapports spécifiques. Par exemple, les rapports SKAN.
>   * **Méthode de livraison du rapport** : indique si un champ donné est disponible via Push API, Export data/Pull API et Data Locker. **Remarque** : Même si un champ fait partie du schéma principal des rapports AppsFlyer, il peut ne pas faire partie des rapports fournis par une méthode spécifique. Par exemple, le champ du placement fait partie du schéma principal d'AppsFlyer, mais il ne s'affiche que dans les rapports fournis via Data Locker, API Pull ou la page d'exportation de données, et non via API Push.

| Groupe du champ | Nom du champ | Nom de l'API | Source | Description | Format |
| --- | --- | --- | --- | --- | --- |
| <span id="attribution"></span>Attribution | Publicité | af\_ad | Lien | Nom de la publicité | Chaîne 100 |
| <span id="skan"></span>SKAN | Identifiant de publicité | {"ad_network"}  <br />{"_ad_id"} | Réseau publicitaire | Identifiant de publicité | Chaîne |
| <span id="attribution::de448d77"></span>Attribution | Identifiant de publicité | af\_ad\_id | Lien | Identifiant de publicité | Chaîne 24 |
| <span id="skan::2fb2335a"></span>SKAN | Nom de la publicité | {"ad_network"}  <br />{"_ad_name"} | Réseau publicitaire | Nom de la publicité | Chaîne |
| <span id="skan::70c7a914"></span>SKAN | ID du réseau publicitaire | {"skad_ad"}  <br />{"_network_id"} | iOS | ID du réseau publicitaire auquel le postback a été envoyé | Chaîne |
| <span id="skan::5a2fa279"></span>SKAN | Nom du réseau publicitaire | {"ad_network"}  <br />{"_name"} | Réseau publicitaire | <ul><li>Nom du réseau publicitaire communiqué par le réseau publicitaire à AppsFlyer.</li><li>Si ce champ est vide, c'est que le réseau publicitaire ne l'a pas rempli ou n'a pas pu le remplir.</li><li>Vous pouvez corriger le nom du réseau publicitaire en utilisant skad\_ad\_network\_id. Pour ce faire, utilisez <Anchor target="_blank" href="/marketers/fr/docs/skan-integrated-partners-list#apple-skadnetwork-ids-of-ad-networks">ce tableau</Anchor>.</li></ul> | Chaîne |
| <span id="skan::39724216"></span>SKAN | ID de l'app source du réseau publicitaire | ad\_network\_source\_app\_id | Réseau publicitaire | ID de l'application de l'éditeur communiqué par le réseau publicitaire. Utilisé pour réconcilier les coûts ; rapporté par le réseau publicitaire. L'application de l'éditeur fournit la base de ces données. | Chaîne |
| <span id="skan::11414be7"></span>SKAN | Horodatage du réseau publicitaire | {"ad_network"}  <br />{"_timestamp"} | Réseau publicitaire | <ul><li>Heure à laquelle le postback a été reçu par le réseau publicitaire.</li><li>Dans le cas de Google Ads, ce champ n'est pas renseigné.</li></ul> | Horodatage |
| <span id="attribution::7ea87d9e"></span>Attribution | Placement des publicités | ad\_placement | Lien | Renseigné pour le placement publicitaire CTV | Chaîne 64 |
| <span id="attribution::59547559"></span>Attribution | Type de publicité | af\_ad\_type | Lien | Exemple : bannière, pied de page | Chaîne 24 |
| <span id="ad-revenue"></span>Revenus publicitaires | Unité publicitaire | ad\_unit | API de revenu publicitaire | Nom du segment publicitaire des revenus publicitaires lorsque des tests A/B sont effectués | Chaîne 1024 |
| <span id="attribution::5209dd66"></span>Attribution | Ensemble de publicités | af\_adset | Lien | Nom d'adset, identifiant d'un groupe contenant une ou plusieurs publicités | Chaîne 100 |
| <span id="skan::5dca70a1"></span>SKAN | Identifiant de l'ensemble de publicités | {"ad_network"}  <br />{"_adset_id"} | Réseau publicitaire | Identifiant de l'ensemble de publicités | Chaîne |
| <span id="attribution::9b2f9ab6"></span>Attribution | Identifiant de l'ensemble de publicités | af\_adset\_id | Lien | ID d'adset, identifiant d'un groupe contenant une ou plusieurs publicités | Chaîne 24 |
| <span id="skan::d952fce5"></span>SKAN | Nom d'adset | {"ad_network"}  <br />{"_adset_name"} | Réseau publicitaire | Nom d'adset | Chaîne |
| <span id="device-info"></span>Infos appareil | ID publicitaire pour les appareils Android | advertising\_id | SDK | <ul><li>ID d'appareil réinitialisable par l'utilisateur, également nommé GAID.</li><li>Pour CTV, il s'agit de l'ID CTV, par exemple RIDA ou VIDA.</li></ul> | Chaîne 40 |
| <span id="skan::1e316e1d"></span>SKAN | Indicateur d'attribution AF | {"af_attribution"}  <br />{"_flag"} | AF | Lorsque la fonctionnalité <Anchor target="_blank" href="/marketers/fr/docs/skan-modeled-data#null-conversion-values">SSOT (Source Unique de Vérité)</Anchor> est activée : si TRUE, l'installation a été attribuée à la fois par AppsFlyer et SKAN. Si FALSE, l'installation n'a pas été attribuée par AppsFlyer. Si la valeur skad\_conversion\_value est nulle, l'indicateur est soit true, soit false (en fonction de <Anchor target="_blank" href="/marketers/fr/docs/skan-modeled-data#null-conversion-values">la modélisation</Anchor>). | Booléen |
| <span id="device-info::a9ae30bc"></span>Infos appareil | ID Amazon Fire | amazon\_aid | SDK | ID publicitaire réinitialisable par l'utilisateur présent sur les appareils Amazon. | Chaîne 100 |
| <span id="skan::85b51b68"></span>SKAN | Événement ambigu | {"skad_ambiguous"}  <br />{"_event"} | AF | Si la réponse est true, le postback iOS a été reçu au cours des 72 premières heures après qu'un annonceur a modifié les paramètres SKAN dans le tableau de bord.  <br />En raison des différents chronomètres utilisés par SKAN, AppsFlyer ne peut pas cartographier l'événement avec précision. | Booléen |
| <span id="device-info::3a055021"></span>Infos appareil | ID Android | android\_id | SDK | ID d'appareil permanent | Chaîne 20 |
| <span id="app"></span>Téléchargement | ID d'app | app\_id | SDK | Identifiant d'app unique propre à Appsflyer. Exemple :<ul><li>iOS : id123456789</li><li>Android : com.appsflyer.referrersender</li></ul> | iOS : chaîne 12  <br />Android : chaîne 100 |
| <span id="skan::89c88e44"></span>SKAN | ID d'app | skad\_app\_id | iOS | ID d'app | Chaîne |
| <span id="app::38720e5d"></span>Téléchargement | Nom de l'app | app\_name | SDK | Défini par l'annonceur | Chaîne 100 |
| <span id="app::5a1697f1"></span>Téléchargement | Type d'app | app\_type | Clip d'app | Valeurs : app\_clip, full\_app | Chaîne |
| <span id="app::f992fbe9"></span>Téléchargement | Version de l'app | app\_version | SDK | Défini par l'annonceur | 8 car. max. |
| <span id="device-info::98b3ecc7"></span>Infos appareil | ID AppsFlyer | appsflyer\_id | SDK | <ul><li>Un ID unique généré par le SDK lorsque l'app est installée sur un appareil. L'ID permet d'attribuer les événements in-app dans les flux LTV, de récupérer les données de conversion et d'affilier les événements in-app.</li><li>Un nouvel ID est généré si l'app est supprimée puis réinstallée. La restauration de l'app à partir d'une sauvegarde iCloud n'est pas considérée comme une installation.</li><li>Pour le CTV, ce champ est rempli avec le custom\_device\_id (l'identifiant de l'appareil géré par l'annonceur).</li></ul> | iOS : chaîne 24  <br />Android : chaîne 33 |
| <span id="device-info::dd85d811"></span>Infos appareil | ATT | att | SDK | <ul><li>ATT (ou att\_status) est disponible sous iOS 14 et +, et est renseigné par les valeurs suivantes : renvoyé par <Anchor target="_blank" href="https://developer.apple.com/documentation/apptrackingtransparency/attrackingmanager/authorizationstatus/">ATTrackingManager</Anchor>, envoyé par S2S, déterminé par AppsFlyer.</li><li><Anchor target="_blank" href="/marketers/fr/docs/att-implications-ios-14-and-deprecation-of-lat">Les valeurs</Anchor> ATT sont les suivantes : not\_determined, restricted, denied, authorized, af\_unknown, af\_authorized, af\_unavailable.</li></ul> | Chaîne 20 |
| <span id="attribution::46498f6f"></span>Attribution | Temps de touch attribué | {"attributed_touch"}  <br />{"_time"} | AF | <ul><li>UA : heure du touch que nous avons attribué.</li><li>Retargeting : heure de l'engagement que nous avons attribué.</li></ul> | Date Heure |
| <span id="attribution::65deebe6"></span>Attribution | Type de touche d'attribution | {"attributed_touch"}  <br />{"_type"} | AF | <ul><li>UA : valeurs possibles = clic/impression/préinstallé</li><li>Retargeting : clic, impression</li></ul> | Enum 10 car max |
| <span id="attribution::acbd5bea"></span>Attribution | Fenêtre d'attribution rétrospective | {"af_attribution"}  <br />{"_lookback"} | Lien | <ul><li>Période maximale durant laquelle une installation peut être attribuée à une publicité donnée.</li><li>UA : pour l'attribution de clics, définissez le paramètre du lien d'attribution sur af\_click\_lookback.</li><li>Retargeting : défini dans les paramètres de l'app pour la <Anchor target="_blank" href="/marketers/fr/docs/set-up-re-attribution-window#setting-the-re-attribution-window">fenêtre rétrospective post-clic de retargeting.</Anchor></li></ul> | 3 car. max. |
| <span id="skan::95b0801d"></span>SKAN | Signature d'attribution | {"skad_attribution"}  <br />{"_signature"} | iOS | Signature ajoutée par le réseau publicitaire aux postbacks SKAN | Chaîne |
| <span id="protect360"></span>Protect360 | Motif bloqué | blocked\_reason | AF | Protect360 : la raison pour laquelle l'installation est bloquée. Exemple : install\_hijacking, bots | Chaîne 100 |
| <span id="protect360::e47c57b1"></span>Protect360 | Règle du motif de blocage (obsolète) | {"blocked_reason"}  <br />{"_rule"} | AF | Obsolète | Chaîne 100 |
| <span id="protect360::ecb2f1e5"></span>Protect360 | Valeur du motif bloqué | {"blocked_reason"}  <br />{"_value"} | AF | Protect360 : informations supplémentaires concernant le blocage. Exemple : ID de site, nom(s) de la règle de validation | Chaîne 100 |
| <span id="protect360::e5842829"></span>Protect360 | Sous-motif bloqué | {"blocked_sub"}  <br />{"_reason"} | AF | Protect360 : sous-motif particulier du blocage d'une installation. Exemple : motif = install\_hijacking. Sous-motif : referer hijack, CTIT\_anomalies, validation\_rules | Chaîne 100 |
| <span id="app::d66d86c7"></span>Téléchargement | ID de groupe | bundle\_id | SDK | <ul><li><Anchor target="_blank" href="https://developer.apple.com/documentation/appstoreconnectapi/bundle_ids">iOS : identification permettant de faire correspondre une seule app ou un groupe d'apps dans iOS (voir</Anchor> <Anchor target="_blank" href="https://developer.apple.com/documentation/appstoreconnectapi/bundle_ids">ID de groupe des développeurs Apple</Anchor>)</li><li>Android : ID d'app</li><li>Remarque : ce champ ne concerne pas la PBA AppsFlyer.</li></ul> | Chaîne 100 |
| <span id="skan::ccaf995e"></span>SKAN | Campagne | {"ad_network"}  <br />{"_campaign"}  <br />{"_name"} | Réseau publicitaire | Nom de la campagne communiqué par le réseau publicitaire à AppsFlyer. | Chaîne |
| <span id="attribution::274e74d5"></span>Attribution | Campagne | campagne | Lien | Nom de la campagne | Chaîne 100 |
| <span id="skan::6f93cee6"></span>SKAN | Identifiant de la campagne | {"ad_network"}  <br />{"_campaign_id"} | Réseau publicitaire | ID de campagne communiqué par le réseau publicitaire à AppsFlyer. | Chaîne |
| <span id="attribution::75430560"></span>Attribution | Identifiant de la campagne | af\_c\_id | Lien | Identifiant de la campagne | Chaîne |
| <span id="skan::9c8a097a"></span>SKAN | Identifiant de la campagne | {"skad_campaign"}  <br />{"_id"} | iOS | ID de la campagne utilisé pour publier la publicité. Plage de valeurs : 0-100 | Entier |
| <span id="attribution::1ce994b8"></span>Attribution | Type de campagne | campaign\_type | AF | Source qui amène l'utilisateur :<ul><li>UA</li><li>Trafic</li><li>Retargeting</li><li>Inconnue (1)</li></ul>(1) Événements in-app/sessions non attribués à une source média. Les données sont supprimées à la suite d'une demande relative à la politique de protection de la vie privée ou du RGPD. | Chaîne |
| <span id="device-info::5ba059c9"></span>Infos appareil | carrier | carrier | SDK | Le nom de l'opérateur fourni par Android à l'aide de <Anchor target="_blank" href="https://developer.android.com/reference/android/telephony/TelephonyManager#getSimCarrierIdName()">getSimCarrierIdName()</Anchor>. Voir également <Anchor target="_blank" href="https://android.googlesource.com/platform/packages/providers/TelephonyProvider/+/master/assets/carrier_list.textpb">mappage d'opérateur</Anchor>. | Chaîne 50 |
| <span id="skan::5fe116d5"></span>SKAN | Canal | {"ad_network"}  <br />{"_channel"} | Réseau publicitaire | Le champ est ajouté aux rapports mais n'est pas nécessairement rempli | Chaîne |
| <span id="attribution::1d1e08b5"></span>Attribution | Canal | af\_channel | Lien | Canal de la source média. Exemple : YouTube pour Google, Instagram pour Meta ads | Chaîne Enum dynamique 20 |
| <span id="device-location"></span>Localisation de l'appareil | city | city | AF | La localisation de l'utilisateur la plus précise basée sur l'adresse IP de son appareil. La valeur comprend normalement un nom de ville, mais parfois également le quartier pour une meilleure précision. | Chaîne 100 |
| <span id="skan::275a8850"></span>SKAN | Valeur de conversion approximative | {"skad_coarse"}  <br />{"_conversion"}  <br />{"_value"} | iOS | <ul><li>La valeur peut être faible, moyenne ou élevée.</li><li>Pour SKAN 3, la valeur est nulle.</li></ul> | Chaîne |
| <span id="attribution::860c6c0d"></span>Attribution | Campagne du contributeur[n] | contributor[n]  <br />\_campaign  <br />(n=1-3) | AF | Campagne du contributeur | Chaîne 100 |
| <span id="attribution::daff87fa"></span>Attribution | Type de correspondance du contributeur[n] | contributor[n]  <br />\_match\_type  <br />(n=1-3) | AF | Les valeurs possibles sont les mêmes que le type de matching. | Chaîne 50 |
| <span id="attribution::78fcf7ca"></span>Attribution | Source média du contributeur[n] | contributor[n]  <br />\_media\_source  <br />(n=1-3) | AF | Source média du contributeur | Chaîne 50 |
| <span id="attribution::f1c497c7"></span>Attribution | Partenaire du contributeur[n] | contributor[n]  <br />\_af\_prt  <br />(n=1-3) | AF | Agence ou PMD - toujours converti(e) en minuscules | Chaîne 50 |
| <span id="attribution::d7d270cf"></span>Attribution | Heure de touch du contributeur[n] | contributor[n]  <br />\_touch\_time  <br />(n=1-3) | AF | Heure de touch du contributeur | Date Heure |
| <span id="attribution::43d06f64"></span>Attribution | Type de touch du contributeur[n] | contributor[n]  <br />\_touch\_type  <br />(n=1-3) | AF | Valeurs possibles : clic/impression | Enum 10 car max |
| <span id="attribution::40c20c30"></span>Attribution | Types de conversion | conversion\_type | AF | Le type de conversion :<ul><li>sans rapport</li><li>Réinstallation (1)</li><li>Réengagement</li><li>Inconnu (2)</li></ul>(1) Si conversion\_type= reinstall et campaign\_type=retargeting est équivalent à retargeting\_conversion\_type=re-attribution<br /><br />(2) Événements in-app/sessions non attribués à une source média. | Chaîne |
| <span id="skan::41d3b405"></span>SKAN | Valeur de conversion | {"skad_conversion"}  <br />{"_value"} | iOS | <ul><li>Valeur de conversion rapportée par iOS. Plage de valeurs : 0-63</li><li>Si null, iOS n'a pas rempli le champ.</li></ul> | Entier |
| <span id="attribution::8c179e3b"></span>Attribution | Devise des coûts | af\_cost\_currency | Lien | <Anchor target="_blank" href="http://www.xe.com/symbols.php#section1">Code de devise à 3 lettres (USD, EUR) qui suit la norme ISO-4217 .</Anchor> <Anchor target="_blank" href="http://www.xe.com/symbols.php#section1">La valeur par défaut</Anchor> est USD. | Chaîne 3 caractères |
| <span id="attribution::8733a05b"></span>Attribution | Modèle de coût | af\_cost\_model | Lien | Modèle de coût rapporté sur le lien d'attribution. CPC/CPI/CPM/Autre. Tous les coûts sont actuellement calculés selon l'IPC, quelle que soit cette valeur | Chaîne 20 |
| <span id="attribution::5647f309"></span>Attribution | Valeur des coûts | af\_cost\_value | Lien | Montant en devise de coût. 4 chiffres maximum après la virgule. Exemple : 320,5095 | Chaîne 20 |
| <span id="device-location::4a3ca194"></span>Localisation de l'appareil | Code pays | country\_code | AF | <ul><li>Code pays utilisant <Anchor target="_blank" href="https://www.iso.org/iso-3166-country-codes.html">ISO 3166 (alpha-2)</Anchor> Exemple : US, CN.</li><li>Le code implémenté pour le Royaume-Uni est UK et non pas GB.</li></ul> | Enum chaîne 2 |
| <span id="skan::5125d426"></span>SKAN | Créatif | {"ad_network"}  <br />{"_creative"} | Réseau publicitaire | <ul><li>La valeur est basée sur l'enrichissement des données reçues du réseau publicitaire.</li><li>Pour SKAN 3, la valeur est nulle.</li></ul> | Chaîne |
| <span id="subscription"></span>Abonnement | CUID | af\_cuids | Connecteur SDK d'achat AppsFlyer | <ul><li>Dans le cadre de l'ARS, ce paramètre contient un tableau avec tous les CUID.</li><li>Le tableau des CUID s'affiche indépendamment des ID des appareils. Ainsi, les mêmes CUID peuvent s'afficher pour plus d'un numéro d'identification d'appareil.</li></ul> |  |
| <span id="attribution::36c62977"></span>Attribution | Données personnalisées | custom\_data | SDK | Données définies par l'annonceur dans le SDK ou via S2S, et généralement utilisées pour l'intégration avec des tiers, Audiences, etc. Voir <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#setadditionaldata">Android</Anchor> et <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#setadditionaldata">iOS</Anchor> | Chaîne 1024 |
| <span id="attribution::dc3d05d"></span>Attribution | Dimension personnalisée | <Anchor target="_blank" href="/marketers/fr/docs/customer-user-id-field-cuid">custom  <br />\_dimension</Anchor> | SDK | Prévu pour une future utilisation AppsFlyer | Chaîne |
| <span id="device-info::8be2aaee"></span>Infos appareil | ID utilisateur  <br />du client | customer  <br />\_user\_id | SDK | Un ID d'utilisateur d'app unique, défini par le propriétaire de l'app. | Chaîne 100 |
| <span id="device-info::ed856308"></span>Infos appareil | URL de deep link | deeplink\_url | SDK | Le chemin vers une activité interne à l'app à laquelle les utilisateurs sont deep linkés. Vous pouvez l'utiliser pour le deep linking et le deep link différé.Ce champ contient la valeur af\_dp du lien d'attribution | Chaîne 1024 |
| <span id="protect360::8cb25250"></span>Protect360 | Date de détection | detection\_date | AF | Date où la fraude post attribution a été détectée. | Chaîne 100 |
| <span id="device-info::1fd8f0c4"></span>Infos appareil | Catégorie de l'appareil | device\_category | SDK | Les valeurs possibles comprennent : téléphone, tablette, autre | Chaîne 20 |
| <span id="device-info::dfd9504e"></span>Infos appareil | Heure de téléchargement de l'appareil | {"device_download"}  <br />{"_time"} | SDK | Heure de fin du téléchargement de l'app basée sur l'horloge de l'appareil <Anchor target="_blank" href="https://developer.android.com/reference/android/content/pm/PackageInfo#firstInstallTime">Android</Anchor>/<Anchor target="_blank" href="https://developer.apple.com/documentation/foundation/nsfilecreationdate?language=occ">iOS</Anchor> et convertie au format UTC. La valeur est toujours affichée en heure UTC.  <br />Format : aaaa-mm-jj hh:mm:ss.sss | Date Heure |
| <span id="device-info::4a5568db"></span>Infos appareil | Type d'ID d'appareil | device\_id\_type | SDK | Renseigné pour le CTV avec le type d'ID de la plateforme CTV. Par exemple, RIDA pour Roku. | Enum 4 |
| <span id="device-info::716c46bf"></span>Infos appareil | Modèle d'appareil | device\_model | SDK | Le nom du modèle commercial de l'appareil. Exemple : xiaomi::Redmior iPhone7 | Chaîne 100 |
| <span id="device-info::2be6278"></span>Infos appareil | Type d'appareil | device\_type | SDK | <ul><li>Le nom de modèle commercial de l'appareil.</li><li>[Depuis le 2 février 2022, ce champ n'est plus renseigné.]</li><li>Au lieu de ce champ, utilisez le modèle d'appareil renseigné de manière similaire.</li><li>Exemple :<ul><li>Modèle d'appareil : xiaomi::Redmi Note 8</li><li>Type d'appareil : xiaomi-Redmi Note 8</li><li>Modèle d'appareil : iPhone7</li><li>Type d'appareil : iPhone 7</li></ul></li></ul> | Chaîne 100 |
| <span id="skan::accd42a5"></span>SKAN | A gagné | skad\_did\_win | iOS | <ul><li>Utilisé pour distinguer les campagnes <Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/skadnetwork_release_notes/skadnetwork_version_3_0_release_notes">qui contribuent à l'installation</Anchor> ou auxquelles l'installation est attribuée.</li><li>Si true, la campagne est attribuée à l'installation.</li><li>Si false, la campagne est reconnue comme contribuant à l'installation, mais elle n'est incluse dans aucun tableau de bord ni rapport SKAN.</li><li>Si null, iOS n'a pas rempli le champ en raison d'une  <Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/skadnetwork_release_notes/skadnetwork_version_3_0_release_notes">version ancienne d'iOS ou de SKAdNetwork</Anchor>.</li></ul> | Booléen |
| <span id="iapsubscription"></span>Abonnement  <br />IAP | ID de remise | af\_discount\_id | Connecteur SDK d'achat AppsFlyer | L'ID de l'offre donnée à l'utilisateur lors de l'achat initial. L'ID n'est renseigné que lorsqu'un code de réduction existe. |  |
| <span id="subscription::83d8905f"></span>Abonnement | Type de remise | af\_discount\_type | Connecteur SDK d'achat AppsFlyer | Le type de remise utilisé par l'utilisateur. Valeurs possibles :<ul><li>IOS :<ul><li>introductory</li><li>abonnement</li></ul></li><li>Android :<ul><li>intro price</li><li>one\_time\_code</li><li>vanity\_code</li></ul></li></ul> |  |
| <span id="device-location::e6a26925"></span>Localisation de l'appareil | DMA | dma | AF | Marchés ou zones géographiques désignés. Définis par la société Nielsen. Permet de déterminer l'emplacement de l'utilisateur. | Chaîne 10 |
| <span id="iapsubscription::6b5c7f1f"></span>Abonnement  <br />IAP | Environnement | af\_environment | Connecteur SDK d'achat AppsFlyer | L'environnement à partir duquel les données sont transmises, production ou sandbox |  |
| <span id="event"></span>Événement | Heure de l'événement | event\_time | Postback | Horaire de l'événement arrondi à l'heure la plus proche | Date Heure |
| <span id="event::13df6252"></span>Événement | Nom de l'événement | event\_name | AF/SDK | <ul><li>Le type d'événement d'attribution ou le nom de l'événement in-app envoyé par l'app. Exemples de types d'événements d'attribution : installation, réengagement, etc.</li><li>Dans Data Locker, dans le cadre des rapports de retargeting, le nom de l'événement est défini comme suit : retargeting signifie réengagement, et installation signifie réattribution. Pour les rapports SKAN, le nom de l'événement in-app est celui configuré dans AppsFlyer.</li><li>Pour le rapport SKAN SRN, il s'agit du nom de l'événement in-app tel que configuré dans Meta ads.</li></ul> | Chaîne 100 |
| <span id="event::2f7f426"></span>Événement | Revenu des évènements | event\_revenue | SDK | <ul><li>La valeur des revenus selon la devise des revenus d'événements.</li><li>Les montants inférieurs à -10 000 $ et supérieurs à +10 000 $ (ou équivalent) sont affichés dans les rapports de données brutes mais pas dans les rapports agrégés.</li></ul> | Chaîne 20 |
| <span id="skan::eb2c0d57"></span>SKAN | Revenu des évènements | event\_revenue | AF | Formule : [somme des valeurs de l'événement spécifique en USD]/[nombre d'événements survenus un jour donné]. | Float |
| <span id="event::78cfad98"></span>Événement | Devise du revenu des évènements | {"event_revenue"}  <br />{"_currency"} | SDK | Le code de la devise du revenu d'évènement rapporté par le SDK. | Chaîne 20 |
| <span id="event::6b26cc93"></span>Événement | Revenus de l'événement dans la devise sélectionnée | {"event_revenue"}  <br />{"_xxx"} |  | <ul><li>Le montant du revenu. La devise dépendra de l'outil de reporting utilisé.</li><li>Préféré ou sélectionné induit la devise spécifique à l'app qui a été définie dans ses paramètres.</li><li>Data Locker : toujours en USD</li><li>Page d'exportation : devise sélectionnée</li><li>API Pull sélectionnable : soit USD soit sélectionné à l'aide de &currency=preferred.</li><li>API Push : contient toujours les deux champs, USD et devise sélectionnée</li></ul> | Chaîne 20 |
| <span id="event::f6999087"></span>Événement | Revenu de l'évènement en USD | {"event_revenue"}  <br />{"_usd"}* | AF | <ul><li>Le montant du revenu. La devise dépendra de l'outil de reporting utilisé.</li><li>Préféré ou sélectionné induit la devise spécifique à l'app qui a été définie dans ses paramètres.</li><li>Data Locker : toujours en USD</li><li>Page d'exportation : devise sélectionnée</li><li>API Pull sélectionnable : soit USD soit sélectionné à l'aide de &currency=preferred.</li><li>API Push : contient toujours les deux champs, USD et devise sélectionnée</li></ul> | Chaîne 20 |
| <span id="attribution::eb80c5ea"></span>Attribution | Source de l'évènement | event\_source | AF | Soit SDK soit S2S | Enum 3 car max |
| <span id="event::b3d24688"></span>Événement | Heure de l'évènement | event\_time | SDK | Heure à laquelle l'événement a eu lieu | Date Heure |
| <span id="event::94d6064c"></span>Événement | Type d'événement | event\_type | AF/SDK | Le type d'événement d'attribution. Exemples de types d'événements d'attribution : installation, réengagement, etc. | Chaîne 100 |
| <span id="pba-event"></span>Événement PBA | URL de l'événement | event\_url | SDK Web | URL de la page web où l'événement s'est produit (équivaut à l'URL d'origine dans les visites de sites web) | Chaîne |
| <span id="event::819be544"></span>Événement | Valeur de l'événement | event\_value | SDK | Contenu détaillé de l'événement envoyé par le SDK. Remarque: veillez à ne pas envoyer plus de 1000 caractères car ils risquent d'être tronqués. | Chaîne 1000 |
| <span id="skan::b328108"></span>SKAN | Valeur de l'événement | event\_value | S2S | <ul><li>Valeur par défaut : null</li><li>Contient une chaîne définie par les applications utilisant un décodage personnalisé ou l'envoi d'événements par <Anchor target="_blank" href="/marketers/fr/docs/server-to-server-events-api-for-mobile-s2s-mobile">S2S</Anchor>.</li><li>Les annonceurs consomment ces données dans leurs systèmes. AppsFlyer n'utilise pas cette fonctionnalité.</li></ul> | Chaîne (JSON) |
| <span id="skan::15ab0ab2"></span>SKAN | Type de fidélité | fidelity\_type |  | <ul><li><Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/receiving_ad_attributions">Différencie les options de</Anchor> <Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/receiving_ad_attributions">présentation de la publicité</Anchor> qui affectent l'attribution. Indiquées à l'aide des valeurs 0 et 1 comme suit :<ul><li>Publicités post vue (0)</li><li>Publicités rendues par StoreKit (1)</li><li>Ne pas tenir compte de la valeur du champ si la version de SKAN est antérieure à 2.2.</li></ul></li></ul> | Entier |
| <span id="skan::3b4ad54f"></span>SKAN | Type de fidélité | {"skad_fidelity"}  <br />{"_type"} | iOS | <ul><li>Différencie <Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/receiving_ad_attributions">les options de présentation des publicités</Anchor> qui affectent l'attribution. Indiqué avec les valeurs 0 et 1 comme suit :<ul><li>Publicités post vue (0)</li><li>Publicités rendues par StoreKit (1)</li><li>Ne pas tenir compte de la valeur du champ si la version de SKAN est antérieure à 2.2. Le champ est ajouté aux rapports mais n'est pas nécessairement rempli</li></ul></li></ul> | Entier |
| <span id="protect360::e2ef1cd4"></span>Protect360 | Motif de la fraude | fraud\_reason | AF | Protect360 : voir le motif du blocage | Chaîne 100 |
| <span id="protect360::f3bc9fc2"></span>Protect360 | Sous-motif de la fraude | {"fraud_sub"}  <br />{"_reason"} | AF | Protect360 : | Chaîne 100 |
| <span id="attribution::169162d3"></span>Attribution | Référent de diffusion Google Play | {"gp_broadcast"}  <br />{"_referrer"} | Google Play store | Référent de diffusion Google Play | Chaîne 1024 |
| <span id="attribution::2ad3d84b"></span>Attribution | Heure du clic Google Play | gp\_click\_time | Champ Google Play | <ul><li>Heure du chargement de la page d'app sur Google Play après avoir cliqué sur la publicité.</li><li>Source de l'heure : API Google</li><li>Disponible sur le SDK Android à partir de la version 4.8.5</li><li>Exemple : comparaison entre l'heure d' install\_time et gp\_click. Vous pouvez ainsi connaître la durée entre le moment ou l'utilisateur télécharge une app et celui ou il l'ouvre.</li></ul> | Horodatage |
| <span id="attribution::d8bdd9fe"></span>Attribution | Heure de début d'installation Google Play | gp\_install\_begin | Google Play store | <ul><li>Heure de début de l'installation</li><li>Source de l'heure : API Google</li><li>Disponible à partir du SDK Android version 4.8.5</li></ul> | Horodatage |
| <span id="attribution::67a30c47"></span>Attribution | Référent Google Play | gp\_referrer | Google Play store | <ul><li>L'URL du référent du package installé.</li><li>Disponible à partir du SDK Android version 4.8.5</li></ul> | Chaîne 1024 |
| <span id="attribution::2191a08e"></span>Attribution | Référent HTTP | http\_referrer | AF | Identifie l'adresse de la page Web dont le lien renvoie à l'URL de clic AppsFlyer. Vérifiez le référent pour savoir d'où provient la requête | Chaîne - 10 000 caractères max. |
| <span id="device-info::e0372922"></span>Infos appareil | idfa | idfa | SDK | ID publicitaire réinitialisable par l'utilisateur présent sur les appareils iOS. Si l'IDFA n'est pas disponible, il est généralement rempli de zéros. | 40 caractères max. |
| <span id="device-info::8471310d"></span>Infos appareil | IDFV | idfv | SDK | ID de prestataire fourni par iOS | 40 caractères max. |
| <span id="device-info::d4bf0a30"></span>Infos appareil | imei | imei | SDK | ID d'appareil permanent | 14 caractères max. |
| <span id="ad-revenue::5406d519"></span>Revenus publicitaires | Impressions | Impressions | API de revenu publicitaire | Nombre de fois où l'utilisateur a vu la publicité | Chaîne 1024 |
| <span id="attribution::3f60dd27"></span>Attribution | App store d'installation | install\_app\_store | SDK | La boutique Android depuis laquelle l'app a été téléchargée (<Anchor target="_blank" href="/marketers/fr/docs/set-up-multi-store-android-attribution">détails</Anchor>) | Chaîne 50 |
| <span id="skan::913c6896"></span>SKAN | Date d'installation | install\_date | iOS | Estimé par AppsFlyer sur la base de l'heure d'arrivée du postback. | Chaîne de temps |
| <span id="attribution::15b5bb86"></span>Attribution | Heure d'installation | install\_time | Postback | <ul><li>UA : premier lancement après l'installation.</li><li>Retargeting : premier lancement de l'app après le réengagement/la réattribution.</li></ul> | Date Heure |
| <span id="skan::84c4214f"></span>SKAN | Type d'installation | install\_type | iOS | Nouvelles installations | Chaîne |
| <span id="skan::576274f5"></span>SKAN | Durée | Durée | AF | Intervalles de la fenêtre d'activité. | Entier |
| <span id="device-location::f8003308"></span>Localisation de l'appareil | IP | ip | AF | <Anchor target="_blank" href="/marketers/fr/docs/determine-user-location">L'adresse IP</Anchor> est IPV4 ou IPV6. AppsFlyer utilise l'adresse pour déterminer la localisation de l'utilisateur. Si nécessaire, les annonceurs peuvent <Anchor target="_blank" href="/marketers/fr/docs/apply-ip-masking-to-user-data">masquer l'adresse IP</Anchor> des rapports et postbacks. | Chaîne |
| <span id="protect360::d8a27dfc"></span>Protect360 | Est organique | is\_organic | AF | Indique si l'événement in-app est associé ou non à une installation organique. | Chaîne 100 |
| <span id="attribution::8aef34c8"></span>Attribution | Est une attribution principale | {"is_primary"}  <br />{"_attribution"} | AF | UA: True  <br />  <br />Retargeting : au cours d'une fenêtre de réengagement, nous attribuons à la fois la source média d'origine (qui précède le réengagement) et la source média de réengagement. Pendant que l'événement se trouve dans la fenêtre de réengagement. La source média d'origine sera FALSE (pas d'attribution principale). La source média de réengagement sera TRUE.<Anchor target="_blank" href="/marketers/fr/docs/resolve-retargeting-double-attribution">Plus d'informations</Anchor> | Enum 5 car max |
| <span id="event::3177f2dd"></span>Événement | Est validé par reçu | {"is_receipt"}  <br />{"_validated"} | AF | true/false/null lors d'un déploiement dans le SDK, sinon vide | Enum 5 car max |
| <span id="attribution::e433456e"></span>Attribution | Est retargeting | is\_retargeting | Lien | <ul><li><Anchor target="_blank" href="/marketers/fr/docs/protect360-raw-data-reports#motifs-de-blocage">UA : False</Anchor></li><li><Anchor target="_blank" href="/marketers/fr/docs/protect360-raw-data-reports#motifs-de-blocage">Retargeting</Anchor>  : TRUE pour les conversions et les événements de retargeting</li></ul> | Enum 5 car boolean |
| <span id="attribution::1fb276b0"></span>Attribution | ID de mot clé | keyword\_id | Lien | ID de mot clé renvoyé par l'ad network Il s'agit de l'ID du af\_keyword. | Chaîne 100 |
| <span id="attribution::dc04765b"></span>Attribution | Type de correspondance de mots-clés | {"keyword_match"}  <br />{"_type"} | AF | <ul><li>Le type de matching des mots-clés est fourni par Google AdWords exclusivement.</li><li>Depuis le 15 février 2021, ce champ n'est plus renseigné en ce qui concerne Apple Search Ads.</li></ul> | Chaîne 100 |
| <span id="attribution::9dd48973"></span>Attribution | Mots-clés | af\_keywords | Lien | Le ou les mots utilisés par l'internaute lors de sa recherche. Tels que rapportés par le réseau publicitaire. | Chaîne 100 |
| <span id="device-info::5d72ff40"></span>Infos appareil | langue | langue | SDK | Langue (locale) signalée par l'appareil et définie par l'OS de l'appareil. Est généralement inscrit sous la forme ll-DD. ll étant la langue et DD le dialecte. Exemple : en-ZA se réfère à l'anglais parlé en Afrique du Sud. | Chaîne 20 |
| <span id="device-info::e79f7a7b"></span>Infos appareil | Limit Ad Tracking | is\_lat | SDK | Limit ad tracking (LAT) :<ul><li>iOS : le lancement du LAT iOS 14 a été rendu obsolète par Apple. Définissez le statut de confidentialité des utilisateurs à l'aide de ATT. Dans ce cas, ne prenez pas en compte is\_lat. Avant iOS 14, si true, l'IDFA n'est pas disponible et est défini sur 0.</li><li><Anchor target="_blank" href="https://developers.google.com/android/reference/com/google/android/gms/ads/identifier/AdvertisingIdClient.Info#public-constructor-summary">Android</Anchor> : si la réponse est true, l'utilisateur a refusé les publicités basées sur les centres d'intérêt. GAID ne collectera pas de données et affichera des zéros.</li></ul> | Enum 5 car boolean |
| <span id="attribution::cecc12c5"></span>Attribution | Type de correspondance | match\_type | AF | <Anchor target="_blank" href="/marketers/fr/docs/appsflyer-attribution-model#méthodes-dattribution">Type de méthode d'attribution.</Anchor> Les valeurs possibles comprennent :<ul><li>SRN</li><li>id\_matching</li><li>probabilistic</li><li>deeplink</li><li>preinstall</li><li>gp\_referrer (chaîne de référent Google Play)</li><li><Anchor target="_blank" href="/marketers/fr/docs/set-up-multi-store-android-attribution#referrer-implementation-thirdparty-android-app-stores">Référent d'App store tiers Android</Anchor></li></ul> | Chaîne 50 |
| <span id="skan::ae39e2c4"></span>SKAN | Compteur d'évènements max. | {"max_event"}  <br />{"_counter"} | AF | Pour déterminer le nombre de fois qu'un utilisateur effectue un événement in-app donné, utilisez la formule suivante : (min\_event\_counter + max\_event\_counter) / 2]. Important ! Vous devez arrondir au nombre entier le plus proche.Exemple :  <br />A. Si min = 0 et max = 1, la moyenne est de 0,5 ; l'arrondi supérieur donne un résultat de 1.  <br />B. Si min = 5 et max = 10, la moyenne est de 7,5 ; l'arrondi supérieur donne un résultat de 8. | Entier |
| <span id="skan::11f44c7e"></span>SKAN | Revenus max. | max\_revenue | AF | Les revenus sont toujours indiqués dans le champ skad\_revenue. Si vous utilisez SKAN 4 ou le mode personnalisé, l'intervalle de compartiments associé à l'événement et utilisé pour calculer skad\_revenue est défini par min\_revenue et max\_revenue. | Nombre réel |
| <span id="skan::61d427e9"></span>SKAN | Temps maximum après l'installation | {"max_time"}  <br />{"_post_install"} | AF | <ul><li>Dans la conversion personnalisée : AppsFlyer calcule le temps d'installation comme le temps d'arrivée du postback - 36h - moyenne (min\_time\_post\_install + max\_time\_post\_install). Toutefois, si VC=0, la moyenne (min\_time\_post\_install + max\_time\_post\_install) est considérée comme 0.</li><li>Dans la conversion de décodage : min\_time\_post\_install est inférieur d'une heure à la valeur définie dans le max\_time\_post\_install qui est égal à hours\_from\_install que vous avez défini dans votre conversion de décodage.</li></ul> | Entier |
| <span id="pba-attribution"></span>Attribution PBA | Canal média | media\_channel | SDK Web | Canal média attribué à la visite du site web | Chaîne |
| <span id="attribution::83b91456"></span>Attribution | Source média | media\_source | Lien | <Anchor target="_blank" href="/marketers/fr/docs/about-raw-data-identifier-restrictions#restrictions-des-sources-média">La source média attribuée à un événement</Anchor> ou <Anchor target="_blank" href="/marketers/fr/docs/about-raw-data-identifier-restrictions#restrictions-des-sources-média">soumise à restriction</Anchor> | Chaîne 50 |
| <span id="ad-revenue::63a5ea9a"></span>Revenus publicitaires | Réseau de médiation | mediation  <br />\_network | API de revenu publicitaire | Réseau de médiation de revenus publicitaires qui signale l'événement à AppsFlyer | Chaîne 1024 |
| <span id="skan::f2af60ce"></span>SKAN | Nombre d'événements min. | {"min_event"}  <br />{"_counter"} | AF | Permet de calculer le nombre de fois qu'un utilisateur effectue un événement. Pour déterminer le nombre de fois qu'un utilisateur effectue un événement in-app donné, utilisez la formule suivante : (min\_event\_counter + max\_event\_counter) / 2]. Important ! Vous devez arrondir au nombre entier le plus proche.Exemple :  <br />A. Si min = 0 et max = 1, la moyenne est de 0,5 ; l'arrondi supérieur donne un résultat de 1.  <br />B. Si min = 5 et max = 10, la moyenne est de 7,5 ; l'arrondi supérieur donne un résultat de 8. | Entier |
| <span id="skan::224372e8"></span>SKAN | Revenus minimums | min\_revenue | AF | Les revenus sont toujours indiqués dans le champ skad\_revenue. Si vous utilisez SKAN 4 ou le mode personnalisé, l'intervalle de compartiments associé à l'événement et utilisé pour calculer skad\_revenue est défini par min\_revenue et max\_revenue. | Nombre réel |
| <span id="skan::2c7e94a3"></span>SKAN | Temps minimum après l'installation | {"min_time"}  <br />{"_post_install"} | AF | <ul><li>Dans la conversion personnalisée : AppsFlyer calcule le temps d'installation comme le temps d'arrivée du postback - 36h - moyenne (min\_time\_post\_install + max\_time\_post\_install). Toutefois, si VC=0, la moyenne (min\_time\_post\_install + max\_time\_post\_install) est considérée comme 0.</li><li>Dans la conversion de décodage : min\_time\_post\_install est inférieur d'une heure à la valeur définie dans le max\_time\_post\_install qui est égal à hours\_from\_install que vous avez défini dans votre conversion de décodage.</li></ul> | Entier |
| <span id="ad-revenue::90d3bcb3"></span>Revenus publicitaires | Réseau de monétisation | monetization  <br />\_network | API de revenu publicitaire | Réseau de revenus publicitaires qui envoie la publicité | Chaîne 1024 |
| <span id="iapsubscription::ebbabfd3"></span>Abonnement  <br />IAP | Revenu net | af\_net\_revenue | API de revenus réels | Les revenus nets sont calculés sen prenant en compte tous les facteurs. Cf af\_net\_revenue\_factors. |  |
| <span id="iapsubscription::d4d47a47"></span>Abonnement  <br />IAP | Revenus nets pays | {"af_net_revenue"}  <br />{"_country"} | API de revenus réels | <ul><li>Code pays ISO à deux lettres pour lequel la taxe est appliquée.</li><li>Exemple : GB</li></ul> |  |
| <span id="iapsubscription::398dcab"></span>Abonnement  <br />IAP | Facteurs de revenu net | {"af_net_revenue"}  <br />{"_factors"} | API de revenus réels | <ul><li>L'ensemble de tous les facteurs qui génèrent le montant rapporté de af\_net\_revenue.</li><li>Exemple de valeur : store\_commission</li></ul> |  |
| <span id="iapsubscription::45acb981"></span>Abonnement  <br />IAP | Revenu net code postal | {"af_net_revenue"}  <br />{"_postal_code"} | API de revenus réels | <ul><li>Suite de lettres et/ou de chiffres</li><li>Exemple : L4J8E3</li></ul> |  |
| <span id="iapsubscription::e1bc387a"></span>Abonnement  <br />IAP | Subdivision des revenus nets | {"af_net_revenue"}  <br />{"_subdivision"} | API de revenus réels | <ul><li>Dans certains pays, il peut y avoir une sous-division (État ou Région) supplémentaire. Traitement selon les codes de sous-division ISO 3166-2.</li><li>Doit inclure le code du pays et le code de la sous-division.</li><li>Exemple : US-CA</li></ul> |  |
| <span id="iapsubscription::9767b912"></span>Abonnement  <br />IAP | Revenus nets hors taxes | {"af_net_revenue"}  <br />{"_tax_exclusive"} | API de revenus réels | <ul><li>Paramètre booléen (true ou false).</li><li>False indique que la taxe est comprise dans les revenus globaux.</li><li>True indique que la taxe doit s'ajouter au total des revenus. Par exemple, comme aux États-Unis ou au Canada où le prix affiché est hors TVA.</li></ul> |  |
| <span id="iapsubscription::60f8530"></span>Abonnement  <br />IAP | Nom de la taxe sur le revenu net | {"af_net_revenue"}  <br />{"_tax_name"} | API de revenus réels | <ul><li>Nom affiché sur la facture du client qui décrit le type de taxe.</li><li>Exemple : ventes, TVA, TPS</li></ul> |  |
| <span id="iapsubscription::e9ec3c4c"></span>Abonnement  <br />IAP | Taux de la taxe sur le revenu net | {"af_net_revenue"}  <br />{"_tax_rate"} | API de revenus réels | <ul><li>Nombre comportant jusqu'à 4 chiffres qui représente le pourcentage taxé.</li><li>Exemple : 7,25</li></ul> |  |
| <span id="attribution::7160d53a"></span>Attribution | ID de compte réseau | network  <br />\_account\_id | Lien | ID du compte de l'annonceur auprès du réseau publicitaire | Chaîne 100 |
| <span id="device-info::4afa15f"></span>Infos appareil | <Anchor target="_blank" href="/marketers/fr/docs/appsflyer-knowledge-base-glossary#o">OAID</Anchor> | oaid | SDK | ID réinitialisable par l'utilisateur présents sur certains appareils Android, remplace généralement le GAID | 40 caractères max. |
| <span id="device-info::44749108"></span>Infos appareil | operator | operator | SDK | <Anchor target="_blank" href="https://developer.android.com/reference/android/telephony/TelephonyManager#getNetworkOperatorName()">Le nom de l'opérateur mobile dérivé de la carte SIM MCCMNC. Disponible si l'utilisateur est enregistré sur le réseau à l'aide d'Android</Anchor> <Anchor target="_blank" href="https://developer.android.com/reference/android/telephony/TelephonyManager#getNetworkOperatorName()">getNetworkOperatorName()</Anchor> | Chaîne 50 |
| <span id="iapsubscription::ddec7a40"></span>Abonnement  <br />IAP | ID de la commande | af\_order\_id | Connecteur SDK d'achat AppsFlyer | <ul><li>L'identifiant de commande de la transaction</li><li>Android uniquement</li></ul> |  |
| <span id="iapsubscription::6a1d1d2a"></span>Abonnement  <br />IAP | L'ID de la transaction originale | {"af_original"}  <br />{"_transaction_id"} | Connecteur SDK d'achat AppsFlyer | <ul><li>L'identifiant de la transaction originale</li><li>iOS uniquement</li></ul> |  |
| <span id="attribution::2e20e418"></span>Attribution | URL d'origine | original\_url | Lien | <ul><li>UA : l'URL de clic/d'impression utilisée. Si le lien est un lien de marque : le champ est complété avec le lien de marque.</li><li>Retargeting : contient l'un des éléments suivants : lien de retargeting, données de deep linking, ou est laissé vide pour les SRN.</li></ul> | Chaîne 10 000 (URL) |
| <span id="device-info::c9430692"></span>Infos appareil | Version OS | os\_version | SDK | Version du système d'exploitation de l'appareil | Chaîne 8 |
| <span id="attribution::9067a60e"></span>Attribution | Partenaire | af\_prt | Lien | Identifiant de l'agence. Pour SKAN, peut ne pas être rempli. | Chaîne |
| <span id="ad-revenue::88ea46f4"></span>Revenus publicitaires | Placement | placement | API de revenu publicitaire | Où la publicité est-elle affichée dans l'app ? | Chaîne 1024 |
| <span id="device-info::858b3f6a"></span>Infos appareil | Plate-forme | platform | SDK | Plate-forme de l'appareil : iOS, Android ou Windows Mobile | Enum chaîne 12 |
| <span id="device-location::9d71ef7e"></span>Localisation de l'appareil | Code postal | postal\_code | AF | Utilise l'adresse IP de l'appareil communiquée par le SDK. Pour SKAN, depuis le 30 août 2021, toujours nulle. | Chaîne - 10 caractères max. |
| <span id="skan::546f8b91"></span>SKAN | Index de la séquence de postbacks | {"skad_postback"}  <br />{"_sequence_index"} | iOS | <ul><li>La valeur représente la fenêtre SKAN, soit 0, 1 ou 2.</li><li>Pour SKAN 3, la valeur est 0.</li></ul> | Entier |
| <span id="iapsubscription::bb6f0cb2"></span>Abonnement  <br />IAP | ID du produit | af\_product\_id | Connecteur SDK d'achat AppsFlyer | L'identifiant du produit d'abonnement |  |
| <span id="iapsubscription::a48bb9e9"></span>Abonnement  <br />IAP | Date d'achat | {"af_purchase"}  <br />{"_date_ms"} | Connecteur SDK d'achat AppsFlyer | Date d'achat de l'événement in-app de l'ID de produit rapporté |  |
| <span id="iap"></span>IAP | Statut d'achat | af\_purchase\_state | Connecteur SDK d'achat AppsFlyer | Valeurs possibles :<ul><li>Acheté</li><li>Annulé</li><li>En attente</li></ul> |  |
| <span id="iapsubscription::4d962f68"></span>Abonnement  <br />IAP | Jeton d'achat | {"af_purchase"}  <br />{"_token"} | Connecteur SDK d'achat AppsFlyer | <ul><li>Le jeton d'achat pour la transaction</li><li>Android uniquement</li></ul> |  |
| <span id="pba"></span>pba | Paramètres de la requête | query\_params | Lien | Paramètres de la requête sur l'URL de redirection (après le ?)  <br />Exemple : [https://www.brandpitt.com/signin?utm\_source=Google  <br />&utm\_term=shoes  <br />&utm\_campaign=cool  <br />&c=summer  <br />&af\_siteid=publisher  <br />&af\_sub1=helloworld  <br />&af\_keyword=shoes](https://www.brandpitt.com/signin?utm_source=Google&utm_term=shoes&utm_campaign=cool&c=summer&af_siteid=publisher&af_sub1=helloworld&af_keyword=shoes)<br /><br />Si l'URL n'a pas de paramètres de requête, la valeur sera nulle. | Chaîne |
| <span id="iapsubscription::b0119997"></span>Abonnement  <br />IAP | Motif | af\_reason | Connecteur SDK d'achat AppsFlyer | Dans les événements liés à l'annulation ou au désabonnement, le motif pour lequel l'utilisateur a résilié ou annulé son abonnement. Valeurs possibles :<ul><li>iOS :<ul><li>cancell\_intent</li><li>billing\_issue</li><li>declined\_price\_increase</li><li>product\_unavailable</li></ul></li><li>Android :<ul><li>Je n'utilise pas suffisamment ce service</li><li>Problèmes techniques</li><li>problème de coûts</li><li>J'ai trouvé une meilleure app</li><li>Autre</li></ul></li><li>Dans les événements liés au retour d'abonnement, le motif pour lequel l'utilisateur a repris son abonnement. Valeurs possibles : Android : pause et reprise<br />désactivation et réactivation, renouvellement automatique</li><li>Dans les événements liés à un remboursement,la raison pour laquelle l'utilisateur a perçu un remboursement. Valeurs possibles :iOS:1 : problème avec votre application<br />0 : autre raison</li></ul> |  |
| <span id="skan::8e4acd4"></span>SKAN | Télécharger à nouveau | skad  <br />\_redownload | iOS | Si TRUE, l'application a été re-téléchargée. | Booléen |
| <span id="attribution::15cc3657"></span>Attribution | Fenêtre de réengagement | {"af_reengagement"}  <br /> {"_window"} | Lien | <ul><li>Retargeting : période durant laquelle des évènements peuvent être attribués à une campagne de retargeting.</li><li>Remarque : le champ n'est pas rempli dans les campagnes de retargeting.</li></ul> | Chaîne - 3 caractères max. |
| <span id="iapsubscription::d5fc1fe4"></span>Abonnement  <br />IAP | ID de l'opération de remboursement | {"af_refunded"}  <br />{"_transaction_ids"} | Connecteur SDK d'achat AppsFlyer | <ul><li>Un tableau de tous les identifiants de transaction remboursées</li><li>iOS uniquement</li></ul> |  |
| <span id="device-location::1720981c"></span>Localisation de l'appareil | Région | Région | AF | Utilise l'adresse IP de l'appareil communiquée par le SDK. Pour SKAN, déterminé en fonction du code pays. | Chaîne 100 |
| <span id="protect360::d685b64e"></span>Protect360 | Motif rejeté | rejected\_reason | AF | Protect360 : dépréciation prévue. Contient actuellement le motif bloqué. | Chaîne 100 |
| <span id="protect360::440536f1"></span>Protect360 | Motif du rejet (valeur) | rejected  <br />{"_reason_value"}  <br />Dans Data Locker : validation  <br />{"_reason_value"} | AF | <ul><li>Protect360: affiche le contributeur valide (source média) pour les installations/événements in-app détournés en post-attribution. Renseigné avec contributeur[1-3] ou organique.</li><li>Dans Data Locker, il s'affiche sous la valeur validation\_reason\_value.</li></ul> | Chaîne 100 |
| <span id="attribution::eecda2a2"></span>Attribution | Type de conversion de retargeting | retargeting  <br />\_conversion\_type | AF | <ul><li>AU: réinstallation.</li><li>Re-targeting : ré-engagement, réattribution.</li><li>Ce champ sera bientôt obsolète. Utilisez conversion\_type et campaign\_type pour déterminer le contexte de la conversion.</li></ul> | Enum 14 car max |
| <span id="skan::d831aefd"></span>SKAN | Revenus | skad\_revenue | iOS | Montant des revenus de l'événement en USD. | Float |
| <span id="app::89931c41"></span>Téléchargement | Version du SDK | sdk\_version | SDK | Version du SDK d'AppsFlyer | Chaîne 8 |
| <span id="ad-revenue::ae2875be"></span>Revenus publicitaires | Segment | segment | API de revenu publicitaire | Nom du segment publicitaire des revenus publicitaires | Chaîne 1024 |
| <span id="attribution::e9b53459"></span>Attribution | ID site | af\_siteid | Lien | ID éditeur | Chaîne 24 |
| <span id="skan::8c407dd5"></span>SKAN | Fenêtre de mesure SKAN | measurement  <br />\_window | AF | Durée de la fenêtre d'activité. 24 heures par défaut. | Entier |
| <span id="skan::a36c9f3c"></span>SKAN | Mode SKAN | skad\_mode | AF | Mode de mesure de la conversion utilisé pour décoder le postback iOS. Options :<ul><li>custom\_decode</li><li>revenus</li><li>évènements</li><li>skan4</li><li>custom\_encode</li><li>Engagement</li></ul> | Chaîne |
| <span id="skan::b186321d"></span>SKAN | ID de transaction SKAN | skad  <br />\_transaction\_id | iOS | ID de postback donné par Apple | Chaîne |
| <span id="skan::3f316453"></span>SKAN | Version SKAN | skad\_version | iOS | Version SKAN | Chaîne |
| <span id="skan::dac0929a"></span>SKAN | ID de l'app source | {"ad_network"}  <br />{"_source_app_id"} (1) | Réseau publicitaire | ID de l'application de l'éditeur communiqué par le réseau publicitaire. Utilisé pour réconcilier les coûts ; rapporté par le réseau publicitaire. La base de ces données est fournie par l'application de l'éditeur. Le champ est ajouté aux rapports mais n'est pas nécessairement rempli | Chaîne |
| <span id="skan::6d2ea88c"></span>SKAN | ID de l'app source | {"skad_source"}  <br />{"_app_id"} | iOS | <ul><li>ID du site (l'application qui publie la publicité).</li><li>Le champ est rempli en fonction des seuils de confidentialité.</li></ul> | Chaîne |
| <span id="skan::3dbc953"></span>SKAN | Domaine de la source | {"skad_source"}  <br />{"_domain"} | iOS | <ul><li>La valeur représente la source des publicités web attribuables.</li><li>Pour SKAN 3, la valeur est nulle.</li></ul> | Chaîne |
| <span id="skan::19de61ba"></span>SKAN | Identifiant de la source | {"skad_source"}  <br />{"_identifier"} | iOS | <ul><li>La valeur peut inclure jusqu'à 4 chiffres.</li><li>Pour SKAN 3, la valeur est nulle.</li></ul> | Chaîne |
| <span id="device-location::6ae9b695"></span>Localisation de l'appareil | État | État | AF | Utilise l'adresse IP de l'appareil signalée par le SDK | Chaîne 100 |
| <span id="iapsubscription::22a14b24"></span>Abonnement  <br />IAP | Store | af\_store | Connecteur SDK d'achat AppsFlyer | L'app store auprès où le produit d'abonnement a été acheté |  |
| <span id="iapsubscription::bd419a23"></span>Abonnement  <br />IAP | Frais du store | store\_commission | API de revenus réels | <ul><li>Le pourcentage calculé des frais que le store perçoit sur le produit acheté.</li><li>Affiché en nombre à deux chiffres.</li><li>Exemple : 30</li></ul> |  |
| <span id="attribution::4c11e393"></span>Attribution | Page du produit du store | {"store_product"}  <br />{"_page"} | AF | Page produit personnalisée dans l'App Store d'Apple, vers laquelle l'utilisateur a été redirigé. Disponible : iOS 15+ | Chaîne 100 |
| <span id="device-info::2dc09e38"></span>Infos appareil | Réinstallation du store | store\_reinstall | SDK | <ul><li>Grâce à l'ID utilisateur Apple, l'app store Apple détermine si un utilisateur amené par Apple Search Ads est un cas de réinstallation</li><li>Nouvel utilisateur : false</li><li>Réinstallation par un utilisateur existant : true</li></ul> | Enum 5 car boolean |
| <span id="attribution::eaeca85c"></span>Attribution | Sous-paramètre [n] | af\_sub[n] (n=1-5) | Lien | Paramètre renseigné par l'annonceur dans le lien d'attribution. | Chaîne 100 |
| <span id="attribution::9fdff16d"></span>Attribution | Identifiant du sous-site | af\_sub\_siteid | Lien | ID sous-éditeur | Chaîne 50 |
| <span id="subscription::9d10090e"></span>Abonnement | Date d'expiration de l'abonnement | {"af_expires"}  <br />{"_date_ms"} |  | Date d'expiration du cycle de facturation de l'abonnement en cours |  |
| <span id="subscription::6f140cd3"></span>Abonnement | Type de propriété de l'abonnement | {"af_subscription"}  <br />{"_ownership_type"} | Connecteur SDK d'achat AppsFlyer | FAMILY\_SHARED signifie que l'utilisateur a un accès via partage familial. PURCHASED signifie que l'utilisateur payant a effectué l'achat. |  |
| <span id="subscription::b4ee3dae"></span>Abonnement | Type de période d'abonnement | af\_period\_type | Connecteur SDK d'achat AppsFlyer | <ul><li>Type d'abonnement ou de période d'essai.</li><li>Valeurs possibles : essai, intro, normal.</li></ul> |  |
| <span id="skan::c7910cfb"></span>SKAN | Horodatage | Horodatage | Réseau publicitaire | Heure à laquelle le postback a été reçu par AppsFlyer  <br />Pour Google et Meta ads, il s'agit de l'heure à laquelle AppsFlyer reçoit les données de l'API Google et Meta ads, respectivement. | Horodatage |
| <span id="iapsubscription::4571d5da"></span>Abonnement  <br />IAP | ID de transaction | af\_transaction\_id | Connecteur SDK d'achat AppsFlyer | <ul><li>L'identifiant de la transaction</li><li>iOS uniquement</li></ul> |  |
| <span id="device-info::a74b0cd"></span>Infos appareil | Agent utilisateur | user\_agent | Lien | L'agent utilisateur de l'URL/de l'appareil | Chaîne 1024 |
| <span id="device-info::fdb1b524"></span>Infos appareil | wifi | wifi | SDK | Réglé sur TRUE ou FALSE | Enum 5 car boolean |
| <span id="iap::a1f84da0"></span>IAP |  | {"af_cancelation"}  <br />{"_date_ms"} | Connecteur SDK d'achat AppsFlyer | Date de l'annulation |  |
| <span id="skan::d5ea0b47"></span>SKAN |  | did\_win | iOS | <ul><li>Utilisé pour distinguer les campagnes <Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/skadnetwork_release_notes/skadnetwork_version_3_0_release_notes">qui contribuent à l'installation</Anchor> ou auxquelles l'installation est attribuée.</li><li>Si true, la campagne est attribuée à l'installation.</li><li>Si false, la campagne est reconnue comme contribuant à l'installation, mais elle n'est incluse dans aucun tableau de bord ni rapport SKAN.</li><li>Si null, iOS n'a pas rempli le champ en raison d'une  <Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/skadnetwork_release_notes/skadnetwork_version_3_0_release_notes">version ancienne d'iOS ou de SKAdNetwork</Anchor>.</li></ul> | Booléen |
| <span id="skan::ed9e6b7a"></span>SKAN |  | event\_uuid | AF | Un identifiant aléatoire unique permettant aux partenaires d'identifier les postbaks en double. | Chaîne |
| <span id="skan::3cd1002"></span>SKAN |  | source\_app\_id | AF | ID du site. L'app qui publie l'annonce. Ce champ est identique à skad\_source\_app\_id. | Chaîne |

<div data-zendesk-anchors="rawdata-fields-dictionary=dictionnaire-des-champs-de-donn%C3%A9es-brutes 01H8BNKT33BS52JW7VSJW9CZZN=dictionnaire-des-champs-de-donn%C3%A9es-brutes 01H8BNKT33XGHES55AZXCY1H03=astuce" />
