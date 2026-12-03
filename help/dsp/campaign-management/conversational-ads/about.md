---
title: DSP의 [!DNL ChatGPT Ads] 정보
description: 자격, 온보딩, Adobe Analytics 추적, 청구 및 캠페인 관리를 포함하여 DSP의 ChatGPT 광고에 대해 알아봅니다.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 381a983bb0dd81bdf7eb169c5630cee59a127f42
workflow-type: tm+mt
source-wordcount: '431'
ht-degree: 0%
---
# DSP의 [!DNL ChatGPT Ads] 정보

*Beta 기능*

[!DNL Adobe] DSP과 [!DNL OpenAI Ads]의 통합을 통해 [!DNL ChatGPT]개의 대화 내에 표시되는 [!DNL ChatGPT Ads]개의 채팅 카드 광고를 실행할 수 있습니다. 이 기능을 위해 DSP은 대화형 광고 계정을 만들고 조직을 대신하여 미디어를 구입합니다. ads.openai.com에서 광고 계정에 액세스할 수 없습니다. 이 기능을 사용하여 [!DNL ChatGPT Ads]과(와) 직접 관계를 설정하지 않고도 AI 미디어를 테스트합니다.

구조가 다른 일반 DSP 캠페인과 별도로 캠페인, 광고 그룹 및 광고를 포함한 [!DNL ChatGPT Ads] 대화 광고 계정을 관리합니다. 또한 DSP 캠페인과 별도로 [캠페인, 광고 그룹 및 광고에 대한 성과 데이터를  [!DNL ChatGPT Ads] 볼 수 있습니다](campaign-manage.md#campaign-views-about).

[!UICONTROL Conversational Ads]에서, 계정에 대해 [추적 픽셀을 만들고](conversion-pixel-create.md), [전환 이벤트](conversion-event-create.md), [사용자 지정 대상을 관리하고](audience-manage.md), [변경 기록을 보고](change-history-view.md)할 수도 있습니다.

## 적격성 {#eligibility}

다음은 이 기능의 적격성을 결정합니다.

* **기존 [!DNL Search, Social, & Commerce] 고객:** 광고주가 이미 [!DNL Search, Social, & Commerce]을(를) 사용하고 있는 경우 [DSP이 아닌 검색, 소셜 및 Commerce에서  [!DNL ChatGPT Ads] 캠페인을 만들고 관리](/help/search-social-commerce/manage/campaigns/campaign-manage.md)합니다.

* **제한된 업종:** 모든 범주의 광고주가 대화 광고 계정을 만들 수 있습니다. 금융 서비스 및 의료 서비스와 같은 제한된 범주는 [!DNL OpenAI]개의 추가 검토를 필요로 하며 사안별로 승인됩니다. 계정 생성은 광고 전달을 보장하지 않습니다.

선택한 광고주가 적격하지 않은 경우 [!UICONTROL Accounts] 및 [!UICONTROL Campaigns] 탭에 원인이 표시됩니다. 광고주 선택기를 사용하여 다른 광고주로 전환할 수 있습니다.

이 기능을 사용하려면 [!DNL Adobe] 계정 팀에 문의하여 온보딩 프로세스를 시작하십시오.

## [!DNL ChatGPT Ads]에 대한 [!DNL Adobe Analytics] 추적 {#analytics-tracking}

[!DNL Adobe Analytics for Advertising] 통합을 통해 [!DNL Analytics]에서 [!DNL ChatGPT Ads] 캠페인과 연결된 웹 사이트 활동을 측정할 수 있습니다. DSP은 집계 캠페인 지표(노출 횟수, 클릭 수 및 미디어 지출) 및 클릭 수준 추적기(고유 식별자 [ef_id] 및 광고 수준 식별자 [광고 그룹 ID, 캠페인 ID 및 광고 계정 ID] 포함)에 다음 정보를 [!DNL Analytics]에 보냅니다.

[!DNL Adobe] 계정 팀에 문의하여 광고주의 통합이 [!DNL ChatGPT Ads] 데이터를 받도록 구성되어 있는지 확인하십시오. 캠페인 데이터를 추적하고 보고하려면 광고주의 [!DNL Analytics] 통합에 이미 지정된 보고서 세트를 사용하는 대신 각 [!DNL ChatGPT Ads] 계정에 대해 [!DNL Analytics] 보고서 세트를 지정합니다.

계정을 만들거나 편집할 때 추적을 활성화하고 [계정 설정](account-manage.md#account-settings)에서 보고서 세트를 지정하십시오. [캠페인 설정](campaign-manage.md#campaign-settings)에서 개별 캠페인에 대한 추적을 활성화하거나 비활성화할 수도 있습니다.

이 설정은 [!DNL OpenAI] [추적 픽셀](conversion-pixel-create.md) 및 [전환 이벤트](conversion-event-create.md)를 만드는 것과 별개입니다.

## 청구 {#billing}

 [!DNL ChatGPT Ads] account[&#128279;](account-manage.md#account-settings)에 사용된 통화 및 시간대에 관계없이 DSP 계정에 대한 청구 통화 및 청구 시간대를 사용하여 다른 인보이스와 함께 월말에 [!DNL ChatGPT Ads] 사용에 대해 청구됩니다. 청구 관련 질문은 [!DNL Adobe] 계정 팀에 문의하십시오.

>[!MORELIKETHIS]
>
>* [대화 광고 계정 관리 [!DNL ChatGPT Ads] 대화 광고 계정](account-manage.md)
>* [대화 광고 캠페인, 광고 그룹 및 광고 관리 [!DNL ChatGPT Ads] 2&rbrace;](campaign-manage.md)
