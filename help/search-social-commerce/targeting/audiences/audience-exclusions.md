---
title: '[!DNL Google Ads] 및 [!DNL Microsoft Advertising]에 대한 대상 제외 관리'
description: Google 광고 제외를 삭제하는 방법을 포함하여 Google 광고 및 Microsoft Advertising 대상 제외에 대해 알아봅니다.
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
source-wordcount: '458'
ht-degree: 0%
---
# [!DNL Google Ads] 및 [!DNL Microsoft Advertising]에 대한 대상 제외 관리

*[!DNL Google Ads]및 [!DNL Microsoft Advertising] 계정만*

>[!NOTE]
>
>이 페이지의 프로시저는 [!DNL ChatGPT Ads]에 적용되지 않습니다. [!DNL ChatGPT Ads] 캠페인에서 사용자 지정 대상을 제외하려면 [!UICONTROL Exclusions] 보기가 아닌 [캠페인 설정](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)의 &quot;[!UICONTROL Exclude audience]&quot; 설정에서 선택합니다.

대상자 제외를 사용하면 캠페인이나 광고 그룹의 광고가 특정 [대상자](audience-manage.md)의 사용자에게 표시되지 않습니다.

이 보기에서는 기존 대상 제외를 편집할 수 없습니다.

[!DNL Google Ads] 계정의 경우 대상 유형을 제외할 수 있습니다. [!DNL Microsoft Advertising] 계정의 경우 동적 리마케팅 대상자만 제외할 수 있습니다.

>[!NOTE]
>
>제외는 항상 [대상 대상](audience-targets-manage.md)을 재정의합니다.

## [!UICONTROL Exclusions] 보기 정보 {#audience-exclusions-view-about}

[!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Exclusions] 보기에는 선택한 광고주에 대해 필터링된 보기의 대상 제외가 나열됩니다.

데이터를 보려면 [!UICONTROL View Audiences] 권한이 필요합니다. 제외를 만들고 행을 선택하고 지원되는 제외를 삭제하려면 [!UICONTROL Edit Audience Exclusions] 권한이 필요합니다.

### 사용 가능한 작업

* [대상자 제외 구성](#audience-exclusions-create)

* [대상 제외 삭제](#audience-exclusions-delete)

* [선택한 행의 모든 데이터를 클립보드에 복사](#copy-to-clipboard)

## 대상자 제외 구성 {#audience-exclusions-create}

제외를 만들려면 [!UICONTROL Edit Audience Exclusions] 권한이 필요합니다.

1. 주 메뉴에서 **[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;을(를) 클릭한 다음 **[!UICONTROL Exclusions]** 탭을 클릭합니다.

1. **[!UICONTROL Create Exclusion]**&#x200B;을(를) 클릭합니다.

1. **[!UICONTROL Basic Settings]**&#x200B;에서 광고 네트워크 및 계정을 선택합니다.

1. 계정에서 대상을 한 명 이상 선택합니다. 목록을 검색할 수 있습니다.

   [!DNL Google Ads] 고객 일치 대상은 검색 및 쇼핑 캠페인에만 사용할 수 있습니다.

1. 대상자를 제외할 캠페인 또는 광고 그룹을 하나 이상 선택하십시오.

   * 캠페인을 선택하려면 **[!UICONTROL Campaigns]** 열에서 캠페인 옆에 있는 선택 원을 클릭합니다.

   * 개별 광고 그룹을 선택하려면 캠페인 옆에 있는 화살표를 클릭하여 **[!UICONTROL Adgroups]** 열을 표시한 다음, 적용 가능한 각 광고 그룹 옆에 있는 선택 원을 클릭합니다.

   * 특정 캠페인 또는 광고 그룹을 찾으려면 해당 열 머리글에서 필터 아이콘을 클릭하고 검색 텍스트를 입력합니다.

   선택 항목이 **[!UICONTROL Selection]** 영역의 **[!UICONTROL Excluded]** 아래에 나타납니다. 캠페인과 해당 광고 그룹을 독립적으로 선택할 수 있습니다.

1. **[!UICONTROL Review and Save]**&#x200B;을(를) 클릭합니다.

1. 선택 사항을 검토합니다. 변경하려면 해당 섹션에서 **[!UICONTROL Edit]**&#x200B;을(를) 클릭하십시오.

1. **[!UICONTROL Create]**&#x200B;을(를) 클릭합니다.

## 대상 제외 삭제 {#audience-exclusions-delete}

*[!DNL Google Ads]개 제외만*

[!DNL Google Ads]개 이상의 대상 제외를 삭제할 수 있습니다. 이 보기에서는 [!DNL Microsoft Advertising] 제외를 삭제할 수 없습니다.

1. 주 메뉴에서 **[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;을(를) 클릭한 다음 **[!UICONTROL Exclusions]** 탭을 클릭합니다.

1. (선택 사항) 특정 대상 제외를 포함하도록 목록을 필터링합니다.

1. 삭제할 각 [!DNL Google Ads] 제외 옆의 확인란을 선택하십시오. 선택 항목에 다른 광고 네트워크에서의 제외를 포함하지 마십시오.

   여러 행 선택에 대한 팁은 &quot;[여러 행 선택](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md)&quot;을 참조하십시오.

1. 일괄 작업 도구 모음에서 **[!UICONTROL Delete]**&#x200B;을(를) 클릭합니다.

1. 확인 메시지에서 **[!UICONTROL Confirm]**&#x200B;을(를) 클릭합니다.

## 선택한 행의 모든 데이터를 클립보드에 복사 {#copy-to-clipboard}

보기에 표시되는 적용된 필터 및 열에 따라 선택한 행에 표시되는 정보를 복사합니다. 정보는 탭으로 구분된 값(TSV)으로 저장됩니다.

1. 데이터를 복사할 각 행 옆의 확인란을 선택합니다.

1. 일괄 작업 도구 모음에서 **[!UICONTROL Copy]**&#x200B;을(를) 클릭합니다.

>[!MORELIKETHIS]
>
>* [대상자 관리](audience-manage.md)
>* [대상 관리 [!DNL Google Ads] 및 [!DNL Microsoft Advertising]](audience-targets-manage.md)
