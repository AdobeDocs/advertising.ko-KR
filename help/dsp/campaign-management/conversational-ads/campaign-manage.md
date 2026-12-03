---
title: '[!DNL ChatGPT Ads]개의 대화형 광고 캠페인 관리'
description: AI 비서 대화 내에 광고를 배치하는 Beta 기능인 [!DNL ChatGPT Ads] 캠페인, 광고 그룹 및 채팅 카드 광고를 만들고 관리하는 방법을 알아봅니다.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 381a983bb0dd81bdf7eb169c5630cee59a127f42
workflow-type: tm+mt
source-wordcount: '1660'
ht-degree: 0%
---
# [!DNL ChatGPT Ads]개의 대화형 광고 캠페인, 광고 그룹 및 광고 관리

*Beta 기능*

[대화 광고 계정](account-manage.md)에서 [!DNL ChatGPT Ads]개의 캠페인, 광고 그룹 및 채팅 카드 광고를 관리합니다.

다른 인보이스와 함께 월말에 [!DNL ChatGPT Ads] 사용량에 대한 청구됩니다. 청구 질문이 있는 경우 Adobe 계정 팀에 문의하십시오.

## [!UICONTROL Conversational Ads Beta] > [!UICONTROL Campaigns] 보기 {#campaign-views-about}

[!UICONTROL Conversational Ads Beta] > [!UICONTROL Campaigns] 보기에는 [!UICONTROL Campaigns], [!UICONTROL Ad Groups] 및 [!UICONTROL Ads]의 세 가지 탭이 있습니다. 각 탭에는 선택한 날짜 범위에 대한 성능 데이터와 함께 선택한 계정에 대한 캠페인, 광고 그룹 또는 광고가 나열됩니다. 캠페인, 광고 그룹 및 광고 수준의 성능 데이터에는 [!UICONTROL Impressions], [!UICONTROL Clicks], [!UICONTROL Conversions], [!UICONTROL Media Cost], [!UICONTROL Total Cost], [!UICONTROL CTR], [!UICONTROL Avg CPC] 및 [!UICONTROL Avg CPM]이(가) 포함됩니다.

[!UICONTROL Media Cost]은(는) 미디어 사용량입니다. [!UICONTROL Total Cost]에는 미디어 지출, [!DNL Adobe] 기술 비용 및 예상 세금이 포함됩니다. 비용 값이 [!DNL ChatGPT Ads] 계정의 통화로 있습니다.

### 사용 가능한 작업

<!-- * [Refresh information about your campaigns](#refresh) -- Add topic below. -->

* 캠페인 [만들기](#campaign-create) 또는 [편집](#campaign-edit)

* 기존 캠페인에 대한 광고 그룹을 [만들기](#ad-group-create) 또는 [편집](#ad-group-edit)

* 기존 광고 그룹에 대한 광고를 [만들기](#ad-create) 또는 [편집](#ad-edit)

* [캠페인, 광고 그룹 또는 광고 활성화 또는 일시 중지](#pause-activate)

* [캠페인, 광고 그룹 또는 광고 보관](#archive)

* [캠페인에서 광고 그룹 및 광고로 드릴다운](#drill-down)

* [캠페인, 광고 그룹 또는 광고 목록 새로 고침](#refresh)

## 캠페인

### [!DNL ChatGPT Ads] 대화형 광고 캠페인 만들기 {#campaign-create}

캠페인을 만들 때 선택적으로 첫 번째 광고 그룹 및 광고를 만들 수 있습니다. 각 단계에서는 **[!UICONTROL Next]**&#x200B;을(를) 클릭하는 즉시 해당 엔터티를 만들기 때문에 이전 단계로 돌아갈 수 없습니다. 이후에 변경해야 하는 경우에는 마법사를 닫은 후 해당 엔터티를 편집하십시오.

[!UICONTROL Conversions] 목표를 가진 캠페인의 경우 먼저 계정에 대해 [전환 이벤트를 만듭니다](conversion-event-create.md).

1. 주 메뉴에서 **[!UICONTROL Conversational Ads Beta]**&#x200B;을(를) 클릭합니다.

1. 하위 메뉴에서 **[!UICONTROL Campaigns]** 탭을 클릭합니다.

1. 오른쪽 상단에서 광고주와 [!DNL ChatGPT Ads] 계정을 선택합니다.

1. 오른쪽 상단에서 **[!UICONTROL Create]>[!UICONTROL Campaign]**&#x200B;을(를) 클릭합니다.

1. [캠페인 설정](#campaign-settings)을 지정하십시오.

1. **[!UICONTROL Next]**&#x200B;을(를) 클릭하여 캠페인 설정을 저장합니다.

1. 다음 중 하나를 수행합니다.

   * 캠페인에 대한 광고 그룹을 만들지 않으려면 **[!UICONTROL Close]**&#x200B;을(를) 클릭합니다.

     >[!TIP]
     >
     >나중에 광고 그룹 또는 광고를 만들려면 &quot;[광고 그룹 만들기](#ad-group-create)&quot; 또는 &quot;[광고 만들기](#ad-create)&quot;를 참조하십시오.

   * (선택 사항) 광고 그룹을 만듭니다.

     1. [광고 그룹 설정](#ad-group-settings)을 지정하십시오.

     1. 광고 그룹 설정을 저장하려면 **[!UICONTROL Next]**&#x200B;을(를) 클릭합니다.

     1. (선택 사항) 캠페인에 대한 광고를 만들지 않으려면 **[!UICONTROL Close]**&#x200B;을(를) 클릭합니다.

   * (광고 그룹을 만든 후 선택 사항) 광고를 만듭니다.

     1. [광고 설정](#ad-settings)을 지정하십시오.

     1. **[!UICONTROL Create ad]**&#x200B;을(를) 클릭합니다.

### [!DNL ChatGPT Ads] 대화형 광고 캠페인 설정 편집 {#campaign-edit}

1. 주 메뉴에서 **[!UICONTROL Conversational Ads Beta]**&#x200B;을(를) 클릭합니다.

1. 왼쪽의 하위 메뉴에서 **[!UICONTROL Campaigns]**&#x200B;을(를) 클릭합니다.

1. 오른쪽 상단에서 광고주와 [!DNL ChatGPT Ads] 계정을 선택합니다.

1. (필요한 경우) 데이터 테이블 위에서 **[!UICONTROL Campaigns]** 탭을 클릭합니다.

1. 커서를 행 위에 놓고 **[!UICONTROL ...]>[!UICONTROL Edit]**&#x200B;을(를) 클릭합니다.

1. [캠페인 설정](#campaign-settings)을(를) 편집합니다.

1. **[!UICONTROL Save]**&#x200B;을(를) 클릭합니다.

### [!DNL ChatGPT Ads] 대화형 광고 캠페인 설정 {#campaign-settings}

**[!UICONTROL Campaign name]:** 캠페인의 고유한 이름입니다. 이름에는 최소 3개의 문자가 포함되어야 합니다.

**[!UICONTROL Campaign type]:**(읽기 전용) *Standard*&#x200B;만 사용할 수 있습니다.

**[!UICONTROL Objective]:** 캠페인에 집중할 지표: *도달*, *클릭 수* 또는 *전환 수*. 목표는 사용 가능한 [광고 그룹 입찰 전략](#ad-group-settings)을 결정합니다. 캠페인을 만든 후에는 목표를 변경할 수 없습니다.

**[!UICONTROL Billing event]:**([!UICONTROL Conversions] 목표를 가진 캠페인만 해당) 청구 방법: *클릭 수(CPC)*(기본값) 또는 *노출 수(CPM)*. 캠페인을 만든 후에는 청구 이벤트를 변경할 수 없습니다. 노출이 [!UICONTROL Reach] 목표인 캠페인은 노출에 대해 청구되고 클릭이 [!UICONTROL Clicks] 목표인 캠페인은 클릭에 대해 청구됩니다.

**[!UICONTROL Conversion event]** 또는 **[!UICONTROL Conversion events]:** 캠페인에 사용할 계정의 [전환 이벤트](conversion-event-create.md):

* [!UICONTROL Conversions] 목표가 있는 캠페인에는 최적화하기 위해 하나의 이벤트가 필요합니다. 캠페인을 만든 후에는 이벤트를 변경할 수 없습니다.

* [!UICONTROL Reach] 또는 [!UICONTROL Clicks] 목표를 가진 캠페인은 선택적으로 여러 이벤트를 추적할 수 있습니다. 선택한 이벤트는 나중에 변경할 수 있습니다.

**[!UICONTROL Enable Tracking]:** 캠페인에 대한 랜딩 페이지 접미사 기반 추적을 사용할지 여부를 지정합니다. 새 캠페인에서는 기본적으로 [계정의 추적 설정](account-manage.md#account-settings)을 사용합니다. 개별 캠페인에 대한 추적 설정을 변경할 수 있습니다.

추적을 활성화하면 DSP에서 [!DNL OpenAI]에 보내는 랜딩 페이지 접미사의 `ef_id` 추적 매개 변수를 관리합니다. Adobe Analytics 통합을 사용하는 계정의 경우 DSP에서 AMO ID(`s_kwcid`) 매개 변수도 관리합니다. Adobe Analytics 측정의 경우 [계정 설정](account-manage.md#account-settings)에서 [!DNL ChatGPT Ads] 계정 데이터가 전송되는 [!DNL Analytics] 보고서 세트를 확인할 수 있습니다.

[!UICONTROL Enable Tracking] 설정은 [!DNL OpenAI] 추적 픽셀 및 전환 이벤트와 별개입니다.

**[!UICONTROL Landing page suffix]:**(선택 사항) 랜딩 페이지 URL에 추가할 추가 매개 변수(예: `utm_source=chatgpt&utm_medium=cpc`). 선행 `?` 또는 `&` 없이 공백 없이 `&`(으)로 구분된 `key=value` 쌍으로 매개 변수를 입력하십시오.

**[!UICONTROL Locations]:**(선택 사항) 하나 이상의 국가, 주 또는 도시를 대상으로 합니다. 제외를 제외한 지원되는 모든 위치를 타깃팅하려면 이 설정을 비워 둡니다. 위치를 찾으려면 이름에 두 개 이상의 문자를 입력한 다음 검색 결과에서 위치를 선택합니다.

**[!UICONTROL Excluded locations]:** (선택 사항) 광고를 실행하지 않으려는 하나 이상의 국가, 주 또는 도시입니다. [!UICONTROL Locations]과(와) 같은 방법으로 위치를 검색하고 선택하십시오.

**[!UICONTROL Platforms]:** 광고를 실행할 플랫폼: *Android 앱*, *Android 웹*, *데스크톱 웹*, *iOS 앱* 및 *iOS 웹*. 기본적으로 모든 플랫폼이 선택됩니다. 플랫폼을 하나 이상 선택하십시오.

**[!UICONTROL Include audience]:**(선택 사항) 타깃팅할 하나 이상의 [사용자 지정 대상](audience-manage.md). 일치하는 사용자가 25,000명 이상인 준비된 대상자만 포함할 수 있습니다.

**[!UICONTROL Exclude audience]:**(선택 사항) 제외할 하나 이상의 [사용자 지정 대상](audience-manage.md). 대상이 준비되어야 하지만 제외에 대한 최소 일치 사용자 수가 없습니다. 동일한 대상을 포함 및 제외할 수 없습니다.

**[!UICONTROL Budget type]:** *일일 예산* 또는 *평생 예산*.

**[!UICONTROL Budget]:** 지정한 예산 유형의 예산(계정 통화)입니다. 값은 0보다 커야 합니다.

**[!UICONTROL Start date]:** 캠페인이 시작되는 날짜입니다(계정의 시간대).

**[!UICONTROL Set an end date]:**(선택 사항) 캠페인의 종료 날짜를 지정할 수 있습니다. 이 옵션을 선택하면 **[!UICONTROL End date]**&#x200B;을(를) 지정하십시오.

## 광고 그룹

### 기존 캠페인에 대한 [!DNL ChatGPT Ads] 광고 그룹 만들기 {#ad-group-create}

1. 주 메뉴에서 **[!UICONTROL Conversational Ads Beta]**&#x200B;을(를) 클릭합니다.

1. 하위 메뉴에서 **[!UICONTROL Campaigns]** 탭을 클릭합니다.

1. 오른쪽 상단에서 광고주와 [!DNL ChatGPT Ads] 계정을 선택합니다.

1. 오른쪽 상단에서 **[!UICONTROL Create]>[!UICONTROL Ad Group]**&#x200B;을(를) 클릭합니다.

1. 상위 캠페인을 포함하여 [광고 그룹 설정](#ad-group-settings)을 지정하십시오.

1. **[!UICONTROL Create ad group]**&#x200B;을(를) 클릭합니다.

## [!DNL ChatGPT Ads] 광고 그룹 편집 {#ad-group-edit}

1. 주 메뉴에서 **[!UICONTROL Conversational Ads Beta]**&#x200B;을(를) 클릭합니다.

1. 왼쪽의 하위 메뉴에서 **[!UICONTROL Campaigns]**&#x200B;을(를) 클릭합니다.

1. 오른쪽 상단에서 광고주와 [!DNL ChatGPT Ads] 계정을 선택합니다.

1. 데이터 테이블 위에서 **[!UICONTROL Ad Groups]** 탭을 클릭합니다.

1. 커서를 행 위에 놓고 **[!UICONTROL ...]>[!UICONTROL Edit]**&#x200B;을(를) 클릭합니다.

1. [광고 그룹](#ad-group-settings) 설정을 편집합니다.

1. **[!UICONTROL Save]**&#x200B;을(를) 클릭합니다.

### [!DNL ChatGPT Ads] 광고 그룹 설정 {#ad-group-settings}

**[!UICONTROL Parent campaign]:**(기존 캠페인에 대한 광고 그룹만 해당) 광고 그룹이 속한 캠페인입니다.

**[!UICONTROL Ad group name]:** 광고 그룹의 고유한 이름입니다. 이름에는 최소 3개의 문자가 포함되어야 합니다.

**[!UICONTROL Bid strategy]:**(목표 [!UICONTROL Clicks] 또는 [!UICONTROL Conversions]인 캠페인 전용) 입찰이 설정되는 방법:

* **[!UICONTROL Autobid]:**(새 광고 그룹의 기본값) 캠페인 목표에 따라 캠페인 예산 내에서 가장 많은 클릭 수 또는 전환을 가져오는 입찰을 자동으로 설정합니다.

* **[!UICONTROL Target CPC]:**([!UICONTROL Clicks] 목표만 있는 캠페인) 클릭당 평균 비용으로 최적화됩니다.

* **[!UICONTROL Target CPA]:**([!UICONTROL Conversions] 목표만 있는 캠페인)은 전환당 평균 비용으로 최적화됩니다.

수동 최대 입찰을 사용하는 기존 광고 그룹에도 [!UICONTROL Manual: Max bid]이(가) 표시됩니다. 입찰 금액은 읽기 전용이며 [!UICONTROL Autobid], [!UICONTROL Target CPC] 또는 [!UICONTROL Target CPA]&#x200B;(으)로 전환하지 않는 한 유지됩니다.

**[!UICONTROL Target CPC]** 또는 **[!UICONTROL Target CPA]:**(대상 입찰 전략을 선택하는 경우) 클릭 또는 전환당 지불할 평균 금액(계정의 통화 단위)입니다. 값은 0보다 커야 합니다. 개별 클릭 또는 전환은 타겟보다 비용이 많거나 적을 수 있습니다. 타겟은 최대 입찰가가 아닙니다.

**[!UICONTROL Maximum CPM bid]:**(목표 [!UICONTROL Reach]인 캠페인만 해당) 계정 통화로 표시된 1,000회 노출에 대해 지불할 최대 금액입니다. 값은 0보다 커야 합니다. 더 높은 입찰가는 더 많은 경매를 얻을 수 있다.

**[!UICONTROL Context hints]:**(선택 사항) 제품이나 서비스와 관련된 대화, 주제 또는 키워드에 대한 설명입니다. 이러한 힌트는 일치를 안내하지만 정확히 일치하는 타기팅 규칙은 아닙니다.

## 광고

### 기존 광고 그룹에 대한 [!DNL ChatGPT Ads] 채팅 카드 광고 만들기 {#ad-create}

1. 주 메뉴에서 **[!UICONTROL Conversational Ads Beta]**&#x200B;을(를) 클릭합니다.

1. 하위 메뉴에서 **[!UICONTROL Campaigns]** 탭을 클릭합니다.

1. 오른쪽 상단에서 광고주와 [!DNL ChatGPT Ads] 계정을 선택합니다.

1. 오른쪽 상단에서 **[!UICONTROL Create]>[!UICONTROL Ad]**&#x200B;을(를) 클릭합니다.

1. 상위 캠페인 및 광고 그룹을 포함하여 [광고 설정](#ad-settings)을 지정하십시오.

1. **[!UICONTROL Create ad]**&#x200B;을(를) 클릭합니다.

## [!DNL ChatGPT Ads] 채팅 카드 광고 편집 {#ad-edit}

1. 주 메뉴에서 **[!UICONTROL Conversational Ads Beta]**&#x200B;을(를) 클릭합니다.

1. 왼쪽의 하위 메뉴에서 **[!UICONTROL Campaigns]**&#x200B;을(를) 클릭합니다.

1. 오른쪽 상단에서 광고주와 [!DNL ChatGPT Ads] 계정을 선택합니다.

1. 데이터 테이블 위에서 **[!UICONTROL Ads]** 탭을 클릭합니다.

1. 커서를 행 위에 놓고 **[!UICONTROL ...]>[!UICONTROL Edit]**&#x200B;을(를) 클릭합니다.

1. [ad](#ad-settings) 설정을 편집합니다.

1. **[!UICONTROL Save]**&#x200B;을(를) 클릭합니다.

### [!DNL ChatGPT Ads] 채팅 카드 광고 설정 {#ad-settings}

**[!UICONTROL Parent campaign]** 및 **[!UICONTROL Parent ad group]:**(기존 광고 그룹의 광고만 해당) 광고가 속한 캠페인 및 광고 그룹입니다.

**[!UICONTROL Ad name]:** 광고의 고유한 이름입니다. 이름에는 최소 3개의 문자가 포함되어야 합니다.

**[!UICONTROL Ad URL (Link)]:** `http://` 또는 `https://`(으)로 시작하는 랜딩 페이지 URL.

**[!UICONTROL Title (headline)]:** 광고 헤드라인입니다. 제목은 3~50자 사이여야 합니다. **참고:** 일부 배치 유형에서는 제목이 잘릴 수 있습니다.

**[!UICONTROL Description]:** 광고 본문입니다. 설명은 3~100자 사이여야 합니다.

**[!UICONTROL Ad image]:** 광고에 포함할 JPG 또는 PNG 이미지입니다. 이미지를 업로드하려면 (새 광고) **[!UICONTROL Upload image (PNG/JPG)]** 또는 **[!UICONTROL Change image]**&#x200B;을(를) 클릭한 다음 장치 또는 네트워크에서 파일을 찾아 선택합니다.

**[!UICONTROL Preview]:** 광고 설정을 기반으로 하는 광고 미리 보기입니다.

## [!DNL ChatGPT Ads] 캠페인, 광고 그룹 또는 광고 활성화 또는 일시 중지 {#pause-activate}

1. 주 메뉴에서 **[!UICONTROL Conversational Ads Beta]**&#x200B;을(를) 클릭합니다.

1. 왼쪽의 하위 메뉴에서 **[!UICONTROL Campaigns]**&#x200B;을(를) 클릭합니다.

1. 오른쪽 상단에서 광고주와 [!DNL ChatGPT Ads] 계정을 선택합니다.

1. **[!UICONTROL Campaigns]**, **[!UICONTROL Ad Groups]** 또는 **[!UICONTROL Ads]** 탭에서 행을 찾습니다.

1. **[!UICONTROL Active]** 열에서 다음 중 하나를 실행하십시오.

   * 일시 중지된 항목을 활성화하려면 토글(오른쪽)을 켭니다.

   * 활성 항목을 일시 중지하려면 토글을 끕니다(왼쪽).

## [!DNL ChatGPT Ads] 캠페인, 광고 그룹 또는 광고 보관 {#archive}

보관하면 [!UICONTROL Conversational Ads] 보기에서 캠페인, 광고 그룹 또는 광고가 영구적으로 제거됩니다.

1. 주 메뉴에서 **[!UICONTROL Conversational Ads Beta]**&#x200B;을(를) 클릭합니다.

1. 왼쪽의 하위 메뉴에서 **[!UICONTROL Campaigns]**&#x200B;을(를) 클릭합니다.

1. 오른쪽 상단에서 광고주와 [!DNL ChatGPT Ads] 계정을 선택합니다.

1. **[!UICONTROL Campaigns]**, **[!UICONTROL Ad Groups]** 또는 **[!UICONTROL Ads]** 탭에서 행 위에 커서를 놓고 **[!UICONTROL ...]>[!UICONTROL Archive]**&#x200B;을(를) 클릭합니다.

## [!DNL ChatGPT Ads] 캠페인에서 광고 그룹 및 광고로 드릴다운 {#drill-down}

* 캠페인 행을 클릭하여 **[!UICONTROL Ad Groups]** 탭에서 해당 광고 그룹만 보거나 광고 그룹 행을 클릭하여 **[!UICONTROL Ads]** 탭에서 해당 광고만 봅니다.

필터를 제거하고 보기의 모든 행을 보려면 데이터 테이블 위의 필터에서 **X**&#x200B;을(를) 클릭합니다.

## 캠페인, 광고 그룹 또는 광고 목록 새로 고침 {#refresh}

다른 사용자가 변경하거나 추가했을 수 있는 경우 캠페인, 광고 그룹 또는 광고 목록을 다시 표시합니다.

1. 주 메뉴에서 **[!UICONTROL Conversational Ads Beta]**&#x200B;을(를) 클릭합니다.

1. **[!UICONTROL Campaigns]**, **[!UICONTROL Ad Groups]** 또는 **[!UICONTROL Ads]** 보기에서 데이터 테이블 위의 **[!UICONTROL Refresh]**&#x200B;을(를) 클릭합니다.

>[!MORELIKETHIS]
>
>* [DSP의  [!DNL ChatGPT Ads] 정보](about.md)
>* [대화 광고 계정 관리](account-manage.md)
>* [전환 이벤트 만들기](conversion-event-create.md)
>* [사용자 지정 대상 관리](audience-manage.md)
>* [변경 기록 보기](change-history-view.md)
