---
title: 사용자 지정 보고서 기본 정보
description: 사용자 지정 보고서를 수동으로 만들거나 사전 구성된 보고서 템플릿을 사용하는 옵션에 대해 알아봅니다.
feature: DSP Custom Reports
exl-id: 321062f3-754b-4379-9587-003862c4221b
TQID: 'https://experienceleague.adobe.com/s4EiBrtWrkDbweibjuPa7KAv4s8pMtbLYEG-CEeXBdY'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
  - id: a8f4be51-fec2-5e52-b41e-a611c28e444c
    internal-label: DSP Custom Reports
subfeature_v2:
  - id: cc3b7f3c-58f0-4ba4-b808-391002930fd4
    internal-label: Custom reports
  - id: d9510790-d834-436d-8423-8d69cd50464a
    internal-label: Ads
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 8731ed75ef127c285618a232d247df931d0b7bcf
workflow-type: tm+mt
source-wordcount: '1760'
ht-degree: 0%
---
# 사용자 지정 보고서 기본 정보

사용자 지정 보고서를 사용하면 캠페인 차원(광고주, 배치, 사이트 또는 지역 등)과 사용자에게 가장 중요한 지표를 사용하여 보고서 데이터를 사용자 지정할 수 있습니다. 다음 중 하나를 수행할 수 있습니다.

* 세분화된 수준에서 캠페인 성과 보고서를 구성합니다.

* 사전 구성된 보고서 템플릿 중에서 선택하고 선택적으로 추가로 사용자 지정합니다.

보고서를 한 번 생성하거나 지정된 기준(예: 15일마다 또는 매월 1일)에 따라 지정된 시간대의 03:00에 매일, 매주 또는 매월 예약할 수 있습니다. 보고서가 생성되면 [!UICONTROL Reports] > [!UICONTROL Custom Reports] 또는 다음 유형의 연결된 [보고서 대상](/help/dsp/reports/report-destinations/report-destination-about.md)에서 다운로드할 수 있습니다.

* [!DNL Amazon Simple Storage Service] ([!DNL S3])
* FTP
* FTP SSL <!-- (in beta) -->
* [!DNL Google Sheets]
* SFTP

>[!NOTE]
>
>캠페인(캠페인, 패키지, 배치 또는 광고)의 모든 수준에서 온디맨드 데이터를 볼 수도 있습니다. [관련 캠페인 관리 보기](/help/dsp/campaign-management/reports/campaign-reports-about.md).

## 사용 가능한 보고서 유형

* **[!UICONTROL Custom]:** 이 보고서는 대부분의 차원과 지표를 사용하여 사용자 지정 보고서를 만드는 데 사용할 수 있는 빈 템플릿입니다. [!UICONTROL Conversion], [!UICONTROL Device], [!UICONTROL Geo] 및 [!UICONTROL Site] 보고서는 각 사용 사례에 대해 미리 선택된 열과 차원이 있는 이 템플릿의 변형입니다.

* 사전 구성된 보고서 템플릿

  * **[!UICONTROL All-in Cost]**: (Advertising Creative 및 Advertising DSP을 모두 사용하는 광고주만 해당) 이 보고서를 사용하여 Advertising DSP 지출이 Adobe Creative의 광고 제공으로 인한 것인지 확인하십시오. 캠페인, 패키지, 배치 및 광고 수준에서 크리에이티브, 속성, 타겟 및 기타 데이터를 볼 수 있습니다.

  * **[!UICONTROL Billing]:** 이 보고서를 사용하여 캠페인별 미디어 비용 지표와 같은 주요 청구 지표를 이해할 수 있습니다. 날짜별로 세부 정보를 보고 포함된 각 패키지, 패키지 플라이트, 배치, 세그먼트, 피드 또는 장치의 속성별로 세부 정보를 볼 수 있습니다. 범용 ID를 대상으로 하는 배치에는 데이터를 사용할 수 없습니다.

    >[!NOTE]
    >
    >이 보고서는 노출이 기여하는 세그먼트를 기반으로 합니다. 사용자 또는 장치에 여러 세그먼트에 속하는 노출이 제공된 경우 한 세그먼트만 노출로 크레딧되고 비용은 실제(청구된) 합계에 합산됩니다.

  * **[!UICONTROL Content]:** 이 보고서를 사용하여 지정된 콘텐츠 차원(예: 장르, 프로덕션 품질 및 콘텐츠 등급)별로 노출 전달 및 기타 지표를 이해함으로써 타깃팅을 최적화하고 브랜드 안전을 보장할 수 있습니다. 보고서는 콘텐츠 차원 외에도 대부분의 표준 차원, 지표 및 필터를 포함합니다. 콘텐츠 차원별 데이터는 [!DNL FreeWheel], [!DNL Index], [!DNL Magnite], [!DNL Microsoft], [!DNL Nexxen], [!DNL Pubmatic], [!DNL Sharethrough] 및 [!DNL Triplelift]에 사용할 수 있습니다. 게시자는 비트스트림 중에 가용성에 따라 콘텐츠 신호를 전달합니다.

  * **[!UICONTROL Conversion]:** 이 보고서를 사용하여 Adobe Advertising 전환 추적을 사용하여 캡처된 전환 지표에 따라 캠페인이 수행되는 방식을 이해합니다. 이 보고서에는 멀티 터치 속성이 포함됩니다.

  * **[!UICONTROL Custom Creative]:**(Advertising Creative을 사용하는 광고주만 해당) 이 보고서를 사용하여 Advertising Creative 광고 경험 전반에서 성과를 모니터링합니다.

  * **[!UICONTROL Device]:** 미리 채워진 이 템플릿을 사용하여 장치 관련 차원별 주요 지표를 확인합니다.

  * **[!UICONTROL DSP Self-Attributed Conversions]:** 이 보고서를 사용하여 전환에 대한 Advertising DSP의 기여도(DSP이 역할을 했지만 나중에 터치(Adobe Advertising 검색 클릭 등)가 다른 보고서에서 마지막 클릭 크레딧을 받은 고객 여정 포함)를 확인할 수 있습니다. 자세한 내용은 &quot;[사용자 지정 보고서에 대한 FAQ](/help/dsp/reports/faq-reports.md)&quot;를 참조하십시오.

    **중요:** 이 보고서는 Adobe Analytics 보고서의 기존 속성 방법론이나 속성을 변경하지 않습니다. 전환 기여도에 대한 보완적인 DSP 관련 보기를 제공합니다.

  * **[!UICONTROL Frequency (by Impression)]:** 이 보고서를 사용하여 고유 뷰어에 표시된 노출 분포(예: 한 노출, 두 노출, 세 노출 등을 본 고유 뷰어의 수)를 파악합니다. 배치 또는 캠페인으로 데이터를 사용할 수 있습니다.

    >[!NOTE]
    >
    >* 데이터는 2019년 3월 1일 이후에 사용할 수 있습니다.
    >* 빈도는 데이터 샘플링을 기반으로 계산됩니다.
    >* 일부 인벤토리의 경우 게시자는 장치 식별자를 전달하지 않으므로 빈도를 추적할 수 없습니다. 이 보고서에는 장치 식별자를 사용할 수 있었던 노출만 포함됩니다.

  * **[!UICONTROL Frequency (by App/Site)]:** 이 보고서를 사용하여 앱 또는 사이트당 광고 도달 범위를 파악할 수 있습니다. 또한 특정 앱 또는 사이트를 통해서만 광고에 도달한 고유 사용자 수(&quot;고유 사용자&quot;)를 확인할 수 있습니다.

    >[!NOTE]
    >
    >* 데이터는 2018년 11월 15일 이후에 사용할 수 있습니다.
    >* 일부 개인 인벤토리의 경우 게시자는 장치 식별자를 전달하지 않으므로 빈도를 추적할 수 없습니다.

  * **[!UICONTROL Geo]**: 미리 채워진 이 템플릿을 사용하여 지리적 차원별 주요 지표를 확인하십시오.

  * **[!UICONTROL Household Conversions]:** 이 보고서를 사용하여 장치/쿠키 수준이 아닌 IP 주소를 기반으로 하는 가구 수준에서 뷰스루 전환을 볼 수 있습니다. 이 인사이트를 사용하여 캠페인 성과를 측정하고 최적화할 수 있습니다. 자세한 내용은 &quot;[사용자 지정 보고서에 대한 FAQ](/help/dsp/reports/faq-reports.md)&quot;를 참조하십시오. 범용 ID를 대상으로 하는 배치에는 데이터를 사용할 수 없습니다. 이 보고서 유형에 대해 [!DNL Google Sheets] 대상이 지원되지 않습니다.

  * **[!UICONTROL Household Reach & Frequency]:** 이 보고서를 사용하여 장치/쿠키 수준이 아닌 IP 주소를 기반으로 하는 가구 수준에서 단일 차원에 대한 노출 횟수, 도달 범위 및 빈도를 확인할 수 있습니다. 인사이트를 사용하여 미디어 믹스를 최적화하고, 성능을 개선하고, 증분 도달 기회를 식별합니다. 자세한 내용은 &quot;[사용자 지정 보고서에 대한 FAQ](/help/dsp/reports/faq-reports.md)&quot;를 참조하십시오. 범용 ID를 대상으로 하는 배치에는 데이터를 사용할 수 없습니다.

  * **[!UICONTROL Margin]:** 이 보고서를 사용하여 캠페인 또는 배치별 이익, 이익 및 기타 주요 지출 지표를 볼 수 있습니다. 범용 ID를 대상으로 하는 배치에는 데이터를 사용할 수 없습니다.

  * **[!UICONTROL Path to Conversion]:** 이 보고서를 사용하여 성과가 가장 좋은 광고 상호 작용 시퀀스를 기반으로 예산을 최적화하고 광고를 개인화하는 방법을 확인하십시오. 이 보고서는 지정된 데이터 범위에서 선택한 각 전환 지표를 유도하는 동일한 가구의 상호 작용 포인트 시퀀스를 보여 줍니다. 보고서는 첫 번째 상호 작용과 전환 사이에 지정된 전환 확인 기간을 사용하며 다음 차원 하나를 포함할 수 있습니다.

    * [!UICONTROL Channel Assist Type]: [!UICONTROL Audio Impression], [!UICONTROL CTV Impression], [!UICONTROL Display Click], [!UICONTROL Display Impression], [!UICONTROL Native Click], [!UICONTROL Native Impression], [!UICONTROL Search Click], [!UICONTROL Video Click] 또는 [!UICONTROL Video Impression] 마케팅 채널이 전환 프로세스를 어떻게 지원했는지 표시합니다.

    * [!UICONTROL Campaign ID] 또는 [!UICONTROL Campaign Name]: 전환 프로세스를 지원한 캠페인을 표시합니다.

    * [!UICONTROL Ad ID] 또는 [!UICONTROL Ad Name]은(는) 전환된 DSP 광고를 표시합니다.

    * [!UICONTROL Ad ID & Paid Keyword (SSC)] 또는 [!UICONTROL Ad Name & Paid Keyword (SSC)]은(는) 전환된 Search, Social 및 Commerce 키워드를 표시합니다.

    보고서의 열에는 &quot;[!UICONTROL Event #1]&quot; - &quot;[!UICONTROL Event #10]&quot;,&quot;[!UICONTROL Path Length]&quot;, &quot;% \&lt;전환 지표 이름 1\>&quot;, &quot;% \&lt;전환 지표 이름 2\>&quot; 등이 포함됩니다.

    최대 10개의 최신 상호 작용 지점이 포함됩니다. 경로 행은 전환 횟수별로 정렬됩니다.

    이 보고서를 [!DNL Advanced Measurement Services] 및 Adobe Analytics에서 만든 보고서와 비교하려면 &quot;[사용자 지정 보고서에 대한 FAQ](/help/dsp/reports/faq-reports.md)&quot;를 참조하십시오.

  * **[!UICONTROL Path Length]:** 최적의 광고 빈도를 선택할 수 있도록 이 보고서를 사용하여 시간에 따른 전환에 필요한 사용자 상호 작용 지점 수를 추적합니다. 이 보고서는 사용자가 광고 상호 작용을 한 번, 광고 상호 작용을 두 번 한 후 발생한 전환 수와 같이 경로 길이(상호 작용 지점)별 전환 수를 보여줍니다. 보고서는 여러 전환 지표에 대한 데이터를 포함할 수 있으며 첫 번째 상호 작용과 전환 간에 지정된 전환 확인 기간을 사용합니다. 보고서의 열에는 &quot;[!UICONTROL Path Length]&quot;, &quot;[!UICONTROL Number of] \&lt;전환 지표 이름 1\>,&quot;% \&lt;전환 지표 이름 1\>,&quot; \&lt;전환 지표 이름 2\>,&quot;% \&lt;전환 지표 이름 2\> 등이 있습니다.

    데이터는 최대 10의 각 경로 길이에 대해 표시되며, 10보다 큰 경로 길이에 대한 데이터는 함께 그룹화됩니다.

  * **[!UICONTROL Segment]:** 미리 채워진 이 템플릿을 사용하여 타깃팅된 대상 세그먼트별로 성능을 평가합니다. 이 보고서에는 세그먼트 이름, 설명, 키 및 세그먼트 공급자명이 포함됩니다. 전환 지표 및 사용자 지정 목표 데이터를 포함할 수 있지만 빈도나 모든 가구 수준 지표는 포함할 수 없습니다.

    >[!NOTE]
    >* 노출이 여러 세그먼트와 일치하는 경우 노출과 모든 표준, 지출 및 성능 지표는 일치하는 각 세그먼트에 연결됩니다. 결합된 세그먼트 행에 대한 지표는 캠페인 합계보다 높을 수 있습니다.
    >* 세그먼트에 대한 전환 지표 및 사용자 지정 목표 데이터는 2019년 8월 2일 이후에 사용할 수 있습니다. 세그먼트에 대한 다른 모든 데이터는 2018년 6월 1일 이후부터 사용할 수 있습니다.

  * **[!UICONTROL Site]:** 기본적으로 표준 지표, 사이트별 총 미디어 순 지출 및 총 청구 가능 순 지출을 포함합니다.

  * **[!UICONTROL Time to Conversion]:** 이 보고서를 사용하여 최적의 속성 전환 확인 기간을 결정하고 전환 시간이 더 긴 캠페인을 식별하십시오. 전환 시간이 더 길어질 수 있으며, 이는 재타겟팅의 이점을 얻을 수 있습니다. 이 보고서는 마지막 상호 작용(광고 노출 또는 클릭)에서 전환까지의 시간(일)별 전환 수를 보여줍니다. 보고서는 여러 전환 지표에 대한 데이터를 포함할 수 있으며 첫 번째 상호 작용과 전환 간에 지정된 전환 확인 기간을 사용합니다. 보고서의 열에는 &quot;[!UICONTROL Time Taken (in days)]&quot;, &quot;[!UICONTROL Number of] \&lt;전환 지표 이름 1\>,&quot;% \&lt;전환 지표 이름 1\>,&quot; \&lt;전환 지표 이름 2\>,&quot;% \&lt;전환 지표 이름 2\> 등이 있습니다. 전환 확인 기간보다 오래 걸리는 전환은 한 행으로 그룹화됩니다(예: 보고서에서 30일 전환 확인 기간을 사용하는 경우, 발생하는 데 30일 이상 걸리는 모든 전환은 &quot;[!UICONTROL Time Taken (in days)]&quot; 값이 &quot;30+&quot;인 행으로 그룹화됨).

## 계정 간 보고 {#cross-account-reporting}

여러 DSP 계정이 있는 조직은 조직의 필요에 따라 선택적으로 사용자 지정 보고서에서 교차 계정 데이터를 활성화할 수 있습니다. 예를 들어 계정 A에게 계정 B의 데이터에 대한 액세스 권한을 부여하고 계정 B에게 계정 C의 (계정 A의 데이터는 아님) 데이터에 대한 액세스 권한을 부여할 수 있습니다. 이 기능을 활성화하고 구성하려면 Adobe 계정 팀에 문의하십시오.

조직에 대해 기능이 활성화되면 [!UICONTROL Custom], [!UICONTROL Site], [!UICONTROL Segment], [!UICONTROL Geo], [!UICONTROL Device], [!UICONTROL Frequency (by Impression)] 및 [!UICONTROL Conversion] 보고서 유형을 계정별로 [필터링](report-settings.md)할 수 있습니다.

[!UICONTROL Settings] > [!UICONTROL Account]의 계정 설정은 a) 계정에 데이터를 사용할 수 있는 다른 계정과 b) 계정의 데이터에 액세스할 수 있는 다른 계정을 나타냅니다.

## [!UICONTROL Custom Reports] 보기

[!UICONTROL Reports] > [!UICONTROL Custom Reports]에는 생성된 보고서, 향후 생성이 예약된 보고서 및 실패한 보고서를 포함하여 기존 보고서가 나열됩니다. &quot;[!UICONTROL Report Run]&quot; 열은 2024년 8월 22일부터 보고서가 트리거된 날짜를 표시합니다. 기본적으로 사용자가 만든 보관되지 않은 모든 보고서가 나열되며 가장 최근의 보고서가 맨 위에 표시됩니다. 보고서가 반복인지 일회인지 여부, 보고서 유형, 대상 유형 및 보고서 작성자 상태 별로 목록을 추가로 필터링할 수 있습니다.

새 사용자 지정 보고서를 만들거나, 기존 보고서를 편집하거나, 복제하여 새 보고서를 만들거나, 보고서를 즉시 실행하고, 지난 4개월 동안의 보고서 인스턴스를 다운로드하고, 보고서를 삭제할 수 있습니다.

## 보고서 상태 {#custom-report-status}

* **[!UICONTROL Yet to start]:** 보고서가 실행된 적이 없습니다.

* **[!UICONTROL Report generating]:** 보고서를 만드는 중입니다.

* **[!UICONTROL Ready to download]:**(반복 보고서만 해당) 하나 이상의 보고서 인스턴스를 다운로드할 수 있으며 더 많은 보고서 인스턴스가 예약되어 있습니다.

* **[!UICONTROL Failed]:** 보고서 작업이 실패했습니다. 보고서 행에 대해 개별 보고서 인스턴스가 실패한 이유를 보려면 [!UICONTROL Download] 옆에 있는 ![아래쪽 화살표](/help/dsp/assets/chevron-down.png "아래쪽 화살표")를 클릭하십시오. 실패한 보고서 작업은 오류 아이콘(![오류 표시기](/help/dsp/assets/indicator-critical.png "오류 표시기"))으로 표시됩니다. 오류 설명을 보려면 커서를 오류 아이콘 위에 놓습니다.

* **[!UICONTROL Completed]:** 반복되지 않는 보고서의 경우 보고서가 완료됩니다. 반복 보고서의 경우 모든 보고서 인스턴스가 완료되었습니다. 지난 4개월 동안 완료된 모든 보고서를 다운로드할 수 있습니다.

* **[!UICONTROL Archived]:** 보고서가 보관되어 있으므로 실행할 수 없습니다. 이 상태는 보고서에 대해 보고서 생성에 여러 번 실패하는 경우 설정됩니다. 현재 사용자 인터페이스에서는 이 상태를 설정할 수 없습니다.

>[!MORELIKETHIS]
>
>* [사용자 지정 보고서 만들기](/help/dsp/reports/report-create.md)
>* [사용자 지정 보고서 다운로드](/help/dsp/reports/report-download.md)
>* [사용자 지정 보고서 설정](/help/dsp/reports/report-settings.md)
>* 사용자 지정 보고서에 대한 [FAQ](/help/dsp/reports/faq-reports.md)
>* [캠페인 관리 보기의 성과 보고서 유형](/help/dsp/campaign-management/reports/campaign-reports-about.md)
>* [사용 가능한 보고서 열](/help/dsp/reports/report-columns.md)
>* [보고서 대상 정보](/help/dsp/reports/report-destinations/report-destination-about.md)
>* [Google Data Studio에서 사용자 지정 보고서 데이터 사용](/help/dsp/reports/report-google-data-studio.md)
