---
title: Campaign v8 Web 사용자 인터페이스 릴리스 정보
description: 최신 Campaign Web 사용자 인터페이스 릴리스에 포함된 새로운 기능 살펴보기
exl-id: a0d2ab24-1854-4ad6-8a8c-b55488b20bf9
TQID: 'https://experienceleague.adobe.com/HkI2JUqLNM805hPfVsXl-8nwR70TzxRP31V9EI4yKGA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '373'
ht-degree: 35%
---
# 릴리스 정보 {#latest-release}

>[!CONTEXTUALHELP]
>id="acw_homepage_learning_card2"
>title="릴리스 정보"
>abstract="Adobe Campaign Web 사용자 인터페이스 릴리스는 기능 배포에 대한 보다 확장 가능한 단계별 접근 방식을 고려하는 연속 게재 모델에서 작동합니다. 따라서 Campaign 릴리스 정보는 최신 기능, 개선 사항 및 수정 사항을 포함하여 한 달에 여러 번 업데이트됩니다. 정기적으로 확인하는 것이 좋습니다."

>[!BEGINSHADEBOX]

**이 페이지에서:** LINE 메시지 지원, 탐색 액세스 개선, 게재 승인 및 SMS 타겟팅 등 2026년 9월 Adobe Campaign 웹 사용자 인터페이스 릴리스를 사용하여 최신 변경 사항을 활용하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

Adobe Campaign Web 사용자 인터페이스 릴리스는 기능 배포에 대한 보다 확장 가능한 단계별 접근 방식을 고려하는 연속 게재 모델에서 작동합니다. 따라서 이들 릴리스 정보는 월별로 여러 차례 업데이트됩니다. 이들 릴리스 정보를 정기적으로 확인하십시오.

## 2026년 9월 릴리스 {#26-9-release}

_2026년 9월 22일_

### 새로운 기능 {#26-9-features}

<table>
<thead>
<tr>
<th><strong>LINE 채널</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Adobe Campaign은 이제 인기 있는 인스턴트 메시징 응용 프로그램인 <strong>LINE</strong> 채널을 지원합니다. 텍스트, 이미지 또는 비디오 콘텐츠를 사용하여 독립 실행형 게재 또는 워크플로우에서 다른 채널과 함께 LINE 메시지를 만들고 보낼 수 있습니다. <a href="../line/get-started-line.md">자세히 보기</a></p>
</td>
</tr>
</tbody>
</table>

### 개선 사항 {#26-9-improvements}

* **측면 탐색 액세스**: 관리자는 이제 측면 탐색에서 특정 메뉴 항목을 숨길 수 있습니다. [자세히 보기](../administration/schemas-browse-access.md#screen-def)
* **추가 승인 유형**: 이제 콘텐츠 및 대상 승인 외에 캠페인 게재에 대한 예산 및 게재 시작 승인이 필요할 수 있습니다. [자세히 보기](../campaigns/campaign-approvals.md#configure-approvals)
* **방문자 기반 SMS 타겟팅**: 이제 SMS 게재에 방문자 타겟 매핑을 사용할 수 있습니다. [자세히 보기](../sms/create-sms.md)
* **워크플로 취소 단추**: 새 **취소** 단추를 사용하면 워크플로에서 저장하지 않은 변경 내용을 되돌릴 수 있습니다. [자세히 보기](../workflows/orchestrate-activities.md#save-cancel)
* **여러 값을 사용하여 중복 제거**: **값 목록 팔로우** 옵션이 이제 여러 특성을 지원합니다. [자세히 보기](../workflows/activities/deduplication.md#deduplication-configuration)
* **모바일 대상 매핑**: 이제 모바일 응용 프로그램 대상에 대한 대상 매핑을 만들 수 있습니다. [자세히 보기](../administration/target-mappings.md#create-mapping)
* **외부 데이터베이스 보강**: 이제 **보강** 또는 **대상 작성** 활동에서 외부 데이터베이스의 데이터를 보강할 수 있습니다. [자세히 보기](../workflows/activities/enrichment.md#external-data)
* **파일 대상 조정**: 이제 파일에서 대상을 타깃팅할 때 수신자를 데이터베이스로 가져올지 여부를 구성할 수 있습니다. [자세히 보기](../audience/file-audience.md#upload)
* **컬렉션에 직접 조인**: 컬렉션에서 특성을 직접 선택할 때 권장 기본 옵션, 집계 함수 또는 고급 직접 조인을 사용하여 조건을 빌드하는 방법을 선택할 수 있습니다. [자세히 보기](../query/build-query.md#links)

