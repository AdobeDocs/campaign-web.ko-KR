---
audience: end-user
title: 이메일 디자이너 콘텐츠 구성 요소 사용
description: 이메일에 콘텐츠 구성 요소를 사용하는 방법 알아보기
exl-id: a77e7438-4bd3-4f99-a166-b98094a1292b
TQID: 'https://experienceleague.adobe.com/iT-8fzpVcEzhMpuUynQB3uvnA8FcJoJfnzb9-hsN5Vo'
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
source-wordcount: '1556'
ht-degree: 29%
---
# 콘텐츠 구성 요소 사용 {#content-components}

>[!CONTEXTUALHELP]
>id="ac_content_components_email"
>title="콘텐츠 정보"
>abstract="콘텐츠 구성 요소는 이메일 레이아웃 제작에 사용할 수 있는 빈 콘텐츠 플레이스홀더입니다."

>[!CONTEXTUALHELP]
>id="ac_content_components_landing_page"
>title="콘텐츠 정보"
>abstract="콘텐츠 구성 요소는 랜딩 페이지 레이아웃 제작에 사용할 수 있는 빈 콘텐츠 플레이스홀더입니다."

>[!CONTEXTUALHELP]
>id="ac_content_components_fragment"
>title="콘텐츠 정보"
>abstract="콘텐츠 구성 요소는 콘텐츠 조각 레이아웃 제작에 사용할 수 있는 빈 콘텐츠 플레이스홀더입니다."

>[!CONTEXTUALHELP]
>id="ac_content_components_template"
>title="콘텐츠 정보"
>abstract="콘텐츠 구성 요소는 템플릿 레이아웃 제작에 사용할 수 있는 빈 콘텐츠 플레이스홀더입니다."

>[!BEGINSHADEBOX]

**이 페이지에서:** 전자 메일 Designer의 전자 메일 구조에 콘텐츠 구성 요소를 추가하고, 컨테이너를 사용하여 별도의 스타일을 적용하고, 받는 사람을 다른 페이지로 안내하는 단추를 구성하여 전자 메일의 각 요소를 사용자 지정하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

전자 메일 콘텐츠를 만들 때 **[!UICONTROL 콘텐츠]** 구성 요소를 사용하면 전자 메일에 배치한 후 사용할 수 있는 비어 있는 원시 구성 요소로 전자 메일을 개인화할 수 있습니다.

전자 메일 레이아웃을 정의하는 **[!UICONTROL 구조]**&#x200B;에 필요한 수만큼 **[!UICONTROL 콘텐츠]**&#x200B;를 추가할 수 있습니다.

## 콘텐츠 구성 요소 추가 {#add-content-components}

이메일에 콘텐츠 구성 요소를 추가하고 필요에 맞게 조정하려면 아래 단계를 따르십시오.

1. 이메일 Designer에서 [기존 콘텐츠](existing-content.md)를 사용하거나 **[!UICONTROL 구조]**&#x200B;를 빈 콘텐츠로 끌어다 놓아 이메일 레이아웃을 정의합니다. [방법 알아보기](create-email-content.md)

1. 선택한 **[!UICONTROL 콘텐츠]**&#x200B;를 관련 구조 내부에 끌어다 놓습니다.

   ![콘텐츠 구성 요소를 전자 메일 Designer 구조에 끌어다 놓는 방법을 보여 주는 스크린샷입니다.](assets/email_designer_add_content_components.png){zoomable="yes"}

   >[!NOTE]
   >
   >여러 구성 요소를 단일 구조 및 구조의 각 열에 추가할 수 있습니다.

1. 상황별 **[!UICONTROL 설정]** 탭을 사용하여 각 구성 요소에 대한 옵션을 조정합니다. 예를 들어 데스크탑 또는 모바일 디바이스에만 표시하거나 둘 다에 표시하도록 선택합니다. 이 탭에서 링크 옵션을 관리할 수도 있습니다. [링크 관리에 대해 자세히 알아보기](message-tracking.md)

1. **[!UICONTROL 스타일]** 탭을 사용하여 각 구성 요소의 스타일 특성을 조정합니다. 예를 들어 각 구성 요소의 텍스트 스타일, 패딩 또는 여백을 변경합니다. [정렬 및 패딩에 대해 자세히 알아보기](alignment-and-padding.md)

   ![전자 메일 Designer의 콘텐츠 구성 요소에 대한 설정 탭을 표시하는 스크린샷입니다.](assets/email_designer_content_components_settings.png){zoomable="yes"}

1. 오른쪽 창에 있는 **[!UICONTROL 콘텐츠]**&#x200B;의 고급 메뉴에서 필요에 따라 콘텐츠 구성 요소를 삭제하거나 복제합니다.

## 컨테이너 {#container}

간단한 컨테이너를 추가하여 다른 콘텐츠 구성 요소를 추가할 수 있습니다. 이렇게 하면 컨테이너에 특정 스타일을 적용할 수 있습니다. 이는 내부에 사용된 구성 요소와 다릅니다.

예를 들어 **[!UICONTROL 컨테이너]** 구성 요소를 추가한 다음 해당 컨테이너 내부에 [버튼](#button) 구성 요소를 추가하면 컨테이너에는 특정 배경을 사용하고 단추에는 다른 배경을 사용합니다.

![전자 메일 Designer에서 컨테이너 구성 요소를 추가하는 방법을 보여 주는 스크린샷입니다.](assets/email_designer_container_component.png){zoomable="yes"}

## 버튼 {#buttons}

**[!UICONTROL 버튼]** 구성 요소를 사용하여 이메일에 하나 이상의 버튼을 삽입하고 이메일 대상자를 다른 페이지로 리디렉션할 수 있습니다.

1. **[!UICONTROL 콘텐츠]** 목록에서 **[!UICONTROL 버튼]** 구성 요소를 드래그하여 **[!UICONTROL 구조]** 구성 요소에 놓습니다.

   ![이메일 Designer에서 단추 구성 요소를 드래그 앤 드롭하는 방법을 보여 주는 스크린샷](assets/email_designer_13.png){zoomable="yes"}

1. 텍스트를 개인화하고 **[!UICONTROL 설정]** 및 **[!UICONTROL 스타일]** 탭에 액세스하려면 새로 추가한 단추를 클릭하십시오.

   ![전자 메일 Designer의 단추 구성 요소에 대한 설정 탭을 표시하는 스크린샷입니다.](assets/email_designer_14.png){zoomable="yes"}

1. **[!UICONTROL 설정]** 탭의 **[!UICONTROL URL]** 필드에서 단추를 클릭할 때 리디렉션할 URL을 추가합니다.

1. **[!UICONTROL Target]** 드롭다운 목록을 사용하여 콘텐츠가 표시되는 방식을 선택하십시오.

   * **[!UICONTROL None]**: 링크를 클릭한 프레임과 동일한 프레임에서 링크를 엽니다(기본값).
   * **[!UICONTROL Blank]**: 새 창이나 탭에서 링크를 엽니다.
   * **[!UICONTROL Self]**: 링크를 클릭한 프레임과 동일한 프레임에서 링크를 엽니다.
   * **[!UICONTROL Parent]**: 상위 프레임에서 링크를 엽니다.
   * **[!UICONTROL Top]**: 최상위 창에서 링크를 엽니다.

   ![전자 메일 Designer의 단추 구성 요소에 대한 대상 옵션을 보여 주는 스크린샷입니다.](assets/email_designer_15.png){zoomable="yes"}

1. **[!UICONTROL 스타일]** 탭에서 **[!UICONTROL 테두리]**, **[!UICONTROL 크기]**, **[!UICONTROL 여백]** 등의 스타일 특성을 변경하여 단추를 개인화할 수 있습니다.

## 텍스트 {#text}

**[!UICONTROL 텍스트]** 구성 요소를 사용하여 전자 메일에 텍스트를 삽입하고 스타일(테두리, 크기, 패딩 등)을 조정합니다. **[!UICONTROL 설정]** 및 **[!UICONTROL 스타일]** 탭 사용.

1. **[!UICONTROL 콘텐츠]** 메뉴에서 **[!UICONTROL 텍스트]**&#x200B;을(를) **[!UICONTROL 구조]** 구성 요소로 끌어다 놓습니다.

   ![이메일 Designer에서 텍스트 구성 요소를 드래그 앤 드롭하는 방법을 보여 주는 스크린샷](assets/email_designer_11.png){zoomable="yes"}

1. 텍스트를 개인화하고 **[!UICONTROL 설정]** 및 **[!UICONTROL 스타일]** 탭에 액세스하려면 새로 추가한 구성 요소를 클릭합니다.

1. 상황별 도구 모음에서 다음 옵션을 사용하여 텍스트를 변경합니다.

   ![전자 메일 Designer에서 텍스트 편집 도구 모음을 표시하는 스크린샷입니다.](assets/email_designer_27.png){zoomable="yes"}

   * **[!UICONTROL 텍스트 스타일 변경]**: 텍스트에 굵게, 기울임꼴, 밑줄 또는 취소선을 적용합니다.
   * **맞춤 변경**: 텍스트를 왼쪽, 오른쪽, 가운데 또는 양쪽 맞춤 중에서 선택합니다.
   * **[!UICONTROL 목록 만들기]**: 글머리 기호 또는 번호 목록을 텍스트에 추가합니다.
   * **[!UICONTROL 제목 설정]**: 텍스트에 최대 6개의 제목 수준을 추가합니다.
   * **글꼴 크기**: 텍스트의 글꼴 크기를 픽셀 단위로 선택합니다.
   * **[!UICONTROL 이미지 편집]**: Adobe Experience Manager Assets 라이브러리 또는 컴퓨터에서 텍스트 구성 요소에 이미지를 추가하거나 Adobe Campaign 인스턴스에서 사용할 수 있는 이미지를 다시 사용합니다. [자세히 알아보기](#image)
   * **[!UICONTROL 소스 코드 표시]**: 텍스트의 소스 코드를 표시합니다. 소스 코드는 수정할 수 없습니다.
   * **[!UICONTROL 복제]**: 텍스트 구성 요소의 복사본을 추가합니다.
   * **[!UICONTROL 삭제]**: 이메일에서 선택한 텍스트 구성 요소를 삭제합니다.
   * **[!UICONTROL 개인화 추가]**: 개인화 필드를 추가하여 프로필 데이터의 콘텐츠를 사용자 정의합니다.
   * **[!UICONTROL 조건부 콘텐츠 사용]**: 조건부 콘텐츠를 추가하여 구성 요소의 콘텐츠를 타겟팅된 프로필로 조정하십시오.

1. **[!UICONTROL 스타일]** 탭에서 텍스트 색상, 글꼴 모음, 테두리, 패딩, 여백 등의 다른 스타일 특성을 조정합니다.

   ![전자 메일 Designer의 텍스트 구성 요소에 대한 스타일 탭을 표시하는 스크린샷입니다.](assets/email_designer_12.png){zoomable="yes"}

## 구분선 {#divider}

**[!UICONTROL 구분선]** 구성 요소를 사용하여 이메일의 레이아웃과 콘텐츠를 구성하기 위한 구분선을 삽입할 수 있습니다.

**[!UICONTROL 스타일]** 탭에서 선 색상, 스타일, 높이 등의 스타일 특성을 조정할 수 있습니다.

![전자 메일 Designer에서 분할자 구성 요소를 추가하는 방법을 보여 주는 스크린샷입니다.](assets/email_designer_16.png){zoomable="yes"}

## HTML {#HTML}

**[!UICONTROL HTML]** 구성 요소를 사용하여 기존 HTML의 일부를 복사하여 붙여 넣으십시오. 이를 통해 자유 모듈식 HTML 구성 요소를 만들어 외부 콘텐츠를 재사용할 수 있습니다.

1. **[!UICONTROL 구성 요소]**&#x200B;에서 **[!UICONTROL HTML]** 구성 요소를 드래그하여 **[!UICONTROL 구조]** 구성 요소에 놓습니다.

   ![이메일 Designer에서 HTML 구성 요소를 드래그 앤 드롭하는 방법을 보여 주는 스크린샷](assets/email_designer_22.png){zoomable="yes"}

1. 새로 추가된 구성 요소를 클릭한 다음 상황별 도구 모음에서 **[!UICONTROL 소스 코드 표시]**&#x200B;를 선택하여 HTML을 추가합니다.

   ![이메일 Designer에서 HTML 구성 요소에 대한 소스 코드 옵션을 보여 주는 스크린샷.](assets/email_designer_23.png){zoomable="yes"}

>[!NOTE]
>
>외부 콘텐츠가 이메일 Designer을 준수하도록 하려면 [메시지를 처음부터 만들고](create-email-content.md) 기존 이메일의 콘텐츠를 구성 요소로 복사하는 것이 좋습니다.

## 이미지 {#image}

**[!UICONTROL 이미지]** 구성 요소를 사용하여 전자 메일에 이미지를 삽입합니다.

1. **[!UICONTROL 콘텐츠]** 메뉴에서 **[!UICONTROL 이미지]**&#x200B;을(를) **[!UICONTROL 구조]** 구성 요소로 끌어다 놓습니다.

   ![이메일 Designer에서 이미지 구성 요소를 드래그 앤 드롭하는 방법을 보여 주는 스크린샷](assets/email_designer_9.png){zoomable="yes"}

1. 다음 옵션 중 하나를 선택하여 이미지를 추가합니다.

   ![이메일 Designer의 이미지 구성 요소에 대한 옵션을 보여 주는 스크린샷입니다.](assets/email_designer_28.png){zoomable="yes"}

   +++**[!UICONTROL 찾아보기]**

   Adobe Experience Manager Assets 라이브러리에서 이미지를 선택하려면 이 옵션을 선택하십시오.

   >[!IMPORTANT]
   >
   >이 옵션을 사용하려면 활성 Adobe Experience Manager as a Cloud Service 라이선스가 필요합니다.

   폴더를 탐색하여 필요한 특정 에셋을 찾거나 검색 창을 사용하여 에셋을 효율적으로 찾습니다. 에셋을 찾으면 **[!UICONTROL 선택]**&#x200B;을 클릭합니다.

   ![전자 메일 Designer에서 자산 선택 프로세스를 보여 주는 스크린샷입니다.](assets/email_designer_29.png){zoomable="yes"}

   Adobe Experience Manager에서 에셋을 업로드하고 추가하는 방법에 대한 자세한 내용은 [Adobe Experience Manager as a Cloud Service 설명서](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/assets/manage/add-assets.html?lang=ko)를 참조하세요.

   +++

   +++**[!UICONTROL 가져오기]**

   컴퓨터에서 새 이미지를 업로드하려면 이 옵션을 선택합니다. 파일은 Adobe Campaign 인스턴스에서 공개 리소스로 업로드됩니다.

   +++

   +++**[!UICONTROL 공개 리소스 가져오기]**

   이전에 이메일 Designer에서 가져온 파일 또는 클라이언트 콘솔의 공개 리소스로 가져온 파일과 같이 Adobe Campaign 인스턴스에서 이미 사용할 수 있는 이미지를 선택하려면 이 옵션을 선택합니다.

   ![전자 메일 Designer에서 공개 리소스 선택 프로세스를 보여 주는 스크린샷입니다.](assets/email_designer_30.png){zoomable="yes"}

   이름으로 리소스를 검색합니다. 필터를 사용하고 열을 다시 구성할 수도 있습니다.

   >[!NOTE]
   >
   >보안 제한은 클라이언트 콘솔과 동일합니다. 사용자 권한에 따라 액세스 권한이 있는 리소스만 선택할 수 있습니다.

   리소스를 선택한 다음 **[!UICONTROL 확인]**&#x200B;을 클릭합니다.

   +++

1. 새로 추가한 구성 요소를 클릭하고 **[!UICONTROL 설정]** 탭을 사용하여 이미지 속성을 설정합니다.

   * **[!UICONTROL 이미지 제목]**&#x200B;을 통해 이미지의 제목을 정의할 수 있습니다.
   * **[!UICONTROL 대체 텍스트]** 속성을 사용하면 이미지에 연결된 캡션을 정의할 수 있습니다. 이는 대체 HTML 속성에 해당합니다.

   ![전자 메일 Designer의 이미지 구성 요소에 대한 설정 탭을 표시하는 스크린샷입니다.](assets/email_designer_10.png){zoomable="yes"}

1. 대상자를 다른 콘텐츠로 리디렉션하기 위한 링크를 추가합니다. [자세히 알아보기](message-tracking.md)

1. **[!UICONTROL 스타일]** 탭을 사용하여 여백, 테두리 및 기타 스타일과 같은 다른 스타일 특성을 조정합니다.

## 소셜 {#social}

**[!UICONTROL 소셜]** 구성 요소를 사용하면 이메일 콘텐츠에 소셜 미디어 페이지에 대한 링크를 삽입할 수 있습니다.

1. **[!UICONTROL 구성 요소]** 메뉴에서 **[!UICONTROL 소셜]** 구성 요소를 드래그하여 **[!UICONTROL 구조]** 구성 요소에 놓습니다.

1. 새로 추가된 구성 요소를 클릭합니다.

1. **[!UICONTROL 설정]** 탭의 **[!UICONTROL 소셜]** 필드에서 추가 또는 제거할 소셜 미디어를 선택합니다.

   ![전자 메일 Designer에서 소셜 구성 요소에 대한 설정 탭을 표시하는 스크린샷입니다.](assets/email_designer_20.png){zoomable="yes"}

1. **[!UICONTROL 이미지 크기]** 필드에서 아이콘의 크기를 선택합니다.

1. 각 소셜 미디어 아이콘을 클릭하여 대상자가 리디렉션되는 **[!UICONTROL URL]**&#x200B;을 구성합니다.

   ![이메일 Designer의 소셜 미디어 아이콘에 대한 URL 구성을 보여주는 스크린샷입니다.](assets/email_designer_21.png){zoomable="yes"}

1. 필요한 경우 **[!UICONTROL Source]** 필드에서 각 소셜 미디어의 아이콘을 변경합니다.

1. **[!UICONTROL 스타일]** 탭에서 스타일, 여백, 테두리 및 기타 스타일과 같은 다른 스타일 특성을 조정합니다.
