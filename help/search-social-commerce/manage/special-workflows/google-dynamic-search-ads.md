---
title: '[!DNL Google Ads] 동적 검색 광고 구현'
description: '[!DNL Google Ads] 동적 검색 광고를 설정하는 워크플로에 대해 알아봅니다.'
exl-id: 69e5069f-3f82-4ee3-841a-0c1292677223
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2HsYFUdcvlEr9-LZHMtgS07jZ5A0DOMEj-byGZlf6aE'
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
source-wordcount: '599'
ht-degree: 0%
---
# [!DNL Google Ads] 동적 검색 광고 구현

광고 수준 또는 키워드 및 광고 수준 추적만 포함하는 *[!DNL Google Ads]개의 검색 전용 캠페인*

동적 검색 광고는 키워드 대신 웹 사이트의 콘텐츠를 사용하여 광고를 표시할 시기를 결정합니다. 광고 그룹에 대해 별도의 동적 검색 타겟을 설정하거나 웹 사이트 콘텐츠를 사용하여 광고를 타겟팅하는 캠페인 수준 설정을 선택하여 콘텐츠가 동적 검색 광고를 타겟팅하는 데 사용되는 웹 사이트의 페이지를 정의할 수 있습니다.

개별적으로 또는 일괄 시트를 사용하여 동적 검색 광고를 설정할 수 있습니다. 다음 지침에는 개별 엔티티 만들기에 대한 링크가 포함되어 있습니다.

## [!DNL Google Ads]개의 동적 검색 광고를 설정하는 단계

1. 동적 검색 광고에 대한 [캠페인을 만들기](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create):

   1. [!UICONTROL Budget Options] 탭에서 처음에는 캠페인 예산을 일일 검색 캠페인 지출의 10%로 설정합니다.

      광고가 가치를 입증하면 나중에 예산을 늘릴 수 있습니다.

   1. (웹 사이트의 콘텐츠를 기반으로 [!DNL Google Ads]에 동적 검색 광고를 표시하려면) [!UICONTROL DSA Options] 탭에서 **[!UICONTROL Website Domain]**&#x200B;의 루트 도메인과 **[!UICONTROL DSA Language]**&#x200B;의 도메인 언어를 지정합니다.

      >[!NOTE]
      >
      >타겟팅할 [!DNL Google Ads] 유기 검색 인덱스로 도메인을 인덱싱해야 합니다. 또한 도메인에 여러 언어로 된 페이지가 포함되어 있고 이러한 페이지를 모두 타겟팅하려면 각 언어에 대해 별도의 캠페인을 만듭니다.

      웹 사이트 도메인을 사용하여 광고를 타깃팅하지 않는 경우 각 광고 그룹에 대해 동적 검색 타겟을 만듭니다(4단계 참조). 대상을 [개별적으로](/help/search-social-commerce/targeting/dynamic-search-target-manage.md#auto-target-create)만들거나 [일괄 시트](/help/search-social-commerce/set-up/bulksheets/about.md)를 사용할 수 있습니다.

   1. [!UICONTROL Basic Settings] 탭에서 **[!UICONTROL Campaign Type]**&#x200B;을(를) 표시 네트워크가 아닌 **[!UICONTROL Search Network Only]**(으)로 설정합니다.

   1. (선택 사항) [!UICONTROL Additional Campaign Information] 탭의 **[!UICONTROL Negative Keywords]**&#x200B;에서 키워드를 제외합니다.

   1. (선택 사항) [!UICONTROL URL Options] 탭에서 캠페인 수준 **[!UICONTROL Tracking Template]**&#x200B;을(를) 구성하십시오. 이는 계정 수준 추적 템플릿을 무시하지만 더 낮은 수준에서 재정의할 수 있습니다.

      (서버측 추적이 없는 Adobe Analytics을 사용하는 광고주) 검색, 소셜 및 Commerce의 데이터 피드에 대한 추적을 [!DNL Analytics]에 포함하려면 AMO ID 추적 코드를 계정 수준 [!UICONTROL Landing Page Suffix]에 추가하여 최종 URL에 코드를 추가합니다. 하위 수준 접미사는 계정 수준 접미사를 재정의하므로 재정의하는 접미사에 AMO ID를 포함합니다. &quot; [!DNL Analytics]&#x200B;[&#128279;](/help/integrations/analytics/ids.md)에서 사용하는 Adobe Advertising ID&quot;를 참조하십시오.&quot;

1. 다음 단계를 포함하여 캠페인 내에서 [광고 그룹을 만듭니다](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create).

   1. [!UICONTROL Ad Group Details] 탭에서 **[!UICONTROL Ad Group Type]**&#x200B;을(를) **[!UICONTROL Search Dynamic]**(으)로 설정합니다.

   1. [!UICONTROL Budget Options] 탭에서 모든 광고에 대해 기본값 **[!UICONTROL Bid]**&#x200B;을(를) 설정합니다.

      구성 시 개별 동적 검색 타겟에 대한 기본 입찰을 재정의할 수 있습니다.

   1. (선택 사항) [!UICONTROL URL Options] 탭에서 광고 그룹 수준 **[!UICONTROL Tracking Template]**&#x200B;을(를) 구성합니다. 이 메서드는 더 높은 수준의 추적 템플릿을 무시하지만 광고 수준에서 재정의할 수 있습니다.

1. 광고 그룹 내에서 [각 동적 검색 광고를 만듭니다](/help/search-social-commerce/manage/ads/ad-manage.md#ad-create).

   [!UICONTROL Basic Settings]에서 네트워크, 계정, 캠페인, 광고 그룹 및 광고 유형을 선택한 다음 [확장된 동적 검색 광고 설정](/help/search-social-commerce/manage/ads/ad-settings-google-dsa.md)을 지정하십시오.

   [!DNL Google Ads]은(는) 각 광고의 헤드라인, 표시 URL 및 랜딩 페이지 URL을 동적으로 생성합니다. 필요에 따라 리디렉션 및 추적을 [!UICONTROL Tracking URL]의 광고 수준 **[!UICONTROL Tracking Template]**&#x200B;에 추가할 수 있습니다. 이는 더 높은 수준의 추적 템플릿을 무시합니다.

1. (캠페인 설정의 [!UICONTROL DSA Options] 탭에 루트 도메인과 도메인에 대한 언어를 포함하지 않을 때 필요함. 그렇지 않으면 선택 사항) 광고 그룹에 대해 [동적 검색 대상 만들기](/help/search-social-commerce/targeting/dynamic-search-target-manage.md#auto-target-create). 광고 그룹 수준 입찰을 타겟 수준 입찰로 선택적으로 대체할 수 있습니다.

   타겟은 광고 네트워크가 웹 사이트에 있는 페이지의 전체 또는 하위 집합을 사용하여 동적 검색 광고를 타깃팅할지 여부를 정의합니다. 성능을 가장 잘 추적하려면 동적 검색 대상당 하나의 광고 그룹으로 캠페인을 구성하고 모든 기준을 타깃팅하는 광고 그룹을 포함하십시오.

1. 필요에 따라 [캠페인 설정을 편집](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit)하여 캠페인 예산을 조정하고 추가 키워드를 캠페인에서 제외하여 트래픽을 세분화합니다.
