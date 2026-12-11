---
title: 보고서 대상 정보
description: 사용자 지정 보고서의 게재 위치 관리에 대해 알아봅니다.
feature: DSP Custom Reports
exl-id: f1cc7a0d-13cb-4a27-816b-897f373984a6
TQID: 'https://experienceleague.adobe.com/l9Fbughu2gYhR6rZujlWI0NNXtvMXtk3flVcmYZTceQ'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 8731ed75ef127c285618a232d247df931d0b7bcf
workflow-type: tm+mt
source-wordcount: '223'
ht-degree: 3%
---
# 보고서 대상 정보

사용자 지정 보고서에 대해 *[!DNL report destinations]*(이)라는 게재 위치를 만들고 관리할 수 있습니다. 보고서 대상을 구성하고 나면 한 개 이상의 단일 대상 유형 위치에 배달될 각 사용자 지정 보고서를 설정할 수 있습니다. 보고서를 저장하면 대상 유형을 변경할 수 없습니다.

## 사용 가능한 [!UICONTROL Destination Types]

* [!DNL Amazon Simple Storage Service] ([!DNL S3])
* FTP
* FTP SSL (Beta)
* [!DNL Google Sheets]: 저장된 대상에 서비스 계정 자격 증명이 포함되어 있습니다. 각 보고서는 대상 스프레드시트와 워크시트를 별도로 지정하며 보고서 양식은 하나의 활성 대상을 허용합니다. [!DNL Google Data Studio] 대시보드에 전달된 데이터를 사용하려면 &quot;[Google Data Studio에서 사용자 지정 보고서 데이터 사용](/help/dsp/reports/report-google-data-studio.md)&quot;을 참조하십시오.
* SFTP

>[!NOTE]
>
> 저장된 보고서 대상이 필요하지 않은 사용자 지정 보고서를 이메일 수신자에게 전달할 수도 있습니다. 보고서 설정 내에서 저장된 대상 대신 이메일 수신자를 지정할 수 있습니다.

## [!UICONTROL Report Destinations] 보기

[!UICONTROL Report Destinations] 보기에는 기존의 모든 대상 및 각 대상에 연결된 보고서 수가 표시됩니다. 대상 유형별로 목록을 필터링할 수 있습니다.

이 보기에서 새 대상을 만들고 기존 대상을 편집 및 삭제할 수 있습니다.

>[!NOTE]
>
>기존 보고서 대상에 대한 자격 증명을 업데이트해도 자격 증명이 유효한 한 보고서 배달이 중단되지 않습니다.

![보고서 대상](/help/dsp/assets/report-destinations.png)

>[!MORELIKETHIS]
>
>* [보고서 대상 만들기](/help/dsp/reports/report-destinations/report-destination-create.md)
>* [보고서 대상 설정](/help/dsp/reports/report-destinations/report-destination-settings.md)
>* [[!UICONTROL Report Destination]](/help/dsp/reports/report-destinations/report-destination-edit.md) 편집
>* [보고서 대상 삭제](/help/dsp/reports/report-destinations/report-destination-delete.md)
