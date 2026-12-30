---
audience: end-user
title: Campaign Standard에서 Adobe Campaign Web으로의 전환
description: Campaign Web 사용자 인터페이스 살펴보기
exl-id: 4cf406af-4cf5-434d-b1c7-a7c102f8dc2f
TQID: 'https://experienceleague.adobe.com/nD7hOr0bHeBrGYrxutHio-M2EEJM4mYPVoaPelYzJXs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: bf97c196-a4d1-4fa3-a151-e68a114c8ac0
    internal-label: REST API
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '602'
ht-degree: 92%
---
# Campaign Standard에서 Campaign v8로의 전환 {#acs-to-ac}

>[!BEGINSHADEBOX]

**이 페이지에서:** Adobe Campaign Standard에서 Adobe Campaign Managed Cloud Services v8로 전환할 때의 이점을 평가하고 웹 인터페이스 기능을 사용하며 전환을 지원하는 기능을 적용하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

이제 Adobe Campaign Standard 사용자가 Adobe Campaign Managed Cloud Services v8로 전환할 수 있습니다. 이러한 전환은 다음과 같은 여러 가지 이점을 제공합니다.

* **강력한 IT 인프라**: Managed Cloud Services v8은 보다 강력한 IT 인프라를 활용하여 캠페인에 향상된 성능, 신뢰성 및 확장성을 제공합니다.
* **향상된 지원**: Managed Cloud Services 팀은 원활한 전환과 지속적인 플랫폼 모니터링을 보장하는 최상의 지원을 제공합니다. 지원에는 문제 해결 및 사전 예방적 유지 관리가 포함됩니다.
* **Adobe Experience Platform과의 통합**: Managed Cloud Services v8은 Adobe Experience Platform과 원활하게 연결되어 클라이언트가 데이터를 최대한 활용하고 채널 전반에 걸쳐 개인화된 영향력 있는 캠페인을 제공할 수 있도록 지원합니다.
* **일관된 사용자 인터페이스 및 경험**: Managed Cloud Services v8로 전환해도 워크플로가 중단되지 않습니다. 사용자들은 익숙한 인터페이스와 경험을 계속해서 즐기고 있으며, 팀의 학습 곡선을 최소화하고 있습니다.

**Campaign v8로 전환하는 Campaign Standard 사용자라면 [이 문서에서](../../adoption/home.md) 시작하는 방법을 알아보십시오.**

<!--
As a Campaign Standard user, we now offer you a way to migrate to Adobe Campaign v8. You will benefit from both the new Campaign Web interface and the v8 console.
-->

## 주요 기능 {#key-features}

Campaign v8 사용자는 새로운 Campaign Web 인터페이스와 v8 콘솔 모두에 액세스할 수 있습니다. 데이터와 설정은 환경 간에 동기화됩니다. 클라이언트 콘솔에 제공된 모든 데이터 및 설정이 탐색기 왼쪽 탐색 메뉴의 Campaign Web 사용자 인터페이스에 표시됩니다. [자세히 알아보기](../get-started/user-interface.md#user-interface-explorer)

Campaign Web 사용자 인터페이스는 마케팅 담당자가 캠페인을 손쉽게 빌드하고 조율할 수 있도록 설계되었습니다. Campaign v8 Web 사용자 인터페이스의 주요 기능은 다음과 같습니다.

* **현대적이고 친숙하며 통합된 경험**. [자세히 알아보기](../get-started/connect-to-campaign.md).
* **강력한 새로운 기능 및 원활한 프로세스**. [자세히 알아보기](../get-started/user-interface.md).
* **간편하고 직관적인 쿼리 모델러**. [자세히 알아보기](../query/query-modeler-overview.md).
* **기본 제공 크로스 채널 캠페인 관리 기능**. [자세히 알아보기](../msg/gs-messages.md).
* **재설계된 캠페인 워크플로 활동**. [자세히 알아보기](../workflows/gs-workflows.md).
* **간편한 프로필 생성 및 관리**. [자세히 알아보기](../audience/about-recipients.md).
* **미리 정의된 필터**. [자세히 알아보기](../get-started/predefined-filters.md).
* **이메일 디자인용 HTML 변환기**. [자세히 알아보기](../email/existing-content.md).
* **SMS와 오퍼**. [자세히 알아보기](../msg/offers.md).

Campaign 클라이언트 콘솔은 관리자와 개발자가 자신의 환경을 구성하고 사용자 정의할 수 있도록 설계되었습니다. Campaign 클라이언트 콘솔에서 이용할 수 있는 주요 기능은 [이 설명서](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/new/whats-new){target="_blank"}에서 자세히 살펴볼 수 있습니다.

>[!NOTE]
>
>지원 및 미지원 기능과 Campaign Web 사용자 인터페이스와 Campaign 클라이언트 콘솔 간 상호 운용성에 대한 자세한 내용은 [이 페이지](../get-started/capability-matrix.md)에서 확인할 수 있습니다.

<!--
## Terminology {#terminology}
Most concepts are similar between Campaign v8 and Campaign Standard. However, there are a few terminology differences. Examples include:
* Profiles are **Recipients** in the console. [Learn more](../audience/gs-audiences-recipients.md).
* Test profiles are **Seed addresses**. [Learn more](../preview-test/test-deliveries.md).
* The delivery preparation is the **Delivery analysis**. [Learn more](../monitor/prepare-send.md).
* Audiences are **Lists**. [Learn more](../audience/gs-audiences-recipients.md).
* Custom resources are **Schemas**
* Messages are referred to as **Deliveries**
* Roles are configured with **Named Rights**
* Security Groups are **Operator Groups**
* Organizational units are managed through **Folder Permissions**
* Product users are **Operators** in the client console
* Delivery preparation is the **Delivery analysis** in the client console
-->

## 특정 기능 {#new-features}

Campaign v8로 원활하게 전환할 수 있도록 다음과 같은 주요 Campaign Standard 기능이 Campaign v8에 추가되었습니다.

* **동적 보고**: 동적 보고는 마케팅 활동의 영향을 측정하기 위해 사용자 정의 가능한 실시간 보고서를 제공합니다. 이 기능은 프로필 데이터에 대한 액세스를 포함하여 열기 및 클릭과 같은 기능적 이메일 캠페인 데이터 외에도 성별, 도시, 연령과 같은 프로필 차원별로 인구통계학적 분석을 지원합니다. [자세히 알아보기](../reporting/dynamic-reporting/get-started-reporting.md).

* **중앙 집중식 브랜딩**: Adobe Campaign을 통해 기업은 브랜드의 시각적 및 기술적 지침을 정의할 수 있습니다. 사용자는 로고부터 이메일 발신자, URL 도,메인과 같은 기술적인 측면까지 일관된 브랜드를 고객에게 제공할 수 있습니다. [자세히 알아보기](../administration/branding/branding-gs.md).

* **REST API**: Campaign Standard로 마이그레이션된 사용자는 REST API를 사용하여 Adobe Campaign의 통합을 만들고 Adobe Campaign을 다른 기술과 통합하여 생태계를 구축할 수 있습니다. [자세히 알아보기](https://experienceleague.adobe.com/docs/campaign/campaign-v8/developer/apis/get-started-apis.html?lang=ko){target="_blank"}.

* **랜딩 페이지**: Campaign v8 랜딩 페이지에는 Campaign Standard에 맞게 조정할 수 있는 개선 사항이 포함되어 있습니다. <!-- Some differences remain, as listed in [Differences between Campaign Standard and Campaign v8](../../adoption/get-started/acs-v8-differences.md#channels). --> [릴리스 정보](../rn/release-notes.md#new-24-4) 및 랜딩 페이지 [설명서](../landing-pages/get-started-lp.md)에서 자세한 내용을 살펴보십시오.

* **시각적 조각**: 시각적 조각은 하나 이상의 이메일 게재나 콘텐츠 템플릿에서 참조하는 재사용 가능한 시각적 구성 요소입니다. 조각을 수정하면 해당 조각을 사용하는 모든 콘텐츠가 업데이트됩니다. 이 기능을 통해 여러 사용자 정의 콘텐츠 블록을 사전 빌드할 수 있으며, 마케팅 사용자는 이들 콘텐츠 블록을 사용하여 향상된 디자인 프로세스로 메시지 콘텐츠를 신속하게 조합합니다. [자세히 알아보기](../content/use-visual-fragments.md).

<!--
* Delivery Alerting: In addition to viewing notifications directly in Campaign, Adobe Campaign also provides an email alerting system to trigger email alerts to users or external stakeholders of important system activities. Create, manage, and receive customizable alerts and dashboards to keep track of delivery successes or failures. Adobe Campaign Delivery Alerting boosts efficiency by keeping all involved Adobe Campaign users in a company automatically informed about the delivery execution status, via email and dashboard. 

* Landing Pages: Landing pages are web forms that can be used to capture information on your audiences, offer subscriptions to a service, display data and grow your database. Landing pages can also be used for acquiring or updating existing profiles, and to set up a double opt-in mechanism, allowing you to protect the platform from wrong or invalid email addresses, or spambots. [Learn more](../landing-pages/get-started-lp.md)
-->