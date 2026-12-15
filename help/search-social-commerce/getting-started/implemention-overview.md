---
title: Search, Social 및 Commerce 구현 개요
description: 포트폴리오를 시작하고 유지 관리하는 일반적인 워크플로우에 대해 알아봅니다.
exl-id: c99dc029-81e4-4416-89b1-7cf8d66658b2
feature: Search Getting Started
TQID: 'https://experienceleague.adobe.com/AFMTue1YGuFjAJF04HTHEimfd2JC8ZxSkYCRDu8wDFY'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 54967645-9f46-5896-8af7-b943b426aadf
    internal-label: Search Getting Started
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 523beea4f9ddf150119d06c7f116fac4b4bac08b
workflow-type: tm+mt
source-wordcount: '886'
ht-degree: 0%
---
# Search, Social 및 Commerce 구현 개요

[!DNL Adobe] 또는 제휴 에이전시 중 하나가 각 광고주와 협력하여 온라인 광고 포트폴리오를 시작하고 추가 광고 캠페인을 추적합니다. 처음 시작 후 진행 중인 추가 작업을 통해 광고주의 목표를 계속 달성할 수 있습니다.

다음은 검색, 소셜 및 Commerce을 구현하고 사용하기 위한 일반적인 워크플로우입니다.

## 초기 실행

[!DNL Adobe] 및/또는 에이전시가 귀하와 함께 작업하면 다음과 같은 작업이 수행됩니다.

1. 높은 수준의 비즈니스 목표를 평가하고 이를 달성하기 위한 전략을 수립합니다.

   1. 비즈니스 모델 및 마케팅 목표를 파악합니다.

   1. 전환 추적 요구 사항 식별

   1. 기존 온라인 광고 계정 구조를 분석합니다.

   1. 포트폴리오 최적화 및 보고를 위한 지표를 식별합니다.

1. (관리자 또는 계정 관리자 사용자) 관리 계정을 설정합니다.

   1. 광고주 계정을 설정합니다. 기관이 광고주의 데이터를 관리하는 경우 광고주의 계정이 에이전시 계정과 연결되어 있어야 합니다.

   1. (필요한 경우) 광고주가 캠페인 데이터를 보고 관리하고 보고서를 생성할 수 있는 사용자 계정을 만듭니다.

   관리자와 함께 Adobe Admin Console 및 적절한 제품 프로필을 사용하여 액세스를 구성합니다. &quot;[검색, 소셜 및 Commerce에 대한 사용자 관리](/help/search-social-commerce/user-administration.md)&quot;를 참조하십시오.

1. 각 광고 네트워크 계정에 대한 캠페인과 동기화하거나 만듭니다.

   * API 연결 계정의 경우 [!UICONTROL Manage] > [!UICONTROL Accounts]에서 [계정 세부 정보를 만들고](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#create-account), 네트워크별 인증을 완료하고 추적 옵션을 구성하고 계정을 사용하도록 설정하십시오.

   * API를 지원하지 않는 계정의 경우 [데이터 업로드](/help/search-social-commerce/manage/accounts/data-upload-accounts/data-upload-account-manage.md) 또는 [추적 전용 계정](/help/search-social-commerce/manage/accounts/template-account-manage.md) 워크플로를 따르십시오. 이러한 계정은 광고 네트워크와 동기화되지 않거나 포트폴리오 최적화를 지원합니다.

   * 계정에 캠페인 데이터가 아직 포함되어 있지 않은 경우 검색, 소셜 및 Commerce 내 또는 광고 네트워크 내에서 캠페인, 광고 그룹, 키워드, 광고 및 배치를 추가하십시오.

     자세한 설정 확인 목록은 &quot;[광고 네트워크 계정 및 캠페인 설정](campaign-implementation-overview.md)&quot;을 참조하십시오. 지원되는 캠페인 유형의 경우 [!UICONTROL Manage] > [!UICONTROL Campaigns]을(를) 사용하여 [캠페인을 만들고 관리](/help/search-social-commerce/manage/campaigns/campaign-manage.md)하십시오.

1. Adobe Advertising에서 전환을 추적하려는 모든 광고에 대한 추적을 설정합니다.

   1. (필요한 경우) 클릭 추적 URL을 생성하고 업로드하여 광고, 선택적으로 키워드, [!DNL Google Ads] 배치 및 [!DNL Google Ads] 확장에 대해 [클릭 추적을 설정](/help/search-social-commerce/tracking/click-tracking-ways-to-generate.md)합니다.

      Adobe Advertising 픽셀 기반 전환 추적 서비스를 사용하는 광고주를 위한 클릭 추적 URL에는 [!DNL Adobe] 서버로 리디렉션이 포함됩니다.

   1. [전환 추적을 설정합니다](/help/search-social-commerce/tracking/conversion-tracking-about.md). 구현에 따라, 여기에는 적절한 웹 페이지에 전환 추적 태그를 추가하거나, 자체 방법을 사용하여 수집한 전환 데이터에 대해 일별 피드 드롭 설정이 포함될 수 있습니다. [!UICONTROL Goals] > [!UICONTROL Conversions]에서 [Adobe Advertising 전환 추적 태그를 생성](/help/search-social-commerce/goals/conversions/conversion-tag-generate.md)할 수 있습니다.

      자세한 내용은 &quot;[검색, 소셜 및 Commerce 추적 정보](/help/search-social-commerce/tracking/tracking-about.md)&quot;를 참조하십시오.

1. 추가 제품과의 통합 설정:

   1. (Adobe Analytics 및/또는 Adobe Audience Manager이 있는 광고주) Adobe Advertising이 다양한 계정과 데이터를 교환할 수 있도록 계정 간의 통합을 설정합니다.

      &quot;[CX Enterprise과 통합](/help/integrations/home.md)&quot;에 대한 안내서를 참조하십시오.

   1. (광고주: [!DNL Google Analytics]) 최적화 및 보고를 위해 [!DNL Google Analytics] 계정, 속성 및 보기 조합에 대한 전환 지표를 동기화합니다.

      이 구성은 기존 사용자 인터페이스를 사용합니다. 필요한 경우 &quot;[동기화 정보 [!DNL Google Analytics] 전환 지표](/help/search-social-commerce/legacy-ui/admin/data-sources/data-source-about.md)&quot;와 [기존 인터페이스로 전환](ui-switch.md)을 참조하십시오.

1. (선택 사항) 포트폴리오 설정 및 실행:

   1. [!UICONTROL Goals] > [!UICONTROL Conversions]에서 [전환 지표를 검토하고 필요한 지표를 표시](/help/search-social-commerce/goals/conversions/conversion-metrics-manage.md#conversion-metrics-change-available)합니다. [!UICONTROL Goals] > [!UICONTROL Objectives]에서 최적화를 위해 [목표를 만들거나 선택](/help/search-social-commerce/goals/objectives/objective-about.md)합니다.

   1. [!UICONTROL Manage] > [!UICONTROL Portfolios]에서 적절한 [적격 캠페인](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-portfolio)을 사용하여 목표 및 비즈니스 목표를 충족하도록 구성된 [포트폴리오 만들기](/help/search-social-commerce/manage/portfolios/portfolio-create.md)를 참조하십시오. 데이터를 수집하고 모델링하려면 [포트폴리오를 활성화](/help/search-social-commerce/manage/portfolios/portfolio-change-status.md)하십시오. 그런 다음 구현 팀은 최소 14일 동안 클릭 및 매출 데이터를 수집하고 확인하고 포트폴리오 설정을 확인합니다.

      >[!NOTE]
      >
      >Search, Social 및 Commerce은 포트폴리오에 할당되지 않은 캠페인에 대한 데이터를 추적하고 보고하지만 최적화를 제공하지 않습니다.

   1. [기준선을 설정하는 데 충분한 데이터를 사용할 수 있게 되면](/help/search-social-commerce/manage/portfolios/portfolio-establish-baseline.md) 팀은 포트폴리오 상태를 최적화로 [변경](/help/search-social-commerce/manage/portfolios/portfolio-change-status.md)할 수 있습니다. 이를 통해 Search, Social 및 Commerce에서 포트폴리오 유형 및 캠페인 입찰 전략에 따라 포트폴리오의 입찰, 예산 및/또는 입찰 전략 목표를 최적화할 수 있습니다.

   최적화 지원 및 포트폴리오 상태에 대해서는 &quot;[포트폴리오 정보](/help/search-social-commerce/manage/portfolios/portfolio-about.md)&quot;를 참조하십시오.

1. 포트폴리오 성능 모니터링:

   1. [!UICONTROL Dashboard] > [!UICONTROL Overview]을(를) 사용하여 [포트폴리오 트렌드를 검토](/help/search-social-commerce/dashboard/dashboard-overview.md)하고 [포트폴리오 성능 세부 정보를 보기](/help/search-social-commerce/manage/portfolios/portfolio-details.md)하여 결과와 모델 정확도를 조사하십시오.

   1. 성능 모니터링을 위해 [사용자 지정 경고를 설정](/help/search-social-commerce/common-tasks/alerts-manage.md) 및 [사용자 지정 보고서를 생성](/help/search-social-commerce/reports/management/report-manage.md)합니다. 필요한 경우 [보고서 템플릿](/help/search-social-commerce/reports/report-templates-manage.md) 및 [스프레드시트 피드](/help/search-social-commerce/reports/spreadsheet-feeds-manage.md)를 사용하여 보고를 자동화합니다.

   자세한 내용은 &quot;[캠페인 및 포트폴리오 성과 모니터링](/help/search-social-commerce/manage/manage-about.md#monitor-performance)&quot;을 참조하십시오.

1. (선택 사항) 보려는 데이터를 표시하도록 [성능 데이터 보기](/help/search-social-commerce/common-tasks/data-views/data-views-about.md)를 구성합니다.

## 진행 중인 작업

처음 시작 후 다음의 진행 중인 작업이 필요합니다. 계약 조건에 따라 [!DNL Adobe], 제휴 에이전시 또는 광고주가 다음 작업을 수행합니다.

* 경고, 각 포트폴리오와 해당 구성 요소 캠페인에 대한 성과 데이터, 사용자 정의 가능한 보고서 및 (일부 역할) 시뮬레이션을 보고 각 포트폴리오의 성과를 계속 모니터링하고 분석할 수 있습니다.

* 포트폴리오의 실제 및 예상 성과와 성장 기회를 기반으로 포트폴리오 세트를 관리하는 데 사용하는 다양한 전략과 설정을 필요에 따라 조정합니다.

  * 포트폴리오 예산, 목표 및 기타 설정을 조정합니다.

  * 마케팅 전략의 변경 사항에 맞게 계정/캠페인 구조를 조정합니다.

  * 캠페인 구성 요소를 추가/일시 중지/삭제합니다. 여기에는 검색어 분석을 기반으로 키워드 세트를 확장하고 광고 사본 및 랜딩 페이지를 테스트하는 작업이 포함될 수 있습니다.

  * 고급 성능 보고서를 기반으로 지리적 및 사이트 타겟팅 전략을 업데이트합니다.

  * (선택 사항) 개별 검색 키워드나 광고 그룹, 캠페인 또는 포트폴리오의 모든 키워드에 입찰 제한을 추가합니다.

  * 새 포트폴리오를 추가합니다.

캠페인 및 포트폴리오 모니터링 및 설정 조정에 대한 지침은 &quot;[캠페인 및 포트폴리오 관리 정보](/help/search-social-commerce/manage/manage-about.md)&quot; 및 &quot;[포트폴리오 세부 정보 편집](/help/search-social-commerce/manage/portfolios/portfolio-edit.md)&quot;을 참조하십시오.
