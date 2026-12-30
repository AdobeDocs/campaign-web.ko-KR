---
audience: end-user
title: 증분 쿼리 워크플로우 활동 사용
description: 증분 쿼리 워크플로우 활동을 사용하는 방법을 알아봅니다
exl-id: 72bd307b-eba2-42a0-9744-05e089c34925
TQID: 'https://experienceleague.adobe.com/TsjFvMucie8cVAB7FlWiVq9BhMoS5oGQhKQkg5CYKDQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '753'
ht-degree: 11%
---
# 증분 쿼리 {#incremental-query}

>[!CONTEXTUALHELP]
>id="acw_orchestration_incrementalquery"
>title="증분 쿼리"
>abstract="**증분 쿼리** 활동은 쿼리 모델러를 사용하여 데이터베이스를 쿼리할 수 있는 **타기팅** 활동입니다. 이 활동이 실행될 때마다 이전 실행의 결과가 제외됩니다. 이를 통해 새 요소만 타기팅할 수 있습니다."

>[!CONTEXTUALHELP]
>id="acw_orchestration_incrementalquery_history"
>title="증분 쿼리 기록"
>abstract="증분 쿼리 기록"

>[!CONTEXTUALHELP]
>id="acw_orchestration_incrementalquery_processeddata"
>title="증분 쿼리 처리된 데이터"
>abstract="증분 쿼리 처리된 데이터"

>[!BEGINSHADEBOX]

**이 페이지에서:** 이전 결과를 제외하는 예약된 증분 쿼리 실행을 사용하여 새 레코드만 타겟팅하는 방법에 대해 알아보고, 활동을 구성하고, 주간 뉴스레터 구독 예제를 따라 동일한 프로필에 두 번 도달하지 않도록 합니다.

>[!ENDSHADEBOX]

**증분 쿼리** 활동은 일정에 따라 데이터베이스를 쿼리할 수 있는 **타깃팅** 활동입니다. 이 활동이 실행될 때마다 이전 실행의 결과가 제외됩니다. 이렇게 하면 새 요소만 타겟팅할 수 있습니다.

>[!NOTE]
>
>Campaign 클라이언트 콘솔은 **[!UICONTROL 증분 쿼리]** 활동을 기본 제공 스케줄러와 통합하는 동안 Campaign 웹 사용자 인터페이스는 이 기능을 별도로 처리합니다. 증분 쿼리 실행을 예약하려면 **[!UICONTROL 증분 쿼리]** 활동 전에 워크플로우에 **[!UICONTROL 스케줄러]** 활동을 추가하십시오. [스케줄러 활동을 구성하는 방법 알아보기](scheduler.md)

**[!UICONTROL 증분 쿼리]** 활동은 다양한 용도로 사용할 수 있습니다.

* 메시지, 대상자 또는 기타 작업의 타겟을 정의하기 위한 개인 세그먼트화.
* 데이터 내보내기. 예를 들어 활동을 사용하여 파일에서 새 로그를 정기적으로 내보냅니다. 이 기능은 외부 보고 또는 비즈니스 인텔리전스 도구에 유용합니다.

이전 실행에서 이미 타겟팅한 모집단은 워크플로우에 저장됩니다. 동일한 템플릿에서 시작된 두 개의 워크플로우가 동일한 로그를 공유하지 않습니다. 그러나 동일한 워크플로우에서 동일한 증분 쿼리를 기반으로 하는 두 작업은 동일한 로그를 사용합니다.

증분 쿼리의 결과가 실행 중 0인 경우 워크플로우가 쿼리가 다음에 프로그래밍될 때까지 일시 중지됩니다. 증분 쿼리 다음에 오는 전환 및 활동은 다음 실행 전에 처리되지 않습니다.

## 증분 쿼리 활동 구성 {#incremental-query-configuration}

**증분 쿼리** 활동을 구성하려면 다음 단계를 따르십시오.

[설명: Adobe Campaign의 증분 쿼리 활동에 대한 구성 인터페이스를 보여주는 스크린샷입니다.]\
![](../assets/incremental-query.png)

1. 워크플로우에 **증분 쿼리** 활동을 추가합니다.

1. **[!UICONTROL 대상]** 섹션에서 **타깃팅 차원**&#x200B;을 선택한 다음 **[!UICONTROL 계속]**&#x200B;을 클릭합니다.

   타겟팅 차원은 수신자, 계약 수혜자, 운영자 또는 구독자와 같이 작업이 타겟팅하는 모집단을 정의합니다. 기본적으로 대상은 수신자 중에서 선택됩니다. [타겟팅 차원에 대해 자세히 알아보기](../../audience/about-recipients.md#targeting-dimensions)

1. 새 이메일을 디자인할 때 대상을 만드는 방법과 유사하게 쿼리 모델러를 사용하여 쿼리를 정의합니다. [쿼리 모델러를 사용하여 작업하는 방법을 알아봅니다](../../query/query-modeler-overview.md)

1. **[!UICONTROL 처리된 데이터]** 섹션에서 사용할 증분 모드를 선택하십시오.

   * **[!UICONTROL 이전 실행 결과 제외]**: 활동이 실행될 때마다 이전 실행 결과가 제외됩니다.

     이전 실행에서 이미 타겟팅한 레코드는 타겟팅한 날로부터 최대 일 수 동안 기록할 수 있습니다. **[!UICONTROL 일 단위 기록]** 필드를 사용하여 이 값을 설정하십시오. 이 값이 0이면 수신자는 로그에서 삭제되지 않습니다.

   * **[!UICONTROL 날짜 필드 사용]**: 이 옵션은 특정 날짜 필드를 기반으로 한 이전 실행의 결과를 제외합니다. 선택한 타겟팅 차원에 사용할 수 있는 속성 목록에서 원하는 날짜 필드를 선택합니다. 워크플로우의 후속 실행 시 마지막 실행 날짜 이후에 수정되거나 생성된 데이터만 검색됩니다.

     워크플로우를 처음 실행하면 **[!UICONTROL 마지막 실행 날짜]** 필드를 사용할 수 있습니다. 다음 실행에 사용되는 날짜를 지정하며 워크플로우가 실행될 때마다 자동으로 업데이트됩니다. 필요에 맞게 이 값을 수동으로 재정의할 수 있습니다.

   >[!NOTE]
   >
   >**[!UICONTROL 날짜 필드 사용]** 모드에서는 선택한 날짜 필드에 따라 보다 유연하게 대처할 수 있습니다. 예를 들어 지정된 필드가 수정 날짜에 해당하는 경우 날짜 필드 모드는 최근에 업데이트된 데이터를 검색합니다. 다른 모드에서는 워크플로우의 마지막 실행 이후 수정되었더라도 이전 실행에서 이미 타겟팅된 레코딩은 제외됩니다.

## 예제 {#incremental-query-example}

다음 예제에서는 매주 Adobe Campaign 데이터베이스의 프로필을 필터링하는 워크플로우의 구성을 보여줍니다. 요가 뉴스레터 서비스에 가입한 개인을 대상으로 하며 환영 이메일을 보냅니다.

![요가 뉴스레터 서비스에 가입한 프로필을 필터링하기 위한 예제 워크플로 구성의 스크린샷입니다.](../assets/incremental-query-example.png)

워크플로에는 다음 요소가 포함됩니다.

* 매주 월요일 오전 6시에 워크플로우를 실행하는 **[!UICONTROL 스케줄러]** 활동.
* 첫 번째 실행 시 현재 모든 구독자를 타겟으로 하고 후속 실행 시 새 구독자만 타겟으로 하는 **[!UICONTROL 증분 쿼리]** 활동.
* **[!UICONTROL 전자 메일 게재]** 활동.