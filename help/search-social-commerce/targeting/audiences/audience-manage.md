---
title: 대상자 관리
description: 대상 라이브러리 및 [!DNL Google Ads], [!DNL Microsoft Advertising] 및 [!DNL ChatGPT Ads]에 대해 지원되는 대상을 관리하는 방법에 대해 알아봅니다.
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 939c2d3f0d6f9230313d7f68423a05bb39512c08
workflow-type: tm+mt
source-wordcount: '2151'
ht-degree: 0%
---
# 대상자 관리

*[!DNL Google Ads], [!DNL Microsoft Advertising] 및 [!DNL ChatGPT Ads] 계정만*

대상은 동일한 광고 네트워크에서 지원되는 캠페인 및 광고 그룹에 대해 [타겟](audience-targets-manage.md) 또는 [제외](audience-exclusions.md)(으)로 사용할 수 있는 사용자 그룹입니다. 광고 네트워크는 대상이 타겟팅되어야 하는 대상의 크기를 결정합니다.

[!DNL ChatGPT Ads]의 경우 [!UICONTROL Targets] 및 [!UICONTROL Exclusions] 보기 대신 [캠페인 설정](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)에 포함하거나 제외할 대상을 선택하십시오.

## [!UICONTROL Library] 보기 정보 {#audience-view-about}

[!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Library] 보기에는 선택한 광고주의 대상이 나열됩니다.

### 네트워크별 대상

**[!UICONTROL Network]** 메뉴를 사용하여 볼 대상을 선택하십시오.

* 다음을 포함한 **[!UICONTROL All Other Network]:** [!DNL Google Ads] 및 [!DNL Microsoft Advertising] 대상:

  * **[!DNL Google Ads]:** 고객 데이터 기반, 마켓 내 및 유사한 대상자입니다.

  * **[!DNL Microsoft Advertising]:** 리마케팅, 동적 리마케팅, 사용자 지정, 고객 일치, 마켓 내 및 유사한 대상.

* **[!UICONTROL ChatGPT Ads]:** 개별 [!DNL ChatGPT Ads] 계정에 속하는 고객 목록 대상자입니다.

### 필수 권한

* **[!UICONTROL View Audiences]:** 대상 데이터를 봅니다.

* **[!UICONTROL Edit Audience Library]:** 지원되는 대상을 만들고 편집하고, 행을 선택하고, 지원되는 대상을 삭제합니다.

### 사용 가능한 작업

* [고객 목록에서  [!DNL ChatGPT Ads] 사용자 지정 대상 만들기](#audience-chatgpt-create)

* [고객 데이터 목록에서 고객 일치 대상 만들기](#audience-customer-list-create)

* [&#x200B; [!DNL Adobe] 대상에서  [!DNL Google Ads] 대상 만들기](#audience-adobe-create)

* [Microsoft Advertising 동적 리마케팅 대상자 만들기](#audience-dynamic-create)

* [고객 데이터 목록을 사용하여 고객 일치 대상 업데이트](#audience-customer-list-edit)

* [동적 리마케팅 대상자 편집](#audience-dynamic-edit)

* [동적 리마케팅 대상자 삭제](#audience-delete)

* [선택한 행의 모든 데이터를 클립보드에 복사](#copy-to-clipboard)

## 대상 데이터 소스 {#audience-data-sources}

다음 데이터 소스를 기반으로 대상을 사용할 수 있습니다.

* **Adobe 대상 세그먼트:** 옵트인 Adobe Audience Manager 또는 Adobe Analytics 계정이 있는 광고주는 기존 [!DNL Adobe] 세그먼트를 기반으로 하는 [!DNL Google Ads] 고객 일치 대상을 사용할 수 있습니다.

  * Audience Manager이 없는 [!DNL Analytics] 계정이 있는 광고주의 경우 대상은 Adobe CX Enterprise과 공유된 [!DNL Analytics] 세그먼트의 사용자 ID를 사용합니다.

  * Audience Manager 계정이 있는 광고주의 경우 대상은 검색, 소셜 및 Commerce이 대상으로 있는 Audience Manager 세그먼트의 사용자 ID를 사용합니다. 여기에는 Adobe CX Enterprise에 게시된 [!DNL Analytics]개의 세그먼트와 Adobe CX Enterprise 대상 라이브러리를 사용하여 만든 세그먼트가 포함될 수 있습니다.

  [!DNL Google Ads] 계정은 [고객 일치 가능](https://support.google.com/adspolicy/answer/6299717)이어야 하며 [사용자 ID 세그먼트](https://support.google.com/google-ads/answer/9199250)를 옵트인해야 합니다. Search, Social 및 Commerce의 광고주 계정도 고객 일치 대상을 만들 수 있도록 구성해야 합니다. 이 기능을 활성화하려면 Adobe 계정 팀에 문의하십시오.

  고객 데이터 기반 대상의 [!DNL Adobe] 세그먼트 데이터 및 쿠키 동기화 파일이 매일 [!DNL Google Ads]에 동기화됩니다.

* **Adobe Campaign 전자 메일 목록:** Adobe 계정 팀은 [!DNL Campaign]의 전자 메일 목록에서 [!DNL Google Ads] 고객 일치 대상을 만들고 업데이트하는 워크플로를 설정하는 데 도움을 줄 수 있습니다. 워크플로우가 대상 라이브러리가 아닌 [!DNL Campaign]에서 구성되었습니다. &quot;[Adobe Campaign 이메일 목록에서 고객 일치 대상 만들기](/help/search-social-commerce/legacy-ui/campaign-management/campaigns/google-audience-from-campaign-email-list.md)&quot;를 참조하십시오.

* **고객 데이터 목록:** 적격 [!DNL Google Ads] 또는 [!DNL Microsoft Advertising] 계정이 있는 광고주는 CRM(고객 관계 관리) 시스템의 기본 식별자가 포함된 CSV 파일을 기반으로 고객 일치 대상을 사용할 수 있습니다. [!DNL ChatGPT Ads] 계정은 CSV 또는 TXT 고객 목록에서 만든 [사용자 지정 대상](#audience-chatgpt-create)을 지원합니다.

* **동적 리마케팅 목록:** [!DNL Microsoft Advertising] 계정이 있는 광고주는 제품 뷰어 또는 이전 구매자와 같이 최근에 제품과 상호 작용한 사용자를 기반으로 대상을 사용할 수 있습니다. 이러한 대상을 사용하려면 관련 웹 페이지에서 광고 네트워크의 JavaScript 전환 및 대상 추적 태그가 필요합니다.

  동적 리마케팅 대상자는 검색 및 대상 네트워크의 쇼핑 캠페인과 함께 사용하여 제품 광고로 사용자를 재타겟팅하고, 검색 캠페인과 함께 사용하여 텍스트 광고 및 동적 검색 광고로 사용자를 재타겟팅할 수 있습니다.

  >[!NOTE]
  >
  >동적 리마케팅 대상자 타겟에 대한 입찰 수정자가 [!UICONTROL Auto-optimize Bid Adjustment Values] 설정이 있는 포트폴리오에서 최적화되지 않았습니다.

>[!NOTE]
>
>[!DNL Google Ads] 및 [!DNL Microsoft Advertising] 대상자의 경우 검색, 소셜 및 Commerce은 업로드한 고객 데이터나 대상을 만들거나 편집하는 데 사용한 [!DNL Adobe] 세그먼트의 고객 데이터를 저장하지 않습니다.

## 고객 목록에서 [!DNL ChatGPT Ads] 사용자 지정 대상 만들기 {#audience-chatgpt-create}

[!DNL ChatGPT]의 *광고는[!DNL OpenAI]*&#x200B;의 파일럿 기능입니다.

[!DNL ChatGPT Ads] 캠페인의 사용자를 타깃팅하거나 제외할 사용자 지정 대상을 고객 목록에서 만드십시오. 대상을 만들려면 [!UICONTROL Edit Audience Library] 권한이 필요합니다.

대상을 만든 후에는 [!DNL ChatGPT Ads] 대상을 편집할 수 없습니다. 다른 고객 목록을 사용하려면 새 대상을 만들고 [캠페인 설정](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)을 업데이트하세요.

### 대상 파일 준비

최대 500MB의 CSV 또는 TXT 파일을 사용합니다. 지원되는 식별자에는 원시 또는 SHA-256 해시된 이메일 주소 및 전화 번호와 원시 Android 광고 ID(GAID)가 포함됩니다.

* **CSV:** 각 열의 데이터를 식별하는 헤더를 포함합니다. 지원되는 헤더는 `email`, `phone_number`, `phone`, `email_sha256`, `phone_number_sha256` 및 `gaid`입니다.

* **TXT:** 머리글 행 없이 한 줄에 하나의 식별자를 포함합니다. 파일을 업로드할 때 식별자 유형을 선택합니다.

### 목록 업로드 및 대상자 만들기

1. 주 메뉴에서 **[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;을(를) 클릭한 다음 **[!UICONTROL Library]** 탭을 클릭합니다.

1. **[!UICONTROL Network]** 메뉴에서 **[!UICONTROL ChatGPT Ads]**&#x200B;을(를) 선택합니다.

1. **[!UICONTROL Create Audience]**&#x200B;을(를) 클릭합니다.

1. **[!UICONTROL Basic Settings]**&#x200B;에서 [!DNL ChatGPT Ads] 및 계정을 선택합니다.

1. **[!UICONTROL Audience Details]**&#x200B;에서 **[!UICONTROL Audience Name]**&#x200B;과(와) 선택적 **[!UICONTROL Description]**&#x200B;을(를) 입력하십시오.

1. 연결된 [!DNL Adobe] 및 [!DNL ChatGPT] 개인정보 처리방침을 읽은 다음 확인란을 선택하여 해당 약관에 동의함을 나타냅니다.

1. **[!UICONTROL Audience file]**&#x200B;의 경우 장치 또는 네트워크에서 파일을 선택하십시오.

1. (TXT 파일만 해당) **[!UICONTROL Identifier type]**: *[!UICONTROL Email]*, *[!UICONTROL Phone]*, *[!UICONTROL Android advertising ID (GAID)]*, *[!UICONTROL Hashed Email (SHA-256)]* 또는 *[!UICONTROL Hashed Phone (SHA-256)]*&#x200B;을(를) 선택합니다.

1. **[!UICONTROL Upload File]**&#x200B;을(를) 클릭하고 업로드가 완료될 때까지 기다립니다.

1. **[!UICONTROL Review and Save]**&#x200B;을(를) 클릭합니다.

1. 설정을 검토합니다. 설정을 변경하려면 해당 섹션에서 **[!UICONTROL Edit]**&#x200B;을(를) 클릭합니다.

1. **[!UICONTROL Create]**&#x200B;을(를) 클릭합니다.

처리에 시간이 걸릴 수 있습니다. [!UICONTROL Library] 보기에서 **[!UICONTROL Refresh]**&#x200B;을(를) 클릭하여 대상 데이터를 업데이트합니다.

처리 후 [캠페인 설정](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)에서 **[!UICONTROL Include audience]** 또는 **[!UICONTROL Exclude audience]**&#x200B;의 대상자를 선택하십시오. 대상자는 캠페인과 동일한 계정에 속해야 하며 포함 또는 제외에 대한 자격 요구 사항을 충족해야 합니다.

## 고객 데이터 목록에서 고객 일치 대상 만들기 {#audience-customer-list-create}

고객 일치 항목에만 적합한 *[!DNL Google Ads]및 [!DNL Microsoft Advertising] 계정*

[!DNL Microsoft Advertising]의 경우 파일에 전자 메일 주소를 포함할 수 있습니다. [!DNL Google Ads]의 경우 파일에는 전자 메일 주소, 우편 주소, 전화 번호, 사용자 ID 또는 모바일 장치 ID가 포함될 수 있습니다.

1. 필요한 형식으로 고객 데이터를 사용하여 최대 10MB의 CSV 파일을 준비합니다.

   이름과 성, 이메일 주소 및 전화 번호는 SHA-256을 사용하여 해시해야 합니다. 선택한 식별자 유형에 대한 광고 네트워크의 서식 요구 사항을 따릅니다. 고객 일치 목록 준비에 대한 [Google 광고 서식 지침](https://support.google.com/google-ads/answer/7476159) 또는 [Microsoft Advertising 지침](https://help.ads.microsoft.com/#apex/ads/en/56921)을 참조하세요.

1. 주 메뉴에서 **[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;을(를) 클릭한 다음 **[!UICONTROL Library]** 탭을 클릭합니다.

1. **[!UICONTROL Network]** 메뉴에서 **[!UICONTROL All Other Network]**&#x200B;을(를) 선택합니다.

1. **[!UICONTROL Create Audience]**&#x200B;을(를) 클릭합니다.

1. **[!UICONTROL Basic Settings]**&#x200B;에서 광고 네트워크 및 계정을 선택합니다.

1. **[!UICONTROL Data Source]**&#x200B;에서 고객 목록 옵션을 선택합니다.

1. **[!UICONTROL Audience Name]**&#x200B;을(를) 입력하고 **[!UICONTROL Data Upload Type]**&#x200B;을(를) 선택합니다.

   * ([!DNL Microsoft Advertising]) **[!UICONTROL Emails]**.

   * ([!DNL Google Ads]) **[!UICONTROL Emails, Phones, and/or Mailing Addresses]**, **[!UICONTROL User IDs]** 또는 **[!UICONTROL Mobile Device IDs]**.

     [!DNL Google Ads] 계정이 사용자 ID 세그먼트에 대해 적격이고 옵트인된 경우에만 사용자 ID 목록을 사용하십시오.

1. (모바일 장치 ID 목록만 해당) **[!UICONTROL OS Type]**&#x200B;을(를) 선택하고 **[!UICONTROL App ID]**&#x200B;을(를) 입력합니다.

   Android 앱의 경우 `https://play.google.com/store/apps/details?id=com.example.game`의 `com.example.game`과(와) 같이 [!DNL Google Play]에서 해당 패키지 이름을 사용합니다. iOS 앱의 경우 `id284882215`과(와) 같은 [!DNL App Store]의 응용 프로그램 ID를 사용합니다. 개발 팀에서 ID를 제공할 수 있습니다.

1. **[!UICONTROL Select File]**&#x200B;에서 장치 또는 네트워크에서 CSV 파일을 선택하십시오.

1. [!DNL Adobe] 및 광고 네트워크 개인정보 처리방침에 동의함을 나타내려면 확인란을 선택하십시오.

1. ([!DNL Google Ads]; 선택 사항) EEA(European Economic Area) 또는 영국(UK)에서 비즈니스를 수행하고 필요한 모든 사용자 동의를 수집한 경우 동의 확인란을 선택하여 광고 및 광고 개인화를 위해 동의 상태를 **[!UICONTROL GRANTED]**(으)로 보냅니다.

   확인란을 선택하지 않은 상태로 두면 동의 상태가 **[!UICONTROL UNSPECIFIED]**(으)로 전송됩니다. [!DNL Google Ads]은(는) 지정되지 않은 동의 상태의 EEA 및 영국 사용자에 대한 데이터를 무시하므로 데이터 불일치 및 성능 문제가 발생할 수 있습니다.

1. **[!UICONTROL Upload File]**&#x200B;을(를) 클릭하고 업로드가 완료될 때까지 기다립니다.

1. 사용 가능한 경우 **[!UICONTROL Membership Days]**&#x200B;을(를) 포함한 나머지 대상 설정을 구성합니다.

   멤버십 일수는 <!-- cookies --> 사용자가 대상자에 남아 있는 기간을 지정합니다. 선택한 계정 및 대상자 유형에 대해 양식에 표시된 제한을 따릅니다.

1. **[!UICONTROL Review and Save]**&#x200B;을(를) 클릭합니다.

1. 설정을 검토합니다. 설정을 변경하려면 해당 섹션에서 **[!UICONTROL Edit]**&#x200B;을(를) 클릭합니다.

1. **[!UICONTROL Create]**&#x200B;을(를) 클릭합니다.

광고 네트워크에서 파일을 처리하는 데 최대 24시간이 걸릴 수 있습니다. 고객 일치 및 제한 사항에 대해서는 [Google 광고 설명서를 참조하십시오](https://support.google.com/displayvideo/answer/9539301).

## [!DNL Adobe]개 대상에서 [!DNL Google Ads]개 고객 일치 대상 만들기 {#audience-adobe-create}

*Adobe Advertising-Adobe Audience Manager 또는 Adobe Advertising-Adobe Analytics 통합만 있는 광고주*

선택한 각 [!DNL Adobe] 세그먼트에 대해 별도의 [!DNL Google Ads] 대상이 만들어집니다. 각 새 대상의 이름은 원래 [!DNL Adobe] 대상의 이름과 같습니다. 라이브러리에서 이러한 대상을 편집할 수 없습니다.

1. 전제 조건을 완료합니다.

   1. 광고주에 대해 고객 일치 대상을 활성화하려면 [!DNL Adobe] 관리자 또는 계정 관리자에게 문의하십시오.

   1. [Adobe Experience Platform ID 서비스](https://experienceleague.adobe.com/docs/id-service/using/home.html?lang=ko){target="_blank"} 버전 2.0 이상을 구현합니다.

   1. 대상자를 추적해야 하는 광고주의 웹 페이지에 다음 태그를 가능한 한 많이 배포합니다.

      `<script src="//pixel.everesttech.net/rlsa/<Advertising_Cloud_UserID>" type="text/javascript"> </script>`

      `Advertising_Cloud_UserID`을(를) 광고주의 고유 숫자 사용자 ID로 바꿉니다.

   1. 인증된 사용자 [Adobe CX Enterprise에서 광고주의 조직 계정과 동기화를 구성](/help/search-social-commerce/legacy-ui/admin/sync-adobe-audiences.md)하도록 합니다.

1. 주 메뉴에서 **[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;을(를) 클릭한 다음 **[!UICONTROL Library]** 탭을 클릭합니다.

1. **[!UICONTROL Network]** 메뉴에서 **[!UICONTROL All Other Network]**&#x200B;을(를) 선택한 다음 **[!UICONTROL Create Audience]**&#x200B;을(를) 클릭합니다.

1. **[!UICONTROL Basic Settings]**&#x200B;에서 [!DNL Google Ads] 및 계정을 선택합니다.

1. **[!UICONTROL Data Source]**&#x200B;에서 [!DNL Adobe] 대상 옵션을 선택합니다.

   양식에 Adobe 계정 관리자에게 문의하라는 메시지가 표시되면 광고주에 대해 기능이 활성화되지 않습니다. 활성화될 때까지 계속할 수 없습니다.

1. **[!UICONTROL Adobe Audience]**&#x200B;에서 사용 가능한 세그먼트를 하나 이상 선택하십시오. 목록을 검색할 수 있습니다.

1. **[!UICONTROL Audience Type]**&#x200B;에서 사용 가능한 고객 목록 사용자 ID 옵션을 선택하십시오.

1. [!DNL Adobe] 및 광고 네트워크 개인정보 처리방침에 동의함을 나타내려면 확인란을 선택하십시오.

1. 사용 가능한 경우 **[!UICONTROL Membership Days]**&#x200B;을(를) 포함한 나머지 대상 설정을 구성합니다.

   선택한 계정 및 대상자 유형에 대해 양식에 표시된 제한을 따릅니다.

1. **[!UICONTROL Review and Save]**&#x200B;을(를) 클릭하고 설정을 검토한 다음 **[!UICONTROL Create]**&#x200B;을(를) 클릭합니다.

Search, Social 및 Commerce은 [!DNL Google]이(가) 대상자를 추적할 수 있도록 [!DNL Google] 추적 URL을 각 소스 세그먼트로 자동으로 푸시합니다. [!DNL Google]에서 대상을 처리하는 데 최대 24시간이 걸릴 수 있습니다.

>[!TIP]
>
>실시간 세그멘테이션의 경우 Audience Manager에서 만든 대상자를 사용합니다. Adobe CX Enterprise에 동기화된 [!DNL Analytics] 세그먼트는 매일 동기화되므로 인구가 더 적을 수 있습니다. 세그먼트에 대한 자격이 있는 사용자는 다음 날까지 포함되지 않을 수 있습니다.

## Microsoft Advertising 동적 리마케팅 대상자 만들기 {#audience-dynamic-create}

동일한 추적 태그를 사용하여 여러 동적 리마케팅 대상자를 만들 수 있습니다.

1. 관련 웹 페이지에서 필요한 제품 ID 및 페이지 유형 매개 변수로 [Microsoft Advertising UET(범용 이벤트 추적) 태그를 구현](#exp85)합니다. 태그의 이름을 식별합니다.

1. 주 메뉴에서 **[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;을(를) 클릭한 다음 **[!UICONTROL Library]** 탭을 클릭합니다.

1. **[!UICONTROL Network]** 메뉴에서 **[!UICONTROL All Other Network]**&#x200B;을(를) 선택한 다음 **[!UICONTROL Create Audience]**&#x200B;을(를) 클릭합니다.

1. **[!UICONTROL Basic Settings]**&#x200B;에서 [!DNL Microsoft Advertising] 및 계정을 선택합니다.

1. **[!UICONTROL Data Source]**&#x200B;에서 동적 리마케팅 목록 옵션을 선택합니다.

1. **[!UICONTROL Audience Name]** 입력.

1. **[!UICONTROL Tag Name]**&#x200B;에서 사용자가 대상자를 구성하는 웹 페이지의 UET 태그를 선택합니다.

1. **[!UICONTROL Whom to add to your audience]**&#x200B;에서 **[!UICONTROL General Visitors]**, **[!UICONTROL Product Searchers]**, **[!UICONTROL Product Viewers]**, **[!UICONTROL Past Buyers]** 또는 **[!UICONTROL Shopping Cart Abandoners]**&#x200B;을(를) 선택합니다.

1. 사용 가능한 경우 **[!UICONTROL Membership Days]**&#x200B;을(를) 포함한 나머지 대상 설정을 구성합니다. 양식에 표시된 제한을 따릅니다.

1. **[!UICONTROL Review and Save]**&#x200B;을(를) 클릭하고 설정을 검토한 다음 **[!UICONTROL Create]**&#x200B;을(를) 클릭합니다.

동적 리마케팅 대상자에 300명 이상의 사용자가 포함되면 타겟팅할 수 있습니다.

## 고객 데이터 목록을 사용하여 고객 일치 대상 업데이트 {#audience-customer-list-edit}

*[!DNL Google Ads]및 [!DNL Microsoft Advertising] 계정만*

데이터 파일에서 만든 고객 일치 대상은 업데이트할 수 있지만 [!DNL Adobe]개의 대상에서 만든 [!DNL Google Ads]개의 대상은 업데이트할 수 없습니다. 멤버를 추가 또는 삭제하거나 기존 멤버를 모두 바꿀 수 있습니다. 한 번에 여러 라이브러리 대상을 편집하거나 **[!UICONTROL Audience Name]**, **[!UICONTROL Data Source]** 또는 **[!UICONTROL Data Upload Type]**&#x200B;을(를) 변경할 수 없습니다.

1. 원본 목록과 동일한 데이터 유형을 사용하여 필요한 형식으로 최대 10MB의 CSV 파일을 준비합니다.

   이름과 성, 이메일 주소 및 전화 번호는 SHA-256을 사용하여 해시해야 합니다. 선택한 식별자 유형에 대한 광고 네트워크의 서식 요구 사항을 따릅니다. 고객 일치 목록 준비에 대한 [Google 광고 서식 지침](https://support.google.com/google-ads/answer/7476159) 또는 [Microsoft Advertising 지침](https://help.ads.microsoft.com/#apex/ads/en/56921)을 참조하세요.

1. 주 메뉴에서 **[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;을(를) 클릭한 다음 **[!UICONTROL Library]** 탭을 클릭합니다.

1. **[!UICONTROL Network]** 메뉴에서 **[!UICONTROL All Other Network]**&#x200B;을(를) 선택합니다.

1. 한 대상자 옆에 있는 확인란을 선택한 다음 일괄 작업 도구 모음에서 **[!UICONTROL Edit]**&#x200B;을(를) 클릭합니다.

1. (모바일 장치 ID 목록만 해당) **[!UICONTROL OS Type]**&#x200B;을(를) 선택하고 원래 목록과 동일한 앱 및 운영 체제를 사용하여 **[!UICONTROL App ID]**&#x200B;을(를) 다시 입력합니다.

1. **[!UICONTROL Select Action]**&#x200B;에서 다음을 선택합니다.

   * **[!UICONTROL Add]:** 업로드된 파일에서 아직 대상자에 없는 구성원을 추가합니다.

   * **[!UICONTROL Delete]:** 업로드한 파일의 구성원을 대상에서 제거합니다.

   * **[!UICONTROL Replace]:** 기존의 모든 대상 구성원을 업로드된 데이터로 바꿉니다.

1. **[!UICONTROL Select File]**&#x200B;에서 CSV 파일을 선택하고 개인정보 처리방침에 동의하며 해당 동의 설정을 구성합니다.

   대상자를 업데이트할 때마다 새 파일을 업로드하고 개인정보 처리방침에 동의해야 합니다.

1. **[!UICONTROL Upload File]**&#x200B;을(를) 클릭하고 업로드가 완료될 때까지 기다립니다.

1. **[!UICONTROL Review and Save]**&#x200B;을(를) 클릭하고 설정을 검토한 다음 **[!UICONTROL Update]**&#x200B;을(를) 클릭합니다.

광고 네트워크에서 대상자 업데이트를 처리하는 데 시간이 걸릴 수 있습니다.

## 동적 리마케팅 대상자 편집 {#audience-dynamic-edit}

[!DNL Microsoft Advertising] 동적 리마케팅 대상자의 이름, UET 태그 및 방문자 유형을 변경할 수 있습니다. 한 번에 여러 라이브러리 대상을 편집할 수 없습니다.

1. 주 메뉴에서 **[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;을(를) 클릭한 다음 **[!UICONTROL Library]** 탭을 클릭합니다.

1. **[!UICONTROL Network]** 메뉴에서 **[!UICONTROL All Other Network]**&#x200B;을(를) 선택합니다.

1. 동적 리마케팅 대상자 옆에 있는 확인란을 선택한 다음 일괄 작업 도구 모음에서 **[!UICONTROL Edit]**&#x200B;을(를) 클릭합니다.

1. **[!UICONTROL Audience Name]**, **[!UICONTROL Tag Name]** 또는 **[!UICONTROL Whom to add to your audience]**&#x200B;을(를) 편집합니다.

1. 양식에서 편집할 수 있는 다른 설정을 구성합니다.

1. **[!UICONTROL Review and Save]**&#x200B;을(를) 클릭하고 설정을 검토한 다음 **[!UICONTROL Update]**&#x200B;을(를) 클릭합니다.

## 동적 리마케팅 대상자 삭제 {#audience-delete}

동적 리마케팅 대상자를 한 번에 하나씩 [!DNL Microsoft Advertising]개 삭제할 수 있습니다. 라이브러리에서 다른 [!DNL Google Ads] 또는 [!DNL Microsoft Advertising] 대상 유형을 삭제할 수 없습니다.

1. 주 메뉴에서 **[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;을(를) 클릭한 다음 **[!UICONTROL Library]** 탭을 클릭합니다.

1. **[!UICONTROL Network]** 메뉴에서 **[!UICONTROL All Other Network]**&#x200B;을(를) 선택합니다.

1. 하나의 동적 리마케팅 대상자 옆에 있는 확인란을 선택합니다.

1. 일괄 작업 도구 모음에서 **[!UICONTROL Delete]**&#x200B;을(를) 클릭합니다.

1. 확인 메시지에서 **[!UICONTROL Confirm]**&#x200B;을(를) 클릭합니다.

## 선택한 행의 모든 데이터를 클립보드에 복사 {#copy-to-clipboard}

보기에 표시되는 적용된 필터 및 열에 따라 선택한 행에 표시되는 정보를 복사합니다. 정보는 탭으로 구분된 값(TSV)으로 저장됩니다.

1. 데이터를 복사할 각 행 옆의 확인란을 선택합니다.

1. 일괄 작업 도구 모음에서 **[!UICONTROL Copy]**&#x200B;을(를) 클릭합니다.

>[!MORELIKETHIS]
>
>* [대상 관리 [!DNL Google Ads] 및 [!DNL Microsoft Advertising]](audience-targets-manage.md)
>* [대상 제외 관리 [!DNL Google Ads] 및 [!DNL Microsoft Advertising]](audience-exclusions.md)
