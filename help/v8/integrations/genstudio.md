---
title: GenStudio for Performance Marketing을 사용하여 Adobe Campaign으로 작업
description: Adobe Campaign에서 GenStudio for Performance Marketing을 사용하는 방법 알아보기
feature: Email Design
topic: Content Management, Artificial Intelligence
role: User
level: Beginner, Intermediate
exl-id: c22a44a8-e4e2-453a-9ca2-b80f7c0edc19
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
subfeature_v2:
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '596'
ht-degree: 6%
---
# GenStudio for Performance Marketing 작업 {#genstudio}

>[!CONTEXTUALHELP]
>id="ac_genstudio_button"
>title="GenStudio에서 제작된 템플릿 사용하기"
>abstract="Adobe GenStudio for Performance Marketing과의 원활한 통합 덕분에 Adobe AI 기술로 향상된 GenStudio 템플릿을 손쉽게 가져올 수 있습니다."

>[!BEGINSHADEBOX]

**이 페이지에서:** 기술 및 성능 마케터가 브랜드 전자 메일에 대해 공동 작업할 수 있도록 [!DNL GenStudio for Performance Marketing]과의 통합을 사용하고, [!DNL Adobe Campaign]에서 HTML 템플릿을 내보내고, 생성된 전자 메일 변형을 게재로 가져오는 방법을 알아봅니다.

>[!ENDSHADEBOX]

## GenStudio 시작 {#gs-genstudio}

[Adobe GenStudio for Performance Marketing](https://experienceleague.adobe.com/ko/docs/genstudio-for-performance-marketing/user-guide/home){target="_blank"}은(는) 마케팅 팀이 고유한 광고 및 이메일을 만들어 브랜드 표준을 준수하고 엔터프라이즈 정책을 준수하는 영향력이 크고 개인화된 마케팅 캠페인을 유도할 수 있는 생성 AI 우선 애플리케이션입니다. Adobe AI 기술을 활용하여 컨텐츠 생성 및 관리의 복잡성을 간소화하여 크리에이티브가 혁신에 집중할 수 있는 포괄적인 도구 모음을 제공합니다.

>[!AVAILABILITY]
>
>이 기능은 이메일 채널에만 사용할 수 있습니다.

마케팅 효율성을 높이고 브랜드 일관성을 유지하기 위해 [!DNL **GenStudio for Performance Marketing**] 경험을 [!DNL **Adobe Campaign**]&#x200B;과(와) 원활하게 통합할 수 있습니다. 이를 통해 [!DNL Adobe Campaign]의 고급 오케스트레이션 기능과 함께 [!DNL GenStudio]의 AI 파워 콘텐츠 생성을 활용할 수 있습니다.

>[!INFO]
>
>더 자세히 알아보려면 이 [개요](https://business.adobe.com/kr/products/genstudio-for-performance-marketing.html#watch-overview){target="_blank"}와 [!DNL Adobe GenStudio for Performance Marketing]의 [데모](https://business.adobe.com/kr/products/genstudio-for-performance-marketing.html#demo){target="_blank"}을(를) 확인하십시오.

## Adobe Campaign에서 GenStudio 기능 사용 {#use-genstudio}

[!DNL GenStudio for Performance Marketing] 및 [!DNL Adobe Campaign] 통합을 사용하면 회사 마케터가 함께 더 효율적으로 작업하여 프로세스를 간소화할 수 있습니다.

예를 들어 [!DNL Adobe Campaign]을(를) 사용하여 이메일 캠페인을 개발 및 자동화하는 기술 마케터는 [!DNL GenStudio]을(를) 사용하여 콘텐츠를 만드는 성능 마케터와 공동 작업을 수행할 수 있습니다.

이 통합을 통해 두 플랫폼 모두 함께 작동하여 [!DNL GenStudio]의 브랜드 내 콘텐츠를 [!DNL Adobe Campaign]&#x200B;(으)로 쉽게 통합하여 특정 고객 세그먼트를 타겟팅하고 판매를 촉진하는 매력적인 이메일을 제공할 수 있습니다.

### Adobe Campaign에서 GenStudio으로 HTML 템플릿 내보내기 {#export-from-campaign-to-genstudio}

먼저 브랜드 지침을 포함하는 [!DNL Adobe Campaign] HTML 템플릿을 [!DNL GenStudio for Performance Marketing]&#x200B;(으)로 내보낼 수 있습니다. 아래 단계를 수행합니다.

1. [!DNL Adobe Campaign]에서 전자 메일 콘텐츠에 액세스합니다. [방법 알아보기](../email/create-email.md#create-content)

1. 이메일 Designer의 **[!UICONTROL 자세히]** 단추에서 **[!UICONTROL HTML 내보내기]**&#x200B;를 선택합니다.

   ![](assets/genstudio-export-template.png){zoomable="yes"}

1. 이 HTML 내보내기 템플릿을 [!DNL GenStudio for Performance Marketing]에 업로드합니다. <!--Make sure you detect the fields that the generative AI uses to insert content in order to create an actionable template.-->

   >[!NOTE]
   >
   >[HTML 사용 안내서](https://experienceleague.adobe.com/ko/docs/genstudio-for-performance-marketing/user-guide/content/templates/use-templates#templates-from-ajo-and-marketo){target="_blank"} 전용 섹션에서 [!DNL GenStudio]에 Adobe GenStudio for Performance Marketing 템플릿을 업로드하는 방법을 알아봅니다.<!--GenStudio doc to be updated with Campaign-->

1. GenStudio에서 이 템플릿을 사용하여 AI 프롬프트가 있는 여러 이메일 변형을 만들고 저장합니다.

   >[!NOTE]
   >
   >GenStudio 전용 [섹션](https://experienceleague.adobe.com/ko/docs/genstudio-for-performance-marketing/user-guide/create/create-email-experience){target="_blank"}에서 전자 메일 경험을 만드는 방법을 알아봅니다.

### Adobe Campaign에서 GenStudio 경험 활용 {#leverage-genstudio-experiences}

[!DNL Adobe Campaign]&#x200B;(으)로 가져와서 방금 만든 [!DNL GenStudio] 전자 메일 변형을 활용하려면 아래 단계를 따르십시오.

1. [!DNL Adobe Campaign]에서 [전자 메일 게재를 만들기](../email/create-email.md)합니다.

1. 전자 메일 게재 대시보드에서 **[!UICONTROL 콘텐츠 편집]** 단추를 클릭합니다. [자세히 알아보기](../email/create-email.md#create-content)

1. Designer 전자 메일 홈페이지에서 **[!UICONTROL HTML 가져오기]**&#x200B;를 선택하고 **[!UICONTROL Adobe GenStudio for Performance Marketing]** 단추를 클릭합니다.

   ![](assets/genstudio-pem-import-email.png){zoomable="yes"}

1. GenStudio 경험을 탐색하여 콘텐츠 빌드를 시작합니다. 제품, 가상 사용자, 브랜드 또는 색상과 같은 여러 기준에 따라 경험을 필터링할 수 있습니다.

   <!--![](assets/genstudio-filter-experiences.png){zoomable="yes"}-->

1. 경험을 선택하고 **[!UICONTROL 사용]**&#x200B;을 클릭하세요.

   ![](assets/genstudio-use-experience.png){zoomable="yes"}

1. GenStudio 경험을 가져올 폴더를 선택합니다.

   ![](assets/genstudio-choose-destination.png){zoomable="yes"}

1. 선택한 콘텐츠가 이메일 Designer에 표시됩니다.

   ![](assets/genstudio-email-content.png){zoomable="yes"}

   >[!NOTE]
   >
   > [!DNL Adobe Campaign] 템플릿[&#128279;](#export-from-ajo-to-genstudio)에서 만든 GenStudio 경험 을(를) 이메일 Designer으로 직접 가져옵니다. [!DNL Adobe Campaign] 템플릿 없이 만든 GenStudio 경험을 [호환성 모드](../email/existing-content.md)(으)로 가져옵니다.

   [전자 메일 콘텐츠 편집 도구](../email/create-email-content.md) 및 [개인화 필드](../personalization/personalize.md)를 사용하여 전자 메일을 원하는 대로 편집하세요. 콘텐츠를 저장합니다.

<!--Detail a use case with A/B testing to import other GenStudio variations and track how your tratments are performing.-->


<!--
## How-to video {#video}

Discover the process of exporting an email template from Adobe Campaign to GenStudio for Performance Marketing, crafting brand-compliant emails using the template in GenStudio, and importing them seamlessly back into Adobe Campaign.

>[!VIDEO](https://video.tv.adobe.com/v/3456056/?captions=kor&quality=12)
TO REPLACE WITH CAMPAIGN VIDEO WHEN/IF RELEASED
-->