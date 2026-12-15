---
title: (새 UI) 사용자 지정 경고 관리
description: 사용자 지정 경고 및 경고 템플릿을 생성, 구성, 일시 중지, 활성화, 삭제, 보기 및 내보내는 방법을 알아봅니다.
feature: Search Alerts
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d26a7c77-52b3-5c68-80ee-315aaaaee689
    internal-label: Search Alerts
source-git-commit: 6254e9c53aecc39b28ce288927d3647655f84f1a
workflow-type: tm+mt
source-wordcount: '1867'
ht-degree: 0%
---
# (새 UI) 사용자 지정 경고 관리

경고 템플릿을 만들어 포트폴리오, 계정, 캠페인, 광고 그룹, 광고, 키워드 또는 제품 그룹이 지정된 기간 동안 성능 지표와 같은 특정 조건을 충족하는 시점을 식별한 다음 경고를 생성합니다. 경고는 단일 광고주에 대해 사용할 수 있습니다. 경고는 관련 기본 보기의 모든 열을 포함합니다. 예를 들어 캠페인 수준 경고에는 기본 [!UICONTROL Campaigns] 보기의 모든 열이 포함됩니다.

[!UICONTROL Custom Alerts] 패널의 [!UICONTROL Alert Templates] 탭이나 페이지의 맨 위에서 경고 템플릿을 만들 수 있습니다.

경고 템플릿에 대해 경고 인스턴스가 트리거되는 경우:

* 지정된 수신자는 이메일 알림을 받습니다. 경고에 최대 1000개의 레코드가 포함된 경우 전자 메일 알림에 경고를 트리거한 모든 엔터티에 대한 데이터를 포함하여 경고 데이터가 포함된 [CSV](/help/search-social-commerce/glossary.md#c-d) 파일이 포함됩니다.

* 경고가 [!UICONTROL Custom Alert Templates] 패널의 [!UICONTROL Triggered Alerts] 탭에 나열됩니다.<!-- Not available as of 5/22 for alerts triggered the day before:  A downloadable report is available for ten days after the alert is triggered. -->

<!-- This doesn't seem to be true as of 5/22 -- check on this behavior:    * The alert is listed in the [!UICONTROL Notifications] center in the applicable entity view, which is available from the right toolbar. Notifications remain in the [!UICONTROL Notifications] center unless you delete them or mark them as read. -->

## 예시 사용 사례

다음 예를 사용하여 성능 문제와 계정 구성 차이를 식별하십시오. 예제 임계값을 비즈니스에 적합한 값으로 바꾸고 목표를 나타내는 전환 지표를 선택합니다.

[!UICONTROL Alert me when]에서 사용할 수 있는 열은 광고주와 [!UICONTROL What entity to monitor?]에서 선택한 엔터티에 따라 다릅니다. 해당 엔티티에 사용할 수 있는 열과 연산자만 사용합니다. CPA, ROI 또는 추적 비율과 같은 계산된 측정값의 경우 기존 지표를 선택하거나 먼저 [사용자 지정 지표를 만들고](/help/search-social-commerce/common-tasks/custom-metrics/custom-metric-create.md)을(를) 조건 목록에 표시되는지 확인하십시오. 경고 조건에서는 공식을 직접 입력할 수 없습니다.

경고의 모든 조건은 AND를 사용하여 결합됩니다. 여러 조건 중 하나가 충족될 때 경고를 트리거하려면 각 조건에 대해 별도의 경고 템플릿을 만듭니다.

아래 식에서 *X*&#x200B;은(는) 임계값을 나타내고 *전환*&#x200B;은(는) 선택한 전환 지표를 나타냅니다. 표현식은 UI에서 선택할 조건을 요약합니다. 입력할 공식이 아닙니다.

| 사용 사례 | 모니터링할 엔티티 | 예제 조건 및 데이터 창 | 목적 |
|---|---|---|---|
| 높은 CPA 또는 낮은 ROI | [!UICONTROL Campaign] 또는 [!UICONTROL Ad Group] | CPA `>` *X*<br>&#x200B;개별 경고: ROI `<` *X*<br>&#x200B;창: [!UICONTROL Last 7 Days] 또는 전환이 충분한 다른 범위입니다. 각 임계값을 선택한 지표의 정의 및 단위에 일치시킵니다. | 효율성 목표를 충족하지 않는 캠페인 또는 광고 그룹을 식별합니다. 전환 없는 지출의 경우 분모가 0인 CPA 비율이 아닌 &quot;전환 없는 고비용&quot; 예를 사용하십시오. |
| 전환 없이 높은 비용 | [!UICONTROL Campaign] 또는 [!UICONTROL Ad Group] | [!UICONTROL Cost] `>` *X* 및 *전환* `= 0`<br>창: [!UICONTROL Last 7 Days]. | 원하는 전환을 생성하지 않는 지출을 식별합니다. |
| 브랜드 트래픽에 대한 높은 CPC | [!UICONTROL Campaign], [!UICONTROL Ad Group] 또는 [!UICONTROL Keyword] | [!UICONTROL CPC] `>` *X* 및 이름 `contains "brand"`<br>창: [!UICONTROL Last 7 Days]. 이름 조건을 브랜드 명명 규칙 또는 사용 가능한 레이블 분류 조건으로 바꿉니다. | 브랜드 트래픽에 대한 클릭 비용 상승을 식별합니다. 브랜드 트래픽을 안정적으로 구분하는 명명 규칙 또는 레이블을 사용합니다. |
| 전환 없이 키워드 클릭 | [!UICONTROL Keyword] | [!UICONTROL Clicks] `>` *X* 및 *전환* `= 0`<br>창: [!UICONTROL Last 7 Days]. | 원하는 전환을 생성하지 않고 클릭을 유도하는 키워드를 식별합니다. |
| 클릭 없는 키워드 노출 횟수 | [!UICONTROL Keyword] | [!UICONTROL Impressions] `>` *X* 및 [!UICONTROL Clicks] `= 0`<br>창: [!UICONTROL Last 7 Days]. | 노출은 있지만 클릭스루 활동이 없는 키워드를 식별합니다. |
| 비용 없이 광고 노출 횟수 | [!UICONTROL Ad] | [!UICONTROL Impressions] `>` *X* 및 [!UICONTROL Cost] `= 0`<br>창: [!UICONTROL Last 7 Days]. | 노출 횟수는 있지만 기록된 비용은 없는 광고를 식별합니다. 클릭수 및 클릭스루 비율을 검토하여 참여를 평가하십시오. |
| 지출 없는 활성 캠페인 | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` 및 [!UICONTROL Cost] `= 0`<br> 창: [!UICONTROL Yesterday]. | 예기치 않은 비활동을 식별합니다. 배달, 승인, 예산, 청구 및 데이터 동기화를 적절하게 조사합니다. |
| 전환 없는 활성 캠페인 | [!UICONTROL Campaign] | 전환 볼륨이 낮은 캠페인의 경우 [!UICONTROL Status] `= active` 및 *전환* `= 0`<br>창: [!UICONTROL Yesterday] 또는 [!UICONTROL Last 7 Days]. | 가능한 게재, 사이트 또는 추적 문제를 식별합니다. 결론을 내리기 전에 트래픽 및 정상 전환 볼륨을 검토하십시오. |
| 낮은 Adobe Analytics 인스턴스 대 클릭수 비율 | [!UICONTROL Campaign] | 인스턴스 대 클릭 비율 `< 0.5` 및 [!UICONTROL Clicks] `> 0`<br>창: [!UICONTROL Yesterday]. 먼저 사용 가능한 [!DNL Analytics] 인스턴스 지표를 사용하여 `instances / clicks`에 대한 사용자 지정 숫자 지표를 만듭니다. | 조사를 위해 50% 미만의 비율을 지정하십시오. 가져온 실제 지표 이름을 사용하고 사용자 지정 지표를 경고 조건으로 사용할 수 있는지 확인합니다. |
| Adobe Analytics 페이지 조회수 없음 | [!UICONTROL Campaign] | 페이지 보기 수 `= 0`<br>창: [!UICONTROL Yesterday]. 경고 조건으로 사용할 수 있는 가져온 [!DNL Analytics] 페이지 보기 지표가 필요합니다. | 기록된 페이지 조회수가 없는 캠페인을 식별합니다. 트래픽 및 데이터 가용성을 검토하여 비활성 을 가능한 사이트 또는 추적 문제와 구별합니다. |
| 포트폴리오가 없는 활성 캠페인 | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` 및 [!UICONTROL Portfolio] `=` [!UICONTROL unassigned]. | 포트폴리오에 할당해야 할 수 있는 캠페인을 식별합니다. 과제의 부족이 고의적인지 검토한다. |
| 레이블이 없는 활성 캠페인 | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` 및 레이블 분류 `=` [!UICONTROL unassigned]. 분류 열 및 연산자를 사용할 수 있어야 합니다. | 보고서에서 불완전한 세그먼테이션을 초래할 수 있는 누락된 레이블을 식별합니다. 독립적으로 확인해야 하는 각 분류에 대해 별도의 템플릿을 만듭니다. |

전환 또는 [!DNL Analytics] 지표를 사용하는 예제의 경우 데이터 창 및 알림 시간을 선택할 때 일반적인 보고 및 속성 지연을 허용합니다. 경고는 일치하는 조건을 식별하며, 문제의 원인을 규명하지 않습니다.

## [!UICONTROL Custom Alerts] 보기

[!UICONTROL Custom Alerts] 패널을 열려면 오른쪽 상단의 ![사용자 지정 경고](/help/search-social-commerce/assets/custom-alert.png "사용자 지정 경고")를 클릭합니다.

[!UICONTROL Custom Alerts] 패널에는 계정에 대해 만들어진 모든 경고 템플릿을 나열하며 경고 템플릿을 만들고, 편집하고, 일시 중지하고, 다시 활성화하고, 삭제할 수 있는 [!UICONTROL Alert Templates] 보기가 포함되어 있습니다. [!UICONTROL Triggered Alerts] 보기는 생성된 경고 인스턴스를 나열합니다.

## 사용 가능한 작업

* [트리거된 경고 보기](#alert-view)

* [사용자 지정 경고 템플릿 보기](#alert-template-view)

* [사용자 지정 경고 템플릿 만들기](#alert-template-create)

* [사용자 지정 경고 템플릿 편집](#alert-template-edit)

* [사용자 지정 경고 템플릿 일시 중지](#alert-template-pause)

* [사용자 지정 경고 템플릿 활성화](#alert-template-activate)

* [사용자 지정 경고 템플릿 삭제](#alert-template-delete)

<!-- Not available as of 5/22:  * [Export data for triggered alerts](#alert-export-data) -->

## 트리거된 경고 보기 {#alert-view}

1. 페이지의 오른쪽 상단에서 ![사용자 지정 경고](/help/search-social-commerce/assets/custom-alert.png "사용자 지정 경고")를 클릭합니다.

1. **[!UICONTROL Triggered Alerts]** 탭을 클릭합니다.

1. (선택 사항) 특정 엔티티 유형에 대한 경고를 포함하도록 목록을 필터링하거나 템플릿 이름 내에서 텍스트 문자열을 검색합니다. 검색 쿼리는 대/소문자를 구분하지 않습니다.

## 사용자 지정 경고 템플릿 보기 {#alert-template-view}

1. 페이지의 오른쪽 상단에서 ![사용자 지정 경고](/help/search-social-commerce/assets/custom-alert.png "사용자 지정 경고")를 클릭하면 [!UICONTROL Alert Templates] 탭이 열립니다.

1. (선택 사항) 특정 엔티티 유형에 대한 경고를 포함하도록 목록을 필터링하거나 템플릿 이름 내에서 텍스트 문자열을 검색합니다. 검색 쿼리는 대/소문자를 구분하지 않습니다.

1. (선택 사항) 경고 템플릿에 대한 모든 기준을 보려면 기준 수를 클릭합니다(예: ![사용자 지정 경고 기준 예 단추](/help/search-social-commerce/assets/custom-alert-criteria.png "사용자 지정 경고 기준 예 단추")).

## 사용자 지정 경고 템플릿 만들기 {#alert-template-create}

새 경고 템플릿의 상태는 &quot;[!UICONTROL Active]&quot;입니다.

1. 다음 중 하나를 수행합니다.

   * 페이지의 오른쪽 상단에서 ![사용자 지정 경고](/help/search-social-commerce/assets/custom-alert.png "사용자 지정 경고") > **[!UICONTROL Create Custom Alert]**&#x200B;을(를) 클릭합니다.

   * 페이지의 오른쪽 상단에서 ![사용자 지정 경고](/help/search-social-commerce/assets/custom-alert.png "사용자 지정 경고") > **[!UICONTROL View Custom Alerts]**&#x200B;을(를) 클릭합니다. 그러면 [!UICONTROL Alert Templates] 탭이 열립니다. **[!UICONTROL Create Alert]**&#x200B;을(를) 클릭합니다.

1. [!UICONTROL Create Custom Alert] 양식에서 [경고 설정](#alert-template-settings): **[!UICONTROL Alert name]**, **[!UICONTROL What entity to monitor?]**, **[!UICONTROL Alert me when]**, **[!UICONTROL Data Window]** 및 **[!UICONTROL Notify me]**&#x200B;을(를) 지정합니다.

1. **[!UICONTROL Create Alert]**&#x200B;을(를) 클릭합니다.

## 사용자 지정 경고 템플릿 편집 {#alert-template-edit}

1. 오른쪽 상단에서 ![사용자 지정 경고](/help/search-social-commerce/assets/custom-alert.png "사용자 지정 경고") > **[!UICONTROL View Custom Alerts]**&#x200B;을(를) 클릭합니다. 그러면 [!UICONTROL Alert Templates] 탭이 열립니다.

1. (선택 사항) 특정 엔티티 유형에 대한 경고를 포함하도록 목록을 필터링하거나 템플릿 이름 내에서 텍스트 문자열을 검색합니다. 검색 쿼리는 대/소문자를 구분하지 않습니다.

1. 템플릿 이름 옆에 있는 ![편집](/help/search-social-commerce/assets/edit-new.png "편집")을 클릭합니다.

1. [!UICONTROL Edit Custom Alert] 양식에서 **[!UICONTROL Alert name]**&#x200B;과(와) **[!UICONTROL Alert me when]**, **[!UICONTROL Data Window]** 및 **[!UICONTROL Notify me]** 아래의 설정을 포함하여 [경고 설정](#alert-template-settings)을(를) 편집합니다.

   경고 템플릿을 편집할 때 모니터링되는 엔티티 유형을 변경할 수 없습니다.

1. **[!UICONTROL Update Alert]**&#x200B;을(를) 클릭합니다.

## 사용자 지정 경고 템플릿 일시 중지 {#alert-template-pause}

1. 오른쪽 상단에서 ![사용자 지정 경고](/help/search-social-commerce/assets/custom-alert.png "사용자 지정 경고") > **[!UICONTROL View Custom Alerts]**&#x200B;을(를) 클릭합니다. 그러면 [!UICONTROL Alert Templates] 탭이 열립니다.

1. (선택 사항) 특정 엔티티 유형에 대한 경고를 포함하도록 목록을 필터링하거나 템플릿 이름 내에서 텍스트 문자열을 검색합니다. 검색 쿼리는 대/소문자를 구분하지 않습니다.

1. 템플릿 행에서 *[!UICONTROL Paused]*&#x200B;을(를) 선택합니다.

## 사용자 지정 경고 템플릿 활성화 {#alert-template-activate}

1. 오른쪽 상단에서 ![사용자 지정 경고](/help/search-social-commerce/assets/custom-alert.png "사용자 지정 경고") > **[!UICONTROL View Custom Alerts]**&#x200B;을(를) 클릭합니다. 그러면 [!UICONTROL Alert Templates] 탭이 열립니다.

1. (선택 사항) 특정 엔티티 유형에 대한 경고를 포함하도록 목록을 필터링하거나 템플릿 이름 내에서 텍스트 문자열을 검색합니다. 검색 쿼리는 대/소문자를 구분하지 않습니다.

1. 템플릿 행에서 *[!UICONTROL Active]*&#x200B;을(를) 선택합니다.

## 사용자 지정 경고 템플릿 삭제 {#alert-template-delete}

생성한 경고 템플릿만 삭제할 수 있습니다.

1. 오른쪽 상단에서 ![사용자 지정 경고](/help/search-social-commerce/assets/custom-alert.png "사용자 지정 경고") > **[!UICONTROL View Custom Alerts]**&#x200B;을(를) 클릭합니다. 그러면 [!UICONTROL Alert Templates] 탭이 열립니다.

1. (선택 사항) 특정 엔티티 유형에 대한 경고를 포함하도록 목록을 필터링하거나 템플릿 이름 내에서 텍스트 문자열을 검색합니다. 검색 쿼리는 대/소문자를 구분하지 않습니다.

1. 템플릿 행에서 ![삭제](/help/search-social-commerce/assets/delete-new.png "삭제")를 클릭합니다.

1. 확인 메시지 상자에서 **[!UICONTROL Delete]**&#x200B;을(를) 클릭합니다.

## 사용자 지정 경고 템플릿 설정 {#alert-template-settings}

| 섹션 | 매개 변수 | 설명 |
|--- |--- |--- |
| | [!UICONTROL Alert name] | 경고에 대한 고유 이름입니다. 5자 이상이어야 합니다. |
| | [!UICONTROL What entity to monitor?] | (새 경고 템플릿만 해당) 평가할 엔터티 형식: <i>[!UICONTROL Portfolio]</i>, <i>[!UICONTROL Campaign]</i>, <i>[!UICONTROL Ad Group]</i>, <i>[!UICONTROL Keyword]</i>, <i>[!UICONTROL Ad]</i>, <i>[!UICONTROL Account]</i> 또는 <i>[!UICONTROL Product Group]</i>. |
| [!UICONTROL Alert me when] | \[정의된 조건\] | [!UICONTROL Notify me]에 지정된 시간에 경고를 트리거하는 조건입니다. 사용 가능한 열은 엔티티 유형에 따라 다릅니다. 모든 조건은 부울 함수 AND를 사용하여 결합됩니다. 즉, 지정된 모든 조건이 충족되어야 합니다.<ul><li><p>조건을 정의하려면 다음을 수행합니다.</p><ol><li><p>[!UICONTROL Select Condition] 메뉴에서 열 이름을 선택합니다. 선택적으로 텍스트 문자열을 입력하여 열 이름을 필터링합니다.</p></li><li><p>열에 조건을 정의합니다.</p><ul><li><p>(입력 필드가 없는 조건) 두 번째 메뉴 옆의 ![아래쪽 화살표](/help/search-social-commerce/assets/arrow-down-expand.png "아래쪽 화살표")를 클릭한 다음 포함할 각 값 옆의 확인란을 선택합니다.</p></li><li><p>(입력 필드가 있는 다른 모든 조건) 두 번째 메뉴에서 연산자를 선택한 다음 해당 값을 입력합니다.</p><p>예를 들어 [!UICONTROL Clicks] 열을 선택했으며 클릭수가 100개를 초과하는 행만 반환하려는 경우 [!UICONTROL greater than]을(를) 선택하고 입력 필드에 100을 입력합니다.</p><p>데이터 유형에 따라 사용 가능한 연산자에는 <i>[!UICONTROL greater than]</i>, <i>[!UICONTROL less than]</i>, <i>[!UICONTROL equals]</i>, <i>[!UICONTROL contains]</i>, <i>[!UICONTROL doesn't contain]</i>, <i>[!UICONTROL starts with]</i>, <i>[!UICONTROL ends with]</i>, <i>[!UICONTROL no value]</i>, <i>[!UICONTROL has value]</i>, <i>[!UICONTROL before]</i>, <i>[!UICONTROL after]</i> 또는 <i>[!UICONTROL no date]</i>이(가) 포함될 수 있습니다.</p><p>지원되는 숫자 지표의 경우 [!UICONTROL increases by] 또는 [!UICONTROL decreases by]을(를) 선택하여 날짜 범위 간 성능을 비교할 수도 있습니다. 이러한 연산자는 [!UICONTROL Budget]과(와) 같은 속성에 사용할 수 없습니다. 양수를 입력하여 해당 양 이상의 증가 또는 감소를 식별한 후 아래에 설명된 [!UICONTROL Date comparison format]을(를) 선택하십시오.</p><p>**참고:** 텍스트 값은 대/소문자를 구분하지 않습니다. 예를 들어 이름에 &quot;대출&quot;이 있는 캠페인으로 필터링하면 결과에 &quot;소비자 대출&quot; 및 &quot;대출 신청&quot;이 포함될 수 있습니다.</p></li></ul></li></ol></li><li><p>다른 조건을 추가하려면 [!UICONTROL Add Condition]을(를) 클릭하고 새 행에 조건을 정의합니다.</p></li><li><p>조건을 제거하려면 조건 옆에 있는 ![삭제](/help/search-social-commerce/assets/delete.png "삭제")를 클릭합니다.</p></li></ul> |
| [!UICONTROL Alert me when] | [!UICONTROL Date comparison format] | (하나 이상의 조건이 [!UICONTROL increases by] 또는 [!UICONTROL decreases by]을(를) 사용하는 경우) 선택한 기간과 비교 기간 간의 변화를 나타내는 방법:<ul><li><i>[!UICONTROL Variance(#)]</i>(기본값): 변경 내용을 숫자 값으로 표현합니다. 비교 조건 값은 # 접미사를 보여 줍니다.</li><li><i>[!UICONTROL Percentage(%)]</i>: 변경 내용을 백분율로 표현합니다. 비교 조건 값은 % 접미사를 표시합니다.</li></ul>선택한 형식은 경고에서 날짜 비교를 사용하여 모든 지표에 적용됩니다. 다른 조건에는 영향을 미치지 않습니다. 형식을 변경해도 입력한 값이 변환되지 않습니다. 필요에 따라 비교 조건 값을 검토하고 조정하십시오. |
| [!UICONTROL Data Window] | [!UICONTROL Select date range] | 경고에 대한 조건을 평가할 순환 날짜 범위입니다. 지표는 날짜 범위에서 집계하여 평가됩니다. *[!UICONTROL Yesterday]*&#x200B;에서 *[!UICONTROL Last 180 Days]*&#x200B;까지 사전 설정을 선택하거나 *[!UICONTROL Custom]*&#x200B;을(를) 선택하여 [!UICONTROL Window length] 및 [!UICONTROL Starting from] 오프셋을 지정하십시오. 사용자 지정 기간은 고정된 캘린더 날짜가 아닌 상대적 간격이며 경고가 실행될 때 앞으로 이동합니다.<br><br>[!UICONTROL increases by] 또는 [!UICONTROL decreases by]을(를) 사용하는 조건의 경우 검색, 소셜 및 Commerce에서 동일한 길이의 바로 앞에 있는 비교 기간을 자동으로 선택합니다. 예를 들어 [!UICONTROL Last 7 Days]을(를) [!UICONTROL Previous 7 Days]과(와) 비교합니다. 7일의 사용자 정의 기간은 해당 기간의 직전 7일과 비교됩니다. |
| [!UICONTROL Data Window] | [!UICONTROL Window length] | ([!UICONTROL Custom]을(를) 선택한 경우) 순환 간격의 일 수입니다. 적어도 1의 정수를 입력하십시오. 초기 값은 7일입니다. |
| [!UICONTROL Data Window] | [!UICONTROL Starting from] | ([!UICONTROL Custom]을(를) 선택한 경우) 롤링 간격을 배치하는 데 사용되는 오프셋(일)입니다. 적어도 1의 정수를 입력하십시오. 초기 값은 1일입니다. 사용자 정의 창 필드 아래에 표시된 계산된 간격을 검토합니다. 경고 템플릿을 편집하면 저장된 값이 복원됩니다. |
| [!UICONTROL Notify me] | [!UICONTROL Trigger frequency] | 경고가 지정된 조건을 확인하고 모든 조건이 충족되면 이메일 알림을 보내는 빈도. [!UICONTROL Daily], [!UICONTROL Weekly] 또는 [!UICONTROL Every month]을(를) 선택한 다음 적용 가능한 날짜 및 시간을 선택하십시오. **참고:** 이 값은 평가 기간에 영향을 주지 않습니다. |
| [!UICONTROL Notify me] | [!UICONTROL Email Recipients] | (경고 템플릿의 작성자만 편집할 수 있으며 기타 사용자는 읽기 전용) 경고가 트리거될 때 알림을 전송할 등록된 검색, 소셜 및 Commerce 사용자. 기본적으로 사용자 계정의 이름이 선택됩니다. 선택적으로 광고주의 데이터에 액세스할 수 있는 사용자를 추가하거나 제거합니다.<br><br>경고에 최대 1000개의 레코드가 포함된 경우 경고의 CSV 버전이 전자 메일 메시지에 첨부됩니다. |

<!-- Confirm the intended Starting from offset before adding a dated example. The current UI derives the window start by adding Window length and Starting from, rather than treating Starting from as the window's ending date. -->

<!--

Not available as of 5/22:

## Export data for triggered alerts {#alert-export-data}

You can export data for a triggered alert or data for the most recently triggered alert for an alert template as a [!DNL Microsoft Excel] workbook ([XLS](/help/search-social-commerce/glossary.md#w-x) file), a tab-separated values ([TSV](/help/search-social-commerce/glossary.md#s-t)) file, or a comma-separated values ([CSV](/help/search-social-commerce/glossary.md#c-d)) file. Downloadable reports are available for ten days after the alert is triggered and are then automatically deleted.

1. Do either of the following:

   * (To export data for the most recently triggered alert for an alert template) In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert") > **[!UICONTROL View Custom Alerts]**, which opens to the [!UICONTROL Alert Templates] tab.

   * (To export data for a specific triggered alert) In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert"). Click **[!UICONTROL Triggered Alerts]**.

1. In the [!UICONTROL Export] column next to the template or report name, click the name of a format, and then open or save the file according to your browser's normal procedure:

   * **[!UICONTROL XLS]:** For an [!DNL Excel] workbook with a single worksheet (XLS). The report includes one worksheet, labeled at the top with the parameters, with one row for each included component when data for the component is available. Rows with no data are omitted. Basic reports include a total for each numeric column.

   * **[!UICONTROL TSV]:** For a TSV file. The report includes the parameters and one row for each included component.

   * **[!UICONTROL CSV]:** For a CSV file. The report includes the parameters and one row for each included component.

-->
