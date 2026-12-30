---
audience: end-user
title: 게재를 위한 일회성 대상 구축
description: 게재를 위한 일회성 대상을 구축하는 방법을 알아봅니다.
exl-id: 6f2da017-90d6-497d-bbbd-293775da00e9
TQID: 'https://experienceleague.adobe.com/96G-USwsSAOJUSeXTpgpCTgeCNfwgIBHorvcxvObcuw'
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
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '289'
ht-degree: 12%
---
# 일회성 대상자 빌드 {#one-time}

>[!BEGINSHADEBOX]

**이 페이지에서:** 쿼리 모델러를 사용하여 데이터베이스 프로필을 쿼리하고, 게재 대상으로 결과 모집단을 확인하고, 선택적으로 컨트롤 그룹을 정의하여 재사용 가능한 대상을 저장하지 않고 게재를 타깃팅하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

이 섹션에서는 새 게재를 만들 때 대상을 구축하는 방법을 설명합니다. 이 시나리오에서는 쿼리 모델러를 사용하여 데이터베이스를 쿼리하여 게재 대상에 포함된 프로필을 타겟팅합니다. 결과 대상자는 이 게재에 한 번만 사용되며 대상자 목록에 저장되지 않습니다.

게재의 기본 대상을 정의할 때 다음을 수행할 수도 있습니다.
* **[!UICONTROL 대상]** 목록에서 [기존 대상을 선택](add-audience.md)합니다.
* [외부 파일에서 대상자를 로드합니다](file-audience.md)(전자 메일 전용).

게재할 일회성 새 대상을 작성하려면 다음 단계를 수행합니다.

1. 게재 생성 도우미의 **대상자** 섹션에서 **[!UICONTROL 대상자 선택]** 버튼을 클릭합니다.

   [대상자 선택 버튼이 강조 표시된 게재 만들기 도우미의 대상자 섹션을 보여 주는 스크린샷입니다](assets/segment-builder0.png){zoomable="yes"}

1. 쿼리 모델러를 열려면 **직접 만들기**&#x200B;를 선택하십시오. 쿼리 모델러를 사용하면 데이터베이스에 포함된 데이터를 필터링하여 타겟팅된 모집단을 정의할 수 있습니다. [쿼리 모델러를 사용하는 방법을 알아봅니다](../query/query-modeler-overview.md).

   [쿼리 모델러 인터페이스를 보여 주는 스크린샷](assets/query-modeler.png){zoomable="yes"}

1. 쿼리가 준비되면 **확인**&#x200B;을 클릭하여 결과 대상자를 게재의 주요 대상으로 사용합니다.

   캠페인의 영향을 측정하기 위해 컨트롤 그룹을 설정할 수도 있습니다. 컨트롤 그룹이 메시지를 받지 않습니다. 이를 통해 메시지를 받은 모집단의 동작을 받지 않은 연락처의 동작과 비교할 수 있습니다. [자세히 알아보기](control-group.md).