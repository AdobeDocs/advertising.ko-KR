---
title: 보고서 대상 설정
description: 대상 유형별로 보고서 대상에 필요한 세부 정보를 참조하십시오.
feature: DSP Custom Reports
exl-id: 1437ceea-111a-4c2e-a439-037b3a35865c
TQID: 'https://experienceleague.adobe.com/VB5UY9vm147LQJMKKyGOlhZdNcq6mVDYTT0Ef4RcwVs'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
  - id: a8f4be51-fec2-5e52-b41e-a611c28e444c
    internal-label: DSP Custom Reports
subfeature_v2:
  - id: cc3b7f3c-58f0-4ba4-b808-391002930fd4
    internal-label: Custom reports
  - id: e8b92199-d82f-4b20-9fc3-ffe694f93ce5
    internal-label: Planner
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: d5a6146a6904947286f570f9acf0566b21d5b909
workflow-type: tm+mt
source-wordcount: '486'
ht-degree: 0%
---
# 보고서 대상 설정

이메일이 아닌 보고서 대상에 필요한 세부 정보는 대상 유형에 따라 다릅니다.

>[!NOTE]
>
> 저장된 보고서 대상이 필요하지 않은 사용자 지정 보고서를 이메일 수신자에게 전달할 수도 있습니다. 보고서 설정 내에서 저장된 대상 대신 이메일 수신자를 지정할 수 있습니다.

## [!UICONTROL FTP]

**[!UICONTROL Name]:** 대상을 식별하는 데 도움이 되는 이름입니다.

**[!UICONTROL Server]:** 서버의 호스트 이름입니다.

**[!UICONTROL Port]:** 서버에서 사용할 포트 번호입니다. 기본값은 *[!UICONTROL 21]*&#x200B;입니다.

**[!UICONTROL Username]:** 서버에 로그인할 사용자 이름입니다.

**[!UICONTROL Password]:** 서버에 로그인할 암호입니다.

**[!UICONTROL Path (Optional)]:** 파일이 업로드되는 서버 경로입니다.

## [!UICONTROL FTP SSL]

**[!UICONTROL Name]:** 대상을 식별하는 데 도움이 되는 이름입니다.

**[!UICONTROL Server]:** 서버의 호스트 이름입니다.

**[!UICONTROL Port]:** 서버에서 사용할 포트 번호입니다. 기본값은 *[!UICONTROL 21]*&#x200B;입니다.

**[!UICONTROL Username]:** 서버에 로그인할 사용자 이름입니다.

**[!UICONTROL Password]:** 서버에 로그인할 암호입니다.

**[!UICONTROL Path (Optional)]:** 파일이 업로드되는 서버 경로입니다.

## [!UICONTROL Google Sheets] {#google-sheets}

**[!UICONTROL Name]:** 대상을 식별하는 데 도움이 되는 이름입니다.

**[!UICONTROL GCP Key (JSON content)]:** 파일 이름이나 경로가 아닌 보고서 배달에 사용되는 [!DNL Google Cloud] 서비스 계정에 대한 전체 JSON 키 콘텐츠입니다. 키는 [!DNL Google]이(가) 허용하는 올바른 서비스 계정 키여야 합니다. 대상을 저장하면 DSP에서 [!DNL Google]&#x200B;(으)로 키의 유효성을 검사하지만 보고서의 대상 스프레드시트 또는 워크시트에 대한 액세스를 확인하지 않습니다.

**[!UICONTROL How to create a GCP key]**&#x200B;을(를) 확장하여 [!DNL Google Sheets API]을(를) 사용하도록 설정하고, 서비스 계정을 만들고, 해당 JSON 키를 다운로드하고, 스프레드시트를 서비스 계정과 *[!UICONTROL Editor]*(으)로 공유합니다.

각 대상 스프레드시트를 JSON 키의 `client_email` 값인 서비스 계정 전자 메일 주소와 공유하고 이 스프레드시트를 편집할 수 있는 권한을 부여합니다. 키를 다른 서비스 계정에 대한 자격 증명으로 바꾸는 경우 연결된 보고서에서 사용하는 모든 스프레드시트에 대한 액세스 권한을 새 서비스 계정에 부여합니다.

키가 거부되면 JSON 콘텐츠가 완료되었는지 확인하고 키가 비활성화, 삭제 또는 취소되었는지 여부를 [!DNL Google Cloud] 관리자에게 문의하십시오. [!DNL Google] 인증 시간이 초과되거나 사용할 수 없는 경우 다시 저장해 보십시오.

>[!IMPORTANT]
>
>JSON 키에는 개인 자격 증명이 포함되어 있습니다. 보고서, 스프레드시트 또는 스크린샷에 포함하지 마십시오.

대상은 자격 증명만 저장합니다. [보고서 설정](/help/dsp/reports/report-settings.md#google-sheets-delivery)에서 대상 스프레드시트와 워크시트를 지정하십시오. [!DNL Google Data Studio] 대시보드에서 전달된 데이터를 사용하기 위한 전체 워크플로에 대해서는 &quot;[Google Data Studio에서 사용자 지정 보고서 데이터 사용](/help/dsp/reports/report-google-data-studio.md)&quot;을 참조하십시오.

## [!UICONTROL S3]

**[!UICONTROL Name]:** 대상을 식별하는 데 도움이 되는 이름입니다.

**[!UICONTROL S3 Bucket URL]:** 보고서가 업로드되는 [!DNL Amazon Simple Storage Service]&#x200B;(S3) 버킷의 폴더에 대한 전체 경로입니다. 예: `s3://dsp_account/reports`

**[!UICONTROL Access Key ID]:** ([!DNL Amazon S3]) 버킷에 대한 액세스 키 ID([!DNL Amazon]에서 제공)입니다.

**[!UICONTROL Secret Access Key]:** ([!DNL Amazon S3]) 버킷에 대한 비밀 액세스 키([!DNL Amazon]에서 제공)입니다.

## [!UICONTROL SFTP]

**[!UICONTROL Name]:** 대상을 식별하는 데 도움이 되는 이름입니다.

**[!UICONTROL Server]:** 서버의 호스트 이름입니다.

**[!UICONTROL Port]:** 서버에서 사용할 포트 번호입니다. 기본값은 *[!UICONTROL 21]*&#x200B;입니다.

**[!UICONTROL Username]:** 서버에 로그인할 사용자 이름입니다.

**[!UICONTROL Password]:** 서버에 로그인할 암호입니다.

**[!UICONTROL Path (Optional)]:** 파일이 업로드되는 서버 경로입니다.

>[!MORELIKETHIS]
>
>* [보고서 대상 정보](/help/dsp/reports/report-destinations/report-destination-about.md)
>* [보고서 대상 만들기](/help/dsp/reports/report-destinations/report-destination-create.md)
>* [[!UICONTROL Report Destination]](/help/dsp/reports/report-destinations/report-destination-edit.md) 편집
>* [보고서 대상 삭제](/help/dsp/reports/report-destinations/report-destination-delete.md)
