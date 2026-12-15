---
title: (새 UI) 포트폴리오 정보
description: 포트폴리오가 목표, 예측 모델 및 지출 관리를 사용하여 캠페인 성과를 최적화하는 방법을 알아봅니다.
feature: Search Portfolios, Search Optimization
exl-id: 8d023c22-a1dd-4608-8c72-0a61f055e7e5
TQID: 'https://experienceleague.adobe.com/w-NpuD1q3atytkO8AL-ekUWzwhX3NHH-byW9ZIY7WdU'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: ebef6e6f-6552-40b6-b842-0c5256698a4e
    internal-label: Predictive modeling
source-git-commit: 18a22fe3c29c3c318a18956dab68dd26514cf0e8
workflow-type: tm+mt
source-wordcount: '2873'
ht-degree: 0%
---
# (새 UI) 포트폴리오 정보

*Beta 기능*

포트폴리오는 연결된 키워드와 광고를 포함한 광고 캠페인 또는 광고 세트 세트로서, 검색, 소셜 및 Commerce이 단일 비즈니스 목표를 달성하기 위해 총괄적으로 관리합니다. 포트폴리오의 모든 캠페인은 동일한 통화를 사용합니다.

일부 사용자 역할은 포트폴리오를 만들고 구성할 수 있습니다. 포트폴리오 유형에 따라 포트폴리오 설정에는 포트폴리오 목표, 할당된 캠페인, 지출 전략, 포트폴리오 수준의 입찰 제한 및 모델링 및 최적화 매개변수가 포함될 수 있습니다. 검색, 소셜 및 Commerce에서 포트폴리오 최적화를 시작할 준비가 되면 상태를 &quot;최적화됨&quot;으로 변경합니다.

포트폴리오를 [포트폴리오 그룹](portfolio-group-manage.md)(으)로 그룹화하여 전체 그룹에 대한 복합 데이터를 볼 수 있습니다(선택 사항).

설정 및 지속적인 관리에 대한 개요는 &quot;[포트폴리오 실행 및 관리 개요](portfolio-launch-manage.md)&quot;를 참조하십시오. 결과 평가 및 전략 조정에 대한 지침은 &quot;[포트폴리오 성과 모니터링 및 관리](portfolio-monitor-manage-performance.md)&quot;를 참조하십시오.

## 포트폴리오 작동 방식 {#how-portfolios-work}

### 포트폴리오 이론 접근법 {#portfolio-theory}

투자 포트폴리오와 마찬가지로 광고 포트폴리오는 성과 특성이 다른 자산을 결합시킨다. Portfolio 이론은 수학적 모형을 이용하여 각 자산의 위험과 수익률을 따져 전체적인 수익률을 극대화한다. Search, Social 및 Commerce은 AI 기반 모델을 사용하여 이 접근 방식을 적용하여 캠페인 및 입찰 단위 전반에 걸쳐 입찰, 예산 및 입찰 전략 목표의 조합을 평가합니다.

개별 [입찰 단위](/help/search-social-commerce/glossary.md#a-b)를 독립적으로 평가하는 규칙 기반 접근 방식과 달리, 포트폴리오 접근 방식은 각 입찰 단위가 전체 포트폴리오의 성능에 미치는 영향을 고려합니다.

캠페인과 입찰 단위가 서로 다른 금액을 지출하거나 다른 수익을 얻을 수 있으므로 개별 입찰 단위는 포트폴리오의 목표를 단독으로 충족하지 않아도 됩니다. 예를 들어 다른 입찰 단위와 함께 기여도가 포트폴리오 전체 목표를 충족하면서 포트폴리오의 전체 수익률을 높이는 데 도움이 되는 경우 한 키워드가 포트폴리오 목표보다 거래당 비용이 더 높을 수 있습니다.

### Portfolio 목표 {#portfolio-objectives}

목표는 추적 및 최적화할 전환 지표와 상대적 가중치를 지정합니다. Search, Social 및 Commerce은 이러한 지표를 사용하여 클릭 및 수익 모델을 만들고 포트폴리오의 *목표 값*&#x200B;이라고 하는 총 가중 변환을 사용하여 성과를 평가합니다.

예를 들어 온라인 매거진은 기본 온라인 구독(20USD), 프리미엄 온라인 구독(40USD) 및 인쇄 구독(30USD)을 평가할 수 있습니다. 각각 1, 2, 1.5의 가중치는 그러한 상대적 값을 나타낸다.

목표와 지출 전략은 함께 작동합니다. 목표는 최대화할 대상을 정의하고, 지출 전략은 월별 예산 또는 목표 ROI와 같은 예산 또는 성과 목표를 정의합니다. 캠페인 입찰 전략은 지원되는 목표 유형 및 가중치를 결정합니다. 각각 고유한 지출 전략을 사용하여 여러 포트폴리오에 동일한 목표를 사용할 수 있습니다.

자세한 내용은 &quot;[목표 정보](/help/search-social-commerce/goals/objectives/objective-about.md)&quot;를 참조하십시오.

### 전환에 클릭 연결 {#clicks-to-conversions}

Search, Social 및 Commerce은 클릭 및 전환 데이터를 사용하여 성과를 모델링하고 포트폴리오 입찰, 캠페인 예산 및 입찰 전략 타겟을 포트폴리오 유형 및 캠페인 입찰 전략에 적용할 수 있도록 최적화합니다. 이러한 모델에는 정확한 추적 및 전체 전환 데이터가 필수적입니다.

추적 옵션에 대해서는 &quot;[검색, 소셜 및 Commerce 추적 정보](/help/search-social-commerce/tracking/tracking-about.md)&quot;를 참조하십시오. 통합을 통해 제공되는 전환 및 속성 데이터에 대해서는 &quot;[개요 [!DNL Analytics for Advertising]](/help/integrations/analytics/overview.md)&quot; 및 &quot;[Adobe Advertising과(와)  [!DNL Adobe Customer Journey Analytics]](/help/integrations/customer-journey-analytics/overview.md) 간의 통합 개요&quot;를 참조하십시오.&quot;

## 최적화 수준 및 입찰 전략 지원 {#optimization-by-bid-strategy}

최적화 수준은 검색, 소셜 및 Commerce에서 포트폴리오를 관리하는 방법을 결정합니다. 캠페인 또는 광고 그룹 입찰 전략은 검색, 소셜 및 Commerce과 광고 네트워크가 수행하는 작업을 결정합니다.

### 최적화 수준 {#portfolio-types}

* *캠페인 수준 최적화:* 검색, 소셜 및 Commerce은 캠페인 예산과 캠페인 수준에서 CPA(획득 당 비용) 또는 ROAS(광고 투자 수익률) 목표와 CPC 캠페인 입찰을 최적화합니다.

* *광고 그룹 수준 최적화:* 검색, 소셜 및 Commerce은 광고 그룹 수준에서 지원되는 CPA 또는 ROAS 대상을 최적화합니다. 캠페인 예산은 여전히 캠페인 수준에서 관리되며, 입찰은 CPC 캠페인에 최적화할 수 있습니다.

* *키워드 수준의 최적화:* 검색, 소셜 및 Commerce은 키워드 수준의 입찰과 캠페인 예산을 최적화합니다. 레거시 최적화 수준입니다.

캠페인 및 광고 그룹 수준 최적화는 검색, 소셜 및 Commerce 모델과 광고 네트워크의 입찰 기술을 결합합니다. 스마트 입찰 캠페인의 경우 광고 네트워크는 검색어, 언어 및 운영 체제와 같은 신호를 사용하여 경매 시간 입찰을 제어합니다.

포트폴리오에 CPC 캠페인만 포함되어 있는 경우에도 캠페인 또는 광고 그룹 수준의 최적화가 권장됩니다. 최적화 수준을 변경할 때의 구성 세부 정보 및 고려 사항은 &quot;[Portfolio 설정](portfolio-settings.md)&quot;을 참조하십시오.

### 캠페인 또는 광고 그룹 수준 최적화를 고려해야 하는 경우 {#when-to-use}

다음과 같은 경우 이러한 최적화 수준을 고려하십시오.

* 포트폴리오의 성과가 정체되거나 감소되었습니다.

* 익숙한 검색, 소셜 및 Commerce 컨트롤을 사용하여 스마트 입찰을 테스트하려고 합니다.

* 서드파티 자동화 및 감독이 포함된 스마트 입찰을 사용하려는 경우

* 계정에는 광범위한 일치 키워드가 많이 포함되어 있습니다.

### 입찰 전략별 지원 {#bid-strategy-support}

다음 표에는 각 캠페인 또는 광고 그룹 입찰 전략에 대해 지원되는 작업이 나열되어 있습니다. 입찰 단위 열은 광고 네트워크별로 지원되는 최적화 수준을 식별합니다. 캠페인 및 광고 그룹 수준 최적화가 포함된 포트폴리오는 CPC 캠페인에 대한 키워드 입찰을 최적화할 수도 있으므로 포트폴리오의 최적화 수준과 개별 캠페인의 입찰 단위가 반드시 동일하지 않을 수도 있습니다.

수동 CPC 입찰이 있는 캠페인의 경우 검색, 소셜 및 Commerce에서 입찰을 직접 최적화할 수 있습니다. 자동화된 입찰이 있는 캠페인의 경우 광고 네트워크가 최종 입찰을 제어하는 반면 검색, 소셜 및 Commerce은 지원되는 캠페인 예산과 입찰 전략 타겟을 최적화할 수 있습니다.

>[!NOTE]
>
>&#39;스마트 입찰&#39;과 &#39;자동화 입찰&#39;이 혼용되는 경우가 많지만 같은 일은 아니다. 스마트 입찰은 경매 시간 입찰을 사용하는 [!DNL Google Ads] 및 [!DNL Microsoft Advertising] 자동화된 입찰 전략만 참조합니다. 즉, 광고 네트워크는 각 경매 시 전환 또는 전환 값을 최적화합니다.

<!-- Add "Frequency of Bidding (or other actions, like adjusting campaign budget or bid adjustment values?) -->

| 입찰 전략 | 스마트 입찰? | 키워드/제품 그룹 수준의 입찰 | 지원 수준 | 목표 유형 | 입찰 단위 | Adobe은 무엇을 설정합니까? | 광고 네트워크는 무엇을 설정합니까? |
|---|---|---|---|---|---|---|---|
| 수동 CPC([!DNL Google Ads] 전용 옵션) | — | 예 | 만들기, 편집, 최적화 | 가중치 값이 있는 단일 또는 다중 속성 목표 | 키워드 + 일치 유형 + 캠페인 | 키워드 입찰, 캠페인 예산, 입찰 조정 값 | 해당 사항 없음 |
| ECPC(향상된 CPC) | 예 | 예 | 만들기, 편집, 최적화 | 가중치 값이 있는 단일 또는 다중 속성 목표 | 키워드 + 일치 유형 + 캠페인 | 키워드 입찰, 캠페인 예산 | 실시간으로 입찰 조정 |
| 클릭 수 최대화[^1] | — | — | 만들기, 편집, 최적화 | 없음, 클릭으로만 최적화 | 캠페인 | 캠페인 예산 | 실시간으로 입찰가를 조정하여 예산 내에서 클릭 수를 최대화합니다. |
| 전환 최대화<br>(TCPA 포함 또는 제외) | 예 | — | 만들기, 편집, 최적화 | 가중치 1을 사용하는 단일 속성 목표 | 캠페인 또는 광고 그룹([!DNL Google Ads])<br>캠페인만([!DNL Microsoft Advertising]) | 캠페인 예산, 설정된 경우 Target CPA<br>TCPA는 [!DNL Microsoft Advertising]에서 독립 실행형 입찰 전략일 수 있음) | 실시간으로 입찰을 조정하여 예산 내에서 주문/리드를 최대화하고, 대상이 설정될 때 CPA 목표를 충족합니다. |
| 전환 값 <br> 최대화(TROAS 포함 또는 제외) | 예 | — | 만들기, 편집, 최적화 | 가중치 값이 있는 다중 속성 목표 또는 가중치 값이 1보다 큰 단일 속성 목표(통화 값을 나타냄) | 캠페인 또는 광고 그룹([!DNL Google Ads])<br>캠페인만([!DNL Microsoft Advertising]) | 캠페인 예산, 설정된 경우 타겟 ROAS<br>TROAS는 [!DNL Microsoft Advertising]에서 독립형 입찰 전략일 수 있음) | 실시간으로 입찰을 조정하여 예산 내에서 수익/이익을 극대화하고, 대상이 설정될 때 ROAS 목표를 충족합니다. |
| 타겟 노출 점유율 | — | — | 만들기, 편집 | 해당 사항 없음 | 해당 사항 없음 | 해당 사항 없음 - 포트폴리오에 할당할 수 없음 | 노출 점유율 목표를 충족하도록 입찰을 실시간으로 조정 |

[^1]: 광고 네트워크의 [!UICONTROL Maximize Clicks] 입찰 전략 설정이 Search, Social 및 Commerce 목표 [!UICONTROL Maximize Clicks]과(와) 다릅니다. 입찰 전략이 [!UICONTROL Maximize Clicks]인 경우 키워드 수준의 최적화가 있는 포트폴리오가 아니라 캠페인 수준 또는 광고 그룹 수준의 최적화가 있는 포트폴리오에만 지정해야 합니다.

### 캠페인 및 광고 그룹 수준 최적화를 위한 전환 데이터 요구 사항 {#conversion-data}

캠페인 및 광고 그룹 수준 최적화를 사용하는 포트폴리오의 경우 검색, 소셜 및 Commerce과 광고 네트워크는 동일한 전환 지표로 최적화되어야 합니다. 지원되는 소스는 캠페인과 포트폴리오의 목표에 따라 다릅니다. 어느 소스가 조직에 가장 적합한지 잘 모르는 경우 Adobe 계정 팀에 문의하십시오.

#### [!DNL Google Ads]개의 추적된 전환 {#google-conversions}

[!DNL Google Ads]개의 캠페인만 포함하는 캠페인 및 광고 그룹 수준 최적화가 포함된 포트폴리오의 경우 [!DNL Google Ads]개의 추적된 전환만 포함하는 목표를 사용할 수 있으며, 각 전환값은 1입니다. 선택한 전환은 [!DNL Google Ads]이(가) 포트폴리오에서 캠페인을 최적화하는 전환과 일치해야 합니다.

사용 가능한 지표 및 데이터 동기화에 대해서는 &quot;[[!DNL Google Ads] 전환 데이터](/help/search-social-commerce/tracking/google-conversion-data.md)&quot;을(를) 참조하십시오.

#### [!DNL Microsoft Advertising]개의 추적된 전환 {#microsoft-conversions}

[!DNL Microsoft Advertising]개의 캠페인만 포함하는 캠페인 및 광고 그룹 수준 최적화가 포함된 포트폴리오의 경우 [!DNL Microsoft Advertising]개의 추적된 전환만 포함하는 목표를 사용할 수 있으며, 각 전환값은 1입니다. 선택한 전환은 [!DNL Microsoft Advertising]이(가) 포트폴리오에서 캠페인을 최적화하는 전환과 일치해야 합니다.

사용 가능한 지표 및 데이터 동기화에 대해서는 &quot;[[!DNL Microsoft Advertising] 전환 데이터](/help/search-social-commerce/tracking/microsoft-conversion-data.md)&quot;을(를) 참조하십시오.

#### [!DNL Adobe] 및 기타 자사 전환 데이터 {#first-party-conversions}

Adobe Advertising에서 추적한 전환, [!DNL Adobe Analytics]에서 추적한 표준 및 사용자 지정 지표 또는 캠페인 및 광고 그룹 수준의 최적화를 위해 자사 엔터프라이즈 피드의 전환을 포함하는 목표를 사용하려면 목표 업로드를 사용하도록 설정하십시오.

이러한 포트폴리오에는 CPC를 사용하고 자동화된 입찰 전략을 지원하는 [!DNL Google Ads] 및 [!DNL Microsoft Advertising] 캠페인과 다른 광고 네트워크의 CPC 캠페인이 포함될 수 있습니다.

설정 및 전환 목표 요구 사항에 대해서는 &quot;[광고 네트워크에 목표 업로드 사용](/help/search-social-commerce/goals/objectives/objective-upload-to-networks.md)&quot;을 참조하십시오.

## 예측 및 모델링 {#forecasting-models}

Search, Social 및 Commerce은 예측 모델을 사용하여 다양한 지출 수준에서 캠페인 성과를 예측합니다. 최적화 기능은 이러한 예측을 사용하여 할당 결정을 내리고 시뮬레이션을 통해 잠재적 변경 사항을 적용하기 전에 평가하는 데 도움이 됩니다.

사용 가능한 모델링 옵션은 포트폴리오 유형에 따라 다릅니다. 구성에 대한 자세한 내용은 Search, Social 및 Commerce 내에서 사용할 수 있는 &quot;[Portfolio 설정](portfolio-settings.md)&quot;과 최적화 안내서를 참조하십시오.

### 입찰 단위 예측 {#bid-unit-forecasts}

과거 성과를 기반으로 최적화 기능은 두 가지 유형의 모델을 사용하여 다양한 지출 수준에서 입찰 단위에 대한 비용, 트래픽 및 매출을 예측합니다.

* *비용 모델*&#x200B;은(는) 마케팅 채널에 적용할 수 있는 경매에 당첨되는 데 필요한 입찰, 클릭 또는 노출 횟수 볼륨, 클릭당 비용(CPC) 또는 노출당 비용(CPM)을 예측합니다.

* *수익 모델*&#x200B;은(는) 클릭 또는 노출 데이터와 포트폴리오 목표의 전환 지표를 기반으로 전환율과 예상 수익률을 예측합니다.

예측 품질은 내역 데이터의 가용성, 낮은 볼륨 입찰 단위를 모델링할 수 있는 기능 및 변화하는 조건에 대한 적응성에 따라 달라집니다. 테일 키워드는 종종 하루에 한 번 클릭보다 적은 수의 클릭을 받고 자체 데이터가 거의 없습니다. Search, Social 및 Commerce은 유한 혼합 모델을 사용하여 여러 입찰 단위의 클릭 및 매출 데이터를 클러스터링하고 이러한 소량 용어에 대한 공통 모델을 구축합니다.

모델은 경쟁, 계절성, 사용자 행동 및 광고 네트워크 알고리즘의 변화에 대응하기 위해 매일 재구축됩니다. 캠페인 타겟팅, 일치 유형 및 랜딩 페이지 변경 사항은 성능에도 영향을 줄 수 있습니다. 모델 반감기는 최근 데이터에 가중치가 적용되는 방식을 제어하며 날짜 제외를 사용하면 비정형 데이터가 예측에 영향을 주지 않습니다.

&quot;[포트폴리오 성과 세부 정보 보기](portfolio-details.md)&quot;에서 개별 키워드 예측을 검사할 수 있습니다.

### Portfolio 시뮬레이션 {#portfolio-simulations}

*시뮬레이션*&#x200B;이라고 하는 Portfolio 수준 예측에서는 지출과 비즈니스 목표 간의 상충관계를 예측합니다. 여러 지출 수준 및 해당 예산 또는 타겟에서의 예상 비용, 클릭 수, 목표 값 및 전환 지표를 보여 줍니다. 이를 사용하여 성과 목표를 달성하는 데 필요한 예산 및 해당 예산에서 기대할 수 있는 수익을 평가할 수 있습니다.

주간 시뮬레이션은 포트폴리오의 현재 설정을 사용합니다. 맞춤형 시뮬레이션은 포트폴리오 자체를 변경하지 않고도 다양한 지출 전략 및 기타 설정을 평가할 수 있다. 시뮬레이션 결과는 예측이지 보장하지 않는다.

자세한 내용과 지침은 &quot;[시뮬레이션 정보](/help/search-social-commerce/plan/simulations/simulation-about.md)&quot; 및 &quot;[[!UICONTROL Portfolios] 보기에서 시뮬레이션 실행 및 다운로드](portfolio-create-simulation.md)&quot;를 참조하십시오.

목표와 통화가 동일한 최적화 및 활성 포트폴리오의 경우 [!UICONTROL Spend Planner]은(는) 주별 시뮬레이션 데이터를 사용하여 최적의 예산 분배를 권장합니다. &quot;[[!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md) 사용&quot;을 참조하십시오.

### 키워드 학습 및 노출 {#learning-and-exposure}

학습 및 노출 옵션은 기존 수행자에게 전체 예산을 할당하는 대신 신규 또는 테스트되지 않은 입찰 단위를 테스트하는 데 도움이 됩니다.

* *학습*&#x200B;은(는) [!UICONTROL Set Learning Budget]을(를) 사용하여 학습되지 않은 입찰 단위를 테스트하기 위해 포트폴리오의 지출 목표 비율을 할당합니다. 이 옵션은 캠페인 수준 및 레거시 키워드 수준 최적화에 적용됩니다.

* *노출 제로 노출*&#x200B;은(는) [!UICONTROL Manually manage zero impression bid units]을(를) 사용하여 비용 모델을 생성할 수 있는 충분한 데이터가 없는 CPC 입찰 단위의 입찰을 증가시킵니다. 지정된 증분, 간격 및 입찰 제한을 사용합니다. 지출이 할당된 학습 예산을 초과할 수 있습니다.

### 실시간 최적화 {#intraday-bidding}

하루 중 최적화는 현재 하루 동안의 변경 사항에 응답하는 데 도움이 됩니다. 사용 가능한 옵션은 포트폴리오 유형 및 캠페인 입찰 전략에 따라 다릅니다.

* [!UICONTROL Enable Intraday Pacing]은(는) 포트폴리오의 일일 지출 목표를 영구적으로 변경하지 않고 캠페인 예산을 하루에 여러 번 조정합니다. [!DNL Google Ads] 및 [!DNL Microsoft Advertising] 스마트 입찰 캠페인만 포함하는 캠페인 및 광고 그룹 수준 최적화가 포함된 포트폴리오에 적용됩니다.

* [!UICONTROL Enable Intraday Model And Optimize]은(는) 추가 클릭 및 비용 데이터를 검색하고 모델을 업데이트하며 하루 중 필요에 따라 입찰을 조정합니다. 기존 키워드 수준 포트폴리오의 [!DNL Google Ads] 및 [!DNL Microsoft Advertising] 캠페인에 적용됩니다.

실행 시간은 &quot;[포트폴리오에 대한 자동화된 입찰 주기](portfolio-automated-bid-cycles.md)&quot;를 참조하십시오.

### 비용 및 수익 모델 반감기 {#model-half-lives}

모델 반감기는 각 비용 이벤트나 전환에 대해 나이에 따라 가중치를 부여하여 모델이 변화하는 시장 상황에 얼마나 빠르게 반응하는지를 통제한다. 반감기 전의 데이터가 최신 데이터 무게의 절반을 받습니다.

예를 들어, 수익 모델 반감기가 30일인 경우, 30일 전의 수익은 최신 수익 중량의 50%를 받고, 60일 전의 수익은 25%를 받습니다. 짧은 반감기는 최근 변화에 보다 빠르게 반응합니다. 긴 반감기는 이전 데이터의 영향을 더 많이 유지합니다.

### 모델에서 날짜 제외 {#exclude-model-dates}

[!UICONTROL Date Exclusions]을(를) 사용하여 현재 포트폴리오 또는 계정의 모든 포트폴리오에 대한 비용 또는 수익 모델에서 비정형적이거나 누락된 데이터를 제외합니다. 제외 제거는 모델에서 해당 데이터를 사용하여 다시 시작됩니다.

학습, 반감기 및 제외 조정에 대한 지침은 &quot;[포트폴리오 성능 모니터링 및 관리](portfolio-monitor-manage-performance.md#adjust-modeling)&quot;를 참조하십시오.

## 지출 관리 {#spend-management}

지출 관리 옵션은 포트폴리오 유형 및 캠페인 입찰 전략에 따라 다릅니다.

### 지출 전략 {#spending-strategies}

지출 전략은 지정된 금액을 일별, 주별, 월별 또는 주별 또는 월별 개별 요일에 대한 예산에 따라 지출하려고 시도하는 동안 목표 값을 최적화할 수 있습니다. 다른 전략은 투자 수익률(ROI), 거래당 비용(CPT) 또는 한계 CPT 목표를 달성하려고 시도하는 동안 목표 가치를 최적화합니다. 성과 목표 전략의 경우 최소 및 최대 일일 지출 목표를 구성할 수 있습니다.

### 최적화된 캠페인 예산 {#campaign-budgets}

검색, 소셜 및 Commerce은 포트폴리오 전반의 지출을 관리하기 위해 개별 캠페인 예산 한도를 자동으로 조정할 수 있습니다. 과거 실적과 입찰 환경에서 일일 캠페인 비용을 예측합니다. 최소 캠페인 예산과 예측 지출에 대한 승수를 지정할 수 있습니다.

광고 네트워크에 설정된 캠페인 예산 제한은 다음 중 큽니다.

* 예측된 캠페인 지출에 구성된 승수를 곱한 값입니다.

* 최소 캠페인 예산 한도.

### 네트워크 지출 공유 {#network-spend-share}

지원되는 두 개 이상의 광고 네트워크에서 캠페인이 있는 포트폴리오의 경우 [!UICONTROL Network spend share]은(는) 네트워크별 최소 및 최대 예산 공유를 설정합니다. 일별, 주별, 주별, 월별 및 월별 지출 전략을 지원하며 [!UICONTROL Manually set campaign budget limits]이(가) 비활성화된 경우에만 사용할 수 있습니다.

검색, 소셜 및 Commerce이 캠페인 예산을 자동으로 조정하면 네트워크 지출 제약이 구성된 캠페인 예산 승수 및 최소 캠페인 예산 설정 내에서 작동합니다.

### CPC 캠페인에 최적화된 입찰 조정 {#bid-adjustments}

최적화된 포트폴리오의 적격 CPC 캠페인의 경우 검색, 소셜 및 Commerce은 장치별 입찰가, 캠페인 또는 광고 그룹 수준에서 지원되는 대상 타겟, 캠페인 수준에서 [!DNL Google Ads]개의 위치 타겟을 자동으로 조정할 수 있습니다.

대상 및 위치 제외는 최적화되지 않습니다. 각 조정 유형은 적용 가능한 광고 네트워크에 대한 성능 데이터를 사용하여 별도로 계산됩니다. 조정은 일반적으로 [일일 입찰 주기](portfolio-automated-bid-cycles.md) 동안, 또는 일일 최적화가 적용되는 경우 더 자주 업데이트됩니다.

### 브랜드 노출 {#brand-awareness}

브랜드 키워드는 직접 전환 크레딧을 받지 않고도 나중에 비브랜드 키워드를 클릭한 후 전환을 지원할 수 있습니다. 더 많은 노출을 보장할 수 있는 용어를 식별하기 위해 전환 경로를 평가합니다. 최적화된 레거시 키워드 수준 포트폴리오의 적격 입찰 단위의 경우 제한은 브랜드 노출을 지원할 수 있지만 최적기의 입찰 결정을 무시할 수 있습니다. 평가 지침은 &quot;[포트폴리오 성능 모니터링 및 관리](portfolio-monitor-manage-performance.md#brand-strategy)&quot;를 참조하십시오.

## Portfolio 상태 {#portfolio-status}

포트폴리오의 상태는 다음과 같습니다.

<!-- **Link to include file for "Portfolio status"** -->

{{$include /help/_includes/search-portfolio-status.md}}

## [!UICONTROL Portfolios] 보기

[!UICONTROL Portfolios] 보기는 사용자 지정 가능한 성능 데이터와 함께 필터링된 보기의 모든 기존 포트폴리오를 나열합니다. [보기 내의 열을 사용자 지정하고](/help/search-social-commerce/common-tasks/data-views/custom-default-views-manage.md) 도구 모음[&#128279;](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-toolbar.md) 또는 [열 제목](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-column-heading.md)에서 특정 포트폴리오 을(를) 포함하도록 데이터를 필터링할 수 있습니다.

### 사용 가능한 작업 {#available-actions}

* [포트폴리오 만들기](portfolio-create.md)

* [포트폴리오 복제](portfolio-duplicate.md)

* 설정 편집:

  * [포트폴리오 이름 바꾸기](portfolio-rename.md)

  * [전체 포트폴리오 설정 편집](portfolio-edit.md)

  * 포트폴리오 행 내에서 직접 포트폴리오 상태를 포함한 일부 설정을 편집합니다.

  * [일괄 시트 파일을 사용하여 포트폴리오 설정 일괄 편집](portfolio-bulksheets.md)

* 포트폴리오에 포함된 광고 네트워크, 계정, 캠페인, 광고 그룹 및 광고를 드릴다운하고 선택적으로 포함된 캠페인에 대한 키워드를 드릴다운합니다. 시작하려면 포트폴리오 이름을 클릭합니다. 필터링된 [!UICONTROL Networks] 보기에서 광고 네트워크별로 정보가 먼저 나열됩니다. 광고 네트워크를 클릭하여 필터링된 [!UICONTROL Accounts] 보기에서 포함된 계정을 보고, 계정을 클릭하여 필터링된 [!UICONTROL Campaigns] 보기에서 캠페인을 보는 식입니다.

  필터링된 [!UICONTROL Campaigns] 보기에서 [!UICONTROL Keywords] 보기의 키워드 목록을 열려면 [!UICONTROL Keywords] 열의 값을 클릭합니다.

* 제한 수준 및 유형을 포함하여 포트폴리오에 대한 모든 제한 목록을 엽니다. 제한 목록을 보려면 [!UICONTROL Constraints] 열에서 [!UICONTROL Yes]을(를) 클릭합니다. 이 옵션은 포트폴리오 또는 연결된 캠페인과 하위 캠페인 엔티티가 지출에 영향을 주는 제한(네트워크, 캠페인 예산, 타겟, CPC 제한 또는 입찰 단위 제한 등)으로 구성된 경우 사용할 수 있습니다.

* [보기의 모든 포트폴리오에 대한 성능 그래프 보기](portfolio-view-performance-graph.md)

* [포트폴리오 성능 세부 정보 보기](portfolio-details.md)

* [사용자 지정 시뮬레이션 실행 또는 주간 시뮬레이션 다운로드](portfolio-create-simulation.md)

* [포트폴리오의 변경 내역 보기](portfolio-view-change-history.md)

* [[!UICONTROL Portfolios] 보기에서 데이터 다운로드](portfolio-view-report.md)

* [포트폴리오를 포트폴리오 그룹에 추가하고 포트폴리오 그룹을 관리합니다.](portfolio-group-manage.md)

>[!MORELIKETHIS]
>
>* [포트폴리오 실행 및 관리 개요](portfolio-launch-manage.md)
>* [포트폴리오 성능 모니터링 및 관리](portfolio-monitor-manage-performance.md)
>* [포트폴리오 만들기](portfolio-create.md)
>* [포트폴리오 복제](portfolio-duplicate.md)
>* [포트폴리오 편집](portfolio-edit.md)
>* [[!UICONTROL Portfolios] 보기에서 데이터 보기 보고서 관리](portfolio-view-report.md)
