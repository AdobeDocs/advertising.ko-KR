---
title: '[!DNL ChatGPT Ads]픽셀 만들기'
description: '[!DNL ChatGPT Ads] 계정의 픽셀을 만들고 해당 설치 코드를 복사하는 방법을 알아봅니다.'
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
source-wordcount: '230'
ht-degree: 0%
---
# [!DNL ChatGPT Ads]픽셀 만들기

[!DNL ChatGPT]의 *광고는[!DNL OpenAI]*&#x200B;의 파일럿 기능입니다.

[!DNL ChatGPT Ads] 픽셀은 [!DNL ChatGPT Ads] 계정에 대한 웹 사이트 활동을 측정합니다. 픽셀을 만들어 구현한 후에는 [전환 이벤트](conversion-event-chatgpt-create.md)의 데이터 원본으로 사용할 수 있습니다. 각 픽셀은 선택한 광고주용으로 저장되며 광고주 간에 공유할 수 없습니다.

시작하기 전에 [광고 계정을 연결](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#create-account)하여 [검색], [소셜] 및 [Commerce]을 확인하세요. 픽셀을 만들려면 전환을 편집할 수 있는 권한이 필요합니다.

[!DNL ChatGPT Ads]에서 전환 측정이 작동하는 방식과 측정 품질을 개선하는 방법에 대한 자세한 내용은 [[!DNL ChatGPT Ads] 전환 측정에 대한 설명서](https://help.openai.com/en/articles/20001409-conversion-measurement)를 참조하십시오.

1. 메인 메뉴에서 **[!UICONTROL Goals]>[!UICONTROL Conversions]**&#x200B;을(를) 클릭합니다.

1. **[!UICONTROL ChatGPT Ads]** 탭을 클릭합니다.

1. **[!UICONTROL ChatGPT ad account]** 목록에서 계정을 선택합니다.

1. **[!UICONTROL Pixel]**&#x200B;을(를) 클릭한 다음 오른쪽 상단의 **[!UICONTROL Create pixel]**&#x200B;을(를) 클릭합니다.

1. 3~30자로 **[!UICONTROL Pixel name]**&#x200B;을(를) 입력하십시오.

1. **[!UICONTROL Create pixel]**&#x200B;을(를) 클릭합니다.

1. **[!UICONTROL Copy Pixel Code]** 대화 상자에서 코드 옆에 있는 ![픽셀 코드 복사](/help/search-social-commerce/assets/clone-new.png "픽셀 코드 복사&#x200B;")**[!UICONTROL Copy pixel code]**&#x200B;를 클릭합니다.

   **[!UICONTROL Pixel ID]**&#x200B;을(를) 개별적으로 복사하려면 ID 옆에 있는 ![픽셀 ID 복사](/help/search-social-commerce/assets/clone-new.png "픽셀 ID 복사&#x200B;")**[!UICONTROL Copy pixel ID]**&#x200B;를 클릭합니다.

1. 복사된 코드를 활동 및 전환을 측정할 웹 사이트의 각 페이지에 추가합니다. 추적할 픽셀과 이벤트를 구현하려면 [!DNL OpenAI] [변환 측정 지침](https://help.openai.com/en/articles/20001409-conversion-measurement)을(를) 따르십시오.

그런 다음 픽셀을 데이터 소스로 사용하는 [전환 이벤트를 만듭니다](conversion-event-chatgpt-create.md).

>[!MORELIKETHIS]
>
>* [전환 이벤트 만들기 [!DNL ChatGPT Ads] 2&rbrace;](conversion-event-chatgpt-create.md)
>* [[!DNL ChatGPT Ads] 캠페인 설정](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)
