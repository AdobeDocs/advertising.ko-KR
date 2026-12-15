---
title: 포트폴리오에 대한 자동화된 입찰 주기
description: 입찰, 입찰 조정 및 캠페인 예산이 최적화된 포트폴리오에 대해 변경될 수 있는 시기를 알아봅니다.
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
source-wordcount: '360'
ht-degree: 0%
---
# 포트폴리오에 대한 자동화된 입찰 주기

Search, Social 및 Commerce은 다음 시간에 최적화된 포트폴리오에서 CPC 캠페인에 대한 입찰 및 자동화된 입찰 조정을 변경할 수 있습니다. 모든 시간이 광고주의 시간대에 있습니다.

## 입찰 및 입찰 조정 실행 {#bid-execution}

| 실행 시간 | 적용 가능한 포트폴리오 | 조건 |
| --- | --- | --- |
| 00:00(자정) | 모든 적격한 최적화 포트폴리오 | 일반 일일 입찰 실행 주기가 시작됩니다. |
| 07:00-11:00, 시간별 | 실시간 최적화가 활성화된 적격한 레거시 키워드 수준 포트폴리오 | [!DNL Google Ads] 및 [!DNL Microsoft Advertising] 캠페인의 입찰 단위에 대해 필요에 따라 변경됩니다. |
| 12:00 (정오) | 적합한 최적화 포트폴리오 | [!UICONTROL Automatically adjust campaign budget limits]을(를) 사용하도록 설정하면 11시 30분까지 대상 지출이 변경되면 일반 실행 주기 사이에 예산 및 입찰 변경이 필요할 수 있습니다. 일일 최적화가 있는 포트폴리오의 경우 입찰 변경이 필요하지 않으면 이 주기를 건너뜁니다. |
| 13:00-17:00, 시간별 | 실시간 최적화가 활성화된 적격한 레거시 키워드 수준 포트폴리오 | [!DNL Google Ads] 및 [!DNL Microsoft Advertising] 캠페인의 입찰 단위에 대해 필요에 따라 변경됩니다. |

자동 장치, 위치 또는 대상자 입찰 조정이 활성화된 경우 관련 조정이 동일한 실행 시간에 변경될 수 있습니다.

>[!NOTE]
>
>트렌드가 안정적이고 예측과 일관적이거나 변경 사항이 매출에 영향을 주지 않는 경우에는 입찰 및 입찰 조정이 변경되지 않습니다. 제로 임프레션 입찰 때문에 포트폴리오가 20% 이상 과다 지출될 때도 달라지지 않는다.

## 캠페인 예산 조정 {#budget-adjustments}

[!UICONTROL Automatically adjust campaign budget limits]이(가) 활성화되면 일반 입찰 실행 전인 21:00부터 캠페인 예산 조정이 시작됩니다. 정기 실행 주기 사이에 포트폴리오 지출 목표를 변경하려면 정오에 캠페인 예산 조정이 필요할 수도 있습니다.

[!UICONTROL Enable Intraday Model And Optimize]이(가) 있는 레거시 키워드 수준의 포트폴리오의 경우 정오까지 기다리지 않고 [!DNL Google Ads] 및 [!DNL Microsoft Advertising] 캠페인 예산에 필요한 변경 사항이 다음 시간(시간)에 실행됩니다. 예를 들어 10:30에 변경한 경우 11:00에 예산이 조정될 수 있습니다.

하이브리드 포트폴리오에는 캠페인 예산을 하루에 여러 번 조정하는 별도의 [!UICONTROL Enable Intraday Pacing] 옵션이 있습니다. 기존 일일 입찰 실행 일정이 아닙니다. 적용 가능성 및 두 옵션에 대한 개요는 &quot;[포트폴리오 정보](portfolio-about.md#intraday-bidding)&quot;를 참조하십시오.

&quot;[포트폴리오의 변경 내역 및 입찰 변경 내역 보기](portfolio-view-change-history.md)&quot;를 사용하여 입찰 변경 내용을 검토할 수 있습니다.

>[!MORELIKETHIS]
>
>* [포트폴리오 정보](portfolio-about.md)
>* [Portfolio 설정](portfolio-settings.md)
>* [포트폴리오의 변경 기록 및 입찰 변경 기록 보기](portfolio-view-change-history.md)
>* [포트폴리오 성능 모니터링 및 관리](portfolio-monitor-manage-performance.md)
