---
audience: end-user
title: 데이터 업데이트 워크플로우 활동 사용
description: 데이터 업데이트 워크플로우 활동을 사용하는 방법 알아보기
exl-id: db978482-43f6-48a7-8d8d-4b921eb610b2
TQID: 'https://experienceleague.adobe.com/XEGIeWi9D0dUYRFTD-fRY3P2BEpbOTvmm9aD06uq8RA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '516'
ht-degree: 10%
---
# 데이터 업데이트 {#update-data}

>[!BEGINSHADEBOX]

**이 페이지에서:** 데이터베이스의 데이터에 대한 대량 업데이트를 수행할 수 있도록 작업 유형을 선택하고, 대상 레코드를 식별하고, 필드 및 조건을 정의한 다음 중복 관리를 위한 고급 옵션을 검토하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

**데이터 업데이트** 활동은 **데이터 관리** 활동입니다. 데이터베이스의 필드에 대한 대량 업데이트를 수행할 수 있습니다. 데이터 업데이트를 사용자 지정할 수 있는 몇 가지 옵션이 있습니다.

<!--
The **Operation type** field lets you choose the process to be carried out on the data in the database. Select the first option to add data or update it if it has already been added. You can also only add data, only update data, or delete data. Select the **Update and merge collections** to select a primary record to link duplicates to, and delete those duplicates safely.

Specify how to identify the records in the database: if data relate to an existing targeting dimension, select the **Using the targeting dimension** option and select the targeting dimension and fields to update. Otherwise, specify one or more custom links to identify the data in the database, or directly use reconciliation keys.

Select the fields to update and reconciliation settings. You can use the **Auto-mapping** option to automatically identify the fields to be updated.

The **Advanced options** section lets you specify additional settings to manage data and duplicates.

Toggle the **Generate an outbound transition** option to add an outbound transition that will be activated at the end of the execution of the **Update data** activity. The update generally marks the end of a targeting workflow, and therefore the option is not activated by default.

Toggle the **Generate an outbound transition for rejects** option to add an outbound transition containing records that have not been correctly processed after the update (for example, if there is a duplicate). The update generally marks the end of a targeting workflow, and therefore the option is not activated by default.
-->

## 데이터 업데이트 활동 구성 {#update-data-configuration}

**데이터 업데이트** 활동을 구성하려면 활동을 워크플로우에 추가하고 레이블을 정의합니다.

![데이터 업데이트 활동](../assets/workflow-update-data.png)

### 작업 유형

**작업 유형** 필드를 사용하면 데이터베이스의 데이터에 대해 수행할 프로세스를 선택할 수 있습니다.

* **삽입 또는 업데이트**: 데이터베이스에 레코드가 이미 있는 경우 데이터를 삽입하거나 업데이트합니다.
* **삽입**: 데이터만 삽입합니다. 이미 존재하는 레코드는 업데이트되지 않습니다. 조정 기준이 정의된 경우, 조정되지 않은 레코드만 추가됩니다.
* **업데이트**: 데이터베이스에 이미 있는 레코드의 데이터만 업데이트합니다.
* **삭제**: 데이터를 삭제합니다.

**일괄 처리 크기** 필드를 사용하면 업데이트할 인바운드 전환 요소의 수를 선택할 수 있습니다. 예를 들어 500을 지정하면 처음 처리된 500개의 레코드가 업데이트됩니다.

### 레코드 식별

이 섹션에서는 데이터베이스의 레코드를 식별하는 방법을 지정할 수 있습니다.

* 데이터 항목이 기존 타겟팅 차원과 관련된 경우 **타겟팅 차원 사용** 옵션을 선택하고 **업데이트할 타겟팅 차원** 필드에서 선택합니다.
* **사용자 지정 링크 사용**&#x200B;을 선택하고 데이터베이스의 데이터를 식별할 수 있는 링크를 하나 이상 지정할 수도 있습니다.
* 선택한 작업 유형을 업데이트해야 하는 경우 **조정 규칙 사용** 옵션을 사용하십시오.

### 업데이트할 필드

**업데이트할 필드** 섹션에서 업데이트를 적용할 필드를 추가합니다. 필요한 경우 이 업데이트가 수행되도록 조건을 추가합니다. 조건을 정의하려면 **다음 경우 고려** 필드를 사용하십시오. 조건은 목록 순서대로 적용됩니다. 업데이트 순서를 변경하려면 오른쪽의 화살표를 사용합니다. 동일한 대상 필드를 여러 번 사용할 수 있습니다.

**자동 매핑** 단추를 사용하여 필드를 자동으로 연결합니다. 자동 연결은 이름이 같은 필드를 검색합니다.

**삽입 또는 업데이트** 작업 유형 중에 각 필드에 적용할 작업을 개별적으로 선택하십시오. **작업 유형** 필드를 사용하여 원하는 값을 지정하십시오.

### 고급 옵션

**고급 옵션** 섹션에서 데이터 업데이트 및 중복 관리를 처리하는 추가 옵션을 지정할 수 있습니다.

<!--
* **Disable automatic key management**
* **Disable audit**
* **Empty the destination value if the source value is empty**
* **Update all columns with matching names**
* **Ignore records which concern the same target**: only the first in the list of expressions will be considered
-->

마지막 두 옵션을 사용하면 특정 작업을 수행할 수 있습니다.

* **아웃바운드 전환을 생성합니다**: 실행 종료 시 활성화될 아웃바운드 전환을 만듭니다. 업데이트는 일반적으로 타겟팅 워크플로우 끝에 신호를 보내므로 옵션은 기본적으로 활성화되지 않습니다.

* **거부에 대한 아웃바운드 전환을 생성합니다**: 업데이트 후 올바르게 처리되지 않은 레코드가 포함된 아웃바운드 전환을 만듭니다(예: 중복된 경우). 업데이트는 일반적으로 타겟팅 워크플로우의 끝을 표시하며 옵션은 기본적으로 활성화되지 않습니다.