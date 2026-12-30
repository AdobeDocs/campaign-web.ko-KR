---
title: '[!DNL Campaign] 옵션 구성'
description: Campaign 옵션을 구성하고 고유한 사용자 지정 옵션을 만드는 방법을 알아봅니다.
exl-id: 44f90e34-e72e-4506-90d5-06ab68242d34
TQID: 'https://experienceleague.adobe.com/a3MU21qEI7ggDv-gUT4--glIkWdU05mz14v3U9Q2wnM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '623'
ht-degree: 4%
---
# [!DNL Campaign] 옵션 구성 {#options}

>[!CONTEXTUALHELP]
>id="acw_options_list"
>title="옵션"
>abstract="옵션"

>[!CONTEXTUALHELP]
>id="acw_options_create"
>title="옵션 만들기"
>abstract="옵션 만들기"

>[!BEGINSHADEBOX]

**이 페이지에서:** 응용 프로그램을 요구 사항에 맞게 조정할 수 있도록 [!DNL Campaign] 기술 옵션에 액세스하고 필터링하고, 사용자 지정 옵션을 만들고, 게재에 대해 보낸 사람 전자 메일 주소를 제한하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

Adobe Campaign 웹에는 애플리케이션을 보다 구체적으로 구성할 수 있는 기술 옵션이 포함되어 있습니다. 이러한 옵션 중 일부는 내장되어 있으며, 다른 옵션은 필요에 따라 수동으로 추가할 수 있습니다.

>[!IMPORTANT]
>기본 제공 옵션은 사전 구성되어 있으며 고급 사용자만 수정해야 합니다. 질문이 있거나 요청이 있는 경우 Adobe 담당자에게 문의하십시오.

## Campaign 옵션 액세스 {#access}

옵션은 **[!UICONTROL 관리]** / **[!UICONTROL 옵션]** 메뉴에서 사용할 수 있습니다. 필터 창을 사용하여 목록의 범위를 좁히고 필요한 옵션을 빠르게 찾습니다.

![](assets/options-list.png)\
[관리/옵션 메뉴에 표시되는 옵션 목록]

>[!NOTE]
>Adobe Campaign 콘솔과 웹 사용자 인터페이스 간에 옵션 메뉴 위치가 다르지만 목록은 동일하며 거울처럼 작동합니다. 사용 가능한 옵션에 대한 자세한 내용은 [Campaign v7 설명서](https://experienceleague.adobe.com/ko/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options){target="_blank"}의 옵션 목록을 참조하십시오.

옵션 목록에서 다음을 수행할 수 있습니다.

* **옵션 복제 또는 삭제**: 줄임표 단추를 클릭하고 원하는 작업을 선택합니다.
* **옵션 수정**: 옵션 이름을 클릭하여 해당 속성을 엽니다. 변경 작업을 수행한 다음 저장합니다.
* **사용자 지정 옵션 만들기**: **[!UICONTROL 옵션 만들기]** 단추를 클릭합니다.

## 옵션 만들기 {#create}

Adobe Campaign 웹 사용자 인터페이스를 사용하면 요구 사항을 충족하는 사용자 지정 옵션을 만들 수 있습니다. 이 기능은 특히 중간 데이터를 저장하기 위해 **[!UICONTROL JavaScript 코드]** 워크플로 활동을 수행할 때 유용합니다.

옵션을 만들려면 다음 작업을 수행하십시오.

1. 옵션 목록에 액세스하고 **[!UICONTROL 옵션 만들기]**&#x200B;를 클릭합니다.
1. 옵션 이름을 입력하고 해당 유형을 선택한 다음 원하는 값을 설정합니다.
1. 옵션을 만들려면 **[!UICONTROL 만들기]**&#x200B;를 클릭하십시오.

![이름, 형식 및 값에 대한 필드를 표시하는 옵션 인터페이스를 만듭니다](assets/options-create.png)

옵션은 다음과 같은 이점을 제공하는 데이터의 임시 저장소로 사용할 수 있습니다.

* 형식화된 값: 옵션은 날짜, 정수, 문자열 등과 같은 특정 데이터 형식을 지원합니다.
* 유연성: 옵션을 사용하면 데이터베이스 테이블을 관리하는 오버헤드 없이 데이터를 효율적으로 저장하고 검색할 수 있습니다.

아래 예제에서는 초기 값이 &quot;a&quot;인 사용자 지정 옵션 `sampleOption`을(를) 만듭니다. 워크플로우의 **[!UICONTROL JavaScript 코드]** 활동은 이 옵션의 값을 수정하고 변수에 저장합니다. 업데이트된 값이 워크플로우 로그에 표시되고 **[!UICONTROL 옵션]** 메뉴에 반영됩니다.

1. 옵션을 만듭니다.

   ![이름 `sampleOption` 및 초기 값 &quot;a&quot;를 표시하는 사용자 지정 옵션 만들기 인터페이스](assets/options-sample-create.png)

1. **[!UICONTROL JavaScript 코드]** 활동을 구성하고 워크플로우를 시작합니다.

   ![JavaScript 코드 활동 구성 인터페이스](assets/options-sample-javascript.png)

1. 워크플로우를 실행하여 워크플로우 로그에서 업데이트된 값을 확인합니다.

   ![사용자 지정 옵션의 업데이트된 값을 표시하는 워크플로우 로그](assets/options-sample-logs.png)

1. 업데이트된 값이 이제 **[!UICONTROL 옵션]** 메뉴에 표시됩니다.

   ![사용자 지정 옵션의 업데이트된 값을 표시하는 옵션 메뉴](assets/options-sample-updated.png)

## 게재에 대한 발신자 이메일 주소 제한 {#restrict-sender-address}

기본적으로 마케터는 전자 메일 게재의 **[!UICONTROL 보낸 사람 전자 메일]** 필드에 주소를 입력할 수 있습니다. 이 필드를 미리 정의된 주소 목록으로 제한하려면 기본 제공 `NmsDelivery_senderAddressMask` 옵션을 만들거나 편집하고 해당 값을 허용된 보낸 사람 주소의 쉼표로 구분된 목록(예: `abc@adobe.com,bcd@adobe.com`)으로 설정하십시오.

![메뉴에서 값을 제한하는 옵션](assets/option-restrict-from.png)

이 옵션에 값이 있으면 **[!UICONTROL 전자 메일에서]** 필드가 자유 텍스트 필드 대신 이러한 주소만 포함하는 드롭다운 목록이 됩니다. 옵션이 없거나 값이 비어 있으면 필드는 이전처럼 자유 텍스트로 유지됩니다.

![전자 메일에 사용 가능한 값](assets/option-restrict-from2.png)

이 제한은 전역적입니다. 모든 브랜드 및 게재 템플릿에 적용되며, 개인화 필드를 지원하지 않고 정적 주소만 지원합니다.

**[!UICONTROL 전자 메일로]** 필드에 대한 자세한 내용은 [전자 메일 콘텐츠 구성](../email/edit-content.md#edit-content)을 참조하세요.
