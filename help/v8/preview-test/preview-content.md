---
audience: end-user
title: 게재 콘텐츠 미리 보기
description: Campaign 웹 사용자 인터페이스를 사용하여 게재 콘텐츠를 미리 보는 방법 알아보기
exl-id: 663a8395-c5b7-4427-bfdd-055230f9bc05
TQID: 'https://experienceleague.adobe.com/UMmuuMnex1ZqWjUZxNOrUi-g3dtevPO7l7sLXo5Zp1c'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '401'
ht-degree: 0%
---
# 메시지 콘텐츠 미리보기 {#preview-content}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!UICONTROL 콘텐츠 시뮬레이션]에서 프로필, 테스트 프로필 또는 구독자를 푸시하고, 개인화된 게재 미리 보기를 검토하고, 전자 메일 메시지를 보내기 전에 콘텐츠를 확인할 수 있도록 데스크톱 또는 모바일 표시를 조정하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Campaign] 콘텐츠 시뮬레이션 기능을 사용하여 메시지를 보내기 전에 메시지 콘텐츠를 미리 봅니다. 이 기능을 사용하면 개인화를 제어하고 메시지가 수신자에게 표시되는 방식을 확인할 수 있습니다.

게재 콘텐츠를 미리 보려면 다음 단계를 따르십시오.

1. 게재의 콘텐츠 편집 화면 또는 [전자 메일 Designer](../email/get-started-email-designer.md)(으)로 이동합니다.

1. **[!UICONTROL 콘텐츠 시뮬레이션]** 단추를 클릭합니다.

   ![콘텐츠 시뮬레이션 단추를 표시하는 이미지](assets/simulate-button.png){zoomable="yes"}

1. 콘텐츠를 미리 보는 데 사용할 프로필을 선택합니다. 이 작업을 수행하려면 **[!UICONTROL 테스트 프로필 추가]** 단추(전자 메일 및 SMS)나 **[!UICONTROL 구독자 추가]** 단추(푸시 알림)를 클릭하십시오.

1. 프로필과 테스트 프로필을 결합하여 이메일 또는 SMS 메시지를 미리 봅니다.

   * **[!UICONTROL 테스트 프로필]** 탭에는 데이터베이스에 추가된 가상 수신자인 모든 테스트 프로필이 나열됩니다. [테스트 프로필을 사용하여 작업하는 방법을 알아봅니다](../audience/test-profiles.md).

   * **[!UICONTROL 프로필]** 탭에는 데이터베이스에 저장된 모든 프로필이 나열됩니다. [프로필 작업 방법 알아보기](../audience/about-recipients.md).

   ![프로필 선택을 보여 주는 이미지](assets/simulate-select-profiles.png){zoomable="yes"}

1. 테스트 프로필 또는 프로필 목록을 검색할 때 필터를 사용하여 검색을 구체화합니다. 예를 들어 **[!UICONTROL 잠재 고객]** 상태의 모든 테스트 프로필을 찾는 규칙을 정의합니다. [쿼리 모델러를 사용하여 규칙을 추가하는 방법을 알아봅니다](../query/query-modeler-overview.md).

   ![테스트 프로필에 적용된 필터를 보여 주는 이미지](assets/simulate-test-profile-filter.png){zoomable="yes"}

1. 선택을 확인하려면 **[!UICONTROL 선택]**&#x200B;을 클릭하세요.

   게재 콘텐츠 미리 보기가 **[!UICONTROL 시뮬레이션]** 화면의 오른쪽 창에 나타납니다. 개인화된 요소는 왼쪽 창에서 선택한 프로필의 데이터로 바뀝니다.

   ![게재 콘텐츠 미리 보기를 보여 주는 이미지](assets/simulate-preview.png){zoomable="yes"}

1. 여러 프로필이 추가된 경우 목록에서 전환하여 해당 게재 콘텐츠를 미리 봅니다. 테스트 프로필을 더 추가하거나 왼쪽 창의 해당 단추를 사용하여 선택 항목을 지웁니다.

1. 전자 메일 게재의 경우 **[!UICONTROL 확대/축소 수준]**&#x200B;을 조정하고 오른쪽 상단의 전용 아이콘을 사용하여 데스크톱 또는 모바일 장치에서 콘텐츠를 미리 봅니다.

1. **[!UICONTROL 시뮬레이션]** 화면에서 다음을 수행할 수도 있습니다.
   * 유효성 검사를 위해 특정 받는 사람에게 증명을 보냅니다. - [자세히 알아보기](test-deliveries.md).
   * 보낸 증명 로그에 액세스 - [자세히 알아보기](test-deliveries.md#access-test-deliveries).
   * 전자 메일의 경우 인기 있는 전자 메일 클라이언트의 메시지 콘텐츠 렌더링을 확인하세요. - [자세히 알아보기](email-rendering.md).