---
title: 표준 광고에 대한 성능 기반 권장 사항
description: Adobe Advertising Creative에서 성능 기반 권장 사항을 검토 및 다운로드하고, 유연한 HTML5 광고 변형을 생성하고, 새 광고를 경험에 할당할 수 있습니다.
feature: Creative Experiences
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d0d9f2ed-c163-44e1-97a1-4ace121416b8
    internal-label: Creative
subfeature_v2:
  - id: f1a0ef49-c5d6-4fdf-b0dc-ae6685afe30b
    internal-label: Creative experiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: f89723691b6140a47782006518a8d49f1598ca09
workflow-type: tm+mt
source-wordcount: '1202'
ht-degree: 0%
---
# 표준 광고에 대한 성능 기반 권장 사항

*Beta 기능*

**[!UICONTROL Recommendations]** 기능은 경험에 사용되는 표준 광고에서 헤드라인, CTA 및 배경 이미지와 같은 개별 광고 요소를 변경하기 위한 제안을 제공합니다. 권장 사항과 사용자의 주요 성과 지표(KPI)에 미칠 영향을 검토한 다음 [!UICONTROL Ad Variations Generator]을(를) 사용하여 적합한 유연한 HTML5 디스플레이 크리에이티브의 새로운 변형을 만드십시오.

권장 사항은 변경할 광고 콘텐츠를 결정하는 데 도움이 됩니다. 기존 광고를 자동으로 변경하거나 제공할 광고를 결정하는 [크리에이티브 순환 및 최적화 설정](experience-about.md#ad-serving-and-optimization)을 바꾸지 않습니다.

>[!NOTE]
>
>예상되는 영향은 예상 수치이며, 캠페인 성과 향상을 보장하는 것은 아닙니다.

## 가용성 {#availability}

계정에 대해 **[!UICONTROL Recommendations]** 기능을 사용하도록 설정해야 합니다. **[!UICONTROL Recommendations]** 열은 **[!UICONTROL Metrics]**&#x200B;의 사용 여부에 관계없이 기능에 액세스할 수 있는 사용자가 **[!UICONTROL Experiences]**&#x200B;의 카드 및 테이블 보기에서 모두 사용할 수 있습니다.

권장 사항 기반 광고 생성은 유연한 HTML5 디스플레이 크리에이티브에 사용할 수 있습니다. 의사 결정 트리 타겟팅이 있는 경험의 경우 선택한 번들에 하나 이상의 유연한 크리에이티브가 포함되어야 합니다. 의사 결정 트리 타깃팅이 없는 경험의 경우 선택한 크리에이티브가 유연해야 합니다.

권장 사항을 사용할 수 있는 경우 다른 표준 크리에이티브에 대한 권장 사항을 검토할 수 있지만, 유연한 크리에이티브가 없는 선택 항목에 대해서는 권장 사항 기반 생성기를 열 수 없습니다. 동적 광고 권장 사항은 현재 지원되지 않습니다.

## 권장 사항 보기 {#view-recommendations}

1. 메인 메뉴에서 **[!UICONTROL Creative]** > **[!UICONTROL Experiences]**&#x200B;을(를) 클릭합니다.

1. 경험에 대한 **[!UICONTROL Recommendations]** 열에서 정보 아이콘을 클릭합니다.

   요약에는 총 권장 사항 수, **[!UICONTROL Addressed]** 및 **[!UICONTROL Open]** 카운트와 가장 많이 열려 있는 권장 사항을 포함하는 최대 3개의 번들 또는 광고 항목이 표시됩니다.

1. **[!UICONTROL View all recommendations]**&#x200B;을(를) 클릭합니다.

   **[!UICONTROL Overall]** 탭이 선택된 상태로 권장 사항 보기가 열립니다. 요약 카운트 및 예상 KPI 영향을 표시한 다음 경험 구조에 따라 구성된 권장 사항이 표시됩니다.

   * **의사 결정 트리 타깃팅이 있는 경험:** 각 **[!UICONTROL Target]** 그룹은 타깃팅 분기를 나타내며 해당 Creative 번들에 대한 행을 포함합니다.

   * **의사 결정 트리 타깃팅이 없는 경험:** 각 **[!UICONTROL Tag]** 그룹은 광고 태그를 나타내며 광고 크리에이티브에 대한 행을 포함합니다.

1. 번들 또는 크리에이티브 행을 확장하여 권장 사항을 검토합니다.

   각 행에는 노출 횟수, 클릭 수, CTR 및 클릭스루와 뷰스루 전환 같은 권장 사항 수 및 성능 지표가 포함되어 있습니다. 권장 사항에는 제안된 변경 사항과 예상되는 향상도가 포함되며, 이는 영향을 받는 크리에이티브가 서로 다른 영향 값을 가질 때 범위로 표시될 수 있습니다.

1. (선택 사항) 잘린 권장 사항 옆에 있는 **[!UICONTROL Show more]**&#x200B;을(를) 클릭하여 전체 텍스트를 읽습니다. 축소하려면 **[!UICONTROL Show less]**&#x200B;을(를) 클릭하십시오.

>[!NOTE]
>
>경험에 열려 있는 권장 사항이 없으면 **[!UICONTROL View all recommendations]**&#x200B;이(가) 비활성화됩니다. 요약은 권장 사항을 아직 사용할 수 없는지 또는 모든 권장 사항이 해결되었는지 여부를 나타냅니다.

## 권장 사항 다운로드 {#download-recommendations}

1. [권장 사항 보기를 엽니다](#view-recommendations).

1. 다음 중 하나를 수행합니다.

   * 경험에서 권장 사항을 다운로드하려면 헤더에서 **[!UICONTROL Download]**&#x200B;을(를) 클릭합니다.

   * 하나의 타겟팅 분기 또는 광고 태그에 대한 권장 사항을 다운로드하려면 해당 그룹에 대한 다운로드 아이콘을 클릭합니다.

   권장 사항은 CSV 파일로 다운로드됩니다.

## 권장 사항에서 광고 변형 생성 {#generate-variations}

### 생성기 열기 {#open-generator}

1. [권장 사항 보기를 엽니다](#view-recommendations).

1. 적용 가능한 번들 또는 크리에이티브 옆에 있는 **[!UICONTROL Apply Recommendations]**&#x200B;을(를) 클릭합니다.

   [!UICONTROL Ad Variations Generator]이(가) 소스 Creative 컨텍스트와 함께 열립니다. 의사 결정 트리 타깃팅이 있는 경험의 경우 세션은 선택한 타깃팅 분기 및 번들로 범위가 지정됩니다. 의사 결정 트리 타깃팅이 없는 경험의 경우 선택한 광고 태그 및 크리에이티브에 범위가 지정됩니다.

   >[!NOTE]
   >
   >**[!UICONTROL Apply Recommendations]**&#x200B;이(가) 비활성화된 경우 단추 위에 커서를 놓아 원인을 확인합니다. 선택 항목에 유연한 크리에이티브가 포함되어 있지 않거나 생성기를 여는 데 필요한 타깃팅 세부 정보를 사용할 수 없습니다. 일시 중지된 번들만 사용해도 변형이 생성되지 않습니다.

### 권장 사항 선택 및 적용 {#apply-recommendations}

1. **[!UICONTROL AI Assistant]** 패널에서 **[!UICONTROL Show me all the recommendations]**&#x200B;을(를) 클릭하거나 채팅 필드에 요청을 입력합니다.

   **[!UICONTROL Show me recommendations for specific creative]**&#x200B;을(를) 클릭하여 개인 크리에이티브에 대한 요청을 시작할 수도 있습니다.

1. 권장 사항 체크리스트를 검토합니다. 각 권장 사항에는 광고 요소, 제안된 변경 사항, KPI 영향 및 영향을 받는 크기가 표시됩니다. 영어가 아닌 변형에는 언어가 포함됩니다.

   레이블이 **[!UICONTROL Out of scope]**&#x200B;인 권장 사항이 표시되지만 선택할 수 없습니다.

1. 선택한 확인란을 검토하고 적용하지 않으려는 권장 사항을 선택 취소합니다. 새 체크리스트의 범위 내 권장 사항은 기본적으로 선택됩니다.

1. **[!UICONTROL Apply selected]**&#x200B;을(를) 클릭합니다.

   선택한 권장 사항은 광고 변형을 생성하기 위해 AI 도우미로 전송됩니다. 캔버스에서 결과 개념 및 변형을 검토합니다.

1. (선택 사항) 채팅에서 후속 요청을 전송하여 결과를 구체화합니다. 특정 개념이나 변형을 참조하려면 해당 **[!UICONTROL Add to chat]** 작업을 사용하십시오.

   일반 캔버스 및 편집 컨트롤은 [Creative Studio에서 표준 광고 관리](/help/creative/creative-studio/creative-studio-manage-standard-ads.md#generate-standard-ads)를 참조하십시오. 권장 사항 기반 세션에서는 개념을 삭제할 수 있지만 개별 변형에는 **[!UICONTROL Delete]** 작업을 사용할 수 없습니다. 아래에 설명된 대로 저장은 다를 수도 있습니다.

### 피드백 제공 또는 권장 사항 복원 {#recommendation-feedback}

* 권장 사항을 유용한 것으로 표시하려면 권장 사항 위에 커서를 놓고 썸네일 단추를 클릭합니다. 이는 피드백을 기록하며, 광고를 생성하거나 활성화하지 않습니다.

* 권장 사항을 숨기려면 권장 사항 위에 커서를 놓고 썸네일 단추를 클릭합니다. 요청이 AI Assistant로 전송됩니다.

* 체크리스트에 **[!UICONTROL Restore selected]** 작업과 함께 숨겨진 권장 사항이 표시되면 선택적으로 복원할 권장 사항을 선택하고 **[!UICONTROL Restore selected]**&#x200B;을(를) 클릭합니다.

권장 사항을 적용하거나 다른 채팅 메시지를 보낸 후 이전 확인 목록은 읽기 전용이 됩니다. 현재 체크리스트를 사용하여 권장 사항을 선택합니다.

## 생성된 광고 저장 및 할당 {#save-and-assign}

>[!IMPORTANT]
>
>생성된 광고를 저장하면 Creative Library에 새로운 크리에이티브가 생성됩니다. 새로운 크리에이티브 또는 번들을 경험에 자동으로 할당하지 않습니다. 경험에서 새 광고를 사용하기 전에 아래의 해당 할당 및 최적화 단계를 완료하십시오.

### 의사 결정 트리 타겟팅이 있는 경험 {#save-targeted}

1. 생성된 개념에 만족하면 헤더에서 **[!UICONTROL Save Standard Ads]**&#x200B;을(를) 클릭합니다.

1. **[!UICONTROL Save Standard Ads]** 대화 상자에서:

   * **[!UICONTROL Advertiser]** 및 **[!UICONTROL Creative Library]**&#x200B;을(를) 검토합니다. 소스 컨텍스트에서 미리 채워지므로 편집할 수 없습니다.

   * 저장할 개념을 선택하고 저장하지 않을 항목을 선택 취소합니다.

   * 선택한 각 개념에 대해 새 크리에이티브가 첨부된 **[!UICONTROL Bundle name]**&#x200B;을(를) 검토하거나 변경하십시오. 소스 번들 이름 다음에 `-recommendations-`과(와) 카운터가 있는 이름을 미리 채웁니다. 선택한 각 개념은 명명된 번들에 저장됩니다.

   * 각 변형의 **[!UICONTROL Name]**, **[!UICONTROL Language]** 및 클릭스루 URL을 검토하거나 변경합니다.

1. **[!UICONTROL Save Standard Ads]**&#x200B;을(를) 클릭합니다.

   크리에이티브 및 번들은 소스 크리에이티브 라이브러리에 저장되고 원래 경험으로 돌아갑니다. 게시된 실시간 의사 결정 트리의 경우 분기의 번들 할당 및 최적화 대화 상자가 열립니다.

1. 분기의 번들 할당 및 최적화 대화 상자가 열리는 경우:

   1. **[!UICONTROL Assign Bundles]** 탭에서 할당할 각 새 번들 옆의 확인란을 선택합니다.

   1. (선택 사항) **[!UICONTROL Creative optimisation]** 탭에서 [순환 및 예약 설정](experience-optimization-scheduling-targeting.md#rotation-settings)을 검토하거나 변경합니다.

   1. 분기 변경 내용을 저장하려면 **[!UICONTROL Save]**&#x200B;을(를) 클릭합니다.

   대화 상자가 열리지 않으면 [환경을 편집](experience-edit-targeting.md)하여 [번들을 할당](experience-assign-creative-bundles.md)하고 [최적화 및 예약을 구성](experience-optimization-scheduling-targeting.md)하세요. 사용 중인 편집기에 해당하는 저장 및 게시 단계를 따릅니다.

### 의사 결정 트리 타깃팅이 없는 경험 {#save-nontargeted}

1. 생성된 개념에 만족하면 헤더에서 **[!UICONTROL Save Standard Ads]**&#x200B;을(를) 클릭합니다.

1. **[!UICONTROL Save Standard Ads]** 대화 상자에서:

   * **[!UICONTROL Advertiser]** 및 **[!UICONTROL Creative Library]**&#x200B;을(를) 검토합니다. 소스 컨텍스트에서 미리 채워지므로 편집할 수 없습니다.

   * 저장할 개념을 선택하고 저장하지 않을 항목을 선택 취소합니다.

   * 각 변형의 **[!UICONTROL Name]**, **[!UICONTROL Language]** 및 클릭스루 URL을 검토하거나 변경합니다.

1. **[!UICONTROL Save Standard Ads]**&#x200B;을(를) 클릭합니다.

   새로운 광고 크리에이티브는 번들 첨부 없이 소스 크리에이티브 라이브러리에 저장되며, 사용자는 원래 광고 태그로 돌아갑니다.

1. [광고 태그에 새 크리에이티브를 할당](experience-tag-assign-creatives.md)한 다음 [크리에이티브 최적화 및 예약 설정](experience-optimization-scheduling-no-targeting.md)을 검토하십시오.

>[!MORELIKETHIS]
>
>* [Advertising Creative의 경험 정보](experience-about.md)
>* [Creative Studio에서 표준 광고 관리](/help/creative/creative-studio/creative-studio-manage-standard-ads.md)
>* [유연한 HTML5 광고 변형 생성](/help/creative/creative-libraries/creative-generate-variations.md)
>* [최종 노드에 Creative 번들 할당 및 할당 해제](experience-assign-creative-bundles.md)
>* [타깃팅이 없는 경험에 대한 광고 태그에 크리에이티브를 할당](experience-tag-assign-creatives.md)
