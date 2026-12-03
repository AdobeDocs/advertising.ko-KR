---
title: '[!DNL ChatGPT Ads]에 대한 전환 이벤트 만들기'
description: 픽셀 기반 전환 이벤트를 만들어 ChatGPT 광고 캠페인을 추적하거나 최적화하는 방법을 알아봅니다.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5c8abd9803b9b84634160c93c29da110e232b2a0
workflow-type: tm+mt
source-wordcount: '198'
ht-degree: 0%
---
# [!DNL ChatGPT Ads]에 대한 전환 이벤트 만들기

*Beta 기능*

전환 이벤트는 [!DNL ChatGPT Ads] 캠페인에 대해 측정하는 웹 사이트 작업을 정의합니다. [campaign](campaign-manage.md#campaign-settings)을(를) 구성할 때 전환 이벤트를 선택하여 캠페인에 대한 전환으로 계산되는 웹 사이트 작업을 정의할 수 있습니다.

이벤트를 만들기 전에 전환 활동의 소스로 사용할 동일한 전환 광고 계정에 대해 [추적 픽셀을 만듭니다](conversion-pixel-create.md).

1. 주 메뉴에서 **[!UICONTROL Conversational Ads Beta]**&#x200B;을(를) 클릭합니다.

1. 하위 메뉴에서 **[!UICONTROL Conversions]**&#x200B;을(를) 클릭합니다.

1. 오른쪽 상단에서 광고주와 [!DNL ChatGPT Ads] 계정을 선택합니다.

1. **[!UICONTROL Conversion Events]** 탭을 클릭합니다.

1. **[!UICONTROL Create event]**&#x200B;을(를) 클릭합니다.

1. 이벤트 설정을 지정합니다.

   * **[!UICONTROL Conversion name]:** 이름을 1-30자로 입력하십시오. 이 이름은 보고 및 캠페인 설정에 표시됩니다.

   * **[!UICONTROL Data source]:** 이벤트를 보내는 픽셀을 선택합니다.

   * **[!UICONTROL Base event]:** 추적할 작업(예: *만들어진 순서* 또는 *만들어진 잠재 고객*)을 선택하십시오. 사용자 지정 작업을 지정하려면 **[!UICONTROL Enter custom event]**&#x200B;을(를) 선택한 다음 **[!UICONTROL Custom event name]**&#x200B;을(를) 입력하십시오. 1-64개의 소문자, 숫자, 밑줄(`_`) 또는 하이픈(`-`)을 사용합니다. 사용자 지정 이벤트 이름은 기본 제공 이벤트 이름 또는 `custom`일 수 없습니다.

   * **[!UICONTROL Attribution window]:** *7일*, *14일* 또는 *30일*(기본값)을 선택합니다.

1. **[!UICONTROL Create event]**&#x200B;을(를) 클릭합니다.

>[!MORELIKETHIS]
>
>* [DSP의  [!DNL ChatGPT Ads] 정보](about.md)
>* [추적 픽셀 만들기](conversion-pixel-create.md)
>* [대화형 광고 캠페인 관리](campaign-manage.md)
