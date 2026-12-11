---
title: 오프라인 전환을 위해 [!DNL Microsoft Advertising] 고급 전환 구현
description: 오프라인 전환을 위해 [!DNL Microsoft Advertising]개의 향상된 전환을 설정하는 워크플로에 대해 알아봅니다.
feature: Search Campaign Management, Conversions
exl-id: 44937db7-9e80-4a5d-85c7-5bd5febc3b96
TQID: 'https://experienceleague.adobe.com/GLFczqDqV8HE5hUZt8ORAlQMNy4OqQTtMdaHoYoN10U'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
  - id: e6916c1b-e939-4e0b-99f5-768e83e1e99f
    internal-label: Conversion tracking
subfeature_v2:
  - id: d068b149-b9d1-421c-9033-a51495366ddc
    internal-label: Conversions
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '281'
ht-degree: 0%
---
# 오프라인 전환을 위해 [!DNL Microsoft Advertising] 고급 전환 구현

*[!DNL Microsoft Advertising]개의 계정만*

[[!DNL Microsoft Advertising] 향상된 전환](https://help.ads.microsoft.com/#apex/ads/en/60178)을 통해 자사 전환 데이터를 사용하여 사용자를 오프라인 전환에 매핑할 수 있습니다. 웹 사이트 리드의 결과로 발생하는 전화 또는 이메일 판매 추적과 같이 클릭 ID를 사용할 수 없는 환경에서 향상된 전환을 사용합니다.

검색, 소셜 및 Commerce 내에서 다음 작업을 수행할 수 있습니다.

* [!UICONTROL Other Networks] 탭의 [!UICONTROL Goals] > [!UICONTROL Conversions]에서 [오프라인 전환에 대한 기존 향상된 전환 보기](/help/search-social-commerce/goals/conversions/conversion-metrics-manage.md).

  검색, 소셜 및 Commerce은 광고주의 시간대에서 매일 05:00에 기존의 향상된 전환을 동기화합니다.

* 자사 오프라인 전환 데이터를 업로드하여 기존의 향상된 전환 목표에 매핑합니다.

* 보고서 내의 지표와 최적화 목표 내의 가중 지표로 고급 전환을 포함합니다.

이 기능을 사용하려면 다음 단계를 완료하십시오.

1. &quot;[향상된 전환](https://help.ads.microsoft.com/#apex/ads/en/60178)&quot;에 대한 [!DNL Microsoft Advertising] 도움말의 모든 필수 구성 요소를 따르십시오.

1. [향상된 전환 목표를  [!DNL Microsoft Advertising]](https://help.ads.microsoft.com/#apex/ads/en/60178) 내에 설정합니다.

1. 필요한 경우 해시된 이메일 주소 또는 전화 번호를 포함한 자사 데이터를 업로드하여 지정된 계정에 대한 전환에 기여합니다. [검색, 소셜 및 Commerce](/help/search-social-commerce/goals/conversions/conversions-upload-offline-enhanced-conversions.md) 또는 [!DNL Microsoft Advertising] 내에서 이 단계를 완료할 수 있습니다.

   * 검색, 소셜 및 Commerce 내에서 [!DNL Microsoft Excel] 형식으로 템플릿을 다운로드하고, 변환 데이터를 입력하고 로컬에 파일을 저장한 다음 편집된 파일을 업로드할 수 있습니다.

     업로드된 모든 데이터는 실시간으로 [!DNL Microsoft Advertising]에 동기화됩니다.

   * [!DNL Microsoft Advertising] 내의 데이터 업로드에 대한 자세한 내용은 &quot;[고급 전환](https://help.ads.microsoft.com/#apex/ads/en/60178)&quot;에 대한 [!DNL Microsoft Advertising] 도움말의 &quot;오프라인 전환에 대한 고급 전환 설정&quot; 섹션을 참조하십시오.

>[!MORELIKETHIS]
>
>* [향상된 전환을 위해 오프라인 전환 데이터 업로드](/help/search-social-commerce/goals/conversions/conversions-upload-offline-enhanced-conversions.md)
