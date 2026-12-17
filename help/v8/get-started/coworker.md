---
title: Campaign 웹의 동료
description: Adobe Coworker가 무엇인지, Adobe Campaign Web에서 어떻게 작동하는지, 시작하는 방법을 알아봅니다
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
exl-id: e2a28ef3-b673-40db-b554-386f112d2d01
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
source-wordcount: '444'
ht-degree: 1%
---
# Campaign 웹의 동료 {#ai-features}

>[!BEGINSHADEBOX]

**이 페이지에서:** Adobe Coworker가 무엇인지, Adobe Campaign에서 작동하는 방법 및 시작하는 방법에 대해 알아봅니다. 그런 다음 Coworker를 열 위치, Coworker에 요청할 수 있는 작업, 시작하라는 메시지 및 제어권을 유지하는 가드레일을 찾습니다.

>[!ENDSHADEBOX]

Adobe Coworker는 고객 경험 작업을 위한 Adobe의 대화 경험입니다. Campaign 웹에서는 일상적인 언어로 필요한 사항을 설명하고 동료는 워크플로우, 게재, 보고서 및 데이터 모델과 같은 실제 Campaign 개체에 대해 찾고, 빌드하고, 확인하고, 보고합니다. 변경하기 전에 승인을 요청합니다.

동료는 Campaign MCP 서버를 통해 Campaign 인스턴스에 연결하며 항상 고유한 Adobe 로그인 및 Campaign 권한과 함께 작동합니다.

## 빠른 탐색 {#quick-navigation}

다음 그룹화된 링크를 사용하여 필요한 항목으로 이동합니다.

* **대화형 AI 및 Coworker:** [Coworker 정보](#about-cx-coworker), [작동 방법](#how-it-works), [시작](#get-started), [Coworker 액세스](coworker-access.md)
* **스킬:** [수행할 수 있는 작업](coworker-what-you-can-do.md), [제안 프롬프트](coworker-what-you-can-do.md#suggested-prompts), [예제: 아이디어부터 이메일 제공](coworker-what-you-can-do.md#example)
* **제어 및 안전:** [기본 제공 보호](coworker-guardrails.md#guardrails), [현재 범위](coworker-guardrails.md#scope)
* **도움말:** [FAQ](coworker-guardrails.md#faq)

## 동료 기본 정보 {#about-cx-coworker}

Coworker는 비즈니스 애플리케이션과 통합되어 Adobe 애플리케이션 전반에서 고객 경험 및 마케팅 워크플로우를 자동화하고 보다 효율적으로 작업할 수 있는 Adobe의 대화형 경험입니다. 수동 구성 단계를 한 번에 하나씩 실행하는 대신 비즈니스 목표를 자연어로 설명하고 동료가 작업을 계획, 실행 및 검증합니다.

Coworker 설명서에서 자세히 알아보십시오.

* [동료 채팅 시작](https://experienceleague.adobe.com/en/docs/coworker/content/chat/ui-guide){target="_blank"} - 동료 채팅에 액세스하고 탐색하는 방법, 각 경험을 사용할 수 있는 위치.
* [동료 채팅 사용 사례](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"} — 모든 캠페인 기술, 도구 및 샘플 프롬프트.

## 작동 방법 {#how-it-works}

Campaign MCP 서버는 Coworker와 같은 AI 도우미를 Adobe Campaign 인스턴스에 직접 연결합니다.

1. 질문을 하거나 일상적인 언어로 작업을 묘사합니다.
1. 동료가 Campaign MCP 서버에 요청을 보내면 안전한 Campaign 동작으로 바뀝니다.
1. Campaign MCP 서버는 Campaign 인스턴스(워크플로우, 게재, 보고서, 데이터 모델)에서 이러한 작업을 실행하고 결과를 Coworker에 반환합니다.

모든 것이 자체 인스턴스에서 실행됩니다. 모든 작업은 Adobe 로그인 및 고유한 Campaign 권한으로 수행되므로 Campaign에서 이미 보고 수행할 수 있는 작업만 보고 수행할 수 있습니다.

## 시작하기 {#get-started}

1. **연결:** 동료가 액세스할 수 있는 Campaign 인스턴스를 표시합니다.
1. **탐색:** 질문 시작: 무엇이 실행 중인지, 무엇이 실패했는지, 어떻게 수행했습니까?
1. **초안 워크플로 및 게재를 빌드하고 각 변경 내용을 승인합니다.**
