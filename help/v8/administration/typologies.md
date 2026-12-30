---
audience: end-user
title: 비즈니스 규칙 작업 (유형화)
description: 유형화 및 유형화 규칙을 사용하여 게재 전송을 제어, 필터링 및 모니터링하는 방법에 대해 알아봅니다.
exl-id: 54fdd03a-e49d-4f22-b6d4-6055c8922e58
TQID: 'https://experienceleague.adobe.com/LUgINZylWuInxi4LabDWk5-xp6wAv01gsNYT8dnNdx8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1533'
ht-degree: 24%
---
# 비즈니스 규칙 작업 (유형화) {#typologies}

>[!CONTEXTUALHELP]
>id="acw_business_rules"
>title="유형화 규칙"
>abstract="유형화를 통해 모든 게재에서 비즈니스 사례를 표준화할 수 있습니다. 유형화는 게재 전송에 대해 제어, 필터링 및 우선순위 지정을 수행할 수 있는 유형화 규칙 모음입니다. 유형화 규칙 내의 기준과 일치하는 프로필은 준비 단계에 게재 대상자에서 제외됩니다."

>[!CONTEXTUALHELP]
>id="acw_business_rules_typology_rules_type"
>title="필터링"
>abstract=" 사용 가능한 유형 규칙에는 두 가지가 있습니다. <br/><br/>**제어** 규칙은 문자 표시, SMS 길이, 주소 형식 또는 URL 단축과 같이 메시지 품질과 유효성을 전송 전에 보장하는 규칙입니다. <br/><br/>**필터링** 규칙은 연령, 지역, 국가 또는 전화번호와 같은 특정 기준에 따라 타깃 대상자 세그먼트를 제외합니다."

>[!BEGINSHADEBOX]

**이 페이지에서:** 비즈니스 규칙을 그룹화하고, 유형화 및 유형화 규칙을 만들고, 메시지에 적용하여 게재 전송을 제어하고, 필터링하고, 모니터링하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

## 유형화 기본 정보

유형화를 통해 모든 게재에서 비즈니스 사례를 표준화할 수 있습니다. **유형화**&#x200B;은(는) 게재 전송을 제어하고, 필터링하고, 우선 순위를 지정할 수 있는 **유형화 규칙**&#x200B;의 컬렉션입니다. 유형화 규칙 내의 기준과 일치하는 프로필은 준비 단계에 게재 대상자에서 제외됩니다.

유형화는 게재에 항상 구독 취소 링크 또는 제목란과 같은 특정 요소 또는 구독 취소자, 경쟁 업체 또는 비충성도 고객과 같은 의도한 타겟에서 그룹을 제외하는 필터링 규칙을 포함하도록 합니다.

유형화에는 **[!UICONTROL 관리]** > **[!UICONTROL 비즈니스 규칙]** 메뉴를 통해 액세스할 수 있습니다. 이 화면에서 기존의 모든 유형화 및 유형화 규칙에 액세스하거나 필요에 따라 새 유형화를 만듭니다.

![인터페이스의 비즈니스 규칙 목록](assets/business-rules-list.png)

>[!NOTE]
>
>**[!UICONTROL 유형화 규칙]** 목록에는 지금까지 웹 사용자 인터페이스 또는 클라이언트 콘솔에서 만든 모든 기존 규칙이 표시됩니다. 그러나 웹 사용자 인터페이스에서는 **컨트롤** 및 **필터링** 규칙만 만들 수 있습니다. 압력 또는 용량 규칙과 같은 다른 유형의 유형화 규칙을 만들려면 Campaign v8 클라이언트 콘솔을 사용하십시오. [클라이언트 콘솔에서 유형화 규칙을 만드는 방법을 알아봅니다](https://experienceleague.adobe.com/en/docs/campaign/automation/campaign-optimization/campaign-typologies){target="_blank"}

메시지에 유형화를 적용하는 주요 단계는 다음과 같습니다.

1. [유형화를 만듭니다](#typology).
1. [유형화 규칙을 만듭니다](#typology-rule).
1. [유형화에서 유형화 규칙을 참조합니다](#add-rules).
1. [메시지에 유형화를 적용](#message).

## 유형화 만들기 {#typology}

>[!CONTEXTUALHELP]
>id="acw_business_rules_typology_properties"
>title="유형화 속성"
>abstract="유형의 속성을 정의하고 **[!UICONTROL 추가 옵션]** 섹션을 확장하여 고급 설정에 액세스합니다. **[!UICONTROL IP 선호도]** 필드를 사용하여 IP 선호도를 유형화와 연결합니다. 이렇게 하면 각 선호도에 사용할 수 있는 특정 IP 주소를 정의하여 아웃바운드 SMTP 트래픽을 더 효과적으로 제어할 수 있습니다."

>[!CONTEXTUALHELP]
>id="acw_business_rules_typology_ip_affinity"
>title="IP 선호도"
>abstract="IP 주소로 선호도를 관리하면 게재 액션의 유형화에 따라 각 유형의 트래픽에 서로 다른 IP 주소를 연결하여 발신 SMTP 트래픽을 보다 효율적으로 제어할 수 있습니다."

유형화를 만들려면 다음 단계를 수행합니다.

1. **[!UICONTROL 비즈니스 규칙]** 메뉴로 이동한 다음 **[!UICONTROL 유형화]** 탭을 선택합니다.

1. **[!UICONTROL 유형화 만들기]** 단추를 클릭하고 유형화에 대한 **[!UICONTROL 레이블]**&#x200B;을 입력하십시오.

1. **[!UICONTROL 추가 옵션]** 섹션을 확장하여 유형화의 내부 이름, 저장소 폴더 및 설명과 같은 고급 설정을 정의합니다.

   ![유형화 만들기 인터페이스](assets/business-rules-typology.png)

   >[!NOTE]
   >
   >**[!UICONTROL IP 선호도]** 필드를 사용하면 IP 선호도를 유형화와 연결할 수 있습니다. 이렇게 하면 각 선호도에 사용할 수 있는 특정 IP 주소를 정의하여 아웃바운드 SMTP 트래픽을 더 잘 제어할 수 있습니다. 예를 들어 국가 또는 하위 도메인당 하나의 관심도를 사용할 수 있습니다. 그런 다음 국가당 하나의 유형화를 만들고 각 친화성을 해당 유형화에 연결할 수 있습니다.

1. 유형화 만들기를 확인하려면 **[!UICONTROL 만들기]**&#x200B;를 클릭하세요.

유형화 세부 정보가 열립니다. 이 화면에서 기존 유형화 규칙을 직접 참조하거나 나중에 참조할 새 유형화 규칙을 만듭니다.
* [유형화 규칙을 만드는 방법을 알아봅니다](#add-rules)
* [유형화에서 규칙을 참조하는 방법 알아보기](#add-rules)

## 유형화 규칙 만들기 {#typology-rule}

>[!CONTEXTUALHELP]
>id="acw_business_rules_typology_rules_properties"
>title="유형화 규칙 속성"
>abstract="유형화 규칙의 속성을 정의합니다. **제어** 규칙은 전송 전에 메시지 품질과 유효성을 확인하고, **필터링** 규칙은 특정 기준에 따라 타깃 대상자 세그먼트를 제외합니다.<br/><br/>동일한 유형의 여러 규칙이 동일한 메시지 처리 단계에서 실행될 때 규칙의 실행 순서를 변경하여 유형화 규칙이 실행될 순서를 관리할 수도 있습니다."

두 가지 유형의 유형화 규칙을 사용할 수 있습니다.

* **제어**: 문자 표시, SMS 길이, 주소 형식 또는 URL 단축과 같은 메시지 품질과 유효성 사전 전송을 보장합니다. 이러한 규칙은 스크립팅 인터페이스를 사용하여 콘텐츠 확인 및 수정에 대한 복잡한 논리를 정의하는 방식으로 만들어집니다.

* **필터링**: 연령, 위치, 국가 또는 전화 번호와 같은 특정 기준에 따라 대상 대상의 세그먼트를 제외합니다. 이러한 규칙은 타겟팅 차원에 연결됩니다.

>[!NOTE]
>
>현재 웹 사용자 인터페이스에서 **컨트롤** 및 **필터링** 유형화 규칙만 만들 수 있습니다. 다른 유형의 규칙을 만들려면 클라이언트 콘솔을 사용하십시오. [클라이언트 콘솔에서 유형화 규칙을 만드는 방법을 알아봅니다](https://experienceleague.adobe.com/en/docs/campaign/automation/campaign-optimization/campaign-typologies){target="_blank"}

유형화 규칙을 만들려면 다음 단계를 수행합니다.

1. **[!UICONTROL 비즈니스 규칙]** 메뉴로 이동한 다음 **[!UICONTROL 유형화 규칙]** 탭을 선택합니다.

1. **[!UICONTROL 유형화 규칙 만들기]** 단추를 클릭한 다음 아래에 설명된 단계를 수행합니다.

   ![유형화 규칙 만들기](assets/business-rules-create-typo.png)

### 규칙의 주요 속성 정의 {#properties}

>[!CONTEXTUALHELP]
>id="acw_business_rules_typology_rules_filtering"
>title="필터링"
>abstract="**필터링** 규칙은 연령, 지역, 국가 또는 전화번호와 같은 특정 기준에 따라 타깃 대상자 세그먼트를 제외합니다. 유형화 규칙의 타기팅 차원을 선택하고 **[!UICONTROL 규칙 추가]** 버튼을 클릭하여 쿼리 모델러에 액세스하여 규칙을 빌드합니다."

>[!CONTEXTUALHELP]
>id="acw_business_rules_typology_rules_code"
>title="코드"
>abstract="**제어** 규칙은 전송 전에 문자 표시, SMS 길이, 주소 형식 또는 URL 단축과 같은 메시지 품질과 유효성을 검증합니다. 이러한 규칙은 JavaScript 코드를 사용하여 생성됩니다."

다음은 새 유형화 규칙을 만들 때 정의할 기본 속성입니다.

>[!BEGINTABS]

>[!TAB 제어 규칙]

1. 규칙에 대한 **[!UICONTROL 레이블]**&#x200B;을(를) 입력하십시오.

   ![제어 규칙 만들기](assets/business-rules-create-typo1.png)

1. **[!UICONTROL 추가 옵션]** 섹션에서 규칙의 내부 이름, 폴더 저장소 및 설명과 같은 고급 설정에 액세스할 수 있습니다. 규칙을 적용해야 하는 시기와 해당 경고 수준을 지정할 수도 있습니다. 자세한 내용을 보려면 아래 섹션을 확장하십시오.

   +++단계

   규칙이 적용될 배달 수명 주기의 시점을 지정합니다. **[!UICONTROL 단계]** 드롭다운 목록에서 값을 선택하십시오.

   * **[!UICONTROL 타깃팅을 시작할 때]**: 오류가 발생한 경우 개인화 단계가 실행되지 않도록 합니다.

   * **[!UICONTROL 타깃팅 후]**: 제어 규칙을 적용하려면 대상의 볼륨을 알아야 하는 경우 이 단계를 선택합니다. 예를 들어 **[!UICONTROL 증명 크기 확인]** 제어 규칙은 각 타겟팅 단계 후에 적용됩니다. 이 규칙은 증명 수신자가 너무 많은 경우 메시지 개인화를 방지합니다.

   * **[!UICONTROL 개인화 시작 시]**: 제어에서 메시지 개인화 승인이 필요한 경우 이 단계를 선택합니다. 메시지 개인화는 분석 단계 동안 수행됩니다.

   * **[!UICONTROL 분석 종료 시]**: 메시지 개인화를 완료해야 하는 검사를 적용합니다.

   +++

   +++레벨

   규칙에 대한 경고 수준 지정:

   * **[!UICONTROL 오류]**: 메시지 준비 중지

   * **[!UICONTROL 경고]**: 준비 로그에 경고를 표시합니다.

   * **[!UICONTROL 정보]**: 준비 로그에 정보를 표시합니다.

   * **[!UICONTROL 자세한 정보]**: 서버 로그에 정보를 표시합니다.

   +++

1. 규칙의 콘텐츠를 작성하려면 **코드 편집** 단추를 클릭하고 JavaScript을 사용하여 규칙에 대한 논리를 입력하십시오. 아래 예에서는 대상이 비어 있는 경우 로그에 경고를 표시하는 규칙이 만들어집니다.

   ![제어 규칙 코드 편집기](assets/business-rules-code.png)

1. **만들기**&#x200B;를 클릭합니다.


>[!TAB 필터링 규칙]

1. 규칙에 대한 **[!UICONTROL 레이블]**&#x200B;을(를) 입력하십시오.

   ![필터링 규칙 만들기](assets/business-rules-create-typo2.png)

1. **[!UICONTROL 추가 옵션]** 섹션을 확장하여 규칙의 내부 이름, 폴더 저장소 및 설명과 같은 고급 설정에 액세스합니다.

1. 규칙의 콘텐츠를 작성하려면 타겟팅 차원을 선택하고 **[!UICONTROL 규칙 추가]** 단추를 클릭하여 [규칙 빌더](../query/query-modeler-overview.md)를 사용하여 필터링 기준을 정의합니다.

   ![필터링 규칙 쿼리 모델러](assets/business-rules-query.png)

1. **만들기** 클릭

>[!ENDTABS]

### 규칙의 추가 속성 정의 {#add-properties}

이제 추가 매개 변수를 정의하겠습니다. 이 화면에서는 이전에 정의한 기본 속성을 계속 변경할 수 있습니다.

![필터링 규칙 추가 만들기](assets/business-rules-create-typo3.png)

1. 규칙을 만든 후 즉시 활성화하지 않으려면 **[!UICONTROL 활성]** 옵션을 끄십시오.

1. 규칙의 **[!UICONTROL 실행 순서]**&#x200B;를 정의합니다.

   기본적으로 유형화 규칙 순서는 50으로 설정됩니다. 동일한 메시지 처리 단계 동안 동일한 유형의 여러 규칙이 실행될 때 유형화 규칙이 실행되는 시퀀스를 관리하도록 이 값을 조정합니다. 예를 들어 실행 순서가 20인 필터링 규칙은 실행 순서가 30인 필터링 규칙 이전에 실행됩니다.

1. 규칙과 연결할 **[!UICONTROL 채널]**&#x200B;을(를) 선택하십시오.

규칙을 메시지에 적용하기 위해 유형화에서 참조할 준비가 되었습니다.

## 유형화에서 참조 유형화 규칙 {#add-rules}

유형화에서 하나 이상의 규칙을 참조하려면 다음 단계를 수행합니다.

1. **[!UICONTROL 유형화]** 탭으로 이동하여 규칙을 참조할 유형화를 엽니다.

1. **[!UICONTROL 유형화 규칙]** 탭을 선택하고 **[!UICONTROL 규칙 추가)]** 단추를 클릭합니다.

   ![유형화 규칙 인터페이스 추가](assets/business-rules-reference.png)

1. 유형화와 연결할 유형화 규칙을 하나 이상 선택하고 확인합니다.

   ![유형화 규칙 인터페이스 저장](assets/business-rules-typology-save.png)

1. **[!UICONTROL 저장]**&#x200B;을 클릭합니다.

이제 메시지에 유형화를 적용할 수 있습니다. 완료되면 선택한 유형화 규칙이 모두 실행되어 정의된 검사를 수행합니다.

## 메시지에 유형화 적용 {#message}

메시지 또는 메시지 템플릿에 유형화를 적용하려면 메시지 설정에서 유형화를 선택합니다. [게재 설정 구성 방법 알아보기](../advanced-settings/delivery-settings.md#typology)

![메시지 인터페이스에 유형화 적용](assets/business-rules-apply.png)

적용하고 나면 유형화에 포함된 유형화 규칙을 실행하여 메시지 준비 중 게재 유효성을 확인합니다. 유형화 규칙 내의 프로필 일치 기준은 게재 대상자에서 제외됩니다.