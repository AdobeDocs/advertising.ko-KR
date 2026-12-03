---
title: '[!DNL Google Ads] 및 [!DNL Microsoft Advertising]의 대상 관리'
description: Google 광고 및 Microsoft Advertising에 대한 대상 타겟 및 입찰 조정을 관리하는 방법을 알아봅니다.
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: cab5e6126ed2f5a2a5a5e2c67a56f54f98363129
workflow-type: tm+mt
source-wordcount: '787'
ht-degree: 0%
---
# [!DNL Google Ads] 및 [!DNL Microsoft Advertising]의 대상 관리

*[!DNL Google Ads]및 [!DNL Microsoft Advertising] 계정만*

>[!NOTE]
>
>이 페이지의 프로시저는 [!DNL ChatGPT Ads]에 적용되지 않습니다. [!DNL ChatGPT Ads] 캠페인에서 사용자 지정 대상을 타깃팅하려면 [!UICONTROL Targets] 보기가 아닌 [캠페인 설정](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)의 &quot;[!UICONTROL Include audience]&quot; 설정에서 선택하십시오.

[!DNL Google Ads]개의 캠페인과 광고 그룹 및 [!DNL Microsoft Advertising]개의 광고 그룹이 동일한 광고 네트워크에서 특정 [대상자](audience-manage.md)를 타깃팅할 수 있습니다. 광고 네트워크는 대상이 타겟팅되어야 하는 대상의 크기를 결정합니다.

대상자 타겟은 기존 대상자를 캠페인 또는 광고 그룹과 연결합니다. 기존 타겟의 입찰 조정 및 상태를 편집할 수 있습니다.

>[!NOTE]
>
>[대상 제외](audience-exclusions.md)는 항상 대상을 재정의합니다.

## [!UICONTROL Targets] 보기 정보 {#audience-targets-view-about}

[!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Targets] 보기는 선택한 광고주에 대해 필터링된 보기의 대상 대상을 나열합니다.

데이터를 보려면 [!UICONTROL View Audiences] 권한이 필요합니다. 대상을 만들고, 편집하고, 상태를 변경하고, 삭제하려면 [!UICONTROL Edit Audience Targets] 권한이 필요합니다.

### 사용 가능한 작업

* [대상자 타겟 구성](#audience-targets-create)

* [대상 타겟 입찰 조정 및 상태 편집](#audience-targets-edit)

* [대상 타겟의 상태 변경 또는 삭제](#audience-targets-status)

* [선택한 행의 모든 데이터를 클립보드에 복사](#copy-to-clipboard)

## 대상자 타겟 구성 {#audience-targets-create}

대상을 만들려면 [!UICONTROL Edit Audience Targets] 권한이 필요합니다.

1. 주 메뉴에서 **[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;을(를) 클릭한 다음 **[!UICONTROL Targets]** 탭을 클릭합니다.

1. **[!UICONTROL Create Target]**&#x200B;을(를) 클릭합니다.

1. **[!UICONTROL Basic Settings]**&#x200B;에서 광고 네트워크 및 계정을 선택합니다.

1. 계정에서 대상을 한 명 이상 선택합니다. 목록을 검색할 수 있습니다.

   [!DNL Google Ads] 고객 일치 대상은 검색 및 쇼핑 캠페인에만 사용할 수 있습니다.

1. 타겟팅할 캠페인 또는 광고 그룹을 하나 이상 선택하십시오.

   * 캠페인을 선택하려면 **[!UICONTROL Campaigns]** 열에서 캠페인 옆에 있는 선택 원을 클릭합니다.

   * 개별 광고 그룹을 선택하려면 캠페인 옆에 있는 화살표를 클릭하여 **[!UICONTROL Adgroups]** 열을 표시한 다음, 적용 가능한 각 광고 그룹 옆에 있는 선택 원을 클릭합니다.

   * 특정 캠페인 또는 광고 그룹을 찾으려면 해당 열 머리글에서 필터 아이콘을 클릭하고 검색 텍스트를 입력합니다.

   선택 항목이 **[!UICONTROL Selection]** 영역의 **[!UICONTROL Included]** 아래에 나타납니다. 캠페인과 해당 광고 그룹을 독립적으로 선택할 수 있습니다.

1. **[!UICONTROL Review and Save]**&#x200B;을(를) 클릭합니다.

1. 선택 사항을 검토합니다. 변경하려면 해당 섹션에서 **[!UICONTROL Edit]**&#x200B;을(를) 클릭하십시오.

1. **[!UICONTROL Create]**&#x200B;을(를) 클릭합니다.

대상을 만든 후 입찰 조정을 선택적으로 설정하려면 [대상을 편집](#audience-targets-edit)하십시오.

## 대상 타겟 입찰 조정 및 상태 편집 {#audience-targets-edit}

한 번에 하나 이상의 대상 타겟을 편집할 수 있습니다. 변경 사항은 선택한 모든 대상에 적용됩니다.

**[!UICONTROL Bid Adjustment]** 열에서 값을 클릭하여 데이터 테이블에서 직접 단일 대상의 입찰 조정을 편집할 수도 있습니다.

>[!NOTE]
>
>상위 캠페인이 CPC 입찰 전략을 사용하고 대상자 타겟에 대한 입찰 조정 값을 자동 최적화하도록 구성된 포트폴리오에 있는 경우 검색, 소셜 및 Commerce은 입찰 수정자를 자동으로 최적화합니다. [!DNL Microsoft Advertising] 동적 리마케팅 대상 대상에 대한 입찰 수정자가 최적화되지 않았습니다.

1. 주 메뉴에서 **[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;을(를) 클릭한 다음 **[!UICONTROL Targets]** 탭을 클릭합니다.

1. 편집할 각 대상 옆의 확인란을 선택합니다.

   여러 행 선택에 대한 팁은 &quot;[여러 행 선택](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md)&quot;을 참조하십시오.

1. 일괄 작업 도구 모음에서 **[!UICONTROL Edit]**&#x200B;을(를) 클릭합니다.

1. [대상 대상 설정](#audience-targets-edit-settings)을(를) 편집합니다.

   기존 값을 유지하려면 필드를 변경하지 않고 그대로 둡니다.

1. **[!UICONTROL Save]**&#x200B;을(를) 클릭합니다.

## 대상 타겟의 상태 변경 또는 삭제 {#audience-targets-status}

활성 대상 대상을 일시 중지하여 해당 대상에 대한 입찰을 비활성화한 후 나중에 활성화하여 입찰을 다시 시작할 수 있습니다. 활성 또는 일시 중지된 타겟을 삭제할 수도 있습니다.

1. 주 메뉴에서 **[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;을(를) 클릭한 다음 **[!UICONTROL Targets]** 탭을 클릭합니다.

1. (선택 사항) 특정 대상 타겟을 포함하도록 목록을 필터링합니다.

1. 상태를 변경할 각 대상 옆의 확인란을 선택합니다.

1. 일괄 작업 도구 모음에서 다음 중 하나를 클릭합니다.

   * **[!UICONTROL Activate]**&#x200B;을(를) 클릭하여 선택한 대상을 활성화합니다.

   * **[!UICONTROL Pause]**&#x200B;을(를) 클릭하여 선택한 대상을 일시 중지합니다.

   * **[!UICONTROL Delete]**&#x200B;하여 선택한 대상을 삭제합니다.

1. 확인 메시지에서 **[!UICONTROL Confirm]**&#x200B;을(를) 클릭합니다.

## 선택한 행의 모든 데이터를 클립보드에 복사 {#copy-to-clipboard}

보기에 표시되는 적용된 필터 및 열에 따라 선택한 행에 표시되는 정보를 복사합니다. 정보는 탭으로 구분된 값(TSV)으로 저장됩니다.

1. 데이터를 복사할 각 행 옆의 확인란을 선택합니다.

1. 일괄 작업 도구 모음에서 **[!UICONTROL Copy]**&#x200B;을(를) 클릭합니다.

## 대상 타겟 설정 {#audience-targets-edit-settings}

*기존 대상 대상*

**[!UICONTROL Bid Modifier]:** 대상 입찰 조정을 변경하는 방법:

* *[!UICONTROL Set To]:* 기존 입찰 조정을 지정된 비율로 바꿉니다.

* *[!UICONTROL Increase]:* 지정한 비율만큼 기존 값을 늘립니다.

* *[!UICONTROL Decrease]:* 지정한 비율만큼 기존 값을 줄입니다.

[!UICONTROL Increase] 및 [!UICONTROL Decrease]에 대해 음수가 아닌 값을 입력하십시오.

설정된 값의 경우 0%는 입찰가를 조정하지 않습니다. 다른 지원되는 값은 -90%에서 900%까지입니다. 예를 들어 키워드 수준의 입찰이 1 USD이고 대상 입찰 조정이 50%인 경우 해당 대상에 대한 입찰은 1.50 USD으로 증가합니다.

**[!UICONTROL Status]:** **[!UICONTROL Active]**&#x200B;을(를) 선택하여 입찰을 활성화하거나 **[!UICONTROL Paused]**&#x200B;을(를) 선택하여 대상에 대한 입찰을 비활성화합니다.

단일 타겟을 편집하면 현재 상태가 선택됩니다. 여러 대상을 편집하면 필드에 **[!UICONTROL No change]**&#x200B;이(가) 처음에 표시됩니다.

**[!UICONTROL Project Name]:** 편집 작업의 선택적 이름으로, **[!UICONTROL ADDITIONAL DETAILS]**&#x200B;에서 사용할 수 있습니다. 이름은 자동으로 생성되며, 변경할 수 있습니다.

**[!UICONTROL Description]:** 편집 작업에 대한 선택적 설명으로, **[!UICONTROL ADDITIONAL DETAILS]**&#x200B;에서 사용할 수 있습니다.

>[!MORELIKETHIS]
>
>* [대상자 관리](audience-manage.md)
>* [대상 제외 관리 [!DNL Google Ads] 및 [!DNL Microsoft Advertising]](audience-exclusions.md)
