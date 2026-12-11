---
title: '[!DNL Google Data Studio]에서 사용자 지정 보고서 데이터 사용'
description: '[!DNL Google Data Studio]에서 사용할 수 있도록 DSP 사용자 지정 보고서 데이터를 [!DNL Google Sheets]에 전달하는 방법을 알아봅니다.'
feature: DSP Custom Reports
source-git-commit: 1a2f941788dd063406ba3e8d02a995be21b319b4
workflow-type: tm+mt
source-wordcount: '491'
ht-degree: 0%
---
# [!DNL Google Data Studio]에서 사용자 지정 보고서 데이터 사용

DSP 사용자 지정 보고서 데이터를 [!DNL Google Sheets]에 전달하고 [!DNL Google Data Studio]의 기본 [!DNL Google Sheets] 커넥터를 사용하여 대시보드를 빌드할 수 있습니다. DSP은 보고서 데이터를 스프레드시트로 전달합니다. [!DNL Google Data Studio]이(가) DSP에 직접 연결하지 않고 스프레드시트를 읽습니다.

<!-- Author review before publication: Confirm release availability and end-to-end delivery. The supplied workflow specifies replacement rather than appending; the delivery implementation wasn't found for independent verification. Verify empty results, formats, metadata/header removal, numeric/date handling, size limits, and delivery-error notifications. Verify report editing and copying: the inspected UI loads existing subscriptions without restoring the spreadsheet and worksheet metadata used to save Google Sheets targets. -->

[!DNL Google Sheets] 대상은 [!UICONTROL Household Conversions] 보고서에 대해 지원되지 않습니다.

## 사전 요구 사항

* 올바른 JSON 키와 대상 스프레드시트를 편집할 수 있는 권한이 있는 [!DNL Google Cloud] 서비스 계정입니다. &quot;[보고서 대상 설정](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets)&quot;에서 &quot;[!UICONTROL Google Sheets] 대상 설정&quot;을 참조하십시오.
* 보고서 데이터에 대한 기존 [!DNL Google Sheets] 스프레드시트 및 워크시트입니다.
* 스프레드시트를 읽을 수 있는 [!DNL Google] 계정을 사용하여 [!DNL Google Data Studio]에 액세스합니다.

DSP 게재에 전용 워크시트를 사용합니다. 데이터 보강 데이터와 수식을 별도의 워크시트에 보관하고, 동일한 워크시트에 쓸 수 있도록 서로 다른 보고서를 구성하지 마십시오.

## 보고서 게재 구성

1. 서비스 계정에 대해 **[!UICONTROL GCP Key (JSON content)]**&#x200B;을(를) 사용하여 [!DNL Google Sheets] 대상을 만들려면 &quot;[보고서 대상 만들기](/help/dsp/reports/report-destinations/report-destination-create.md)&quot;의 절차를 따르십시오. [자격 증명 요구 사항](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets)을 참조하세요.

1. 보고서 데이터를 구성하고 배달 일정을 예약하려면 &quot;[사용자 지정 보고서 만들기](report-create.md)&quot;의 절차를 따르십시오. **[!UICONTROL Google Sheets]**&#x200B;을(를) **[!UICONTROL Destination Type]**(으)로 선택하고 **[!UICONTROL GCP Key]**&#x200B;에서 저장된 대상을 선택한 다음 **[!UICONTROL Spreadsheet ID]** 및 **[!UICONTROL Sheet Name]**&#x200B;을(를) 입력하십시오. 필드 요구 사항에 대해서는 [게재 설정](report-settings.md)을 참조하세요.

1. 보고서가 실행된 후 예상 데이터를 스프레드시트에서 사용할 수 있는지 확인합니다.

각 게재는 새 행을 추가하지 않고 대상 워크시트의 기존 보고서 데이터를 대체합니다.

## 스프레드시트를 [!DNL Google Data Studio]에 연결

[!DNL Google Data Studio]에서 대시보드 및 시각화를 만들려면 &quot;[Google 시트에 연결](https://docs.cloud.google.com/data-studio/connect-to-google-sheets)&quot;의 [!DNL Google] 지침에 따라 DSP 보고서의 게재 설정에 구성된 워크시트에 [!DNL Google Data Studio]을(를) 연결합니다.

대시보드를 작성하기 전에 전달된 DSP 출력을 확인합니다. 보고서 설명 행(예: 보고서 이름 또는 생성 타임스탬프)이 열 머리글 위에 나타나면 해당 행을 커넥터의 데이터 범위 밖에 둡니다. DSP 날짜 및 지표가 데이터 소스에서 올바르게 해석되었는지 확인합니다.

DSP 보고서 생성과 [!DNL Google Data Studio] 데이터 새로 고침은 별개입니다. DSP 보고서 일정은 새 데이터가 스프레드시트로 전달될 때를 제어합니다. 이 경우 열린 대시보드에 새 데이터가 즉시 표시된다고 보장하지는 않습니다.

## 문제 해결

* **대상을 저장할 수 없습니다.** [서비스 계정 키 요구 사항](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets)을 확인하세요.
* **저장된 대상이 나열되지 않습니다.** 계정 요구 사항 및 목록을 새로 고치는 방법에 대한 지침은 [[!UICONTROL GCP Key] 설정을 확인](report-settings.md#google-sheets-delivery)하십시오.
* **스프레드시트가 업데이트되지 않습니다.** 보고서 상태, 스프레드시트 ID 및 정확한 워크시트 이름을 확인하세요. 워크시트가 여전히 존재하고 서비스 계정에 스프레드시트를 편집할 수 있는 권한이 있는지 확인합니다. 여전히 예상 데이터를 받지 못한 경우 Adobe 계정 팀에 문의하십시오.
* **대시보드에 이전 데이터가 표시됨:** [!DNL Google Data Studio]에서 데이터 원본의 새로 고침 설정을 조사하기 전에 스프레드시트의 최신 데이터를 확인하십시오.
* **날짜 또는 지표에 잘못된 필드 형식이 있습니다.** [!DNL Google Data Studio]에서 원본 값 및 필드 형식을 확인하세요. 보고서의 열 이름과 순서를 대시보드의 데이터 소스와 일관되게 유지합니다.
* **서비스 계정 키 변경:** [업데이트된 자격 증명](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets)을 사용하여 &quot;[보고서 대상 편집](/help/dsp/reports/report-destinations/report-destination-edit.md)&quot;의 절차를 따릅니다.

>[!MORELIKETHIS]
>
>* &quot;[사용자 지정 보고서 정보](report-about.md)&quot;
>* &quot;[사용자 지정 보고서 설정](report-settings.md)&quot;
>* &quot;[보고서 대상 정보](/help/dsp/reports/report-destinations/report-destination-about.md)&quot;
>* &quot;[보고서 대상 설정](/help/dsp/reports/report-destinations/report-destination-settings.md)&quot;
