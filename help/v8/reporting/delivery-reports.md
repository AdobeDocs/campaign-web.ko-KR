---
audience: end-user
title: 게재 보고서
description: 게재 보고서 액세스 및 사용 방법 알아보기
exl-id: 3f76298f-dc0d-4055-b89d-f11d64fcd66d
TQID: 'https://experienceleague.adobe.com/9TSWj4qGMvMRkNIT6zqMxXsYlxi4vNtUcNOnBKjjZ-g'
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
source-wordcount: '416'
ht-degree: 40%
---
# 게재 보고서 시작하기 {#reports}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_deliveries_selection"
>title="집계된 게재 보고"
>abstract="집계된 데이터 보고서를 표시하려면 두 개 이상의 게재를 선택합니다."

>[!BEGINSHADEBOX]

**이 페이지에서:** 게재 대시보드에서 보고서에 액세스하고 표시할 보고서를 선택한 다음 특정 게재 또는 연락 날짜를 선택하여 되풀이되는 게재 결과의 범위를 좁히는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

**게재 보고서**&#x200B;는 각 채널 전반의 **게재**&#x200B;에만 초점을 맞춘 심층적인 인사이트와 데이터를 제공합니다. 이러한 보고서는 개별 게재의 성능, 효율성 및 결과에 대한 자세한 정보를 제공하며 포괄적인 개요를 제공합니다.

각 채널에 대한 보고서 및 관련 지표의 전체 목록은 다음 페이지에서 사용할 수 있습니다.

* [이메일 게재 보고서](email-report.md)
* [SMS 게재 보고서](sms-report.md)
* [푸시 게재 보고서](push-report.md)
* [DM 게재 보고서](direct-mail.md)

## 보고서 대시보드 관리 {#manage-reports}

Adobe Campaign은 각 게재에 대해 액세스할 수 있는 여러 유형의 보고서를 제공합니다. 이러한 보고서는 기본 제공 대시보드에서 메시지의 영향과 성능을 측정하고 시각화합니다.

보고서를 표시하고 관리하려면 다음 단계를 수행합니다.

1. 특정 게재에 대한 보고서를 생성하려면 **[!UICONTROL 게재]** 메뉴로 이동한 다음 보고할 게재를 선택합니다.

1. **[!UICONTROL 게재]** 대시보드에서 **[!UICONTROL 보고서]**&#x200B;를 클릭합니다.

   ![보고서 옵션을 표시하는 게재 대시보드](assets/manage_delivery_report_1.png){zoomable="yes"}

   또는 게재 목록에서 게재 이름 옆에 있는 세 점 **추가 작업** 단추를 사용하고 **[!UICONTROL 보고서 보기]**&#x200B;를 선택합니다.

   ![추가 작업 단추가 강조 표시된 게재 목록](assets/manage_delivery_report_2.png){zoomable="yes"}

1. 왼쪽 메뉴의 목록에서 보고서를 선택합니다.

   ![왼쪽 패널의 보고서 선택 메뉴](assets/manage_delivery_report_3.png){zoomable="yes"}

1. 게재가 반복되는 경우 **[!UICONTROL 게재 선택]**&#x200B;을 클릭하여 보고할 특정 게재를 선택하십시오.

   **[!UICONTROL 연락 날짜]**&#x200B;를 선택하여 보고서에 기간을 적용할 수도 있습니다.

   ![연락일 옵션이 있는 반복 게재 선택](assets/delivery-recurring.png){zoomable="yes"}

1. **[!UICONTROL URL 및 클릭 스트림]**&#x200B;에서 **[!UICONTROL 가장 많이 방문한 링크]** 또는 **[!UICONTROL 기간]**&#x200B;을 선택하세요.

   **[!UICONTROL 보기 기준]** 옵션을 사용하면 URL, 레이블 또는 범주를 필터링할 수 있습니다.

   ![URL, 레이블 또는 범주를 필터링하기 위한 옵션별 보기](assets/manage_delivery_report_5.png){zoomable="yes"}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_line_deliveries_overview"
>title="LINE 게재 개요"
>abstract="LINE 게재의 게재할 메시지, 게재된 메시지 및 게재 오류를 확인하세요."

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_line_targeted_population"
>title="LINE 타깃 모집단"
>abstract="**타깃 모집단** 그래프와 테이블에는 LINE 대상자와 관련된 데이터인 게재할 메시지와 제외 항목이 표시됩니다."

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_line_overall_stats"
>title="LINE 전체 통계"
>abstract="**전체 통계** 보고서에는 전송된 LINE 메시지의 성공 및 오류 데이터가 표시됩니다."

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_line_exclusions"
>title="LINE 제외"
>abstract="**제외** 그래프와 테이블에는 제외된 프로파일이 LINE 메시지를 수신하지 못한 이유가 표시됩니다."

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_throughput_line"
>title="LINE 게재 처리량"
>abstract="**게재 처리량** 보고서에는 지정된 시간 범위 내에서 LINE 메시지의 게재 속도가 표시됩니다."
