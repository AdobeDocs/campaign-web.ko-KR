---
title: 프로필 시작하기
description: Campaign 웹에서 프로필을 모니터링하고 관리하는 방법을 알아봅니다.
exl-id: 0b28741a-28f6-4f46-8c4c-820c5036aeda
TQID: 'https://experienceleague.adobe.com/fY9Y7Fet1y7L09ELWUCEvlJNpPAFwx4dpMmAW6tOye0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '478'
ht-degree: 13%
---
# 프로필 시작하기 {#profiles}

>[!CONTEXTUALHELP]
>id="acw_recipients_list"
>title="프로필"
>abstract="프로필은 Adobe Campaign에서 전송된 메시지를 수신하기 위해 타기팅된 기록입니다. 권한에 따라 이 목록에서 프로필의 세부 정보를 볼 수 있습니다. 필터링 옵션을 사용하여 이 목록을 찾아볼 수 있습니다. 일부 프로필 속성을 편집하고 업데이트할 수 있습니다."

>[!BEGINSHADEBOX]

**이 페이지에서:** 대상 만들기 및 개인화에 프로필을 사용하는 방법을 알아보고, 프로필 목록을 열어 레코드를 필터링하고 액세스가 허용된 데이터를 모니터링하고 관리할 수 있도록 세부 정보를 검토하십시오.

>[!ENDSHADEBOX]

## 프로필이란? {#what}

클라이언트 콘솔에서 &quot;수신자&quot;라고도 하는 **프로필**&#x200B;은(는) Campaign 데이터베이스에 저장된 레코드를 나타냅니다. 게재에 대해 [대상자를 만들고](create-audience.md), 콘텐츠에 대해 [개인 맞춤화를 추가](../personalization/personalize.md) 데이터를 추가하는 데 중요한 구성 요소 역할을 합니다. Adobe Campaign은 Campaign 웹 사용자 인터페이스를 통해 새 항목을 만들고 모든 프로필의 속성 및 서비스 구독에 대한 포괄적인 보기에 액세스하는 등 프로필을 매끄럽게 관리할 수 있습니다.

또한 클라이언트 콘솔에서 &quot;시드 프로필&quot;로 식별된 **[!UICONTROL 테스트 프로필]**&#x200B;을(를) 통해 특정 게재의 타깃팅 기준과 일치하지 않는 추가 수신자를 타깃팅할 수 있습니다. 이러한 프로필에는 가상 연락처 정보 또는 발신자가 제어하는 연락처 정보가 포함되어 있습니다. 테스트 프로필은 증명을 전송하여 메시지를 테스트하는 데 사용되는 증명 수신자입니다. [테스트 프로필 작업 방법 알아보기](test-profiles.md)

프로필과 테스트 프로필 모두 의도한 대상자에게 도달하기 전에 게재를 테스트하는 데 유용합니다. 이를 통해 메시지 콘텐츠 및 개인화를 미리 보고, 테스트 및 유효성 검사를 위한 증명을 보내고, 다양한 플랫폼 및 디바이스에서 이메일 렌더링을 평가하고, 랜딩 페이지를 테스트할 수 있습니다. [게재 미리 보기 및 테스트 방법 알아보기](../preview-test/preview-test.md)

➡️ [비디오에서 이 기능 살펴보기](#video)

## 프로필 목록 액세스 {#access}

왼쪽 탐색 레일의 **[!UICONTROL 고객 관리]** > **프로필** 항목에서 Adobe Campaign 웹에서 프로필에 액세스하고 편집할 수 있습니다. **[!UICONTROL 프로필 및 대상]** > **[!UICONTROL 수신자]** 노드에서 **[!UICONTROL 탐색기]** 보기에서도 액세스할 수 있습니다. 여기에서 폴더 또는 하위 폴더를 탐색, 생성 및 관리하고 관련 권한을 확인합니다. [폴더를 만드는 방법을 알아보세요](../get-started/permissions.md#folders).

>[!NOTE]
>
>사용 권한에 따라 데이터베이스에 저장된 프로필의 전체 목록에 액세스하지 못할 수도 있습니다. [권한에 대해 자세히 알아보기](../get-started/permissions.md)

**필터 표시** 단추에서 사용할 수 있는 검색 필드 또는 필터를 사용하여 **[!UICONTROL 프로필]** 목록을 필터링합니다. 드롭다운 목록을 사용하여 결과를 특정 [폴더](../get-started/permissions.md#folders)(으)로 제한하거나 [쿼리 모델러](../query/query-modeler-overview.md)를 사용하여 규칙을 추가하십시오.

![프로필 목록에서 사용할 수 있는 필터](assets/profiles-list-filters.png){zoomable="yes"}

프로필의 세부 정보에 액세스하려면 목록에서 해당 이름을 클릭합니다. 프로필에 대한 세부 보기가 열리고, 해당 속성과 프로필이 구독한 서비스를 탐색할 수 있습니다. [프로필의 세부 정보를 살펴보는 방법 알아보기](create-profile.md)

프로필을 삭제하려면 **[!UICONTROL 추가 작업]** 메뉴에서 해당 옵션을 선택하십시오.

## 사용 방법 비디오 {#video}

Campaign 웹 사용자 인터페이스를 사용하여 프로필에 액세스, 관리 및 탐색하는 방법을 알아봅니다.

>[!VIDEO](https://video.tv.adobe.com/v/3448371?captions=kor&quality=12)