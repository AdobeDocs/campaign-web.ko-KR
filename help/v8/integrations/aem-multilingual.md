---
audience: end-user
title: Adobe Experience Manager을 사용하여 다국어 이메일 만들기
description: Campaign 웹에서 Adobe Experience Manager 언어 사본을 사용하여 다국어 이메일 게재를 만드는 방법을 알아봅니다.
feature: Email
topic: Content Management
role: User
level: Intermediate
exl-id: 6fc6ff43-ac7f-46c7-aa1a-9489ffc45423
TQID: 'https://experienceleague.adobe.com/t7jTgugTG9NOGwqQ9OMcRCrLcr83sTI5cu-O-iYQsRk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '564'
ht-degree: 3%
---
# Adobe Experience Manager을 사용하여 다국어 이메일 만들기 {#aem-multilingual}

>[!BEGINSHADEBOX]

**이 페이지에서:** Adobe Experience Manager 언어 사본에 대한 필수 구성 요소를 충족하고, 다국어 게재를 사용하도록 설정하고, Campaign 웹에서 콘텐츠 변형을 만들고, 기본 언어를 관리하여 다른 언어로 콘텐츠가 포함된 전자 메일을 보내는 방법을 알아봅니다.

>[!ENDSHADEBOX]

Adobe Experience Manager 통합을 사용하면 Adobe Experience Manager 언어 사본을 사용하여 다국어 이메일 게재를 만들 수 있습니다. 이를 통해 다양한 언어로 콘텐츠 변형을 관리하고 수신자 언어 환경 설정에 따라 개인화된 이메일을 전달할 수 있습니다.

## 필수 구성 요소 {#prerequisites}

다국어 이메일 게재를 만들기 전에 다음을 확인하십시오.

* Adobe Campaign 웹 인터페이스 통합을 위해 구성된 Adobe Experience Manager 인스턴스에 액세스합니다.
* 언어 사본이 있는 Adobe Experience Manager 콘텐츠가 이미 만들어지고 승인되었습니다. [Adobe Experience Manager 설명서](https://experienceleague.adobe.com/ko/docs/experience-manager-cloud-service/content/sites/administering/reusing-content/translation/wizard)에서 언어 복사 마법사에 대해 자세히 알아보세요
* Adobe Experience Manager 콘텐츠를 수신하도록 구성된 이메일 게재 템플릿입니다. [다국어 모드 사용](#enable-multilingual) 섹션에 설명된 단계를 참조하세요.

## 다국어 게재 만들기

다국어 이메일 게재를 만들려면 먼저 게재 설정에서 다국어 옵션을 활성화해야 합니다. 시스템에서 사용 가능한 언어 사본을 자동으로 감지하여 추가할 언어 사본을 선택할 수 있습니다.

### 다국어 모드 활성화 {#enable-multilingual}

새 게재를 만들고 고급 설정에서 다국어 옵션을 활성화합니다.

1. **[!UICONTROL 게재]** 메뉴에서 **[!UICONTROL 게재 만들기]**&#x200B;를 클릭합니다.

   ![](assets/lg-copy-1.png)

1. **[!UICONTROL AEM 콘텐츠를 사용한 전자 메일 게재]** 템플릿을 선택하고 **[!UICONTROL 게재 만들기]**&#x200B;를 클릭합니다.

   ![](assets/lg-copy-2.png)

1. 게재 레이블을 입력하고 대상자를 구성합니다. [자세히 알아보기](../email/create-email.md)

1. 게재 **[!UICONTROL 설정]**&#x200B;에 액세스한 다음 **[!UICONTROL 고급]** 섹션으로 이동합니다.

1. **[!UICONTROL AEM 다국어 사용]** 옵션을 사용하도록 설정합니다.

   ![](assets/lg-copy-3.png)

1. 다음을 확인하십시오.

   * **[!UICONTROL 콘텐츠 편집 모드]**&#x200B;가 **[!UICONTROL AEM]**(으)로 설정되어 있습니다.
   * 올바른 Adobe Experience Manager **[!UICONTROL 외부 계정]**&#x200B;을(를) 선택했습니다.

1. **[!UICONTROL 저장 후 닫기]**&#x200B;를 클릭합니다.

### 콘텐츠 변형 만들기 {#create-variants}

Adobe Experience Manager 콘텐츠를 선택하고 게재에 포함할 언어 변형을 선택합니다.

1. **[!UICONTROL 콘텐츠 편집]**&#x200B;을 클릭합니다.

1. **[!UICONTROL 콘텐츠 변형 만들기]**&#x200B;를 선택합니다.

   ![](assets/lg-copy-4.png)

1. 목록에서 Adobe Experience Manager 콘텐츠를 선택합니다.

   ![](assets/lg-copy-5.png)

1. 시스템은 선택한 콘텐츠(상위-하위 관계)와 연결된 모든 언어 사본을 감지합니다. 예를 들어 Adobe Experience Manager 콘텐츠에 프랑스어, 독일어 및 이탈리아어의 변형이 있는 경우 모든 변형을 선택할 수 있습니다.

   게재에 포함할 언어 변형을 선택합니다.

   ![](assets/lg-copy-6.png)

1. **[!UICONTROL 저장]**&#x200B;을 클릭합니다.

1. 콘텐츠 편집기에서 언어 변형을 검토합니다. 이제 [각 변형을 개별적으로 관리](#manage-variants)하거나 [게재 보내기](../monitor/prepare-send.md)를 진행할 수 있습니다.

   ![](assets/lg-copy-7.png)

## 언어 변형 관리 {#manage-variants}

콘텐츠 변형을 만든 후 게재에서 직접 관리할 수 있습니다.

1. 기본 언어를 설정하려면 선택한 변형에 대한 고급 메뉴에 액세스하고 **[!UICONTROL 기본값으로 설정]**&#x200B;을 선택합니다. 프로필의 언어 기본 설정이 설정되어 있지 않거나 사용 가능한 변형과 일치하지 않을 경우 기본 언어가 사용됩니다.

   게재에서 변형을 제거하려면 **[!UICONTROL 삭제]**&#x200B;를 클릭하십시오.

   ![](assets/lg-copy-8.png)

1. 콘텐츠 변형 고급 메뉴에서 **[!UICONTROL 로케일 관리]**&#x200B;를 클릭하여 게재에 다른 로케일을 추가합니다.

   ![](assets/lg-copy-9.png)

1. 더 많은 변형을 포함하려면 추가 언어 사본을 선택하고 **[!UICONTROL 저장]**&#x200B;을 클릭하세요.

   ![](assets/lg-copy-11.png)

1. Adobe Experience Manager에서 콘텐츠가 업데이트되면 **[!UICONTROL AEM 콘텐츠 새로 고침]**&#x200B;을 클릭하여 모든 변형을 최신 버전과 동기화합니다.

   ![](assets/lg-copy-10.png)

1. Campaign에서 직접 콘텐츠를 편집하거나 Adobe Experience Manager과의 연결을 끊으려면 **[!UICONTROL AEM 콘텐츠 연결 해제]**&#x200B;를 클릭하십시오.

   >[!CAUTION]
   >
   >연결을 해제하면 Adobe Experience Manager에서 콘텐츠를 새로 고치거나 새 변형을 만들 수 없습니다. 콘텐츠가 Adobe Experience Manager에서 독립됩니다.
