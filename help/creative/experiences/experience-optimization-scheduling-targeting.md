---
title: 경험을 위한 크리에이티브 최적화 및 일정 사용자 정의
description: 타겟팅된 경험에 대한 최적화 및 광고 예약을 구성하는 방법을 알아봅니다.
feature: Creative Experiences
exl-id: 47d1a249-decd-4c3b-ac88-260488d5bcd2
TQID: 'https://experienceleague.adobe.com/gDBTQn7F0ZNeiEylTDA9HNgDockR6FHE3MSvr0bJaDM'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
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
source-git-commit: e62c50e9c4086c66f28fce1885f1dde2e2ecee4c
workflow-type: tm+mt
source-wordcount: '1251'
ht-degree: 0%
---
# 의사 결정 트리 타겟팅을 사용하는 경험에 대한 크리에이티브 최적화 및 예약 사용자 지정

*기존 크리에이티브만 있는 노드 타깃팅*

기본적으로 경험은 할당된 모든 번들에서 전체 클릭스루 속도에 대해 크리에이티브 회전을 최적화합니다. 순환 설정을 사용자 정의하거나 각 예약에 대해 별도의 순환 설정을 사용하여 순차적 기간 동안 실행할 특정 번들을 예약할 수 있습니다.

>[!NOTE]
>
>할당된 크리에이티브 대신 기본 크리에이티브를 사용하는 노드에는 이러한 기능을 사용할 수 없습니다.

AI 기반 편집기(Beta)의 캔버스 또는 수동 편집기에서 이러한 설정을 직접 구성할 수 있습니다. 두 편집기 중 하나에서 번들 대화 상자를 저장하면 작업 트리가 업데이트됩니다. 또한 트리 헤더에서 [경험을 저장](#save)해야 합니다.

## 회전 설정 {#rotation-settings}

* **[!UICONTROL Weighted]:** 상대 가중치에 따라 연결된 Creative 번들의 광고 변형을 표시합니다.

* **[!UICONTROL Algorithmic]:** 클릭스루 비율 또는 Advertising DSP 사용자 지정 목표와 같은 지정된 최적화 목표를 기반으로 가장 효과적인 광고 변형을 더 자주 표시합니다.

* **[!UICONTROL Sequence] (AI 기반 편집기) 또는 [!UICONTROL Sequencing]&#x200B;(수동 편집기):** 연결된 크리에이티브 번들을 지정된 순서로 표시합니다. 시퀀스에 있는 각 번들에 대해 지정된 노출 횟수와 함께 표시됩니다. 기본적으로 번들은 경험에 추가된 순서대로 순서가 지정됩니다. 제공되는 광고 크기는 사용 가능한 인벤토리에 의해 결정됩니다. 최종 번들은 무한정 제공(기본값)되거나 시퀀스가 첫 번째 번들로 다시 루프백될 수 있습니다.

  예를 들어, 시퀀스는 3개의 노출에 대해 번들 1, 1개의 노출에 대해 번들 2, 2개의 노출에 대해 번들 3의 광고 변형을 제공한 다음 반복할 수 있습니다. 반복하지 않고 번들 3은 무기한으로 계속 제공됩니다.

## 예약 없이 크리에이티브 최적화 구성

크리에이티브 일정이 비활성화되면 크리에이티브 최적화 설정이 할당된 모든 크리에이티브에 적용됩니다.

### AI 기반 편집기 사용(Beta) {#without-scheduling-ai}

1. 경험을 [생성](experience-create-targeting.md#ai-editor) 또는 [편집](experience-edit-targeting.md#ai-editor)하는 동안 Creative Leaf 노드에서 **[!UICONTROL ...]** > **[!UICONTROL Edit Bundles]**&#x200B;을(를) 클릭합니다.

   번들이 없는 최종 노드의 경우 먼저 **[!UICONTROL Assign Bundles]** 및 [번들 할당](experience-assign-creative-bundles.md#ai-editor)을 클릭합니다.

1. **[!UICONTROL Creative optimisation]** 탭을 엽니다.

1. **[!UICONTROL Schedule]**&#x200B;을(를) 사용하지 않도록 설정합니다.

1. 크리에이티브 순환 유형을 선택하고 해당 설정을 구성합니다.

   * **[!UICONTROL Weighted]:** 각 번들 행의 상대 가중치를 입력합니다. 무게는 총 100이어야 합니다. 가중치를 균등하게 분배하려면 **[!UICONTROL Apply equal weight]**&#x200B;을(를) 클릭합니다.

   * **[!UICONTROL Algorithmic]:** **[!UICONTROL Optimization goals]** 옵션을 선택하십시오. 사용자 지정 목표를 선택하는 경우 **[!UICONTROL Custom objective]**&#x200B;의 기존 [Advertising DSP 사용자 지정 목표](/help/dsp/optimization/custom-goal.md)를 선택하십시오.

   * **[!UICONTROL Sequence]:** 번들을 원하는 순서로 드래그하고 각 시퀀스의 노출 횟수를 입력합니다. **[!UICONTROL Keep in loop]**&#x200B;을(를) 사용하여 시퀀스를 반복하거나, 마지막 번들의 노출 횟수를 **[!UICONTROL Infinite]**(으)로 설정하려면 사용하지 않도록 설정하십시오.

1. 대화 상자에서 **[!UICONTROL Save]**&#x200B;을(를) 클릭합니다.

1. [경험 저장](#save).

### 수동 편집기 사용 {#without-scheduling-manual}

[수동 편집기를 엽니다](experience-edit-targeting.md#experience-open).

1. 경험을 [생성](experience-create-targeting.md) 또는 [편집](experience-edit-targeting.md)하는 동안 크리에이티브 최적화 설정을 여십시오.

   1. 대상 노드 아래의 크리에이티브 리프 노드 위에 커서를 놓고 다음을 수행합니다.

      * 기존 번들의 경우 **[!UICONTROL ...]** > **[!UICONTROL Edit Bundles]**&#x200B;을(를) 클릭합니다.

      * 새 번들의 경우 **[!UICONTROL ...]** > **[!UICONTROL Assign Bundles]** 및 [번들 할당](experience-assign-creative-bundles.md)을 클릭합니다.

   1. **[!UICONTROL Creative Optimization]** 탭을 클릭합니다.

1. **[!UICONTROL Schedule]**&#x200B;을(를) 사용하지 않도록 설정합니다.

1. 연결된 번들의 광고 변형에 대한 크리에이티브 회전 유형을 선택합니다.

   * *[!UICONTROL Weighted]:* 각 번들의 가중치를 백분율로 입력하십시오. 연결된 모든 번들에 동일한 가중치를 적용하려면 (![동일한 가중치 적용](/help/creative/assets/apply-equal-weight.png "동일한 가중치 적용"))을 클릭합니다. 선택한 모든 번들에 대한 가중치는 최대 100까지 추가해야 합니다.

   * *[!UICONTROL Algorithmic]:* **[!UICONTROL Optimization Goal]**&#x200B;에 대해 *[!UICONTROL Click Through Rate]*, (표준 비디오 광고 경험) *[!UICONTROL Completion Rate]* 또는 *[!UICONTROL Custom Objective]*&#x200B;을(를) 선택하십시오. *[!UICONTROL Custom Objective]*&#x200B;을(를) 선택한 다음 기존 [Advertising DSP 사용자 지정 목표](/help/dsp/optimization/custom-goal.md)를 선택합니다.

   * *[!UICONTROL Sequencing]:*

     1. 할당된 번들을 원하는 순서로 끌어다 놓습니다.

     1. 각 시퀀스에 대한 노출 횟수를 입력합니다.

     1. 마지막 시퀀스의 경우, a\) 시퀀스에 최종 번들을 무기한으로 표시할지(*[!UICONTROL Infinite]*(기본값) 또는 b\) 최종 번들이 표시된 후 첫 번째 번들로 다시 루프할지(*[!UICONTROL Keep in Loop]*) 변경합니다.

1. **[!UICONTROL Save]**&#x200B;을(를) 클릭합니다.

## Creative Scheduling을 통해 크리에이티브 최적화 구성

선택적으로 경험 시작일과 종료일 사이의 지정된 순차적 기간 동안 특정 크리에이티브 번들이 실행되도록 예약하고, 각 예약에 대해 사용자 정의 크리에이티브 순환 설정을 적용할 수 있습니다. 예를 들어 번들 1이 첫 2주 동안 실행되어 클릭스루 비율에 최적화되고 번들 2가 다음 2주 동안 실행되어 지정된 사용자 지정 목표에 최적화되도록 예약할 수 있습니다.

예약을 사용할 때는 경험 기간 동안 번들을 예약해야 합니다.

### AI 기반 편집기 사용(Beta) {#with-scheduling-ai}

1. 경험을 [생성](experience-create-targeting.md#ai-editor) 또는 [편집](experience-edit-targeting.md#ai-editor)하는 동안 Creative Leaf 노드에서 **[!UICONTROL ...]** > **[!UICONTROL Edit Bundles]**&#x200B;을(를) 클릭합니다.

   번들이 없는 최종 노드의 경우 먼저 **[!UICONTROL Assign Bundles]** 및 [번들 할당](experience-assign-creative-bundles.md#ai-editor)을 클릭합니다.

1. **[!UICONTROL Creative optimisation]** 탭을 열고 **[!UICONTROL Schedule]**&#x200B;을(를) 활성화합니다.

1. 일정에 대한 **[!UICONTROL Timezone]**&#x200B;을(를) 선택하십시오.

1. 첫 번째 예약의 경우:

   1. 왼쪽 열에 포함할 각 번들 옆의 확인란을 선택합니다.

   1. 시작 및 종료 날짜 및 시간을 지정합니다.

   1. 크리에이티브 순환 유형을 선택하고 해당 설정을 구성합니다.

      * **[!UICONTROL Weighted]:** 일정에 각 번들 행의 상대 가중치를 입력합니다. 무게는 총 100이어야 합니다. 가중치를 균등하게 분배하려면 **[!UICONTROL Apply equal weight]**&#x200B;을(를) 클릭합니다.

      * **[!UICONTROL Algorithmic]:** **[!UICONTROL Optimization goals]** 옵션을 선택하십시오. 사용자 지정 목표를 선택하는 경우 **[!UICONTROL Custom objective]**&#x200B;의 기존 [Advertising DSP 사용자 지정 목표](/help/dsp/optimization/custom-goal.md)를 선택하십시오.

      * **[!UICONTROL Sequence]:** 번들을 원하는 순서로 드래그하고 각 시퀀스의 노출 횟수를 입력합니다. **[!UICONTROL Keep in loop]**&#x200B;을(를) 사용하여 시퀀스를 반복하거나, 마지막 번들의 노출 횟수를 **[!UICONTROL Infinite]**(으)로 설정하려면 사용하지 않도록 설정하십시오.

1. 각 추가 예약에 대해 **[!UICONTROL + Add Schedule]**&#x200B;을(를) 클릭하고 예약 카드를 선택한 다음 해당 번들, 날짜 및 시간, 순환 설정을 구성합니다.

   번들 확인란은 모든 일정이 아닌 선택한 일정에 적용됩니다. 일정이 할당된 번들로 전체 경험 기간을 포함하는지 확인하십시오.

1. 대화 상자에서 **[!UICONTROL Save]**&#x200B;을(를) 클릭합니다.

1. [경험 저장](#save).

### 수동 편집기 사용 {#with-scheduling-manual}

[수동 편집기를 엽니다](experience-edit-targeting.md#experience-open).

1. 경험을 [생성](experience-create-targeting.md) 또는 [편집](experience-edit-targeting.md)하는 동안 크리에이티브 최적화 설정을 여십시오.

   1. 대상 노드 아래의 크리에이티브 리프 노드 위에 커서를 놓고 다음을 수행합니다.

      * 기존 번들의 경우 **[!UICONTROL ...]** > **[!UICONTROL Edit Bundles]**&#x200B;을(를) 클릭합니다.

      * 새 번들의 경우 **[!UICONTROL ...]** > **[!UICONTROL Assign Bundles]** 및 [번들 할당](experience-assign-creative-bundles.md)을 클릭합니다.

   1. **[!UICONTROL Creative Optimization]** 탭을 클릭합니다.

1. **[!UICONTROL Schedule]** 사용

1. 첫 번째 예약의 경우:

   1. 왼쪽 열에서 첫 번째 예약에 추가할 각 Creative 번들 옆의 확인란을 선택합니다.

   1. 일정의 시작 일자 및 시작 시간과 종료 일자 및 종료 시간을 지정합니다.

   1. 크리에이티브 순환 유형을 선택합니다.

      * *[!UICONTROL Weighted]:* 각 번들의 가중치를 백분율로 입력하십시오. 일정에 있는 모든 번들에 동일한 가중치를 적용하려면 (![동일한 가중치 적용](/help/creative/assets/apply-equal-weight.png "동일한 가중치 적용"))을 클릭합니다. 선택한 모든 번들에 대한 가중치는 최대 100까지 추가해야 합니다.

      * *[!UICONTROL Algorithmic]:* **[!UICONTROL Optimization Goal]**&#x200B;에 대해 *[!UICONTROL Click Through Rate]*, (표준 비디오 광고 경험) *[!UICONTROL Completion Rate]* 또는 *[!UICONTROL Custom Objective]*&#x200B;을(를) 선택하십시오. *[!UICONTROL Custom Objective]*&#x200B;을(를) 선택한 다음 기존 [Advertising DSP 사용자 지정 목표](/help/dsp/optimization/custom-goal.md)를 선택합니다.

      * *[!UICONTROL Sequencing]:*

        1. 할당된 번들을 원하는 순서로 끌어다 놓습니다.

        1. 각 시퀀스에 대한 노출 횟수를 입력합니다.

        1. 마지막 시퀀스의 경우, a\) 시퀀스에 최종 번들을 무기한으로 표시할지(*[!UICONTROL Infinite]*(기본값) 또는 b\) 최종 번들이 표시된 후 첫 번째 번들로 다시 루프할지(*[!UICONTROL Keep in Loop]*) 변경합니다.

1. 각 추가 일정에 대해:

   1. **[!UICONTROL + Add Schedule]**&#x200B;을(를) 클릭합니다.

   1. 왼쪽 열에서 첫 번째 예약에 추가할 각 Creative 번들 옆의 확인란을 선택합니다.

   1. 일정의 시작 및 종료 날짜를 지정합니다.

   1. 크리에이티브 순환 유형을 선택합니다.

      * *[!UICONTROL Weighted]:* 각 번들의 가중치를 백분율로 입력하십시오. 선택한 모든 번들에 대한 가중치는 최대 100까지 추가해야 합니다.

      * *[!UICONTROL Algorithmic]:* **[!UICONTROL Optimization Goal]**&#x200B;에 대해 *[!UICONTROL Click Through Rate]* 또는 *[!UICONTROL Custom Objective]*&#x200B;을(를) 선택하십시오. *[!UICONTROL Custom Objective]*&#x200B;을(를) 선택한 다음 기존 [Advertising DSP 사용자 지정 목표](/help/dsp/optimization/custom-goal.md)를 선택합니다.

      * *[!UICONTROL Sequencing]:*

        1. 할당된 번들을 원하는 순서로 끌어다 놓습니다.

        1. 각 시퀀스에 대한 노출 횟수를 입력합니다.

        1. 마지막 시퀀스의 경우, a\) 시퀀스에 최종 번들을 무기한으로 표시할지(*[!UICONTROL Infinite]*(기본값) 또는 b\) 최종 번들이 표시된 후 첫 번째 번들로 다시 루프할지(*[!UICONTROL Keep in Loop]*) 변경합니다.

1. **[!UICONTROL Save]**&#x200B;을(를) 클릭합니다.

## 경험 저장 {#save}

다음 단계는 두 편집기에 모두 적용됩니다.

{{$include /help/_includes/experience-save.md}}

>[!MORELIKETHIS]
>
>* [권장 사항에서 생성된 광고 저장 및 할당](experience-performance-based-recommendations.md#save-targeted)
>* [경험의 최종 노드에 Creative 번들 할당 및 할당 해제](/help/creative/experiences/experience-assign-creative-bundles.md)
>* [광고 추적 URL 사용자 지정](/help/creative/experiences/experience-tracking-urls-targeting.md)
>* [경험에 대한 변경 로그 보기](/help/creative/experiences/experience-view-change-log.md)
