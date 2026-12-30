---
audience: end-user
title: 대기 워크플로 활동 사용
description: 대기 워크플로 활동을 사용하는 방법에 대해 알아봅니다.
exl-id: 970953a1-0091-477c-9f52-596af3a8857d
TQID: 'https://experienceleague.adobe.com/pe-T3-3w5HaS0pNOZITNC1YS5hiJpj3H3P1eM0GmXb8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '224'
ht-degree: 38%
---
# 대기 {#wait}

>[!CONTEXTUALHELP]
>id="acw_orchestration_wait"
>title="대기 활동"
>abstract="**대기** 활동을 사용하여 활동 간에 전환을 지연시킵니다."

>[!BEGINSHADEBOX]

**이 페이지에서:** [대기]를 사용하여 워크플로우 활동 사이에 지연 시간을 삽입하고, 해당 기간 및 시간 단위를 설정하고, 메시지가 적시에 수신자에게 도달하도록 이메일 초대 후에 SMS를 보내는 예제를 따르는 방법을 알아봅니다.

>[!ENDSHADEBOX]

**대기** 활동은 **흐름 제어** 활동입니다. 두 활동의 실행 사이에 일정한 시간이 지나도록 한다. 예를 들어 이메일 게재 활동 후 며칠 동안 대기한 다음, 이 기간 동안 생성된 열기 및 클릭을 분석한 후 미리 알림을 보내거나 대상자를 만드는 등의 후속 작업을 수행하는 데 사용할 수 있습니다.

## 구성 {#wait-configuration}

**대기** 활동을 구성하려면 다음 단계를 따르십시오.

1. **대기** 활동을 워크플로에 추가합니다.

1. 인바운드 전환과 아웃바운드 전환 사이의 대기 **기간**&#x200B;을 지정합니다.

1. **기간** 필드에서 시간 단위(초, 분, 시간 또는 일)를 선택합니다.

## 예제 {#wait-example}

다음 예제는 일반적인 사용 사례에서의 **대기** 활동을 보여 줍니다. 이벤트 초대 이메일을 전송합니다. 24시간 후 SMS 게재가 동일한 모집단으로 전송됩니다.

![이메일 초대 후 24시간 후에 대기 활동을 사용하여 SMS를 보내는 워크플로우의 예입니다.](../assets/workflow-wait-example.png)