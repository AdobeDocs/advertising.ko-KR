---
title: '[!DNL ChatGPT Ads]에 대한 추적 픽셀 만들기'
description: 추적 픽셀을 만들고 코드를 복사하여 ChatGPT 광고에 대한 웹 사이트 활동을 측정하는 방법에 대해 알아봅니다.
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
source-wordcount: '195'
ht-degree: 0%
---
# [!DNL ChatGPT Ads]에 대한 추적 픽셀 만들기

*Beta 기능*

웹 사이트 활동을 [!DNL ChatGPT Ads]&#x200B;(으)로 보낼 추적 픽셀을 만듭니다. 픽셀은 하나의 [대화형 광고 계정](account-manage.md)에 속하며 계정 간에 공유할 수 없습니다. 픽셀을 만든 후 [픽셀을 사용하는 전환 이벤트를 만듭니다](conversion-event-create.md). 각 캠페인은 최적화하거나 추적할 전환 이벤트를 지정할 수 있습니다.

이러한 추적 픽셀은 DSP의 [!UICONTROL Settings] > [!UICONTROL Conversions] 보기에서 전환 지표와 별도로 관리됩니다.

1. 주 메뉴에서 **[!UICONTROL Conversational Ads Beta]**&#x200B;을(를) 클릭합니다.

1. 하위 메뉴에서 **[!UICONTROL Conversions]**&#x200B;을(를) 클릭합니다.

1. 오른쪽 상단에서 광고주와 [!DNL ChatGPT Ads] 계정을 선택합니다.

1. **[!UICONTROL Pixels]** 탭을 클릭합니다.

1. **[!UICONTROL Create pixel]**&#x200B;을(를) 클릭합니다.

1. 3~30자 중 **[!UICONTROL Pixel name]**&#x200B;자를 입력하십시오.

1. **[!UICONTROL Create pixel]**&#x200B;을(를) 클릭합니다.

1. **[!UICONTROL Copy pixel code]** 대화 상자에서 **[!UICONTROL Copy pixel code]**&#x200B;을(를) 클릭하여 코드를 복사합니다.

   **[!UICONTROL Copy pixel ID]**&#x200B;을(를) 클릭하여 ID를 별도로 복사할 수도 있습니다.

1. **[!UICONTROL Done]**&#x200B;을(를) 클릭합니다.

1. 활동을 측정할 웹 사이트의 모든 페이지에 픽셀 코드를 추가합니다.

픽셀 구현 및 이벤트 전송에 대한 자세한 내용은 [!DNL OpenAI] [전환 측정 설명서](https://help.openai.com/en/articles/20001409-conversion-measurement){target="_blank"}를 참조하십시오.

[픽셀을 사용하는 전환 이벤트를 만듭니다](conversion-event-create.md).

>[!MORELIKETHIS]
>
>* [DSP의  [!DNL ChatGPT Ads] 정보](about.md)
>* [전환 이벤트 만들기](conversion-event-create.md)
>* [대화형 광고 캠페인 관리](campaign-manage.md)
