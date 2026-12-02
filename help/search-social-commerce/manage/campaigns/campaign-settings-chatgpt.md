---
title: '[!DNL ChatGPT Ads] 캠페인 설정'
description: '[!DNL ChatGPT Ads] 캠페인에 대한 설정을 참조합니다.'
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 260819c710e974348b01d83e22f8031bf0f5f27a
workflow-type: tm+mt
source-wordcount: '543'
ht-degree: 0%
---
# [!DNL ChatGPT Ads] 캠페인 설정

[!DNL ChatGPT]의 *광고는[!DNL OpenAI]*&#x200B;의 파일럿 기능입니다.

## [!UICONTROL Basic Settings] 탭

*새 캠페인만*

**[!UICONTROL Network]:** 광고 네트워크입니다.

**[!UICONTROL Account]:** 광고 네트워크 계정입니다.

**[!UICONTROL Campaign Type]:** 광고를 배치할 위치: [!DNL ChatGPT]에 광고를 표시하는 유일한 옵션은 *[!UICONTROL Standard]*&#x200B;입니다.

## [!UICONTROL Campaign Details] 탭

**[!UICONTROL Campaign Name]:** 계정에서 고유한 캠페인 이름.

**[!UICONTROL Status]:** 캠페인의 표시 상태: *활성* 또는 *일시 중지됨*. 새 광고 캠페인의 기본값은 *활성*&#x200B;입니다.

**[!UICONTROL Objective]:** 캠페인 목표: *[!UICONTROL Reach]*, *[!UICONTROL Clicks]* 또는 *[!UICONTROL Conversions]*. 목표는 사용 가능한 [광고 그룹 입찰 옵션](/help/search-social-commerce/manage/ad-groups/ad-group-settings-chatgpt.md)을 결정합니다. 클릭에 대해서는 대상 CPC 입찰이 지원되고 전환에 대해서는 대상 CPA 입찰이 지원됩니다. 대상 CPC 및 대상 CPA 입찰은 도달 캠페인에 사용할 수 없습니다. 캠페인을 저장한 후에는 목표를 변경할 수 없습니다.

**[!UICONTROL Billing Event]:**(목표 [!UICONTROL Conversions]의 캠페인) *[!UICONTROL Impressions (CPM)]* 또는 *[!UICONTROL Clicks (CPC)]*&#x200B;을(를) 기준으로 요금이 부과되는지 여부. 새 캠페인의 기본값은 *[!UICONTROL Impressions (CPM)]*&#x200B;입니다. 목표는 캠페인이 무엇을 위해 최적화하는지를 결정하고, 청구 이벤트는 청구 방법을 결정합니다.

캠페인에 연결할 계정의 기존 전환 이벤트 **[!UICONTROL Conversion events]:**:

* 목표가 *[!UICONTROL Conversions]*&#x200B;인 새 캠페인의 경우 정확히 하나의 이벤트를 선택하십시오. 캠페인을 저장한 후에는 이벤트를 변경할 수 없습니다.

* 목표가 *[!UICONTROL Clicks]* 또는 *[!UICONTROL Reach]*&#x200B;인 캠페인의 경우 선택적으로 여러 이벤트를 선택할 수 있습니다.

[!UICONTROL Goals] > [!UICONTROL Conversions] > [!UICONTROL ChatGPT Ads]에서 [전환 이벤트를 만들 수 있습니다](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md). 성능을 보려면 [캠페인 보기에 전환 지표를 추가](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-set-edit-sort-icon.md)하십시오.

**[!UICONTROL Location Targets]:** 캠페인에서 타겟으로 포함하거나 제외할 수 있는 사용자 지리적 위치가 지원됩니다. 기본적으로 지원되는 모든 위치가 타깃팅됩니다.

* 모든 위치를 타깃팅하려면 위치를 선택하지 마십시오.

* 위치와 자식 위치를 포함하려면 인접한 원을 한 번 클릭합니다.

* 위치와 그 자식 위치를 제외하려면 인접한 원을 두 번 클릭합니다.

* 위치를 해당 하위 구성 요소(예: 지역, 지역 또는 도시)로 확장하려면 위치 이름을 클릭합니다.

* 위치를 검색하려면 입력 필드에 해당 위치의 처음 세 문자 이상을 입력하거나 붙여넣습니다.

**[!UICONTROL Platform Targets]:**(선택 사항) 광고를 실행할 수 있는 장치 플랫폼: *[!UICONTROL Android app]*, *[!UICONTROL Android web]*, *[!UICONTROL Desktop web]*, *[!UICONTROL iOS app]* 및 *[!UICONTROL iOS web]*. 기본적으로 모든 플랫폼이 선택됩니다. 타깃팅의 범위를 좁히려면 타깃팅하지 않을 플랫폼을 제거합니다. 최소 하나 이상의 플랫폼을 타겟팅해야 합니다.

**[!UICONTROL Landing Page Suffix]:**(선택 사항) 정보를 추적하기 위해 랜딩 페이지 URL의 끝에 추가할 모든 매개 변수입니다. 예: `param1=value1&param2=value2`

**[!UICONTROL Include audience]:**(선택 사항) 사용자가 캠페인에서 광고를 볼 수 있는 계정의 기존 [사용자 지정 대상](/help/search-social-commerce/targeting/audiences/audience-manage.md#audience-chatgpt-create). 준비된 대상자와 최소 25,000명의 일치하는 사용자가 있는 대상자만 선택할 수 있습니다. 대상 크기는 정확한 수가 아닌 범위로 표시됩니다.

**[!UICONTROL Exclude audience]:**(선택 사항) 사용자가 캠페인에서 광고를 볼 수 없는 계정의 기존 [사용자 지정 대상](/help/search-social-commerce/targeting/audiences/audience-manage.md#audience-chatgpt-create). 준비된 대상만 선택할 수 있습니다. 일치하는 사용자가 25,000명 미만인 준비된 대상은 포함할 수 없어도 제외할 수 있습니다.

아직 처리 중이거나, 일치하는 사용자가 없거나, 처리가 실패한 대상자는 포함 또는 제외할 수 없습니다.

**[!UICONTROL Budget type]:** 캠페인 예산 유형: *[!UICONTROL Daily budget]* 또는 *[!UICONTROL Campaign total budget]*. 캠페인을 저장한 후에는 예산 유형을 변경할 수 없습니다.

**[!UICONTROL Budget]:** 지정한 예산 유형의 예산(계정 통화)입니다. 일일 예산의 경우 최소 25개 또는 캠페인 총 예산의 경우 100개입니다.

<!-- **[!UICONTROL Start Date]:** -->

{{$include /help/_includes/start-date.md}}

<!-- **[!UICONTROL End Date]:** -->

{{$include /help/_includes/end-date.md}}

## [!UICONTROL Campaign Tracking] 탭

**[!UICONTROL Enable Tracking]:** 캠페인에 대해 [!UICONTROL Search, Social, & Commerce Tracking]에서 랜딩 페이지 접미사 기반 추적을 사용할지 여부를 지정합니다. 새 캠페인은 초기에 계정의 추적 설정을 사용합니다. 개별 캠페인에 대한 설정을 변경할 수 있습니다.

[!DNL Adobe Analytics]에게 캠페인 데이터를 보내려면 계정 설정[&#128279;](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#adobe-analytics)의 [!UICONTROL Set up Adobe Analytics] 탭에서 보고서 세트도 선택하십시오.

>[!MORELIKETHIS]
>
>* [캠페인 관리](campaign-manage.md)
>* [픽셀 만들기 [!DNL ChatGPT Ads] 픽셀](/help/search-social-commerce/goals/conversions/conversion-pixel-chatgpt-create.md)
>* [전환 이벤트 만들기 [!DNL ChatGPT Ads] 2&rbrace;](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md)
