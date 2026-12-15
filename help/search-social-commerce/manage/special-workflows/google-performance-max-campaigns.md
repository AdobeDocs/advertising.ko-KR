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
source-git-commit: e8b0ea68e69738457b4cd7b7384209ff92216736
workflow-type: tm+mt
source-wordcount: '762'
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

## 우수 사례

* 제품 카테고리 또는 서비스 유형과 같은 공통 테마를 중심으로 각 자산 그룹을 구성합니다. 동일한 그룹의 에셋을 결합하여 광고를 만들 수 있으므로 에셋이 함께 작동하는지 확인하십시오. 다양한 고품질 텍스트, 이미지 및 비디오 자산을 제공하여 더 많은 광고 포맷과 인벤토리를 지원합니다. [!DNL Google Ads] 도움말 &quot;[자산 그룹의 작동 방식](https://support.google.com/google-ads/answer/10724748?hl=en)&quot;을 참조하세요.

* 결과를 평가하기 전에 [!DNL Google Ads] 머신 러닝에 데이터를 수집하고 성능을 최적화할 수 있는 시간을 제공하기 위해 최소 6주 동안 새 캠페인을 실행하십시오. 이 초기 학습 기간 동안 예산, 입찰 전략 또는 캠페인 상태를 자주 변경하지 마십시오. [!DNL Google Ads] 도움말 &quot;[모든 비즈니스 유형에 대한 성능 최대 캠페인에 대한 최적화 팁](https://support.google.com/google-ads/answer/11385582?hl=en)&quot;을 참조하세요.

## 검색 캠페인과의 상호 작용

성과 최대 캠페인은 키워드 기반 검색 캠페인을 보완합니다. [!DNL Google Ads]은(는) 동일한 계정의 여러 캠페인이 검색과 일치할 수 있을 때 제공할 적격 광고를 결정합니다.

* 검색어와 동일한 적합한 정확한 일치 키워드는 성과 최대 캠페인보다 우선 순위가 높습니다. 모든 일치 유형의 검색 키워드에 대한 포괄적인 환경 설정이 아닙니다.

* 동일한 구문 및 광범위한 일치 키워드와 성과 최대 검색 테마는 다음 수준의 우선 순위를 갖습니다. 검색어와 같지 않은 후보자의 경우 [!DNL Google Ads]이(가) 관련성을 고려합니다. 후보자의 우선 순위가 같을 때 광고 순위가 가장 높은 광고가 우선 순위를 갖습니다.

* [!DNL AI Max] 검색어 일치 및 최대 성능 모두에 적합한 검색의 경우 [!DNL Google Ads]은(는) 광고 등급을 사용하여 제공되는 광고를 선택합니다.

이러한 환경 설정은 자격 여부에 따라 다릅니다. 예산 제한, 타겟팅, 낮은 검색 볼륨, 승인되지 않은 광고 또는 랜딩 페이지는 검색 캠페인이 제공되지 않을 수 있습니다. 환경 설정은 쇼핑 광고 형식에도 적용되지 않습니다.

자세한 내용과 예외에 대해서는 [!DNL Google Ads] 도움말 &quot;[Google 광고 계정 내의 광고 그룹 및 자산 그룹 우선 순위 정보](https://support.google.com/google-ads/answer/2756257?hl=en)&quot; 및 &quot;[검색 캠페인용 AI Max에 대한 자주 묻는 질문](https://support.google.com/google-ads/answer/15913066?hl=en)&quot;을 참조하십시오.

## [!DNL Google Ads]의 최대 이동 목표 성능

[!DNL Google Ads]은(는) 호텔이 광고 채널 전반에서 예약을 유도하는 데 도움이 되도록 최대 여행 목표 성능을 제공합니다. 이러한 캠페인은 속성별 자산 그룹을 사용하며 호텔 데이터의 이미지, 헤드라인, 설명 및 URL을 제안할 수 있습니다. [!DNL Google Ads]에서 속성 목록을 만들거나 기존 [!DNL Hotel Center] 계정을 연결하고 속성별 보고를 사용하여 각 호텔의 성능을 평가할 수 있습니다. [!DNL Google Ads] 내에서 직접 여행 목표 캠페인을 설정합니다. 속성별 설정 및 보고에 대해서는 [!DNL Google Ads] 도움말 &quot;[여행 목표 대비 최대 성능 정보](https://support.google.com/google-ads/answer/12200336?hl=en)&quot; 및 &quot;[여행 목표 온보딩 정보](https://support.google.com/google-ads/answer/12415140?hl=en)&quot;를 참조하십시오.
