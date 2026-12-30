---
audience: end-user
title: 대상자 시작하기
description: Adobe Campaign 웹에서 대상자를 사용하여 작업하는 방법에 대해 알아봅니다
exl-id: ce0785a0-6af5-4ea1-ace7-0ce9d3ff065f
TQID: 'https://experienceleague.adobe.com/KGSuhMYvY3J-PVy6xB-XLHyQOkOvYFen8Lzn4cS0nTQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '453'
ht-degree: 24%
---
# 대상자 시작하기 {#monitor-manage}

>[!CONTEXTUALHELP]
>id="acw_audiences_properties"
>title="속성"
>abstract="여기에서 원본 또는 스토리지 폴더와 같은 대상자 속성에 대한 요약을 확인할 수 있습니다. 대상자를 만드는 데 사용된 워크플로를 열려면 **마지막 워크플로** 섹션의 링크를 클릭합니다."

>[!CONTEXTUALHELP]
>id="acw_audiences_count"
>title="대상자 크기"
>abstract="여기서 대상자 내의 총 프로필 수를 확인할 수 있습니다. 대상자 결과를 업데이트하고 다시 계산하려면 **계산** 버튼을 클릭합니다."

>[!CONTEXTUALHELP]
>id="acw_audiences_targeting"
>title="타기팅"
>abstract="타기팅"

>[!CONTEXTUALHELP]
>id="acw_audiences_workflow_error_data_execution"
>title="대상자 오류"
>abstract="대상자 데이터를 사용할 수 없습니다. 워크플로 실행이 종료될 때까지 기다려 주십시오."

>[!BEGINSHADEBOX]

**이 페이지에서:** Campaign 웹에서 사용 가능한 대상 및 해당 원본을 찾아보고, 대상 속성 및 프로필 수를 검사하고, 각 대상에 속하는 사용자를 검사할 수 있도록 데이터 보기를 사용자 지정하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

대상자는 게재의 주요 타겟인 메시지를 받는 프로필입니다. Campaign 웹에서 사용할 수 있는 대상자 목록은 **[!UICONTROL 대상자]** 메뉴에서 액세스할 수 있습니다.

![Campaign 웹에서 사용할 수 있는 대상자 목록을 보여 주는 스크린샷](assets/audiences-list.png){zoomable="yes"}

대상은 여러 소스에서 발생할 수 있습니다. **[!UICONTROL 원본]** 열은 지정된 대상이 만들어진 위치를 나타냅니다.

* **[!UICONTROL Adobe Campaign]**: 이러한 대상은 [Adobe Campaign 웹 사용자 인터페이스](create-audience.md) 또는 [Adobe Campaign v8 클라이언트 콘솔](https://experienceleague.adobe.com/docs/campaign/campaign-v8/audience/create-audiences/create-audiences.html?lang=ko){target="_blank"}에서 만들어졌습니다.

* **[!UICONTROL Adobe Experience Platform:]** 이러한 대상은 Adobe Experience Platform 내에서 만들어졌으며 Adobe 소스 및 대상 통합을 사용하여 Campaign 웹에 통합됩니다. [Campaign v8(클라이언트 콘솔) 설명서](https://experienceleague.adobe.com/docs/campaign/campaign-v8/connect/ac-aep/ac-aep.html?lang=ko){target="_blank"}에서 이 통합을 설정하는 방법을 알아봅니다.

  ➡️ [비디오에서 이 기능 살펴보기](#video)

대상자에 대한 추가 정보를 보려면 목록에서 대상자를 엽니다. 대상자 속성이 대상자에 포함된 프로필 수와 함께 표시됩니다. **[!UICONTROL 계산]** 단추를 사용하여 언제든지 대상자 규모를 새로 고치십시오.

대상자의 임시 스키마를 미리 보려면 속성 섹션 아래의 **[!UICONTROL 스키마 미리 보기]** 단추를 클릭하십시오.

**[!UICONTROL 데이터]** 탭에서는 대상에 속하는 프로필을 시각화할 수 있습니다. 열을 추가하여 이 보기를 사용자 지정하거나 고급 필터를 사용하여 표시된 데이터를 구체화합니다.

![프로필 및 사용자 지정 옵션을 포함한 대상 세부 정보를 보여주는 스크린샷입니다.](assets/audiences-details.png){zoomable="yes"}

대상을 복제하거나 삭제하려면 대상 이름 옆 또는 대상 세부 정보 화면 내의 대상 목록에서 사용할 수 있는 **[!UICONTROL 추가 작업]** 단추를 클릭하십시오.

## 사용 방법 비디오 {#video}

Adobe Campaign 웹 사용자 인터페이스에서 Experience Platform 대상을 사용할 대상을 만드는 방법을 알아봅니다.

>[!VIDEO](https://video.tv.adobe.com/v/3427635?quality=12)

Adobe 소스 및 대상 통합을 설정하는 방법에 대한 자세한 내용은 [Campaign v8(클라이언트 콘솔) 설명서](https://experienceleague.adobe.com/docs/campaign/campaign-v8/connect/ac-aep/ac-aep.html?lang=ko){target="_blank"}를 참조하세요.