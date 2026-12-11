---
title: 머천트 센터 계정 관리
description: Google Merchant Center 및 Microsoft Merchant Center 계정에 대한 계정 세부 정보를 만들고 관리하는 방법을 알아봅니다.
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '705'
ht-degree: 0%
---
# 머천트 센터 계정 관리

Search, Social 및 Commerce은 광고주의 [!DNL Google Merchant Center] 및 [!DNL Microsoft Merchant Center] 계정에 대한 제품 데이터를 매일 다운로드하고 표시할 수 있습니다. 검색, 소셜 및 Commerce에서 제품 데이터로 직접 작업하려면 계정 액세스 자격 증명이 포함되고 액세스가 활성화된 해당 계정 레코드를 만듭니다.

가맹점 센터 계정을 보려면 [!UICONTROL View Products] 권한이 있어야 합니다. 계정을 만들거나 편집하거나 다시 인증하려면 [!UICONTROL Edit Products] 권한이 있어야 합니다.

## [!UICONTROL Accounts] 탭 정보 {#account-view-about}

[!UICONTROL Library] > [!UICONTROL Products]에서 [!UICONTROL Accounts] 탭에 판매자 센터 계정이 나열됩니다. 이 탭에서 계정 세부 사항을 만들고 편집할 수 있습니다. [!UICONTROL Products] 탭에 제품 데이터가 나열됩니다.

### 사용 가능한 작업

* [판매자 계정 세부 정보 만들기](#create-merchant-account)

* [판매자 계정 세부 정보 편집](#edit-merchant-account)

* [판매자 계정 재인증](#reauthenticate)

* [판매자 계정에 대한 액세스 활성화 또는 비활성화](#enable-disable-merchant-account)

## 판매자 계정 세부 정보 만들기 {#create-merchant-account}

판매자 계정에 대한 제품 데이터를 검색하려면 해당 계정 레코드를 생성하고 계정에 대한 액세스를 활성화합니다.

>[!NOTE]
>
>판매자 네트워크에 실제 계정을 만들려면 해당 네트워크의 웹 사이트로 이동합니다.

1. 주 메뉴에서 **[!UICONTROL Library]>[!UICONTROL Products]**&#x200B;을(를) 클릭한 다음 **[!UICONTROL Accounts]** 탭을 클릭합니다.

1. **[!UICONTROL Create Account]** 또는 **[!UICONTROL +]**&#x200B;을(를) 클릭합니다.

   표시되는 단추는 브라우저 너비에 따라 다릅니다.

1. [!DNL Microsoft Merchant Center]에 대해 **[!UICONTROL Google Merchant Center]** 또는 **[!UICONTROL Bing Merchant Center]**&#x200B;을(를) 선택한 다음 **[!UICONTROL Next]**&#x200B;을(를) 클릭합니다.

1. [!UICONTROL Authenticate] 탭에서 광고주의 자격 증명을 사용하여 팝업 창에서 로그인을 완료하고 요청된 계정 액세스 권한을 부여합니다.

   설정 화면이 자동으로 업데이트되고 인증이 성공하면 [!UICONTROL Authentication Successful]이(가) 표시됩니다. 로그인 창을 다시 열어야 하는 경우 **[!UICONTROL Open login again]**&#x200B;을(를) 클릭합니다. 브라우저가 창을 차단하는 경우 브라우저 설정을 편집하여 사이트에 대한 팝업을 허용하십시오.

1. **[!UICONTROL Next]**&#x200B;을(를) 클릭합니다.

1. [!UICONTROL Create Account] 탭에서 계정 이름 및 스토어 ID를 포함하여 [판매자 계정 설정](#merchant-account-settings)을 지정하십시오. 제품 데이터를 검색하려면 **[!UICONTROL EF Account Type]**&#x200B;을(를) **[!UICONTROL Enabled]**(으)로 설정합니다.

1. **[!UICONTROL Save]**&#x200B;을(를) 클릭합니다.

   제품 데이터는 다음 일별 동기화 후에 사용할 수 있습니다.

## 판매자 계정 세부 정보 편집 {#edit-merchant-account}

계정 이름을 변경하거나, 액세스를 활성화 또는 비활성화하거나, 연결을 새로 고치려면 계정 세부 정보를 편집합니다. 한 번에 하나의 머천트 계정만 편집할 수 있습니다.

>[!NOTE]
>
>판매자 네트워크에서 실제 계정을 편집하려면 해당 네트워크의 웹 사이트로 이동합니다.

1. 주 메뉴에서 **[!UICONTROL Library]>[!UICONTROL Products]**&#x200B;을(를) 클릭한 다음 **[!UICONTROL Accounts]** 탭을 클릭합니다.

1. 다음 방법 중 하나로 계정을 선택합니다.

   * 계정 이름 옆의 확인란을 선택한 다음 일괄 작업 도구 모음에서 **[!UICONTROL Edit]**&#x200B;을(를) 클릭합니다.

   * 계정 이름 위에 커서를 놓고 **[!UICONTROL ...]**&#x200B;을(를) 클릭한 다음 **[!UICONTROL Edit]**&#x200B;을(를) 클릭합니다.

1. [!UICONTROL Account Details] 탭에서 [판매자 계정 설정](#merchant-account-settings)을(를) 편집합니다.

   기존 계정에 대한 제품 소스, 스토어 ID 또는 시간대를 변경할 수 없습니다.

1. **[!UICONTROL Save]**&#x200B;을(를) 클릭합니다.

## 판매자 계정 재인증 {#reauthenticate}

연결을 새로 고치거나 권한을 업데이트하려면 계정을 다시 인증하십시오.

1. [편집할 판매자 계정 설정을 엽니다](#edit-merchant-account).

1. [!UICONTROL Account Details] 탭의 [!UICONTROL Account Authentication]에서 **[!UICONTROL Re authenticate]**&#x200B;을(를) 클릭합니다.

1. 팝업 창에서 로그인을 완료하고 요청한 계정 액세스 권한을 부여합니다.

   인증이 성공하면 새 자격 증명이 저장됩니다.

1. 계정 이름 또는 사용 상태도 변경한 경우 **[!UICONTROL Save]**&#x200B;을(를) 클릭하여 변경 내용을 저장합니다.

## 판매자 계정에 대한 액세스 활성화 또는 비활성화 {#enable-disable-merchant-account}

판매자 계정을 비활성화하면 Search, Social 및 Commerce이 계정에 로그인하지 않으므로 업데이트된 제품 데이터를 검색하지 않습니다. 계정이 활성화된 동안 수집된 데이터는 여전히 저장되며, 제품 데이터를 사용하여 만든 기존 광고는 피드 템플릿 및 피드 데이터 설정에 따라 업데이트, 일시 중지 또는 삭제되지 않습니다. 나중에 계정을 활성화하여 제품 데이터 검색을 재개할 수 있습니다.

1. [편집할 판매자 계정 설정을 엽니다](#edit-merchant-account).

1. [!UICONTROL Account Details] 탭의 [!UICONTROL Account Synchronization and Management]에서 **[!UICONTROL Account Enabled]**&#x200B;을(를) 켜거나 끕니다.

1. **[!UICONTROL Save]**&#x200B;을(를) 클릭합니다.

## 판매자 계정 설정 {#merchant-account-settings}

### [!UICONTROL Create Account] 탭

*새 계정만*

**[!UICONTROL Account Name]:**(필수) 검색, 소셜 및 Commerce 내에서 계정에 대해 표시된 이름입니다.

**[!UICONTROL Store ID]:**(필수) 가맹점 센터 계정 또는 상점의 ID입니다.

**[!UICONTROL EF Account Type]:** Search, Social 및 Commerce에서 계정에 액세스하는지 여부:

* *[!UICONTROL Enabled]*(기본값): Search, Social 및 Commerce은 계정에 로그인하여 제품 데이터를 검색할 수 있습니다.

* *[!UICONTROL Disabled]:* 검색, 소셜 및 Commerce이 계정에 로그인하지 않거나 업데이트된 제품 데이터를 검색하지 않습니다.

**[!UICONTROL Time Zone]:** 계정의 표준 시간대입니다. 일치하는 시간대를 사용할 수 있는 경우 기본적으로 광고주의 시간대가 선택됩니다. 기존 계정의 값을 변경할 수 없습니다.

### [!UICONTROL Account Details] 탭

*기존 계정만*

**[!UICONTROL Account Name]:** Search, Social 및 Commerce 내에 있는 계정에 대해 표시된 이름입니다.

**[!UICONTROL Store ID]:**(읽기 전용) 머천트 센터 계정 또는 상점의 ID입니다.

**[!UICONTROL Time Zone]:**(읽기 전용) 계정의 시간대입니다.

**[!UICONTROL Account Enabled]:** Search, Social 및 Commerce이 제품 데이터를 검색하기 위해 계정에 액세스하는지 여부입니다.

**[!UICONTROL Re authenticate]:** 연결을 새로 고치거나 사용 권한을 업데이트하는 데 사용합니다.

>[!MORELIKETHIS]
>
>* [광고 네트워크 계정 정보](/help/search-social-commerce/manage/accounts/ad-network-account-about.md)
>* [쇼핑 캠페인 구현 [!DNL Google Ads] 2&rbrace;](/help/search-social-commerce/manage/special-workflows/google-shopping-campaigns.md)
>* [쇼핑 캠페인 구현 [!DNL Microsoft Advertising] 2&rbrace;](/help/search-social-commerce/manage/special-workflows/microsoft-shopping-campaigns.md)
