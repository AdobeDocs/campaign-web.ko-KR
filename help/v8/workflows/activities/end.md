---
audience: end-user
title: 워크플로우 종료 활동 사용
description: 종료 워크플로우 활동을 사용하는 방법 알아보기
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '233'
ht-degree: 45%
---
# 종료 {#end}

>[!CONTEXTUALHELP]
>id="acw_orchestration_end"
>title="종료 활동"
>abstract="**종료** 활동을 사용하여 워크플로의 끝을 그래픽으로 표시할 수 있습니다. 여러 인바운드 전환을 사용할 수 있는 경우 **참여 설정** 섹션을 사용하여 어떤 전환을 활동에 연결할지 선택합니다."

>[!CONTEXTUALHELP]
>id="acw_orchestration_end_sets"
>title="참여 설정"
>abstract="**종료** 활동의 인바운드 전환으로 연결하고자 하는 이전 활동을 확인합니다. 그러면 선택된 활동이 **종료**&#x200B;에 연결됩니다. 이 섹션은 여러 인바운드 전환을 활동에 연결할 수 있는 경우에만 표시됩니다."

>[!CONTEXTUALHELP]
>id="acw_orchestration_signal"
>title="외부 신호"
>abstract="종료 활동 매개변수에서 외부 신호 섹션의 플레이스홀더. 오케스트레이션된 캠페인에만 사용할 수 있습니다. DELETE 금지"

>[!BEGINSHADEBOX]

**이 페이지에서:** 선택적 종료 활동으로 워크플로우의 끝을 표시하고 설정을 사용하여 선택한 이전 활동을 인바운드 전환으로 연결하여 캔버스에 프로세스가 완료된 위치를 명확하게 표시하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

**End** 활동은 **흐름 제어** 활동입니다. 워크플로우의 끝을 그래픽으로 표시할 수 있습니다. 이 활동은 선택 사항입니다.

두 개 이상의 인바운드 전환을 사용할 수 있는 경우 활동은 여러 인바운드 전환을 지원합니다.

**가입하도록 설정** 섹션에서 **End** 활동의 인바운드 전환으로 연결하려는 이전 활동을 확인하십시오. 그러면 선택한 활동이 워크플로 캔버스에서 **End**&#x200B;에 연결됩니다.

![워크플로우 중복 제거 구성 프로세스](../assets/workflow-end.png)
