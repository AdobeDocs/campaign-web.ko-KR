---
audience: end-user
title: DM 채널에 대한 전역 보고서
description: DM 채널에 대한 글로벌 보고서에 대해 자세히 알아보기
exl-id: a42536fe-375b-4169-8775-d47ed26692f8
TQID: 'https://experienceleague.adobe.com/KiKxS4DGB1G8je5lqmO8DGePSzSGXzqfaW--g7GLIII'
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
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '694'
ht-degree: 25%
---
# DM 채널에 대한 전역 보고서 {#global-report-direct}

>[!BEGINSHADEBOX]

**이 페이지에서:** Campaign 인스턴스 전체의 성공적인 게재 및 오류를 이해할 수 있도록 채널 수준 DM 게재 지표를 읽고, 타깃팅된 대상 데이터를 분석하고, 게재 통계를 해석하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

DM 글로벌 보고서는 채널 수준의 트래픽 및 참여 지표에 대한 포괄적인 개요를 사용자에게 제공합니다.

**[!UICONTROL 보고]** 섹션 내의 **[!UICONTROL 보고서]** 메뉴로 이동합니다. 보고서 날짜, 폴더 또는 규칙에 따라 데이터를 필터링할 수 있습니다. [자세히 알아보기](global-reports.md)

## 게재 요약 {#delivery-summary-direct}

### 게재 개요 {#delivery-overview-direct}

>[!CONTEXTUALHELP]
>id="acw_global_reporting_delivery_overview_direct_mail"
>title="게재 개요"
>abstract="**게재 개요**&#x200B;는 각 다이렉트 메일 게재와 방문자의 상호 작용에 대한 심층적인 인사이트를 제공하는 핵심 성과 지표(KPI)를 제시합니다. 지표는 아래에 설명되어 있습니다."

**[!UICONTROL 게재 개요]**&#x200B;에는 주요 성과 지표(KPI)가 표시되어 각 DM 게재와 방문자의 상호 작용에 대한 심도 있는 통찰력을 제공합니다. 지표는 아래에 설명되어 있습니다.

![이 이미지는 DM 게재에 대한 게재 개요 지표를 보여 줍니다.](assets/global_report_direct_mail_delivery_overview.png){zoomable="yes"}{align="center"}

+++게재 개요 지표에 대해 자세히 알아보십시오.

* **[!UICONTROL 게재할 메시지]**: 게재를 준비하는 동안 처리된 총 메시지 수입니다.

* **[!UICONTROL 배달됨]**: 보낸 총 메시지 수와 관련하여 성공적으로 보낸 메시지 수입니다.

* **[!UICONTROL 오류]**: 보낸 총 메시지 수와 관련하여 게재 및 자동 반환 처리 중에 누적된 총 오류 수입니다.

* **[!UICONTROL 구독 취소]**: 구독 취소 링크를 클릭한 수신자 수입니다.

+++

### 타기팅된 대상자 {#delivery-summary-direct-initial-target}

>[!CONTEXTUALHELP]
>id="acw_global_reporting_target_audience_direct_mail_graph"
>title="타기팅된 대상자"
>abstract="수신자 데이터와 메시지 정보는 게재 준비 분석을 반영하여 **타기팅된 대상자** 그래프에 표시됩니다."

>[!CONTEXTUALHELP]
>id="acw_global_reporting_target_audience_direct_mail_table"
>title="타기팅된 대상자"
>abstract="**타기팅된 대상자** 테이블은 게재 준비 프로세스의 결과에 따라 수신자와 해당 메시지에 대한 자세한 분석을 제공합니다."

**[!UICONTROL 타깃팅된 대상]**&#x200B;에 대한 표와 그래프는 아래에 제공된 자세한 지표와 함께 수신자와 관련된 데이터를 표시합니다.

![이 이미지는 DM 게재의 대상 지표를 보여 줍니다.](assets/global_report_direct_mail_targeted_audience.png){zoomable="yes"}{align="center"}

+++타깃팅된 대상 지표에 대해 자세히 알아보십시오.

* **[!UICONTROL 타깃팅된 대상]**: 타깃팅된 총 수신자 수.

* **[!UICONTROL 게재할 메시지]**: 게재를 준비한 후 게재할 총 메시지 수입니다.

* **&#x200B;**: 주소 누락, 격리 또는 차단 목록 제외 등 규칙을 적용할 때 분석 중에 무시된 총 주소 수입니다.

+++

### 게재 통계 {#delivery-summary-direct-exec-stats}

>[!CONTEXTUALHELP]
>id="acw_global_reporting_delivery_statistics_summary_direct_mail_graph"
>title="게재 통계"
>abstract="**게재 통계** 그래프는 성공적인 게재 및 발생한 오류를 포함하여 다이렉트 메일 전송의 효율성에 대한 인사이트를 제공합니다."

>[!CONTEXTUALHELP]
>id="acw_global_reporting_delivery_statistics_summary_direct_mail_table"
>title="게재 통계"
>abstract="**게재 통계** 테이블에는 다이렉트 메일 게재 성공과 발생한 오류가 자세히 표시됩니다."

**[!UICONTROL 게재 통계]** 그래프 및 표에는 모든 DM 게재의 성공 사례를 자세히 설명하고 자세한 지표는 아래에 요약되어 있습니다.

+++게재 통계 지표에 대해 자세히 알아보십시오.

* **[!UICONTROL 게재할 메시지]**: 게재를 준비한 후 게재할 총 메시지 수입니다.

* **[!UICONTROL 성공]**: 배달할 메시지 수와 관련하여 성공적으로 처리된 메시지 수입니다.

* **[!UICONTROL 오류/바운스 수]**: 배달할 메시지 수와 관련하여 배달 및 자동 리바운드 처리 중에 누적된 총 오류 수입니다.

* **[!UICONTROL 새 격리]**: 배달할 메시지 수와 관련하여 배달 실패 후 격리된 총 주소 수(예: 사용자 알 수 없음, 잘못된 도메인)입니다.

+++

### 제외 이유 {#causes-exclusion}

>[!CONTEXTUALHELP]
>id="acw_global_reporting_exclusions_direct_mail_table"
>title="제외"
>abstract="**제외 이유** 테이블에는 게재 준비 과정에서 거부된 메시지를 규칙별로 자세히 분석한 내용이 표시됩니다."

>[!CONTEXTUALHELP]
>id="acw_global_reporting_causes_exclusion_direct_mail_graph"
>title="제외 이유"
>abstract="**제외 원인** 그래프는 게재 준비 과정에서 거부된 메시지의 분포를 각 규칙별로 분류하여 보여 줍니다."

![이 이미지는 DM 게재에 대한 제외 지표의 원인을 보여 줍니다.](assets/global_report_direct_mail_exclusions.png){zoomable="yes"}{align="center"}

제외 그래프 및 표는 타겟팅된 프로필에서 제외된 사용자 프로필이 메시지를 받지 못하는 이유를 설명합니다.

+++제외 지표의 원인에 대해 자세히 알아보십시오.

* **[!UICONTROL 격리된 주소]**: 주소가 격리될 때 오류 유형이 생성됩니다.

* **[!UICONTROL 주소가 지정되지 않음]**: 주소가 존재하지 않음을 나타내기 위해 게재를 보낼 때 오류 유형이 생성되었습니다.

* **[!UICONTROL 잘못된 품질 주소]**: 우편 주소 품질 등급이 너무 낮으면 오류 유형이 생성됩니다.

* **[!UICONTROL 차단 목록에 추가된 주소]**: 게재를 수행할 때 받는 사람이 차단 목록에 추가된으로 있을 때 오류 유형이 생성되었습니다.

* **[!UICONTROL Double]**: 키 값이 고유하지 않아 받는 사람이 제외될 때 오류 형식이 생성되었습니다.

* **[!UICONTROL 컨트롤 그룹]**: 받는 사람의 주소가 컨트롤 그룹의 일부입니다.

* **[!UICONTROL 대상 크기가 제한됨]**: 받는 사람의 최대 게재 크기에 도달했습니다.

+++
