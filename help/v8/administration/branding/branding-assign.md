---
title: 브랜딩
description: 브랜드를 할당하는 방법 살펴보기
audience: administration
context-tags: branding,overview;branding,main
role: Admin
level: Experienced
exl-id: 8f6a5255-0245-497b-880f-d91ea82ee19e
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '701'
ht-degree: 12%
---
# 브랜드 할당 {#branding-assign}

>[!BEGINSHADEBOX]

**이 페이지에서:** 메시지를 구성된 브랜드 데이터를 사용하도록 브랜딩을 게재 템플릿에 연결하고, 개별 게재에 브랜드를 할당하고, 브랜딩 트랜잭션 메시지를 확인하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

## 템플릿에 브랜드 연결 {#linking-a-brand-to-a-template}

브랜드에 대해 정의된 매개 변수를 사용하려면 게재 템플릿에 연결해야 합니다. 이렇게 하려면 템플릿을 만들거나 편집해야 합니다.

템플릿이 브랜드에 연결됩니다. 이메일 편집기에서 **기본 발신자의 이메일 주소**, **기본 발신자 이름**&#x200B;또는 **로고**&#x200B;와 같은 요소는 구성된 브랜드 데이터를 사용합니다.

>[!BEGINTABS]

>[!TAB Adobe Campaign 웹]

게재 템플릿을 만들려면 기본 제공 템플릿을 복제하거나, 기존 게재를 템플릿으로 변환하거나, 처음부터 게재 템플릿을 만들 수 있습니다. [자세히 알아보기](../../msg/delivery-template.md)

일단 템플릿이 생성되면 브랜드에 연결할 수 있습니다. 방법은 다음과 같습니다.

1. **[!UICONTROL 게재]** 왼쪽 메뉴에서 **[!UICONTROL 템플릿]** 탭으로 이동한 다음 게재 템플릿을 선택합니다.

   ![](assets/branding_assign_web_1.png)

1. **[!UICONTROL 설정]**&#x200B;을 클릭합니다.

   ![](assets/branding_assign_web_2.png)

1. **[!UICONTROL 게재]** 탭에서 **[!UICONTROL 브랜딩]** 필드에 액세스하고 템플릿에 연결할 브랜드를 선택합니다.

   ![](assets/branding_assign_web_3.png)

1. 선택을 확인하고 템플릿을 저장합니다.

이제 이 템플릿을 사용하여 게재를 보낼 수 있습니다.

>[!TAB Adobe Campaign V8]

게재 템플릿을 만들려면 기본 제공 템플릿을 복제하거나, 기존 게재를 템플릿으로 변환하거나, 처음부터 게재 템플릿을 만들 수 있습니다. [자세히 알아보기](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/create-templates.html?lang=ko)

일단 템플릿이 생성되면 브랜드에 연결할 수 있습니다. 방법은 다음과 같습니다.

1. Adobe Campaign 탐색기에서 **[!UICONTROL 리소스]** `>` **[!UICONTROL 템플릿]** `>` **[!UICONTROL 게재 템플릿]**(으)로 이동합니다.

1. 게재 템플릿을 선택하거나 기존 템플릿을 복제합니다.

   ![](assets/branding_assign_V8_1.png)

1. 선택한 게재 템플릿의 **[!UICONTROL 속성]**&#x200B;에 액세스합니다.

   ![](assets/branding_assign_V8_2.png)

1. **[!UICONTROL 일반]** 탭의 **[!UICONTROL 브랜딩]** 드롭다운에서 브랜드를 선택합니다.

   ![](assets/branding_assign_V8_3.png)

1. 구성이 완료되면 **확인**&#x200B;을 선택합니다.

이제 이 템플릿을 사용하여 게재를 보낼 수 있습니다.

>[!ENDTABS]

## 게재에 브랜드 할당 {#assigning-a-brand-to-an-email}

>[!BEGINTABS]

>[!TAB Adobe Campaign 웹]

새 독립 실행형 게재를 만들려면 아래 단계를 수행하십시오.

1. 왼쪽 레일의 **[!UICONTROL 게재]** 메뉴로 이동한 다음 **[!UICONTROL 게재 만들기]** 단추를 클릭합니다.

   ![](assets/branding_assign_web_4.png)

1. 채널로 이메일 또는 푸시 알림 을 선택하고 목록에서 게재 템플릿을 선택합니다.

1. **[!UICONTROL 게재 만들기]** 버튼을 클릭하여 확인합니다.

1. **[!UICONTROL 속성]** 페이지에서 **[!UICONTROL 설정]**&#x200B;을 클릭합니다.

   ![](assets/branding_assign_web_5.png)

1. **[!UICONTROL 배달]** 탭에서 **[!UICONTROL 브랜딩]** 필드에 액세스합니다.

   ![](assets/branding_assign_web_6.png)

1. 템플릿에 연결할 브랜드를 선택합니다.

   ![](assets/branding_assign_web_7.png)

1. 게재를 개인화할 수 있습니다. 전자 메일 만들기에 대한 자세한 내용은 [첫 번째 전자 메일 만들기](../../email/create-email.md) 섹션을 참조하세요.

>[!TAB Adobe Campaign V8]

새 독립 실행형 게재를 만들려면 아래 단계를 수행하십시오.

1. 새 게재를 만들려면 **[!UICONTROL 캠페인]** 탭으로 이동합니다.

1. **[!UICONTROL 게재]**&#x200B;를 클릭하고 기존 게재 목록 위에 있는 **[!UICONTROL 만들기]** 단추를 클릭합니다.

   ![](assets/branding_assign_V8_4.png)

1. 게재 템플릿을 선택합니다.

1. 선택한 게재 템플릿의 **[!UICONTROL 속성]**&#x200B;에 액세스합니다.

   ![](assets/branding_assign_V8_5.png)

1. **[!UICONTROL 일반]** 탭의 **[!UICONTROL 브랜딩]** 드롭다운에서 브랜드를 선택합니다.

   ![](assets/branding_assign_V8_6.png)

1. 구성이 완료되면 **확인**&#x200B;을 선택합니다.

1. 게재를 개인화할 수 있습니다. 전자 메일 만들기에 대한 자세한 내용은 [전자 메일 디자인 및 보내기](../../email/create-email.md) 섹션을 참조하세요.

1. 개인화 필드로 브랜드 정보를 추가할 수도 있습니다. **[!UICONTROL 브랜딩]**(으)로 이동하여 삽입할 브랜드 관련 개인화 블록(예: 브랜드 이름, 로고 URL, 웹 사이트 URL, 보낸 사람 정보 등)을 선택합니다.

>[!ENDTABS]


## 트랜잭션 메시지와 연결된 브랜딩 확인 {#check-branding-transactional}

>[!IMPORTANT]
>
>이 섹션은 트랜잭션 메시지(메시지 센터)에만 적용됩니다.
>
>트랜잭션 기능은 Campaign 웹 UI에서 사용할 수 있지만 아래 확인 단계는 Campaign v8 클라이언트 콘솔(컨트롤 인스턴스)에서 수행해야 합니다.

실시간(RT) 실행 인스턴스에서 제어 인스턴스로 동기화된 트랜잭션 게재는 라우팅 또는 브랜딩과 같은 속성을 복제하지 않습니다. 이러한 동기화된 게재는 제어 인스턴스에서 게재 지표를 다시 가져오기 위해 동일한 템플릿에서 매주 생성됩니다.

이러한 이유로 제어 인스턴스에는 기본 브랜드가 표시됩니다. 메시지 실행 중에 사용되는 실제 브랜드 및 라우팅 설정은 컨트롤 인스턴스의 트랜잭션 메시지 템플릿에 정의됩니다.

트랜잭션 메시지에 사용된 브랜드를 확인하려면:

1. 실시간으로 게시된 트랜잭션 템플릿의 내부 이름을 식별합니다(예: `TransactionalMessaging4768`).

   ![](assets/branding-transactional.png)

1. 컨트롤 인스턴스에서 **트랜잭션 메시지 템플릿**&#x200B;에서 이 내부 이름을 검색합니다.

   ![](assets/branding-transactional2.png)

1. 템플릿을 열어 브랜드 및 기타 관련 속성을 확인합니다.
