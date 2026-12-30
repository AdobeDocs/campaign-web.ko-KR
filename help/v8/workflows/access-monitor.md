---
audience: end-user
title: Adobe Campaign Web을 사용하여 워크플로 만들기
description: Adobe Campaign Web을 사용하여 워크플로를 빌드하는 방법 알아보기
exl-id: 2a9b7e52-2b8b-4293-9b4d-a228ba95bed3
TQID: 'https://experienceleague.adobe.com/Xb9IpNhdTmJ3Ho8r8-cWUhVioaSjvMTnFkfk5zexYOA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '398'
ht-degree: 15%
---
# 워크플로 액세스 및 관리 {#access-monitor}

>[!CONTEXTUALHELP]
>id="acw_targeting_workflow_list"
>title="워크플로"
>abstract="이 화면에서 독립형 및 캠페인 워크플로의 전체 목록에 액세스하고, 현재 상태와 마지막/다음 실행 날짜를 확인하며, 새 워크플로를 만들 수 있습니다. 사용 가능한 워크플로 템플릿에 액세스하려면 [템플릿] 탭으로 이동합니다."

>[!BEGINSHADEBOX]

**이 페이지에서:** [워크플로] 메뉴에서 독립 실행형 및 캠페인 워크플로를 탐색하고, 실행 상태를 검토하고, [템플릿] 탭에서 워크플로 템플릿을 열어 필요한 항목을 빠르게 찾는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

**[!UICONTROL 워크플로]** 메뉴에서는 전체 워크플로 목록에 액세스할 수 있습니다. 이 목록에는 이 화면에서 만든 **독립 실행형 워크플로**&#x200B;와 캠페인 내에서 만든 **캠페인 워크플로**&#x200B;가 모두 포함됩니다.

![독립 실행형 및 캠페인 워크플로우를 표시하는 워크플로우 목록 화면](assets/workflow-list.png){zoomable="yes"}

목록의 각 워크플로우에는 현재 [상태](#status), 마지막으로 실행되거나 수정된 시간, 다음에 예약된 실행 날짜 및 시간에 대한 정보가 표시됩니다.

목록의 오른쪽 위 모서리에 있는 **[!UICONTROL 사용자 지정 레이아웃에 대한 열 구성]** 아이콘을 클릭하여 표시된 열을 사용자 지정합니다. 이를 통해 각 워크플로우에 대해 오류가 발생한 마지막 활동이나 적용된 타겟팅 차원과 같은 추가 정보를 목록에 추가할 수 있습니다.

또한 검색 창과 필터를 사용하여 목록 내에서 검색을 단순화할 수 있습니다. 예를 들어 캠페인에 속하는 워크플로우나 특정 날짜 범위 동안 처리된 워크플로우만 표시하도록 워크플로우를 필터링할 수 있습니다.

워크플로우를 복제하거나 삭제하려면 줄임표 버튼을 클릭한 다음 **[!UICONTROL 복제]** 또는 **[!UICONTROL 삭제]**&#x200B;를 선택하십시오.

>[!NOTE]
>
>진행 중인 워크플로를 복제할 수는 있지만 삭제할 수는 없습니다.

## 워크플로 상태 {#status}

워크플로의 상태는 여러 가지가 될 수 있습니다.

* **[!UICONTROL 초안]**: 워크플로우를 만들고 저장했습니다.
* **[!UICONTROL 진행 중]**: 워크플로가 현재 실행 중입니다.
* **[!UICONTROL 완료됨]**: 워크플로 실행이 완료되었습니다.
* **[!UICONTROL 일시 중지됨]**: 오류가 발생한 후 워크플로가 수동 또는 자동으로 일시 중지되었습니다. 오류로 인해 워크플로우가 일시 중지된 경우 워크플로우를 열고 로그 및 작업에 액세스하여 문제를 식별하고 해결합니다. [로그 및 작업을 모니터링하는 방법 알아보기](start-monitor-workflows.md#logs-tasks)

워크플로우 실행을 시작하고 모니터링하는 방법에 대한 자세한 정보는 [이 페이지](start-monitor-workflows.md)에서 확인할 수 있습니다.

## 워크플로 템플릿 {#templates}

**[!UICONTROL 템플릿]** 탭에는 사용 가능한 모든 워크플로 템플릿이 나열됩니다.

워크플로 템플릿에는 새 워크플로를 만드는 데 재사용할 수 있는 사전 구성된 활동 및 전체 속성 구성이 포함됩니다.

기존 워크플로 또는 처음부터 워크플로 템플릿을 만듭니다. [워크플로 템플릿을 만드는 방법을 알아봅니다](create-workflow.md#workflow-templates)