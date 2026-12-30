---
audience: end-user
title: 워크플로 설정 구성
description: Adobe Campaign 웹을 사용하여 워크플로우 설정을 구성하는 방법 알아보기
exl-id: 3aef912b-086b-4aa4-9556-c09396112313
TQID: 'https://experienceleague.adobe.com/u76tPZP4tkdiIUuXc0yIoIFvy-mEO8JRd-MKYY9J11o'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1122'
ht-degree: 26%
---
# 워크플로 설정 구성 {#workflow-settings}

>[!CONTEXTUALHELP]
>id="acw_workflow_creation_properties"
>title="워크플로 속성"
>abstract="이 화면에서 워크플로를 만들고 레이블을 지정하는 데 사용할 템플릿을 선택합니다. **추가 옵션** 섹션을 확장하여 워크플로 내부 이름, 해당 폴더, 시간대, 감독자 그룹 등의 추가적인 설정을 구성합니다. 오류 발생 시 운영자에게 알림을 전송할 수 있도록 감독자 그룹을 선택하는 것을 강력히 권장합니다."

>[!BEGINSHADEBOX]

**이 페이지에서:** 워크플로우 속성을 구성하고, 세그먼테이션 및 실행 설정을 설정하고, 오류 관리 동작을 정의한 다음 초기화 스크립트를 사용하여 변수를 설정하거나 특정 워크플로우의 활동 속성을 수정하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

캔버스에서 워크플로우를 만들거나 워크플로우 활동을 오케스트레이션할 때 워크플로우와 관련된 고급 설정에 액세스합니다. 예를 들어 워크플로우에 대한 특정 시간대를 설정하거나, 오류 발생 시 워크플로우의 동작 방식을 관리하거나, 워크플로우 내역이 삭제되는 지연 시간을 관리합니다.

이러한 설정은 워크플로우를 만들 때 선택한 템플릿에 미리 구성되어 있지만, 필요에 따라 이 특정 워크플로우에 대해 편집할 수 있습니다.

![워크플로 설정 단추 인터페이스](assets/workflow-settings-button.png){zoomable="yes"}{width="70%"}

## 워크플로 속성 {#properties}

>[!CONTEXTUALHELP]
>id="acw_workflow_settings_properties"
>title="워크플로 속성"
>abstract="이 섹션에서는 워크플로를 생성할 때도 액세스할 수 있는 일반 워크플로 속성을 제공합니다. 워크플로를 만들고 레이블을 지정하는 데 사용할 템플릿을 선택할 수 있습니다. 폴더 또는 시간대를 저장하는 워크플로와 같은 특정 설정을 구성하려면 추가 옵션 섹션을 확장합니다."

**[!UICONTROL 속성]** 섹션은 워크플로를 만들 때 구성할 수 있는 일반 설정을 제공합니다. 기존 워크플로의 속성에 액세스하려면 워크플로 캔버스 위의 작업 표시줄에서 사용할 수 있는 **[!UICONTROL 설정]** 단추를 클릭하십시오.

![워크플로 설정 인터페이스](assets/workflow-settings.png){zoomable="yes"}{width="70%"}

이러한 속성에는 다음이 포함됩니다.

* 목록에 표시되는 워크플로의 **[!UICONTROL 레이블]**.
* 워크플로의 **[!UICONTROL 내부 이름]**&#x200B;입니다.
* 워크플로우를 저장할 **[!UICONTROL 폴더]**&#x200B;입니다.
* 모든 워크플로우의 활동에서 사용할 기본 **[!UICONTROL 시간대]**&#x200B;입니다. 기본적으로 워크플로우의 시간대는 현재 캠페인 연산자에 대해 정의된 시간대입니다.
가능한 값:
  * Adobe Campaign 응용 프로그램 서버의 시간대를 사용하려면 **서버 시간대를**&#x200B;하세요.
  * **연산자 시간대** - 클라이언트 콘솔의 연산자 프로필에 정의된 대로 워크플로를 실행하는 Adobe Campaign 연산자의 시간대를 사용합니다.
  * 데이터베이스 서버의 시간대를 사용하려면 **데이터베이스의 시간대**&#x200B;를 사용하십시오.
  * 특정 시간대.
* 워크플로우가 실패하면 **[!UICONTROL 감독자]** 필드에서 선택한 운영자 그룹에 속하는 운영자에게 전자 메일로 알림이 전송됩니다.
* 워크플로우의 **[!UICONTROL 설명]**&#x200B;을(를) 입력하십시오.

워크플로우가 [캠페인에 연결됨](create-workflow.md)이면 **[!UICONTROL 연결된 캠페인]** 필드에 표시됩니다. 해당 필드에서 연결된 캠페인을 엽니다.

## 세분화 설정 {#segmentation-settings}

>[!CONTEXTUALHELP]
>id="acw_workflow_settings_segmentation"
>title="세분화 설정"
>abstract="이 섹션에서는 워크플로에서 프로필을 타기팅할 타기팅 차원을 선택하고 두 실행 간에 워크플로 결과를 유지하도록 선택할 수 있습니다. 이 옵션은 테스트 목적으로만 사용해야 하며 프로덕션 워크플로에서 활성화해서는 안 됩니다."

* **[!UICONTROL 타겟팅 차원]**: 수신자, 계약 수익자, 운영자, 구독자 등과 같은 프로필을 타겟팅하는 데 사용할 타겟팅 차원을 선택합니다. [타겟팅 차원에 대해 자세히 알아보세요](../audience/targeting-dimensions.md).

* **[!UICONTROL 두 실행 사이의 중간 모집단 결과를 유지합니다]**: 기본적으로 워크플로우의 마지막 실행에 대한 작업 테이블만 유지됩니다. 이전 실행의 작업 테이블은 매일 실행되는 기술 워크플로우에서 삭제됩니다.

  이 옵션을 활성화하면 워크플로우를 실행한 후에도 작업 테이블이 유지됩니다. 테스트 목적으로 사용하고, 개발 또는 스테이징 환경에서 **only**&#x200B;이(가) 사용되는지 확인하십시오. 프로덕션 워크플로우에서는 체크해서는 안 됩니다.

## 실행 설정 {#exec-settings}

>[!CONTEXTUALHELP]
>id="acw_workflow_settings_execution"
>title="실행 설정"
>abstract="이 섹션에서는 워크플로 기록이 유지되는 일수와 같이 워크플로 실행과 관련된 설정을 구성할 수 있습니다."

* **[!UICONTROL 일 단위 기록]**: 기록을 제거해야 하는 일 수를 지정합니다. 기록에는 로그, 작업 및 이벤트(워크플로 작업에 연결된 기술 개체)와 같은 워크플로와 관련된 요소가 포함됩니다. 기본 워크플로우 템플릿의 경우 기본값은 30일입니다. 기록 제거는 매일 실행되는 데이터베이스 정리 기술 워크플로우에서 수행됩니다.

  >[!IMPORTANT]
  >
  >**[!UICONTROL 일 단위 기록]** 필드를 비워 두면 해당 값은 &quot;1&quot;로 간주됩니다. 즉, 기록은 1일 후 삭제됩니다.

* **[!UICONTROL 기본 선호도]**: 설치에 여러 워크플로 서버가 포함된 경우 이 필드를 사용하여 워크플로가 실행될 서버를 지정하십시오. 이렇게 하면 특정 서버에서 해당 워크플로우를 강제 실행합니다. 기존 선호도 이름을 선택하되 공백이나 구두점을 사용하지 않도록 하십시오. 다른 서버를 사용하는 경우 쉼표로 구분하여 다른 이름을 지정합니다.

  >[!IMPORTANT]
  >
  >이 필드에 정의된 값이 서버에 없는 경우 워크플로우가 보류 상태로 유지됩니다.

* **[!UICONTROL 로그에 SQL 쿼리 저장]**: 워크플로우의 SQL 쿼리를 로그에 저장하려면 이 옵션을 선택하십시오. 이 기능은 고급 사용자용으로 예약되어 있습니다. **[!UICONTROL 대상자 작성]**&#x200B;과 같이 타깃팅 활동이 포함된 워크플로우에 적용됩니다. 이 옵션을 활성화하면 워크플로우 실행 중에 데이터베이스로 전송된 SQL 쿼리가 워크플로우의 로그에 표시되므로 이를 분석하여 쿼리를 최적화하거나 문제를 진단할 수 있습니다.

## 오류 관리 설정 {#error-settings}

>[!CONTEXTUALHELP]
>id="acw_workflow_settings_error"
>title="오류 관리 설정"
>abstract="이 섹션에서는 워크플로를 통해 실행 중 오류를 관리하는 방법을 정의할 수 있습니다. 프로세스를 일시 중지하거나, 특정 수의 오류를 무시하거나, 워크플로 실행을 중지하도록 선택할 수 있습니다."

* **[!UICONTROL 오류 관리]**: 이 필드를 사용하면 워크플로 작업에 오류가 있는 경우 수행할 작업을 정의할 수 있습니다. 다음과 같은 세 가지 옵션이 있습니다.

  * **[!UICONTROL 프로세스 일시 중단]**: 워크플로가 자동으로 일시 중지되고 상태가 **[!UICONTROL 실패]**(으)로 변경됩니다. 문제가 해결되면 **[!UICONTROL 다시 시작]** 단추를 사용하여 워크플로우를 다시 시작합니다.
  * **[!UICONTROL 무시]**: 오류를 트리거한 작업의 상태가 **[!UICONTROL 실패]**(으)로 변경되지만 워크플로는 **[!UICONTROL 시작됨]** 상태를 유지합니다. <!-- TO ADD ONCE SCHEDULER IS AVAILABLE This configuration is relevant for recurring tasks: if the branch includes a scheduler, it will start normally next time the workflow is executed.-->
  * **[!UICONTROL 프로세스 중단]**: 워크플로가 자동으로 중지되고 상태가 **[!UICONTROL 실패]**(으)로 변경됩니다. 문제가 해결되면 **[!UICONTROL 시작]** 단추를 사용하여 워크플로우를 다시 시작하십시오.

* **[!UICONTROL 연속 오류]**: **[!UICONTROL 오류의 경우]** 필드에서 **[!UICONTROL 무시]** 값을 선택하면 이 필드를 사용할 수 있습니다. 프로세스를 중지하기 전에 무시할 수 있는 오류 수를 지정합니다. 이 수에 도달하면 워크플로 상태가 **[!UICONTROL 실패]**(으)로 변경됩니다. 이 필드의 값이 0인 경우 오류 수에 관계없이 워크플로가 중지되지 않습니다.

## 초기화 스크립트 {#initialization-script}

>[!CONTEXTUALHELP]
>id="acw_workflow_settings_initialization"
>title="초기화 스크립트"
>abstract="이 섹션에서는 워크플로 시작 시 실행되는 JavaScript 코드를 정의할 수 있습니다. 워크플로 활동이 실행되기 전에 변수를 초기화하거나 매개변수를 설정하거나 데이터를 준비하는 데 사용할 수 있습니다."

**초기화 스크립트**&#x200B;를 사용하여 변수를 초기화하거나 활동 속성을 수정할 수 있습니다. **코드 편집** 단추를 클릭하고 실행할 코드 조각을 입력하십시오. 워크플로가 실행될 때 스크립트가 호출됩니다. [이벤트 변수](../workflows/event-variables.md)와 관련된 섹션을 참조하세요.