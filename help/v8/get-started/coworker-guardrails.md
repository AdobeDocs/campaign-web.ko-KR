---
title: 보호 기능 및 FAQ
description: Adobe Campaign에서 Adobe Coworker를 사용할 때 제어할 수 있는 보호 기능, 현재 범위 및 자주 묻는 질문에 대해 이해합니다
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
exl-id: e0f68a8c-2c03-4305-bb89-19cd262f38c3
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
subfeature_v2:
  - id: b2044d1a-3b9b-4bf9-af40-0a221e7e1e53
    internal-label: AI Assistant
  - id: fdac7813-bd56-47ae-9f6d-fa94ad1c5dee
    internal-label: Overview
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: df4469c72d42165c5edc7cfe60d59a556322f2f4
workflow-type: tm+mt
source-wordcount: '364'
ht-degree: 0%
---
# 보호 기능 및 FAQ {#coworker-guardrails}

>[!BEGINSHADEBOX]

**이 페이지에서:** Coworker가 사용자를 관리하는 방법, 현재 지원되는 기능 및 자주 묻는 질문에 대한 답변을 알아봅니다.

>[!ENDSHADEBOX]

## 내장 보호 기능 {#guardrails}

동료는 강력하고, 당신은 통제력을 유지합니다.

* **모든 변경 내용을 승인합니다.** Campaign에 쓰는 모든 내용이 먼저 승인을 요청합니다.
* **미리 보기 우선:** 초안, 시뮬레이션 및 데이터베이스 미리 보기는 실제 미리 보기보다 먼저 표시됩니다.
* **사용 권한 적용:** Adobe 로그인 및 Campaign 권한에 따라 허용되는 사용 권한이 결정됩니다.
* **보호된 개체:** 기본 제공 템플릿과 워크플로 및 실행 중인 워크플로는 편집할 수 없습니다. 초안 게재 및 중지된 워크플로우만 편집할 수 있습니다.
* **우발적 전송 없음:** 동료가 게재를 준비할 수 있지만, 보내거나 예약할 수 없습니다. 보내는 것은 Campaign에서 유지됩니다.
* **안전한 편집:** 개체를 덮어쓰면 백업이 유지되며 그 사이에 다른 사람이 개체를 변경하면 편집이 거부됩니다.
* **쓰기 전 유효성 검사:** 링크, 참조, 채널 및 스키마 정의를 저장하기 전에 확인합니다.
* **데이터 최소화:** 로그 텍스트는 고객 데이터를 인용할 수 있으므로 로그 샘플은 기본적으로 사용되지 않습니다.

## 현재 범위 {#scope}

**오늘 지원됨**

* 이메일, SMS, iOS 푸시 및 Android 푸시 게재.
* 마케팅 게재 및 템플릿.
* 액세스할 수 있는 모든 Campaign 인스턴스

**아직 지원되지 않거나 디자인별로 지원되지 않음**

* Campaign에서 전송 및 유지 예약.
* DM 및 소셜 채널은 아직 지원되지 않습니다.
* 트랜잭션(메시지 센터) 메시지가 곧 표시됩니다.
* AI에서 생성된 초안 검토: 복잡한 필터는 Campaign에서 최종 조정이 필요할 수 있습니다.

## FAQ {#faq}

* **Coworker에서 지원하는 Campaign 버전은 무엇입니까?**

  동료 기술은 Adobe Campaign v8에서 작동합니다. Campaign Classic v7 및 Campaign Standard은 지원되지 않습니다.

* **동료가 게재를 보낼 수 있습니까?**

  아니요. 동료는 게재를 만들고 준비할 수 있습니다. 게재는 타겟팅 및 개인화만 확인하고 전송 및 예약은 Campaign에 유지합니다.

* **동료가 승인 없이 내 데이터를 변경할 수 있습니까?**

  아니요. Campaign에 쓰는 모든 내용은 먼저 승인을 요청하고 Campaign 권한은 모든 작업에 적용됩니다.

* **Campaign 스킬 및 도구의 전체 목록은 어디에서 찾을 수 있습니까?**

  [동료 채팅 사용 사례: Campaign](https://experienceleague.adobe.com/ko/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"}을(를) 참조하십시오.
