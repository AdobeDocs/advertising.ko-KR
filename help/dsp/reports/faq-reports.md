---
title: 사용자 정의 보고서에 대한 FAQ
description: 세대 보고서 및 전환 경로 분석 보고서를 포함하여 사용자 지정 보고서에 대해 자세히 알아보십시오.
exl-id: 3ffd178e-de41-4663-b85f-bd8ce3eb0dad
TQID: https://experienceleague.adobe.com/3AN4vKu3BF-c4jwMusI402Z7lTLY0Nf30uwLZWBUE1E
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 1a2f941788dd063406ba3e8d02a995be21b319b4
workflow-type: tm+mt
source-wordcount: '1443'
ht-degree: 0%
---
# 사용자 정의 보고서에 대한 FAQ

## [!DNL Google Data Studio]에 연결된 [!DNL Google Sheets] 대상

### DSP이 [!DNL Google Data Studio]에 직접 연결됩니까?

아니. DSP은 [!DNL Google Sheets] 대상을 사용하여 사용자 지정 보고서 데이터를 [!DNL Google Sheets]에 전달합니다. 기본 [!DNL Google Sheets] 커넥터를 사용하여 스프레드시트를 [!DNL Google Data Studio]에 연결할 수 있습니다. &quot;[Google Data Studio에서 사용자 지정 보고서 데이터 사용](report-google-data-studio.md)&quot;을 참조하십시오.

### 새 DSP 보고서가 즉시 내 대시보드를 새로 고칩니까?

DSP 보고서 배달과 [!DNL Google Data Studio] 데이터 새로 고침은 별개입니다. 스프레드시트에서 최신 데이터를 확인하고 [!DNL Google Data Studio]에서 데이터 원본의 새로 고침 설정을 확인하세요.

### 다른 소스의 데이터로 보고서 데이터를 보강할 수 있습니까?

예. DSP 게재용 전용 워크시트를 사용하고 데이터 보강 데이터와 공식을 별도의 워크시트에 유지합니다. 동일한 게재 워크시트에 작성하도록 다른 보고서를 구성하지 마십시오.

## 전환 보고서

### [!UICONTROL Conversion] 보고서와 [!UICONTROL DSP Self-Attributed Conversions] 보고서의 차이점은 무엇입니까?

두 보고서는 클릭스루 및 뷰스루 분류를 포함한 동일한 차원, 지표 및 기여도 분석 모델을 사용합니다.

[!UICONTROL Conversion] 보고서를 포함한 대부분의 보고서에서 전환은 전환 전 마지막 클릭으로 크레딧됩니다. 고객이 DSP 광고를 보고 나중에 전환하기 전에 검색 광고를 클릭하면 전환 번호에 해당 DSP 노출이 표시되지 않는 경우가 많습니다.

그러나 [!UICONTROL DSP Self-Attributed Conversions] 보고서는 전환을 DSP 노출 횟수 및 그 이전 클릭 수에 다시 연결하여 DSP의 여정 기여도를 이해할 수 있도록 합니다. 이 보고서를 [!UICONTROL Conversion] 보고서에 대한 수정이 아니라 DSP의 기여도에 대한 보완적인 보기로 생각하십시오. Advertising DSP과 Advertising 검색, 소셜 및 Commerce을 모두 사용하는 광고주에게 가장 유용합니다.

두 보고서는 서로 다른 방법을 사용하여 전환을 광고에 연결하므로 지표 합계가 일치하지 않습니다. 이는 예상되는 것이지, 불일치가 아닙니다.

## 가구 보고서

### [!UICONTROL Household Reach & Frequency] 보고서

#### [!UICONTROL Household Reach & Frequency] 보고서는 다른 사용자 지정 보고서와 어떻게 다릅니까?

[!UICONTROL Household Reach & Frequency] 보고서 측정은 IP 주소를 기반으로 하는 가구 수준의 다양한 차원에 걸쳐 도달, 노출, 빈도를 측정합니다. 다른 사용자 지정 보고서는 장치 또는 쿠키 수준에서 생성됩니다.

예를 들어 한 세대 내의 세 개의 장치에 한 번의 노출이 제공되더라도 고유 세대 도달 지표는 1입니다.

##### 지원되는 차원

[!UICONTROL Household Reach & Frequency] 보고서는 [다음 차원](/help/dsp/reports/report-columns.md)을 지원합니다. &quot;[!UICONTROL Campaign],&quot; &quot;[!UICONTROL Package],&quot; &quot;[!UICONTROL Placement],&quot; &quot;[!UICONTROL Site/Apps]&quot;(중복 지표에 대한 액세스 권한 제공 안 함), &quot;[!UICONTROL Media Type],&quot; &quot;[!UICONTROL Feed Type],&quot; &quot;[!UICONTROL Device],&quot; &quot;[!UICONTROL Publisher],&quot; &quot;[!UICONTROL Audience],&quot;[!UICONTROL Creative Length]&quot; 및 사용자가 만든 배치 &quot;[!UICONTROL Tags].&quot; |

##### 지원되는 지표

[사용 가능한 지표](/help/dsp/reports/report-columns.md)에는 다음이 포함됩니다.

* 중복 지표: [!UICONTROL Frequency Overlap], [!UICONTROL Measurable Impressions (Overlap)] 및 [!UICONTROL Unique Household (Overlap)].

  겹치기 지표는 보고된 차원이나 차원 조합에 대해서만 발생하고 다른 차원에 대해서는 발생하지 않는 값입니다. <!-- For example, it might show the ?? -->

* 겹치지 않는 지표: [!UICONTROL Frequency], [!UICONTROL Incremental Household Reached], [!UICONTROL % Incremental Household Reached], [!UICONTROL Impressions], [!UICONTROL Measurable Impressions] 및 [!UICONTROL Unique Household Reached]

전환 지표 및 사용자 지정 목표는 지원되지 않습니다.

#### 겹치는 지표와 겹치지 않는 지표의 차이점은 무엇입니까?

다음 그림은 세 캠페인(A, B, C)에 대한 세 가지 지표(고유 세대 도달, 증분 세대 도달 및 증분 세대(중복))를 보여줍니다.

![가구 중복 지표의 그림](/help/dsp/assets/household-overlap-metrics-illustration.png "가구 중복 지표의 그림")

* 고유 세대 도달(합계)은 각 캠페인 또는 각 원의 총 영역에서 도달한 고유 세대를 제공합니다. 그림에서 A가 도달한 고유 가구 = A + (A+B) + (A+C) + (A+B+C)가 도달한 증분 가구

* 증분 가구 도달은 캠페인에서만 도달한 고유 가구입니다. 그림에서 A, B, C가 도달한 증분 가구는 각각 A, B, C가 도달한 증분 가구이다.

* 증분 가구(겹치기)는 캠페인 또는 캠페인의 조합으로 도달한 고유 가구입니다. 그림에서 A, C가 도달한 증분 가구는 A+C이다.

#### 워크플로

일반적인 단계에 따라 [사용자 지정 보고서를 만듭니다](report-create.md).

[!UICONTROL Household Reach & Frequency] 보고서에는 하나의 차원만 포함될 수 있습니다. 또한 a) 사이트/앱을 제외한 모든 차원별 중복 지표 또는 b) 비중복 지표를 포함할 수 있지만 둘 다 포함할 수는 없습니다.

#### [!UICONTROL Household Reach & Frequency] 보고서의 일부 제한 사항은 무엇입니까?

겹치기 지표가 있는 보고서는 최대 3개의 값 교차를 출력합니다. 예를 들어 10개의 배치에 대해 [!UICONTROL Unique Household (Overlap)] 지표를 사용하는 경우 개별 배치에 의해 도달된 고유한 가구, 두 배치의 조합에 의해 도달된 일반적인 가구, 세 배치의 조합에 의해 도달된 일반적인 가구를 볼 수 있습니다. 4개 이상의 배치에 의해 도달된 일반적인 가구를 볼 수 없다.

캠페인, 패키지 또는 배치 이외의 차원의 경우 보고서는 각 차원에서 최대 10개의 값을 지원합니다. 예를 들어 [!UICONTROL Audience] 차원에 대한 [!UICONTROL Unique Household Reached] 보고서를 생성하려면 고유한 대상의 수가 10보다 작거나 같아야 합니다. 10개 이상의 고유 대상을 포함하는 경우 빈 보고서가 생성됩니다.

#### [!UICONTROL Custom] 보고서와 [!UICONTROL Household Reach & Frequency] 보고서 간에 빈도 및 고유 도달 값이 다른 이유는 무엇입니까?

[!UICONTROL Household] 보고서의 이러한 지표는 IP 주소의 실제 수를 사용하여 계산되지만 [!UICONTROL Custom] 보고서의 지표는 모델을 사용하여 계산된 예상 수를 사용합니다. 그러나 불일치율은 10% 미만이어야 합니다.

#### [!UICONTROL Placement Tags] 차원에 대한 보고서를 구성하려면 어떻게 해야 합니까?

배치에 태그를 만들려면 [배치 설정을 열고](/help/dsp/campaign-management/placements/placement-edit.md) [[!UICONTROL Placement Tags] 필드에 값을 입력하십시오](/help/dsp/campaign-management/placements/placement-settings.md).

배치에 여러 태그가 포함되어 있는 경우 보고서는 전체 문자열을 하나의 태그로 간주합니다. 보고서에는 각 고유 문자열에 대해 하나의 행이 포함됩니다.

### [!UICONTROL Household Conversions] 보고서

#### [!UICONTROL Household Conversions] 보고서에서 지원되는 속성 방법은 무엇입니까?

두 가지 유형의 속성 메서드가 지원됩니다.

* [!UICONTROL Unique]: 전환 경로에 있는 차원 값(예: 장치 또는 배치)의 횟수를 카운트합니다.

* [!UICONTROL Multi-Touch Attribution (MTA)]: 전환 경로에 있는 차원 값(예: 장치 또는 배치)의 발생 빈도에 따라 각 전환의 크레딧을 배포합니다. 예를 들어 전환 전에 CTV에 8개, 모바일에 2개로 총 10개의 노출이 있었다면 크레딧의 80%(0.8)는 CTV 화면에, 0.2는 모바일에 제공됩니다.

#### 가구 전환 보고는 Adobe Analytics의 CTV 뷰스루 보고와 어떻게 다릅니까?

* [!DNL Analytics]에서 [!DNL CTV View-Through Conversion] 보고서는 CTV 노출이 전환 전 마지막 터치포인트였던 전환 수를 보여줍니다. 반대로 DSP [!UICONTROL Household Conversions] 보고서는 전환 전에 정의된 전환 확인 기간 내의 모든 지점에서 CTV 노출에 노출된 고유한 가구의 수를 보여줍니다.

* [!DNL Analytics]에서 속성 논리는 Adobe Advertising의 마지막 터치포인트에만 전환을 할당합니다. 반면 DSP [!UICONTROL Household Conversions] 보고서는 추가 속성 모델 *[!UICONTROL Unique]* 및 *[!UICONTROL Multi-Touch Attribution (MTA)]*&#x200B;을(를) 지원합니다.

* [!DNL Analytics] 보고서 데이터는 마케팅 채널, 사이트 참여 지표 등을 기준으로 분석하는 데 특히 유용합니다. DSP [!UICONTROL Household Conversions] 보고서는 전환 데이터를 미디어 유형 및 게시자와 같은 다양한 차원으로 분할할 수 있도록 함으로써 보다 세부적인 통찰력을 제공합니다.

### [!UICONTROL Household Reach & Frequency] 및 [!UICONTROL Household Conversions] 보고서와 [!DNL Advanced Measurement Services]의 데이터 비교

가족 단위 기반 도달 범위와 빈도 또는 전환에 대한 고급 보고를 위해 [[!DNL Strategic Advertising Consulting] 팀](/help/dsp/introduction/advanced-measurement-services.md)은(는) 전체적인 전략적 권장 사항과 함께 사용자 지정성이 높은 보고서를 제공할 수 있습니다. [!DNL Advanced Measurement Services]에 대한 자세한 내용은 Adobe 계정 팀에 문의하십시오.

#### 이미 [!DNL Advanced Measurement Services]을(를) 사용하고 있다면 [!UICONTROL Household Reach & Frequency] 및 [!UICONTROL Household Conversions] 보고서를 사용해야 하는 이유는 무엇입니까?

[!UICONTROL Household Reach & Frequency] 및 [!UICONTROL Household Conversions] 보고서를 통해 클라이언트는 가구 수준의 도달, 빈도 및 전환 지표를 각각 실시간으로 자율적으로 가져올 수 있습니다.

#### [!UICONTROL Household Reach & Frequency] 및 [!UICONTROL Household Conversions] 보고서와 [!DNL Advanced Measurement Services]을(를) 모두 사용할 수 있습니까?

가장 좋은 사용 사례는 [!UICONTROL Household] 보고서와 [!DNL Advanced Measurement Services] 보고 및 컨설팅 서비스를 함께 사용하는 것입니다. 매일 최적화를 알리기 위한 트랜잭션 보고서로 [!UICONTROL Household]을(를) 고려하며, 중요한 비즈니스 목표와 관련된 전체적인 학습과 성과를 알리기 위한 보다 전략적인 [!DNL Advanced Measurement Services]을(를) 고려합니다.

## 전환 경로 분석 보고서

### [!UICONTROL Path to Conversion] 보고서는 [!DNL Advanced Measurement Services] 및 Adobe Analytics Analysis Workspace에서 만든 보고서와 어떻게 비교됩니까?

| | [!UICONTROL Path to Conversion] 보고서 | 검색 보고에 대한 Advanced Measurement Services Halo 효과 | Analysis Workspace의 보고서 |
| --- | --- | --- |---|
| 고객 가치 | 셀프 서비스 사용자 지정 보고서를 생성하여 최적화를 높이기 위해 전환된 광고 여정의 경로를 파악합니다. | 검색 클릭에 대한 연결된 TV(CTV) 전술의 영향 이해 | 다른 마케팅 채널과 함께 전체적인 Adobe Advertising 투자가 검색 클릭에 미치는 영향을 이해합니다 |
| 가구 수준 | 예 | 예 | 아니요 |
| CTV가 지원됩니까? | 예 | 예 | 예 |
| 속성 방법론 | 마지막 터치 이벤트(노출 또는 클릭)는 룩북 창 내에 있어야 합니다. | 고유 개수 | 마지막 터치 |
| | 마지막 터치 이벤트가 전환 경로에 고려되기 30일 이전의 상호 작용 지점이 고려됩니다. | (CTV는 사용자의 클릭 경로 내 CTV 노출 위치에 관계없이 크레딧을 받습니다.) | (노출이 전환 확인 기간의 마지막 이벤트이고 CTV 노출 전후에 다른 형식에서 유료 클릭이 없는 경우 CTV가 크레딧을 받습니다.) |
| 보고 수준 | 세부기간 | 세부기간 | 광범위 |
| | (채널 유형, Creative/Ad, 키워드, 경로, 길이, 전환 시간) | (CTV 전술, CTV 앱/게시자) | (Adobe Advertising 및 기타 마케팅 채널) |
| 마케팅 채널 | DSP + 검색(검색, 소셜 및 Commerce) | DSP + 검색(검색, 소셜 및 Commerce) | Adobe Advertising 클릭스루 EF ID로 추적되지 않는 마케팅 채널(예: 유기 검색, 유기 소셜, 이메일 및 제휴) |
| 지원되는 전환 지표 | Adobe Advertising 이벤트 픽셀(AMO ID) 및 Adobe Analytics 추적을 사용하여 추적된 지표 | 클릭 수(전환 없음) | Adobe Analytics 추적을 사용하여 추적된 지표 |

검색 보고에 대한 고급 측정 서비스 후광 효과에 대한 자세한 내용은 &quot;[고급 측정 솔루션](/help/dsp/introduction/advanced-measurement-services.md)&quot;을 참조하십시오.

>[!MORELIKETHIS]
>
>* [사용자 지정 보고서 정보](/help/dsp/reports/report-about.md)
>* [사용자 지정 보고서 만들기](/help/dsp/reports/report-create.md)
>* [사용자 지정 보고서 편집](/help/dsp/reports/report-edit.md)
>* [사용자 지정 보고서 설정](/help/dsp/reports/report-settings.md)
>* [사용 가능한 보고서 열](/help/dsp/reports/report-columns.md)
