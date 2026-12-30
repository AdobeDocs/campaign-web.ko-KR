---
audience: end-user
title: 워크플로 이벤트 변수
description: 워크플로우에서 이벤트 변수를 활용하는 방법을 알아봅니다.
exl-id: 526dc98f-391d-4f3f-a687-c980bf60b93b
TQID: 'https://experienceleague.adobe.com/jAIMH7uI-9k8Fij7eGITONONHDaVMReEOpyZU9X6we0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '403'
ht-degree: 1%
---
# 워크플로 이벤트 변수 {#event-variables}

>[!BEGINSHADEBOX]

**이 페이지에서:** 워크플로우 스크립팅 개체 및 이벤트 변수를 사용한 다음 표현식 편집기에서 이를 사용하여 이전 활동, 빌드 조건 또는 계산 파일 이름에서 데이터를 검색하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

일부 워크플로우 활동을 사용하면 표현식 편집기에서 스크립트를 편집하여 이전 활동에서 데이터 검색, 조건 작성 또는 이벤트 변수를 기반으로 파일 이름 계산과 같은 특정 작업을 수행할 수 있습니다.

## 이벤트 변수 소개 {#scripting}

워크플로우 컨텍스트에서 실행되는 스크립트는 실행 중인 워크플로우 자체(`instance`), 다양한 작업(`task`) 또는 지정된 작업(`event`)을 활성화한 이벤트와 같은 일련의 추가 전역 **개체**&#x200B;에 액세스합니다.

**object**&#x200B;의 각 형식은 **[!UICONTROL JavaScript 코드]** 또는 **[!UICONTROL 테스트]**&#x200B;과 같이 활동에서 스크립트를 편집할 때 표현식 편집기에서 사용할 수 있는 **변수** 범주와 연결되어 있습니다.

* **인스턴스 변수**(`instance.vars.xxx`)은 전역 변수와 비슷합니다. 모든 활동에서 공유됩니다.
* **작업 변수**(`task.vars.xxx`)은(는) 로컬 변수와 비슷합니다. 현재 작업에서만 사용됩니다. 이러한 변수는 데이터를 유지하기 위해 영구적인 활동에서 사용되며 경우에 따라 동일한 활동의 여러 스크립트 간에 데이터를 교환하는 데 사용됩니다.
* **이벤트 변수**(`vars.xxx`)을(를) 사용하면 워크플로우 프로세스의 기본 작업 간에 데이터를 교환할 수 있습니다. 진행 중인 작업을 활성화한 작업에 의해 이러한 변수가 전달됩니다. 그런 다음 다음 다음 활동으로 전달됩니다. **이벤트 변수**&#x200B;은(는) 가장 일반적으로 사용되는 변수이며 인스턴스 변수보다 우선하여 사용해야 합니다.

>[!NOTE]
>
>스크립팅과 Adobe Campaign의 노출된 개체 및 변수에 대한 추가 정보는 [이 섹션](https://experienceleague.adobe.com/ko/docs/campaign/automation/workflows/advanced-management/javascript-scripts-and-templates)의 Campaign v8(클라이언트 콘솔) 설명서에서 확인할 수 있습니다.
>
>이 리소스는 중요한 통찰력을 제공하지만 Campaign 웹 사용자 인터페이스가 아닌 클라이언트 콘솔에 구체적으로 적용되므로 불일치가 존재할 수 있습니다.

## 표현식 편집기에서 이벤트 변수 활용 {#expression-editor}

미리 정의된 이벤트 변수는 표현식 편집기의 왼쪽 창에서 사용할 수 있습니다. 코드에서 새 변수를 초기화하여 새 변수를 만들 수도 있습니다.

![식 편집기의 왼쪽 창에 사전 정의된 이벤트 변수를 표시하는 스크린샷](assets/event-variables.png)

이러한 이벤트 변수 외에 왼쪽 창의 **[!UICONTROL 조건]** 메뉴를 사용하여 조건을 작성하고 **[!UICONTROL 현재 날짜 추가]** 메뉴를 사용하여 날짜 형식과 관련된 함수를 적용할 수도 있습니다.