---
title: '[!DNL Google Ads] 성과 최대 캠페인 구현'
description: '[!DNL Google Ads] 성과 최대 캠페인을 설정하는 워크플로에 대해 알아봅니다.'
exl-id: 4208774c-e4dd-499d-987e-933fe073c04f
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2vNnyo0W66ZuIZ3cY1nlSYWTjEPOiNXkc-ppbuxNMnI'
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
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '334'
ht-degree: 0%
---
# [!DNL Google Ads] 성과 최대 캠페인 구현

[!DNL Google Ads] 성과 최대 캠페인에서는 광고 그룹, 광고 또는 키워드를 설정하지 않습니다. 대신 캠페인 설정 내에서 헤드라인, 설명, 업로드한 이미지, 로고 및 [!DNL YouTube videos]을(를) 포함하는 자산 그룹을 하나 이상 지정합니다. [!DNL Google Ads]은(는) 채널을 기반으로 광고를 제공할 자산을 자동으로 결합합니다([!DNL YouTube], [!DNL Gmail] 또는 [!DNL Search]).

[!UICONTROL Manage] > [!UICONTROL Campaigns] 보기에서 표 및 추세 차트 형식으로 성과 데이터와 함께 기존의 성과 최대 캠페인을 볼 수 있습니다. 캠페인 수준 성과 데이터는 보고서 및 Adobe Analytics([Analytics 통합](/help/integrations/analytics/overview.md)을 사용하는 광고주용)에서도 사용할 수 있습니다. 자산 그룹 성능 데이터는 &quot;[[!UICONTROL Google Asset Group Performance Report]](/help/search-social-commerce/reports/management/specialty/google-asset-group-performance-report.md)&quot;에서 사용할 수 있습니다. [!DNL Analytics]의 성과 최대 캠페인에 대한 성과 데이터를 보려면 캠페인이 [업그레이드된 AMO ID 추적 코드](https://experienceleague.adobe.com/ko/docs/analytics/components/dimensions/amo-id#dimension-items)&#x200B;(캠페인 ID 및 광고 그룹 ID를 추적)를 사용해야 합니다.

>[!NOTE]
>
>* 이미지와 로고를 업로드하거나 [!UICONTROL Asset Library]에서 선택할 수 있습니다. [!DNL Google Merchant Center] 제품 피드에 대한 링크는 지원되지 않습니다.
>* 필요한 설정만 사용할 수 있습니다. 옵션 설정을 보려면 [!DNL Google Ads] 편집기에 로그인합니다.
>* 목록 그룹 지원을 사용할 수 없습니다. 목록 그룹에 대한 데이터를 관리하고 보려면 [!DNL Google Ads] 편집기에 로그인하십시오.

## [!DNL Google Ads] 성과 최대 캠페인을 설정하는 단계

[!UICONTROL Manage] > [!UICONTROL Campaigns] 보기에서 개별적으로 성과 최대 캠페인을 설정할 수 있습니다.

1. [!UICONTROL Basic Settings] 탭에서 **[!UICONTROL Campaign Type]**&#x200B;이(가) **[!UICONTROL Performance Max]**(으)로 설정된 [캠페인을 만듭니다](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create).

   [!UICONTROL Campaign Details], [!UICONTROL Budget Options], [!UICONTROL Campaign Targeting] 및 [!UICONTROL URL Options] 탭에서 설정을 지정하십시오. [!UICONTROL Additional Campaign Information] 탭에서 선택적으로 **[!UICONTROL Negative Keywords]**&#x200B;을(를) 입력하고 **[!UICONTROL Negative Websites]**&#x200B;을(를) 입력하거나 **[!UICONTROL Campaign Tracking]** 옵션을 재정의합니다.

1. 캠페인 설정 내의 [!UICONTROL Asset Groups] 섹션에서 자산 그룹을 만들고 캠페인에 대한 자산을 지정합니다.

   1. 이미지, 로고 및 선택적 [!DNL YouTube] 비디오를 포함하여 첫 번째 자산 그룹에 대한 설정을 지정합니다. [!UICONTROL Asset Library]에서 이미지 및 로고를 업로드하거나 선택할 수 있습니다. 비디오의 경우 [!UICONTROL Asset Library]에서 URL을 입력하거나 비디오를 선택할 수 있습니다.

      요구 사항 및 사양을 이해하려면 [자산 그룹 설정에 대한 설명](/help/search-social-commerce/manage/campaigns/campaign-settings-google.md)을 참조하세요.

   1. 필요에 따라 에셋 그룹을 추가합니다.

1. **[!UICONTROL Review and Save]**&#x200B;을(를) 클릭하고 설정을 검토한 다음 **[!UICONTROL Create]**&#x200B;을(를) 클릭합니다.

1. (선택 사항) 최적화를 위해 하이브리드 포트폴리오에 캠페인을 추가합니다.
