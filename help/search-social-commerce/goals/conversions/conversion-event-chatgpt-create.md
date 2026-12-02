---
title: '[!DNL ChatGPT Ads] 전환 이벤트 만들기'
description: '[!DNL ChatGPT Ads] 계정에 대한 전환 이벤트를 만들고 캠페인과 연결하는 방법을 알아봅니다.'
feature: Conversions
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: e6916c1b-e939-4e0b-99f5-768e83e1e99f
    internal-label: Conversion tracking
subfeature_v2:
  - id: d068b149-b9d1-421c-9033-a51495366ddc
    internal-label: Conversions
source-git-commit: fe08aecf6e525edee125f7022160b14451492b25
workflow-type: tm+mt
source-wordcount: '314'
ht-degree: 0%
---
# [!DNL ChatGPT Ads] 전환 이벤트 만들기

[!DNL ChatGPT]의 *광고는[!DNL OpenAI]*&#x200B;의 파일럿 기능입니다.

전환 이벤트는 구매 또는 등록과 같이 측정할 작업을 정의합니다. [!DNL ChatGPT Ads] 계정에 대한 이벤트를 만든 다음 캠페인과 연결합니다.

시작하기 전에 계정에 대해 [픽셀을 만들고 구현](conversion-pixel-chatgpt-create.md)하세요. 전환 이벤트를 만들려면 전환을 편집할 수 있는 권한이 필요합니다.

## 전환 이벤트 만들기

1. 메인 메뉴에서 **[!UICONTROL Goals]>[!UICONTROL Conversions]**&#x200B;을(를) 클릭합니다.

1. **[!UICONTROL ChatGPT Ads]** 탭을 클릭합니다.

1. **[!UICONTROL ChatGPT ad account]** 목록에서 계정을 선택합니다.

1. **[!UICONTROL Conversion Events]**&#x200B;을(를) 클릭한 다음 오른쪽 상단의 **[!UICONTROL Create conversion event]**&#x200B;을(를) 클릭합니다.

1. [전환 이벤트 설정](#conversion-event-settings)을 지정하십시오.

1. **[!UICONTROL Create event]**&#x200B;을(를) 클릭합니다.

검색, 소셜 및 Commerce에서 이벤트를 만들어도 웹 사이트에서는 이벤트가 구현되지 않습니다. [!DNL OpenAI] [전환 측정 지침](https://help.openai.com/en/articles/20001409-conversion-measurement)에 따라 웹 사이트에서 해당 이벤트를 전송하십시오.

## 전환 이벤트 설정 {#conversion-event-settings}

**[!UICONTROL Conversion name]:** 1~30자의 이름입니다. 이 이름은 보고 및 캠페인 설정에 표시됩니다.

**[!UICONTROL Data source]:** 이벤트를 보내는 픽셀입니다. 계정의 기존 픽셀을 선택합니다. 사용 가능한 픽셀이 없으면 먼저 [픽셀을 만듭니다](conversion-pixel-chatgpt-create.md).

**[!UICONTROL Base event]:** 추적할 작업입니다(예: *[!UICONTROL Order created]* 또는 *[!UICONTROL Registration completed]*).

사용자 지정 이벤트를 지정하려면 *[!UICONTROL Enter custom event]*&#x200B;을(를) 선택하고 이벤트 이름을 입력하십시오. 소문자, 숫자, 밑줄 또는 하이픈을 1~64개 사용합니다. 이름은 기본 제공 이벤트 이름일 수 없으며 웹 사이트에서 보낸 사용자 지정 이벤트와 일치해야 합니다.

**[!UICONTROL Attribution window]:** 전환을 광고 상호 작용으로 특성을 지정하는 데 사용되는 기간: *[!UICONTROL 7 days]*, *[!UICONTROL 14 days]* 또는 *[!UICONTROL 30 days]*. 기본값은 *[!UICONTROL 30 days]*&#x200B;입니다.

## 이벤트를 캠페인과 연결

[캠페인을 만들거나 편집](/help/search-social-commerce/manage/campaigns/campaign-manage.md)할 때 **[!UICONTROL Campaign Details]** 탭의 **[!UICONTROL Conversion events]**&#x200B;에서 이벤트를 선택합니다.

* 목표가 *[!UICONTROL Conversions]*&#x200B;인 새 캠페인의 경우 정확히 하나의 이벤트를 선택하십시오. 캠페인을 저장한 후에는 이벤트를 변경할 수 없습니다.

* 목표가 *[!UICONTROL Clicks]* 또는 *[!UICONTROL Reach]*&#x200B;인 캠페인의 경우 선택적으로 여러 이벤트를 선택할 수 있습니다.

전환 성능을 보려면 [전환 지표를 캠페인 보기에 추가](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-set-edit-sort-icon.md)하십시오.

>[!MORELIKETHIS]
>
>* [픽셀 만들기 [!DNL ChatGPT Ads] 픽셀](conversion-pixel-chatgpt-create.md)
>* [[!DNL ChatGPT Ads] 캠페인 설정](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)
