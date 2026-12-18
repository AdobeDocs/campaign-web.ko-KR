---
audience: end-user
title: 워크플로 활동을 사용하여 작업
description: 워크플로 활동을 사용하는 방법 알아보기
exl-id: 6ba3bcfd-84eb-476c-837d-5aa473b820cd
TQID: 'https://experienceleague.adobe.com/Yt-mvqKULJIMshitpuuU03U7Dl2m0DnhWoP8kdBoaUI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: d1110311-2ca4-442b-be37-088a6db845ee
    internal-label: Data Management activities
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '655'
ht-degree: 17%
---
# 워크플로 활동 정보 {#workflow-activities}

>[!BEGINSHADEBOX]

**이 페이지에서:** 각 워크플로우에 적합한 빌딩 블록을 선택할 수 있도록 대상 작업을 위한 타기팅 활동, 모집단 데이터를 조작하기 위한 데이터 관리 활동, 메시징을 위한 채널 및 흐름 제어 활동 중에서 선택하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

워크플로 활동은 세 가지 카테고리로 그룹화됩니다. 컨텍스트에 따라 사용 가능한 활동이 다를 수 있습니다.

모든 활동은 아래 섹션에 자세히 설명되어 있습니다.

* [타겟팅 및 데이터 관리 활동](#targeting)
* [채널 활동](#channel)
* [흐름 제어 활동](#flow-control)

![워크플로우 활동 개요](../assets/workflow-activities.png)

## 타겟팅 활동 {#targeting}

이러한 활동은 타겟팅에만 해당됩니다. 이를 통해 대상을 정의하고 교차, 결합 또는 제외 작업을 사용하여 이러한 대상을 분할 또는 결합하여 하나 이상의 대상 대상을 작성할 수 있습니다.

* [대상 작성](build-audience.md): 대상 모집단을 정의합니다. 기존 대상자를 선택하거나 쿼리 모델러를 사용하여 자체 쿼리를 정의합니다. **데이터 보강**&#x200B;을 구성할 수도 있습니다(쿼리에 사용 가능).
* [데이터 원본 변경](change-data-source.md): 워크플로우의 작업 테이블에 대한 데이터 원본을 변경합니다.
* [차원 변경](change-dimension.md): 워크플로우를 빌드하는 동안 타깃팅 차원을 변경합니다.
* [결합](combine.md): 인바운드 모집단에서 세분화를 수행합니다. 결합, 교집합 또는 제외를 사용합니다.
* [중복 제거](deduplication.md): 인바운드 활동의 결과에서 중복을 제거합니다.
* [데이터 보강](enrichment.md): 워크플로우에서 처리할 추가 데이터를 정의합니다. 추가 데이터로 출력 전환을 완료하도록 활동을 구성합니다.
* [증분 쿼리](incremental-query.md): 일정에 따라 데이터베이스를 쿼리합니다. 이 활동이 실행될 때마다 이전 실행에서 결과가 제외되고 새 요소만 타깃팅됩니다.
* [조정](reconciliation.md): Adobe Campaign 데이터베이스의 데이터와 작업 테이블의 데이터(예: 외부 파일에서 로드한 데이터) 간의 연결을 정의합니다.
* [대상 저장](save-audience.md): 워크플로우에서 업스트림으로 계산한 모집단에서 기존 대상을 업데이트하거나 새 대상을 만듭니다.
* [분할](split.md): 들어오는 모집단을 여러 하위 집합으로 분할합니다.

## 데이터 관리 활동 {#data}

이러한 활동은 모집단 데이터를 조작하고 보강하는 데 특정적입니다.

* [RDBMS(데이터 로드)](data-loading-rdbms.md): 외부 관계형 데이터베이스에서 워크플로우로 직접 데이터를 로드합니다.
* [파일 추출](extract-file.md): Adobe Campaign에서 다른 시스템으로 데이터를 외부 파일로 내보냅니다.
* [파일 로드](load-file.md): 외부 파일에 저장된 프로필 및 데이터를 사용하여 작업합니다.
* [파일 전송](transfer-file.md): 파일을 받거나 보내고, 파일이 있는지 테스트하거나, 서버에 있는 파일을 나열합니다. 사용되는 프로토콜은 서버 간 프로토콜 또는 HTTP 프로토콜일 수 있습니다.
* [JavaScript 코드](javascript-code.md): 워크플로 컨텍스트 내에서 JavaScript 코드 조각을 실행합니다.
* [구독 서비스](subscription-services.md): 한 번의 작업으로 서비스에 여러 프로필을 구독하거나 구독 취소합니다.
* [데이터 업데이트](update-data.md): 데이터베이스의 필드에 대한 대량 업데이트를 수행합니다. 데이터 업데이트를 개인화할 수 있는 몇 가지 옵션을 제공합니다.

## 채널 활동 {#channel}

Adobe Campaign 웹을 사용하면 여러 채널에서 마케팅 캠페인을 자동화하고 실행할 수 있습니다. 채널 활동을 캔버스에 결합하여 고객 행동에 따라 작업을 트리거하는 크로스 채널 워크플로우를 만듭니다. 전자 메일, SMS, Android 및 iOS 푸시 알림과 같은 **채널** 활동을 사용할 수 있습니다. [워크플로우 컨텍스트에서 게재를 설정하는 방법을 알아봅니다](channels.md).

## 흐름 제어 활동 {#flow-control}

>[!CONTEXTUALHELP]
>id="acw_orchestration_start"
>title="종료 활동"
>abstract="**시작** 활동을 사용하여 워크플로의 시작을 그래픽으로 표시할 수 있습니다. 이 활동은 기능에 영향을 미치지 않으므로 선택 사항입니다."

다음 활동은 워크플로의 구성 및 실행에만 적용됩니다. 주요 작업은 다음과 같은 다른 활동을 조정하는 것입니다.

* [승인](approval.md): 그룹 또는 개별 연산자에게 작업을 할당하고 해당 답변을 기반으로 워크플로우를 라우팅합니다.
* [외부 신호](external-signal.md): 다른 워크플로우 또는 API 호출에서 워크플로우 실행을 트리거합니다.
* [포크](fork.md): 여러 활동을 동시에 시작하려면 아웃바운드 전환을 만듭니다.
* [가입](join.md): 워크플로우의 여러 실행 분기를 동기화합니다.
* [스케줄러](scheduler.md): 워크플로우가 시작되는 시기를 예약합니다.
* **시작** 및 [끝](end.md): 워크플로우의 시작과 끝을 그래픽으로 표시합니다. 이는 선택 사항이며 그 자체로 기능적인 영향을 미치지 않습니다.

  >[!NOTE]
  >
  >**시작** 활동은 26.3 릴리스 전에 만든 모든 워크플로우에 자동으로 추가됩니다. 기본적으로 새 워크플로우에는 삽입되지 않습니다.

* [테스트](test.md): 지정된 조건을 기반으로 전환을 사용합니다.
* [대기](wait.md): 워크플로 일부의 실행을 일시적으로 일시 중지합니다.