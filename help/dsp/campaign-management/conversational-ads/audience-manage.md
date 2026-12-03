---
title: '[!DNL ChatGPT Ads]에 대한 사용자 지정 대상 관리'
description: ChatGPT 광고 캠페인에 대한 고객 목록 대상자를 만들고 삭제하는 방법을 알아봅니다.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5c8abd9803b9b84634160c93c29da110e232b2a0
workflow-type: tm+mt
source-wordcount: '402'
ht-degree: 0%
---
# [!DNL ChatGPT Ads]에 대한 사용자 지정 대상 관리

*Beta 기능*

고객 목록에서 사용자 지정 대상을 만들어 [!DNL ChatGPT Ads] 캠페인의 사용자를 타깃팅하거나 제외합니다. 이러한 대상은 선택한 [대화형 광고 계정](account-manage.md)에 속하며 일반 DSP 대상자와 별도로 관리됩니다.

[!UICONTROL Conversational Ads Beta] > [!UICONTROL Audiences] 보기에는 각 대상의 상태, 일치하는 사용자 수, 설명 및 대상 ID가 나열됩니다. 일치하는 사용자 수는 업로드한 식별자 수가 아닌 범위로 표시됩니다.

## 사용자 지정 대상 만들기 {#audience-create}

대상자를 만든 후에는 대상자를 편집할 수 없습니다. 다른 고객 목록을 사용하려면 새 대상을 만들고 [캠페인 타깃팅](campaign-manage.md#campaign-settings)을(를) 업데이트하세요.

### 대상 파일 준비

비어 있지 않은 CSV 또는 TXT 파일을 최대 500MB까지 사용합니다. 지원되는 식별자에는 원시 또는 SHA-256 해시된 이메일 주소 및 전화 번호와 원시 Android 광고 ID(GAID)가 포함됩니다.

* **CSV:** 각 열의 데이터를 식별하는 헤더를 포함합니다. 지원되는 헤더는 `email`, `phone_number`, `phone`, `email_sha256`, `phone_number_sha256` 및 `gaid`입니다.

* **TXT:** 한 줄에 하나의 식별자를 포함합니다. 파일을 업로드할 때 식별자 유형을 선택합니다.

### 목록 업로드 및 대상자 만들기

1. 주 메뉴에서 **[!UICONTROL Conversational Ads Beta]**&#x200B;을(를) 클릭합니다.

1. 하위 메뉴에서 **[!UICONTROL Audiences]**&#x200B;을(를) 클릭합니다.

1. 오른쪽 상단에서 광고주와 [!DNL ChatGPT Ads] 계정을 선택합니다.

1. **[!UICONTROL Create audience]**&#x200B;을(를) 클릭합니다.

1. **[!UICONTROL Audience name]** 및 선택적 **[!UICONTROL Description]**&#x200B;을(를) 입력하십시오.

1. **[!UICONTROL Audience file]**&#x200B;에 대해 **[!UICONTROL Choose file]**&#x200B;을(를) 클릭한 다음 파일을 찾아 선택합니다.

1. (TXT 파일만 해당) **[!UICONTROL Identifier type]**: *이메일*, *전화*, *Android 광고 ID(GAID)*, *해시된 이메일(SHA-256)* 또는 *해시된 전화(SHA-256)*&#x200B;를 선택합니다.

1. 연결된 개인정보 처리방침을 읽은 다음 **[!UICONTROL I agree to these privacy policies.]**&#x200B;을(를) 선택하십시오.

1. **[!UICONTROL Create audience]**&#x200B;을(를) 클릭합니다.

처리에 시간이 걸릴 수 있습니다. 대상자의 상태 및 일치하는 사용자 수를 업데이트하려면 **[!UICONTROL Refresh]**&#x200B;을(를) 클릭하십시오. 만드는 데 평소보다 시간이 오래 걸리는 경우 대상을 다시 만들기 전에 몇 분 후에 목록을 다시 확인하십시오.

### 캠페인에서 대상자 사용 {#audience-eligibility}

[캠페인 설정](campaign-manage.md#campaign-settings)에서 [!UICONTROL Include audience] 및 [!UICONTROL Exclude audience] 필드 사용:

* **포함:** 대상자가 준비되었고 최소 25,000명의 일치하는 사용자가 있어야 합니다.

* **제외:** 대상자가 준비되어야 하지만 일치하는 최소 사용자 수가 없습니다.

아직 처리 중이거나, 처리 실패 또는 일치하는 사용자가 없는 대상은 선택할 수 없습니다. 동일한 대상을 포함 및 제외할 수 없습니다.

## 사용자 지정 대상 삭제 {#audience-delete}

대상을 삭제하면 [!DNL OpenAI]에 보관됩니다. 작업을 실행 취소할 수 없습니다.

1. 주 메뉴에서 **[!UICONTROL Conversational Ads Beta]**&#x200B;을(를) 클릭합니다.

1. 하위 메뉴에서 **[!UICONTROL Audiences]**&#x200B;을(를) 클릭합니다.

1. 오른쪽 상단에서 광고주와 [!DNL ChatGPT Ads] 계정을 선택합니다.

1. 대상의 **[!UICONTROL Actions]** 열에서 **[!UICONTROL ...]>[!UICONTROL Delete]**&#x200B;을(를) 클릭합니다.

1. 확인 메시지에서 **[!UICONTROL Delete audience]**&#x200B;을(를) 클릭합니다.

>[!MORELIKETHIS]
>
>* [DSP의  [!DNL ChatGPT Ads] 정보](about.md)
>* [대화형 광고 캠페인 관리](campaign-manage.md)
>* [대화 광고 계정 관리](account-manage.md)
