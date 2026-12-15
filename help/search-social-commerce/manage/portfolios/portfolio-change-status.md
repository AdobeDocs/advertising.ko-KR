---
title: (새 UI) 포트폴리오의 상태 변경
description: 포트폴리오 설정을 열지 않고도 포트폴리오의 상태를 변경하거나 하나 이상의 비활성 포트폴리오를 삭제하는 방법에 대해 알아봅니다.
feature: Search Portfolios, Search Optimization
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
source-git-commit: 523beea4f9ddf150119d06c7f116fac4b4bac08b
workflow-type: tm+mt
source-wordcount: '457'
ht-degree: 0%
---
# (새 UI) 포트폴리오의 상태 변경

*Beta 기능*

전체 포트폴리오 설정을 열지 않고도 [포트폴리오의 상태](/help/search-social-commerce/manage/portfolios/portfolio-about.md#portfolio-status)를 빠르게 변경할 수 있습니다.

관련 캠페인에 대한 비용/클릭/노출 데이터 및 수익 데이터 수집을 중단하려면 포트폴리오를 삭제하십시오. 포트폴리오를 삭제하면 검색, 소셜 및 Commerce 내에서 사용할 수 없습니다.

포트폴리오 상태에 대한 모든 변경 사항은 포트폴리오의 변경 내역에 기록됩니다.

>[!NOTE]
>
>[포트폴리오 일괄 시트](portfolio-bulksheets.md)를 사용하여 여러 포트폴리오의 상태를 변경할 수 있습니다.

## [!UICONTROL Portfolios] 보기에서 포트폴리오 최적화, 활성화 또는 비활성화

1. 메인 메뉴에서 **[!UICONTROL Manage]>[!UICONTROL Portfolios]**&#x200B;을(를) 클릭합니다.

1. 포트폴리오 행 위에 커서를 놓고 [!UICONTROL Portfolio Status] 옆에 있는 ![편집](/help/search-social-commerce/assets/edit.png "편집")을 클릭합니다.

1. 상태 변경:

   * 비활성 상태이거나 최적화된 포트폴리오를 활성화하려면 **[!UICONTROL Active]**&#x200B;을(를) 선택하십시오.

   * 활성 포트폴리오나 최적화된 포트폴리오를 비활성화하려면 **[!UICONTROL Inactive]**&#x200B;을(를) 선택하십시오.

   * 활성 포트폴리오를 최적화(시작)하려면 다음을 수행하십시오.

     1. **[!UICONTROL Optimized]**&#x200B;을(를) 선택합니다.

     1. 확인 메시지에서 **[!UICONTROL Update]**&#x200B;을(를) 클릭합니다.

     1. 추가 확인 메시지가 나타나면 나타나는 메시지에 따라 변경 사항을 적용합니다.

     >[!NOTE]
     >
     >* 포트폴리오가 이미 활성 상태이고 하나 이상의 활성 광고 및 키워드/배치가 있는 하나 이상의 활성 캠페인을 포함하는 경우에만 상태를 최적화 로 변경할 수 있습니다.
     >* 상태를 최적화됨으로 변경하기 전에 광고주의 웹 페이지에서 전환 추적 태그를 구현해야 합니다. 또한 가장 좋은 방법은 [기준 분석을 수행](portfolio-establish-baseline.md)하는 것입니다.
     >* 새 포트폴리오를 시작할 때 시작 날짜가 오늘 또는 이후인지 확인하십시오.
     >* 성과가 변동성이 있더라도 최적화 후 첫 주에 포트폴리오를 변경하지 마십시오.
     >* 검색, 소셜 및 Commerce이 포트폴리오 최적화를 시작하면 향후 모든 캠페인 예산과 (해당하는 경우) 입찰 변경 (해당하는 경우)을 관리할 수 있습니다. Search, Social 및 Commerce은 광고 네트워크 내에서 수행한 모든 변경 사항을 덮어씁니다.
     >* 캠페인 일괄 시트를 만들고 게시하여 포트폴리오의 최적화된 CPC 캠페인에 대한 수동 입찰을 일시적으로 설정할 수 있습니다. 게시된 데이터로 인한 모든 입찰 변경 사항은 하루 동안 적용할 수 있습니다. 이후 검색, 소셜 및 Commerce은 자체 최적화 전략에 따라 입찰 설정을 재개합니다.

## [!UICONTROL Portfolios] 보기에서 비활성 포트폴리오를 하나 이상 삭제

비활성 포트폴리오만 삭제할 수 있습니다. 포트폴리오가 최적화 또는 활성인 경우 삭제하기 전에 먼저 상태를 비활성으로 변경해야 합니다.

1. 메인 메뉴에서 **[!UICONTROL Manage]>[!UICONTROL Portfolios]**&#x200B;을(를) 클릭합니다.

1. 다음 중 하나를 수행합니다.

   * 비활성 단일 포트폴리오를 삭제하려면

     1. 포트폴리오 행 위에 커서를 놓고 **[!UICONTROL ...]>[!UICONTROL Delete]**&#x200B;을(를) 클릭합니다.

     1. 확인 메시지에서 **[!UICONTROL Confirm]**&#x200B;을(를) 클릭합니다.

   * 하나 이상의 비활성 포트폴리오를 삭제하려면 다음 작업을 수행하십시오.

     1. 삭제할 각 비활성 포트폴리오 옆의 확인란을 선택합니다.

     1. 일괄 작업 도구 모음에서 ![삭제](/help/search-social-commerce/assets/delete-new.png "삭제")를 클릭합니다.

     1. 확인 메시지에서 **[!UICONTROL Confirm]**&#x200B;을(를) 클릭합니다.

>[!MORELIKETHIS]
>
>* [포트폴리오 만들기](portfolio-create.md)
>* [(새 UI) 포트폴리오 편집](portfolio-edit.md)
>* [포트폴리오 정보](portfolio-about.md)
