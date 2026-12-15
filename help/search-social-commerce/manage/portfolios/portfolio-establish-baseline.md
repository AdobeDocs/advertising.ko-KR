---
title: 포트폴리오 성능의 기준선 설정
description: 포트폴리오를 시작하기 전에 이전 데이터, 모델 적용 범위 및 시뮬레이션을 평가하는 방법을 알아봅니다.
feature: Search Portfolios, Search Optimization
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
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 523beea4f9ddf150119d06c7f116fac4b4bac08b
workflow-type: tm+mt
source-wordcount: '656'
ht-degree: 0%
---
# 포트폴리오 성능의 기준선 설정

포트폴리오를 시작하기 전에 사용자 또는 Adobe 계정 팀이 성과 기준을 설정해야 합니다. Search, Social 및 Commerce은 과거 비용 및 전환 데이터를 사용하여 성과를 예측하므로 모델을 구축하고 현재 예산 또는 성과 목표에서 포트폴리오의 잠재력을 평가할 만큼 충분한 신뢰할 수 있는 데이터가 필요합니다.

1. 데이터 수집 및 모델링 시작:

   * 클릭 및 전환 추적이 구현되었고 목표의 지표를 사용할 수 있는지 확인합니다. &quot;[검색, 소셜 및 Commerce 추적 정보](/help/search-social-commerce/tracking/tracking-about.md)&quot;를 참조하세요.

   * 최적화 없이 데이터를 모델링하려면 포트폴리오를 **[!UICONTROL Active]**(으)로 설정하십시오. &quot;[포트폴리오의 상태 변경](portfolio-change-status.md)&quot;을(를) 참조하십시오.

   * 포트폴리오 설정에서 [!UICONTROL Start Modeling From]을(를) 사용하여 전체 데이터가 있는 첫 번째 날짜를 선택하거나 공백으로 두어 포트폴리오가 활성화될 때 모델링을 시작합니다. 필요에 따라 부정확하거나 불완전한 데이터가 있는 날짜를 제외합니다.

   * 대표 데이터를 수집하는 데 충분한 시간을 허용합니다. Adobe Advertising 픽셀 기반 전환 추적을 사용하는 광고주의 경우 최소 14일 동안 데이터를 수집하십시오. 시작 전에 시뮬레이션을 평가할 때 최소 2주의 데이터를 사용하십시오.

   기존 광고 네트워크 계정에 대해 이전 수입 피드 데이터를 제공하면 검색, 소셜 및 Commerce이 해당 계정과 동기화할 때 이전 클릭 데이터를 검색합니다.

1. (CPC 및 eCPC 입찰 단위) 충분한 입찰 단위에 비용 및 수익 모델이 있는지 평가합니다.

   * [비용 모델 적용 범위](/help/search-social-commerce/glossary.md#c-d)는 비용 모델을 만들 수 있는 충분한 노출이 있는 입찰 단위를 나타냅니다.

   * [매출 모델 적용 범위](/help/search-social-commerce/glossary.md#q-r)는 매출 모델이 있는 입찰 단위를 나타냅니다.

   적절한 적용 범위는 포트폴리오의 예산, 규모 및 캠페인 혼합에 따라 다릅니다. 모든 포트폴리오에 대해 최소 비율은 없습니다. 예를 들어 일일 예산이 10,000이고 모델링된 입찰 단위가 10개에 불과한 포트폴리오는 브랜드 용어만 포함되지 않는 한 적합하지 않은 실행 후보일 수 있습니다. 수백만 개의 입찰 단위를 사용하지만 비용 모델 적용 범위가 1%, 수익 모델 적용 범위가 0.05%에 불과한 포트폴리오도 출시하기 전에 노출이 더 필요할 수 있습니다.

   &quot;[포트폴리오 성과 세부 정보 보기](portfolio-details.md)&quot;를 사용하여 개별 입찰 단위 예측 및 과거 성과를 검토하십시오.

1. (CPC 및 eCPC 입찰 단위) 부적절한 모델 적용 범위를 조사합니다.

   * *낮은 노출:* 캠페인 예산 상한에 반복적으로 도달하지 않고 관련 키워드를 대표 입찰 수준에서 노출 횟수와 클릭 횟수를 충분히 제공할 수 있습니다. 입찰을 점진적으로 늘리고 결과를 모니터링합니다.

   * *낮은 비용 모델 적용 범위:* 낮은 입찰가 또는 제한된 시장 거래량으로 인해 노출이 방지되는지 확인하십시오. 포트폴리오의 학습 및 노출 횟수 제로 설정을 검토합니다. 현재 컨트롤은 [!UICONTROL Set Learning Budget] 및 [!UICONTROL Manually manage zero impression bid units]입니다. 적용 가능성에 차이가 있습니다. &quot;[포트폴리오 정보](portfolio-about.md#learning-and-exposure)&quot;를 참조하세요.

   * *낮은 수익 모델 적용 범위:* 포트폴리오에 아직 평가 중인 수천 개의 입찰 단위가 있는 경우 적용 범위를 다시 확인하기 전에 최소 1주일 더 허용하십시오. 캠페인 예산이 트래픽을 제한하는 경우 [!UICONTROL Automatically adjust campaign budget limits]을(를) 검토하십시오. 입찰이 너무 낮은 경우 학습 및 노출 설정을 검토하십시오.

   * *낮은 매출 가능성:* 비효과적인 입찰 단위를 제거하거나 관련 입찰 단위를 추가하거나 부정적 키워드를 추가하는 것이 좋습니다. &quot;[포트폴리오 성능 모니터링 및 관리](portfolio-monitor-manage-performance.md#bid-unit-set)&quot;를 참조하십시오.

   학습 및 자동 예산 조정은 최적화 중에 적용됩니다. 활성 포트폴리오는 입찰 또는 예산을 최적화하지 않고 데이터를 계속 모델링합니다.

1. &quot;[[!UICONTROL Portfolio Report]](/help/search-social-commerce/reports/management/basic-advanced/portfolio-report.md)&quot;을(를) 사용하여 실제 성능을 모니터링합니다. 포트폴리오의 목표에 모든 전환 지표를 포함합니다.

1. 포트폴리오의 현재 설정을 사용하여 사용자 정의 시뮬레이션을 실행하여 현재 예산 또는 목표에서 기준 성과를 예측합니다.

   사용자 지정 시뮬레이션을 실행하려면 [!UICONTROL Create Simulation] 권한이 필요합니다. &quot;[[!UICONTROL Portfolios] 보기에서 시뮬레이션 실행 및 다운로드](portfolio-create-simulation.md#run-simulation)&quot;를 참조하십시오.

   예측을 광고주의 과거 결과 및 예상과 비교합니다. 예상 성능이 예상보다 낮은 경우 출시 전에 문제를 조사하고 해결합니다. 다른 시뮬레이션에서 다른 매개 변수를 테스트한 다음 포트폴리오 설정을 조정해야 할 수 있습니다.

1. (동일한 목표와 통화를 사용하는 여러 개의 활성 또는 최적화된 포트폴리오) [!UICONTROL Spend Planner]을(를) 사용하여 포트폴리오 집합 전반에 걸친 예산 분포를 평가합니다. &quot;[[!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md) 사용&quot;을 참조하십시오.

기준선이 계획된 전략을 지원하고 포트폴리오가 시작 요구 사항을 충족하면 상태를 **[!UICONTROL Optimized]**(으)로 변경하십시오. &quot;[포트폴리오 실행 및 관리 개요](portfolio-launch-manage.md#initial-setup)&quot;를 참조하십시오.

>[!MORELIKETHIS]
>
>* [포트폴리오 정보](portfolio-about.md)
>* [포트폴리오 실행 및 관리 개요](portfolio-launch-manage.md)
>* [Portfolio 설정](portfolio-settings.md)
>* [포트폴리오 성능 세부 정보 보기](portfolio-details.md)
>* [시뮬레이션을 실행하고 [!UICONTROL Portfolios] 보기에서 다운로드합니다](portfolio-create-simulation.md)
>* [포트폴리오 성능 모니터링 및 관리](portfolio-monitor-manage-performance.md)
