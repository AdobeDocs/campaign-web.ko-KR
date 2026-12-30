---
title: 외부 계정 관리
description: 외부 계정을 구성하는 방법 알아보기
exl-id: 99648377-112b-428a-8faf-5268d730f19a
TQID: 'https://experienceleague.adobe.com/ZkfG6g4YYAkefJI1Pi7xsdulm1zS1BFJdXBTS37x2T8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '249'
ht-degree: 4%
---
# Adobe 솔루션 통합 외부 계정 {#integration-external-account}

>[!BEGINSHADEBOX]

**이 페이지에서:** Adobe ID을 사용하여 Adobe Campaign 콘솔에 연결할 수 있도록 IMS 연결 설정, 클라이언트 자격 증명 및 조직 세부 정보를 정의하여 Adobe Experience Cloud 외부 계정을 구성하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

선택한 Adobe 솔루션 통합 외부 계정의 유형에 따라 아래 단계에 따라 Adobe 서비스와의 원활한 통합을 위해 연결 및 계정 설정을 구성합니다.

## Adobe Experience Cloud

Adobe ID을 사용하여 Adobe Campaign 콘솔에 연결하려면 Adobe Experience Cloud(MAC) 외부 계정을 구성해야 합니다.

![Adobe Experience Cloud MAC 외부 계정 구성 필드를 보여주는 스크린샷입니다.](assets/external-MAC.png)

**[!UICONTROL Adobe Experience Cloud]** 외부 계정을 구성하려면 다음 필드를 채우십시오.

* **[!UICONTROL IMS 서버]**

  IMS 서버의 URL. 스테이지 및 프로덕션 인스턴스가 동일한 IMS 프로덕션 끝점을 가리켜야 합니다.

* **[!UICONTROL IMS 범위]**

  여기서 정의된 범위는 IMS에서 프로비저닝한 범위의 하위 집합이어야 합니다.

* **[!UICONTROL IMS 클라이언트 식별자]**

  IMS 클라이언트의 ID.

* **[!UICONTROL IMS 클라이언트 암호]**

  IMS 클라이언트 암호의 자격 증명입니다.

* **[!UICONTROL 콜백 서버]**

  Adobe Campaign 인스턴스의 URL에 액세스합니다.

* **[!UICONTROL IMS 조직 ID]**

  조직의 ID. 조직 ID를 찾으려면 [이 페이지](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=ko){target=_blank}를 참조하세요.

* **[!UICONTROL 연결 마스크]**

  Enterprise Dashboard의 구성 이름을 Adobe Campaign의 그룹과 동기화할 수 있는 구문

* **[!UICONTROL 서버]**

  Adobe Experience Cloud 인스턴스의 URL.

* **[!UICONTROL 테넌트]**

  Adobe Experience Cloud 테넌트의 이름입니다.
