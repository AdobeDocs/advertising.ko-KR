---
title: '[!DNL Google Ads] 쇼핑 캠페인 구현'
description: '[!DNL Google Ads] 쇼핑 캠페인을 설정하는 워크플로에 대해 알아봅니다.'
exl-id: d80370d9-534d-4854-b7d3-1384a84320ad
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/9xk2sCRBNJdRI1az99RyUkAlL-8P9s3OD70Htmnt4r8'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '467'
ht-degree: 0%
---
# [!DNL Google Ads] 쇼핑 캠페인 구현

쇼핑 캠페인의 광고는 키워드 대신 기존 [!DNL Google Merchant Center] 제품 피드의 제품에 대한 데이터를 사용하여 광고를 표시할 방법과 위치를 결정합니다.

[!DNL Google Ads] 캠페인은 [!UICONTROL Campaign Type] &quot;[!UICONTROL Shopping Network]&quot;을(를) 사용하여 [!DNL Google Shopping Network]을(를) 타깃팅할 수 있습니다. [!DNL Google Shopping] 캠페인에 대한 설정에 우선 순위([!UICONTROL High], [!UICONTROL Medium] 또는 [!UICONTROL Low])가 포함되어 있습니다. 캠페인 수준 설정을 사용하여 선택적으로 쇼핑 광고에 로컬 인벤토리 정보를 표시할 수 있습니다.

광고 그룹 수준에서 다중 수준 *[제품 그룹](/help/search-social-commerce/manage/product-groups-manage.md)*&#x200B;을 설정하여 쇼핑 광고와 함께 표시되는 제품을 제어할 수 있습니다. 제품 그룹은 모든 제품 특성(범주, 제품 유형, 브랜드, 조건, 제품 ID 및 사용자 지정 레이블)을 기반으로 하며 &quot;[!UICONTROL All Products]&quot;을(를) 포함하지 않고 입찰에서 포함하거나 제외할 제품 그룹의 수준을 최대 7개까지 만들 수 있습니다. 일치하는 모든 제품에 대해 동일한 입찰을 사용하여 제품 그룹의 최하위 수준에서 입찰을 설정할 수 있습니다. 동일한 제품이 두 개 이상의 캠페인에 포함된 경우 [!DNL Google Ads]은(는) 캠페인 수준 우선 순위를 먼저 사용하여 광고 경매에 적합한 캠페인(및 관련 입찰)을 결정합니다. 모든 캠페인이 동일한 우선 순위를 갖는 경우 입찰이 가장 높은 캠페인이 적격입니다.

## [!DNL Google Ads] 쇼핑 캠페인을 설정하는 단계

[!DNL Google Shopping]&#x200B;(레거시 UI)에 대해 [인벤토리 피드 템플릿](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/inventory-feeds-about.md)을 사용하거나 [일괄 시트](/help/search-social-commerce/set-up/bulksheets/about.md)를 사용하거나 개별적으로 쇼핑 캠페인을 설정할 수 있습니다. 다음 지침에는 개별 엔티티 만들기에 대한 링크가 포함되어 있습니다.

1. [!DNL Google Merchant Center] 계정을 설정하고 제품 데이터로 채웁니다.

1. [검색, 소셜 및 Commerce에서  [!DNL Google Merchant Center] 계정](/help/search-social-commerce/library/merchant-account-manage.md#create-merchant-account)에서 데이터를 다운로드하도록 허용합니다.

1. [!UICONTROL Basic Settings] 탭에서 **[!UICONTROL Campaign Type]**&#x200B;이(가) **[!UICONTROL Shopping Network]**(으)로 설정된 [캠페인을 만듭니다](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create).

1. [캠페인 내에 광고 그룹을 만들고](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create), [!UICONTROL Budget Options] 탭에서 기본 **[!UICONTROL Bid]**&#x200B;을(를) 설정합니다.

   개별 제품 그룹에 대한 기본 입찰을 재정의할 수 있습니다.

1. 광고 그룹에 대한 제품 그룹 만들기:

   1. [제품 그룹 &quot;[!UICONTROL All Products]&quot;을(를) 만듭니다](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products).

   1. (선택 사항) [하위 제품 그룹을 만듭니다](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child).

   >[!NOTE]
   >쇼핑 광고를 만들 필요가 없습니다. 광고 그룹에 광고 엔터티가 포함되어 있지 않더라도 [!DNL Google Ads]에서 제품에 대한 광고를 표시합니다.

1. (선택 사항) 광고 클릭을 추적하려면 [쇼핑 광고에 대한 추적 템플릿 형식](/help/search-social-commerce/tracking/formats-click-tracking-google.md)을 사용하여 추적 URL을 만든 다음, 계정, 캠페인 또는 제품 그룹 설정에서 **[!UICONTROL Tracking Template]**&#x200B;에 추가하십시오.

1. [보고서 생성](/help/search-social-commerce/reports/management/report-manage.md): &quot;[[!UICONTROL AdWords Shopping Performance Report]](/help/search-social-commerce/reports/management/specialty/adwords-shopping-performance-report.md)&quot; 및 &quot;[[!UICONTROL Product Group Report]](/help/search-social-commerce/reports/management/basic-advanced/product-group-report.md)&quot;을(를) 통해 성능을 모니터링합니다.&quot;

1. 필요한 경우:

   1. 캠페인 예산을 조정하려면 [캠페인 설정을 편집](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit)하세요.

      캠페인이 포트폴리오의 일부인 경우 포트폴리오 설정 &quot;[!UICONTROL Auto adjust campaign budget limits]&quot;을(를) 사용하면 검색, 소셜 및 Commerce에서 포트폴리오의 모든 캠페인에 대한 예산을 최적화할 수 있습니다.

   1. [기존 제품 그룹의 최대 입찰가를 조정](/help/search-social-commerce/manage/product-groups-manage.md#node-edit-maxcpc), [더 이상 광고를 만들지 않을 제품 그룹 삭제](/help/search-social-commerce/manage/product-groups-manage.md#node-delete) 또는 [새 &quot;[!UICONTROL All Products]&quot; 제품 그룹](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products) 또는 [새 하위 제품 그룹](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child)을 추가하여 추가 제품에 대한 광고를 만드십시오.

>[!NOTE]
>
>* [일괄 시트](/help/search-social-commerce/set-up/bulksheets/bulksheet-data-formats/bulksheet-data-google.md) 및 [인벤토리 피드 템플릿](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/ad-templates/template-google-shopping.md)(레거시 UI)을 사용하여 [!DNL Google Shopping] 캠페인 및 제품 그룹을 관리하는 데 필요한 필드를 참조하세요.
>* [!DNL Google Shopping] 캠페인에 대한 자세한 내용은 [[!DNL Google Ads] 설명서](https://support.google.com/google-ads/answer/2454022)를 참조하세요.
