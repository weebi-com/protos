# Protocol Documentation
<a name="top"></a>

## Table of Contents

- [common/address.proto](#common_address-proto)
    - [Address](#weebi-common-address-Address)
  
- [common/chained_ids.proto](#common_chained_ids-proto)
    - [BoutiqueIndexAndDeviceIndex](#weebi-common-chained_ids-BoutiqueIndexAndDeviceIndex)
    - [ChainIdAndboutiqueId](#weebi-common-chained_ids-ChainIdAndboutiqueId)
  
- [common/country.proto](#common_country-proto)
    - [Country](#weebi-common-country-Country)
  
- [common/empty.proto](#common_empty-proto)
    - [Empty](#weebi-common-empty-Empty)
  
- [common/g_common.proto](#common_g_common-proto)
    - [HealthCheckResponse](#google-retail-common-HealthCheckResponse)
    - [StatusResponse](#google-retail-common-StatusResponse)
  
    - [HealthCheckResponse.ServingStatus](#google-retail-common-HealthCheckResponse-ServingStatus)
    - [StatusResponse.Type](#google-retail-common-StatusResponse-Type)
  
    - [Status](#google-retail-common-Status)
  
- [common/g_timestamp.proto](#common_g_timestamp-proto)
    - [Timestamp](#google-protobuf-Timestamp)
  
- [common/options.proto](#common_options-proto)
    - [File-level Extensions](#common_options-proto-extensions)
  
- [common/phone.proto](#common_phone-proto)
    - [Phone](#weebi-common-phone-Phone)
  
- [article/article.proto](#article_article-proto)
    - [ArticleBasketOnTicketPb](#weebi-article-ArticleBasketOnTicketPb)
    - [ArticleBasketPb](#weebi-article-ArticleBasketPb)
    - [ArticleId](#weebi-article-ArticleId)
    - [ArticleRetailOnTicketPb](#weebi-article-ArticleRetailOnTicketPb)
    - [ArticleRetailPb](#weebi-article-ArticleRetailPb)
    - [ArticleUncountableOnTicketPb](#weebi-article-ArticleUncountableOnTicketPb)
    - [ArticleUncountablePb](#weebi-article-ArticleUncountablePb)
    - [CalibreMongo](#weebi-article-CalibreMongo)
    - [CalibreMongo.AdditionalAttributesEntry](#weebi-article-CalibreMongo-AdditionalAttributesEntry)
    - [CalibrePb](#weebi-article-CalibrePb)
    - [ProxyArticlePb](#weebi-article-ProxyArticlePb)
  
    - [ArticleKindPb](#weebi-article-ArticleKindPb)
    - [CalibrePb.StockUnit](#weebi-article-CalibrePb-StockUnit)
  
- [article/article_service.proto](#article_article_service-proto)
    - [CalibreRequest](#weebi-article-service-CalibreRequest)
    - [CalibresIdsResponse](#weebi-article-service-CalibresIdsResponse)
    - [CalibresRequest](#weebi-article-service-CalibresRequest)
    - [CalibresResponse](#weebi-article-service-CalibresResponse)
    - [CategoriesResponse](#weebi-article-service-CategoriesResponse)
    - [CategoryRequest](#weebi-article-service-CategoryRequest)
    - [DeleteAllRequest](#weebi-article-service-DeleteAllRequest)
    - [FindCategoryRequest](#weebi-article-service-FindCategoryRequest)
    - [FindPhotoRequest](#weebi-article-service-FindPhotoRequest)
    - [PhotoRequest](#weebi-article-service-PhotoRequest)
    - [PhotosRequest](#weebi-article-service-PhotosRequest)
    - [PhotosResponse](#weebi-article-service-PhotosResponse)
    - [ReadAllRequest](#weebi-article-service-ReadAllRequest)
    - [ReadCalibreRequest](#weebi-article-service-ReadCalibreRequest)
    - [ReadCategoriesRequest](#weebi-article-service-ReadCategoriesRequest)
    - [ReadIdsRequest](#weebi-article-service-ReadIdsRequest)
    - [ReadPhotosRequest](#weebi-article-service-ReadPhotosRequest)
  
    - [ArticleService](#weebi-article-service-ArticleService)
  
- [article/category.proto](#article_category-proto)
    - [CategoryMongo](#weebi-category-CategoryMongo)
    - [CategoryPb](#weebi-category-CategoryPb)
  
- [article/photo.proto](#article_photo-proto)
    - [ArticlePhotoMongo](#weebi-photo-ArticlePhotoMongo)
    - [ArticlePhotoPb](#weebi-photo-ArticlePhotoPb)
  
    - [ArticlePhotoPb.ExtensionPb](#weebi-photo-ArticlePhotoPb-ExtensionPb)
  
- [contact/contact.proto](#contact_contact-proto)
    - [ContactMongo](#weebi-contact-ContactMongo)
    - [ContactMongo.AdditionalAttributesEntry](#weebi-contact-ContactMongo-AdditionalAttributesEntry)
    - [ContactPb](#weebi-contact-ContactPb)
    - [ContactPb.OthersAttributesEntry](#weebi-contact-ContactPb-OthersAttributesEntry)
  
- [contact/contact_service.proto](#contact_contact_service-proto)
    - [ContactRequest](#weebi-contact-service-ContactRequest)
    - [ContactsIdsResponse](#weebi-contact-service-ContactsIdsResponse)
    - [ContactsRequest](#weebi-contact-service-ContactsRequest)
    - [ContactsResponse](#weebi-contact-service-ContactsResponse)
    - [DeleteAllContactsRequest](#weebi-contact-service-DeleteAllContactsRequest)
    - [ReadAllContactsRequest](#weebi-contact-service-ReadAllContactsRequest)
    - [ReadContactRequest](#weebi-contact-service-ReadContactRequest)
    - [ReadContactsIdsRequest](#weebi-contact-service-ReadContactsIdsRequest)
  
    - [ContactService](#weebi-contact-service-ContactService)
  
- [ticket/ticket.proto](#ticket_ticket-proto)
    - [Counterfoil](#weebi-ticket-Counterfoil)
    - [ItemCartPb](#weebi-ticket-ItemCartPb)
    - [ProxyArticleWorthPb](#weebi-ticket-ProxyArticleWorthPb)
    - [TaxPb](#weebi-ticket-TaxPb)
    - [TicketCoverTotalPb](#weebi-ticket-TicketCoverTotalPb)
    - [TicketMongo](#weebi-ticket-TicketMongo)
    - [TicketMongo.AdditionalAttributesEntry](#weebi-ticket-TicketMongo-AdditionalAttributesEntry)
    - [TicketPb](#weebi-ticket-TicketPb)
    - [TicketSellTotalsPb](#weebi-ticket-TicketSellTotalsPb)
    - [TicketSpendTotalsPb](#weebi-ticket-TicketSpendTotalsPb)
  
    - [TicketPb.PaymentTypePb](#weebi-ticket-TicketPb-PaymentTypePb)
  
- [ticket/ticket_service.proto](#ticket_ticket_service-proto)
    - [DeleteAllTicketsRequest](#weebi-ticket-service-DeleteAllTicketsRequest)
    - [FindTicketRequest](#weebi-ticket-service-FindTicketRequest)
    - [ReadAllTicketsRequest](#weebi-ticket-service-ReadAllTicketsRequest)
    - [TicketRequest](#weebi-ticket-service-TicketRequest)
    - [TicketsRequest](#weebi-ticket-service-TicketsRequest)
    - [TicketsResponse](#weebi-ticket-service-TicketsResponse)
  
    - [TicketService](#weebi-ticket-service-TicketService)
  
- [ticket/ticket_type.proto](#ticket_ticket_type-proto)
    - [TicketTypePb](#weebi-ticket_type-TicketTypePb)
  
- [billing_service.proto](#billing_service-proto)
    - [AccountingYearPurchase](#weebi-billing-service-AccountingYearPurchase)
    - [BillingProduct](#weebi-billing-service-BillingProduct)
    - [BillingProduct.PawapayAmountsEntry](#weebi-billing-service-BillingProduct-PawapayAmountsEntry)
    - [CreateCheckoutSessionRequest](#weebi-billing-service-CreateCheckoutSessionRequest)
    - [CreateCheckoutSessionResponse](#weebi-billing-service-CreateCheckoutSessionResponse)
    - [CreateLicenseRequest](#weebi-billing-service-CreateLicenseRequest)
    - [CreateLicenseResponse](#weebi-billing-service-CreateLicenseResponse)
    - [CreatePawapayCheckoutRequest](#weebi-billing-service-CreatePawapayCheckoutRequest)
    - [CreatePawapayCheckoutResponse](#weebi-billing-service-CreatePawapayCheckoutResponse)
    - [DeleteLicenseRequest](#weebi-billing-service-DeleteLicenseRequest)
    - [FulfillFromPawapayCheckoutRequest](#weebi-billing-service-FulfillFromPawapayCheckoutRequest)
    - [FulfillFromStripeCheckoutSessionRequest](#weebi-billing-service-FulfillFromStripeCheckoutSessionRequest)
    - [FulfillLicenseFromPawapayRequest](#weebi-billing-service-FulfillLicenseFromPawapayRequest)
    - [FulfillLicenseFromStripeRequest](#weebi-billing-service-FulfillLicenseFromStripeRequest)
    - [GetReferralInfoResponse](#weebi-billing-service-GetReferralInfoResponse)
    - [ReadAccountingYearPurchasesResponse](#weebi-billing-service-ReadAccountingYearPurchasesResponse)
    - [ReadBillingProductsResponse](#weebi-billing-service-ReadBillingProductsResponse)
    - [ReadLicensesResponse](#weebi-billing-service-ReadLicensesResponse)
    - [RequestReferralPayoutResponse](#weebi-billing-service-RequestReferralPayoutResponse)
    - [UpdateLicenseRequest](#weebi-billing-service-UpdateLicenseRequest)
    - [UpdatePaymentCustomerIdRequest](#weebi-billing-service-UpdatePaymentCustomerIdRequest)
  
    - [BillingService](#weebi-billing-service-BillingService)
  
- [boutique.proto](#boutique-proto)
    - [BoutiqueMongo](#weebi-boutique-BoutiqueMongo)
    - [BoutiqueMongo.AdditionalAttributesEntry](#weebi-boutique-BoutiqueMongo-AdditionalAttributesEntry)
    - [BoutiquePb](#weebi-boutique-BoutiquePb)
    - [BusinessClassification](#weebi-boutique-BusinessClassification)
    - [BusinessRules](#weebi-boutique-BusinessRules)
    - [ClosedYearPb](#weebi-boutique-ClosedYearPb)
  
    - [CommerceTypePb](#weebi-boutique-CommerceTypePb)
  
- [btq_chain.proto](#btq_chain-proto)
    - [Chain](#weebi-chain-Chain)
    - [Chains](#weebi-chain-Chains)
  
- [device.proto](#device-proto)
    - [Device](#weebi-device-Device)
    - [Devices](#weebi-device-Devices)
    - [HardwareInfo](#weebi-device-HardwareInfo)
  
- [evaluation_service.proto](#evaluation_service-proto)
    - [BusinessDiagnostic](#weebi-evaluation-service-BusinessDiagnostic)
    - [BusinessDiagnostic.ClientExtrasEntry](#weebi-evaluation-service-BusinessDiagnostic-ClientExtrasEntry)
    - [MoneyAmount](#weebi-evaluation-service-MoneyAmount)
    - [PhoneContact](#weebi-evaluation-service-PhoneContact)
    - [RegistrationDetails](#weebi-evaluation-service-RegistrationDetails)
    - [SubmitEvaluationRequest](#weebi-evaluation-service-SubmitEvaluationRequest)
    - [SubmitEvaluationResponse](#weebi-evaluation-service-SubmitEvaluationResponse)
  
    - [CashSeparation](#weebi-evaluation-service-CashSeparation)
    - [CustomerCreditTracking](#weebi-evaluation-service-CustomerCreditTracking)
    - [LegalForm](#weebi-evaluation-service-LegalForm)
    - [RestockFrequency](#weebi-evaluation-service-RestockFrequency)
    - [ShopTenure](#weebi-evaluation-service-ShopTenure)
    - [SupplierCredit](#weebi-evaluation-service-SupplierCredit)
  
    - [EvaluationService](#weebi-evaluation-service-EvaluationService)
  
- [fence_service.proto](#fence_service-proto)
    - [Access](#weebi-fence-service-Access)
    - [ApproveDeviceRequest](#weebi-fence-service-ApproveDeviceRequest)
    - [BoutiqueRequest](#weebi-fence-service-BoutiqueRequest)
    - [BoutiqueResponse](#weebi-fence-service-BoutiqueResponse)
    - [ChainRequest](#weebi-fence-service-ChainRequest)
    - [CodeForPairingDevice](#weebi-fence-service-CodeForPairingDevice)
    - [CreateDeviceResponse](#weebi-fence-service-CreateDeviceResponse)
    - [CreateWebBridgeLinkRequest](#weebi-fence-service-CreateWebBridgeLinkRequest)
    - [CreateWebBridgeLinkResponse](#weebi-fence-service-CreateWebBridgeLinkResponse)
    - [Credentials](#weebi-fence-service-Credentials)
    - [DeleteChainRequest](#weebi-fence-service-DeleteChainRequest)
    - [DeleteDeviceRequest](#weebi-fence-service-DeleteDeviceRequest)
    - [DeviceCredentials](#weebi-fence-service-DeviceCredentials)
    - [ExchangeWebBridgeTokenRequest](#weebi-fence-service-ExchangeWebBridgeTokenRequest)
    - [HealthCheckWeebiResponse](#weebi-fence-service-HealthCheckWeebiResponse)
    - [IsADeviceInChainResponse](#weebi-fence-service-IsADeviceInChainResponse)
    - [MailAndEncyptedPassword](#weebi-fence-service-MailAndEncyptedPassword)
    - [MarkEmailVerifiedRequest](#weebi-fence-service-MarkEmailVerifiedRequest)
    - [PasswordResetConfirmRequest](#weebi-fence-service-PasswordResetConfirmRequest)
    - [PasswordResetRequest](#weebi-fence-service-PasswordResetRequest)
    - [PasswordUpdateRequest](#weebi-fence-service-PasswordUpdateRequest)
    - [PendingDeviceRequest](#weebi-fence-service-PendingDeviceRequest)
    - [ReadAllBoutiquesResponse](#weebi-fence-service-ReadAllBoutiquesResponse)
    - [ReadAllChainsResponse](#weebi-fence-service-ReadAllChainsResponse)
    - [ReadDeviceBtqRequest](#weebi-fence-service-ReadDeviceBtqRequest)
    - [ReadDevicesRequest](#weebi-fence-service-ReadDevicesRequest)
    - [ReadOneUserResponse](#weebi-fence-service-ReadOneUserResponse)
    - [RefreshToken](#weebi-fence-service-RefreshToken)
    - [ServiceVersions](#weebi-fence-service-ServiceVersions)
    - [SessionRequest](#weebi-fence-service-SessionRequest)
    - [Tokens](#weebi-fence-service-Tokens)
    - [UpdateDevicePasswordRequest](#weebi-fence-service-UpdateDevicePasswordRequest)
    - [UpdateSubscriberIdRequest](#weebi-fence-service-UpdateSubscriberIdRequest)
    - [UserId](#weebi-fence-service-UserId)
    - [UsersPublic](#weebi-fence-service-UsersPublic)
  
    - [FenceService](#weebi-fence-service-FenceService)
  
- [firm.proto](#firm-proto)
    - [CreateFirmRequest](#weebi-firm-CreateFirmRequest)
    - [CreateFirmResponse](#weebi-firm-CreateFirmResponse)
    - [Firm](#weebi-firm-Firm)
    - [Firm.ProviderCustomerIdsEntry](#weebi-firm-Firm-ProviderCustomerIdsEntry)
  
- [license.proto](#license-proto)
    - [License](#weebi-license-License)
    - [LicenseSeat](#weebi-license-LicenseSeat)
  
    - [LicensePlan](#weebi-license-LicensePlan)
    - [PaymentProvider](#weebi-license-PaymentProvider)
  
- [stats_service.proto](#stats_service-proto)
    - [FinancialChartRequest](#weebi-stats-service-FinancialChartRequest)
    - [FinancialChartResponse](#weebi-stats-service-FinancialChartResponse)
  
    - [ChartTimePeriod](#weebi-stats-service-ChartTimePeriod)
    - [FinancialChartMetric](#weebi-stats-service-FinancialChartMetric)
  
    - [StatsService](#weebi-stats-service-StatsService)
  
- [user.proto](#user-proto)
    - [PendingUserRequest](#weebi-user-PendingUserRequest)
    - [PendingUserRequest.OthersAttributesEntry](#weebi-user-PendingUserRequest-OthersAttributesEntry)
    - [PendingUserResponse](#weebi-user-PendingUserResponse)
    - [SignUpRequest](#weebi-user-SignUpRequest)
    - [SignUpResponse](#weebi-user-SignUpResponse)
    - [UserPrivate](#weebi-user-UserPrivate)
    - [UserPrivate.OthersAttributesEntry](#weebi-user-UserPrivate-OthersAttributesEntry)
    - [UserPublic](#weebi-user-UserPublic)
    - [UserPublic.OthersAttributesEntry](#weebi-user-UserPublic-OthersAttributesEntry)
  
- [user_permissions.proto](#user_permissions-proto)
    - [AccessFull](#weebi-user-permissions-AccessFull)
    - [AccessLimited](#weebi-user-permissions-AccessLimited)
    - [ArticleRights](#weebi-user-permissions-ArticleRights)
    - [BillingRights](#weebi-user-permissions-BillingRights)
    - [BoolRights](#weebi-user-permissions-BoolRights)
    - [BoutiqueIds](#weebi-user-permissions-BoutiqueIds)
    - [BoutiqueRights](#weebi-user-permissions-BoutiqueRights)
    - [ChainIds](#weebi-user-permissions-ChainIds)
    - [ChainRights](#weebi-user-permissions-ChainRights)
    - [ContactRights](#weebi-user-permissions-ContactRights)
    - [FirmRights](#weebi-user-permissions-FirmRights)
    - [TicketRights](#weebi-user-permissions-TicketRights)
    - [UserManagementRights](#weebi-user-permissions-UserManagementRights)
    - [UserPermissions](#weebi-user-permissions-UserPermissions)
  
    - [Right](#weebi-user-permissions-Right)
  
- [weebi_app_service.proto](#weebi_app_service-proto)
    - [AppMinVersionRequest](#weebi-weebi_app-service-AppMinVersionRequest)
    - [AppMinVersionResponse](#weebi-weebi_app-service-AppMinVersionResponse)
  
    - [WeebiAppService](#weebi-weebi_app-service-WeebiAppService)
  
- [Scalar Value Types](#scalar-value-types)



<a name="common_address-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## common/address.proto



<a name="weebi-common-address-Address"></a>

### Address



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| street | [string](#string) |  |  |
| code | [string](#string) |  |  |
| city | [string](#string) |  |  |
| country | [weebi.common.country.Country](#weebi-common-country-Country) |  |  |
| latitude | [double](#double) |  | optional |
| longitude | [double](#double) |  | optional |





 

 

 

 



<a name="common_chained_ids-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## common/chained_ids.proto



<a name="weebi-common-chained_ids-BoutiqueIndexAndDeviceIndex"></a>

### BoutiqueIndexAndDeviceIndex



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| boutiqueIndex | [int32](#int32) |  |  |
| deviceIndex | [int32](#int32) |  |  |






<a name="weebi-common-chained_ids-ChainIdAndboutiqueId"></a>

### ChainIdAndboutiqueId



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |
| boutiqueId | [string](#string) |  |  |





 

 

 

 



<a name="common_country-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## common/country.proto



<a name="weebi-common-country-Country"></a>

### Country



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| code2Letters | [string](#string) |  |  |
| namel10n | [string](#string) |  |  |





 

 

 

 



<a name="common_empty-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## common/empty.proto



<a name="weebi-common-empty-Empty"></a>

### Empty






 

 

 

 



<a name="common_g_common-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## common/g_common.proto
Copyright 2022 Google LLC

Licensed under the Apache License, Version 2.0 (the &#34;License&#34;);
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an &#34;AS IS&#34; BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.


<a name="google-retail-common-HealthCheckResponse"></a>

### HealthCheckResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| status | [HealthCheckResponse.ServingStatus](#google-retail-common-HealthCheckResponse-ServingStatus) |  |  |






<a name="google-retail-common-StatusResponse"></a>

### StatusResponse
A transfer object suitable for stream and non-stream error


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| timestamp | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  | google.protobuf.Timestamp |
| type | [StatusResponse.Type](#google-retail-common-StatusResponse-Type) |  |  |
| id | [string](#string) |  |  |
| message | [string](#string) |  | The original payload is used in the error response for clients that MUST implement a backoff / replay. This is consistent with Cloud SLOs google.protobuf.Struct payload = 5 [json_name = &#39;payload&#39;]; |





 


<a name="google-retail-common-HealthCheckResponse-ServingStatus"></a>

### HealthCheckResponse.ServingStatus


| Name | Number | Description |
| ---- | ------ | ----------- |
| UNKNOWN | 0 |  |
| SERVING | 1 |  |
| NOT_SERVING | 2 |  |
| SERVICE_UNKNOWN | 3 | Used only by the Watch method. |



<a name="google-retail-common-StatusResponse-Type"></a>

### StatusResponse.Type


| Name | Number | Description |
| ---- | ------ | ----------- |
| SUCCESS | 0 |  |
| ERROR | 1 |  |
| CREATED | 2 |  |
| UPDATED | 3 |  |
| DELETED | 4 |  |


 

 


<a name="google-retail-common-Status"></a>

### Status


| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| Get | [.weebi.common.empty.Empty](#weebi-common-empty-Empty) | [HealthCheckResponse](#google-retail-common-HealthCheckResponse) | Gets service status

{ option (google.api.http) = { get: &#34;/api/v1/status&#34; }; } |

 



<a name="common_g_timestamp-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## common/g_timestamp.proto



<a name="google-protobuf-Timestamp"></a>

### Timestamp
A Timestamp represents a point in time independent of any time zone or local
calendar, encoded as a count of seconds and fractions of seconds at
nanosecond resolution. The count is relative to an epoch at UTC midnight on
January 1, 1970, in the proleptic Gregorian calendar which extends the
Gregorian calendar backwards to year one.

All minutes are 60 seconds long. Leap seconds are &#34;smeared&#34; so that no leap
second table is needed for interpretation, using a [24-hour linear
smear](https://developers.google.com/time/smear).

The range is from 0001-01-01T00:00:00Z to 9999-12-31T23:59:59.999999999Z. By
restricting to that range, we ensure that we can convert to and from [RFC
3339](https://www.ietf.org/rfc/rfc3339.txt) date strings.

# Examples

Example 1: Compute Timestamp from POSIX `time()`.

    Timestamp timestamp;
    timestamp.set_seconds(time(NULL));
    timestamp.set_nanos(0);

Example 2: Compute Timestamp from POSIX `gettimeofday()`.

    struct timeval tv;
    gettimeofday(&amp;tv, NULL);

    Timestamp timestamp;
    timestamp.set_seconds(tv.tv_sec);
    timestamp.set_nanos(tv.tv_usec * 1000);

Example 3: Compute Timestamp from Win32 `GetSystemTimeAsFileTime()`.

    FILETIME ft;
    GetSystemTimeAsFileTime(&amp;ft);
    UINT64 ticks = (((UINT64)ft.dwHighDateTime) &lt;&lt; 32) | ft.dwLowDateTime;

    // A Windows tick is 100 nanoseconds. Windows epoch 1601-01-01T00:00:00Z
    // is 11644473600 seconds before Unix epoch 1970-01-01T00:00:00Z.
    Timestamp timestamp;
    timestamp.set_seconds((INT64) ((ticks / 10000000) - 11644473600LL));
    timestamp.set_nanos((INT32) ((ticks % 10000000) * 100));

Example 4: Compute Timestamp from Java `System.currentTimeMillis()`.

    long millis = System.currentTimeMillis();

    Timestamp timestamp = Timestamp.newBuilder().setSeconds(millis / 1000)
        .setNanos((int) ((millis % 1000) * 1000000)).build();

Example 5: Compute Timestamp from Java `Instant.now()`.

    Instant now = Instant.now();

    Timestamp timestamp =
        Timestamp.newBuilder().setSeconds(now.getEpochSecond())
            .setNanos(now.getNano()).build();

Example 6: Compute Timestamp from current time in Python.

    timestamp = Timestamp()
    timestamp.GetCurrentTime()

# JSON Mapping

In JSON format, the Timestamp type is encoded as a string in the
[RFC 3339](https://www.ietf.org/rfc/rfc3339.txt) format. That is, the
format is &#34;{year}-{month}-{day}T{hour}:{min}:{sec}[.{frac_sec}]Z&#34;
where {year} is always expressed using four digits while {month}, {day},
{hour}, {min}, and {sec} are zero-padded to two digits each. The fractional
seconds, which can go up to 9 digits (i.e. up to 1 nanosecond resolution),
are optional. The &#34;Z&#34; suffix indicates the timezone (&#34;UTC&#34;); the timezone
is required. A proto3 JSON serializer should always use UTC (as indicated by
&#34;Z&#34;) when printing the Timestamp type and a proto3 JSON parser should be
able to accept both UTC and other timezones (as indicated by an offset).

For example, &#34;2017-01-15T01:30:15.01Z&#34; encodes 15.01 seconds past
01:30 UTC on January 15, 2017.

In JavaScript, one can convert a Date object to this format using the
standard
[toISOString()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toISOString)
method. In Python, a standard `datetime.datetime` object can be converted
to this format using
[`strftime`](https://docs.python.org/2/library/time.html#time.strftime) with
the time format spec &#39;%Y-%m-%dT%H:%M:%S.%fZ&#39;. Likewise, in Java, one can use
the Joda Time&#39;s [`ISODateTimeFormat.dateTime()`](
http://joda-time.sourceforge.net/apidocs/org/joda/time/format/ISODateTimeFormat.html#dateTime()
) to obtain a formatter capable of generating timestamps in this format.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| seconds | [int64](#int64) |  | Represents seconds of UTC time since Unix epoch 1970-01-01T00:00:00Z. Must be from 0001-01-01T00:00:00Z to 9999-12-31T23:59:59Z inclusive. |
| nanos | [int32](#int32) |  | Non-negative fractions of a second at nanosecond resolution. Negative second values with fractions must still have non-negative nanos values that count forward in time. Must be from 0 to 999,999,999 inclusive. |





 

 

 

 



<a name="common_options-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## common/options.proto


 

 


<a name="common_options-proto-extensions"></a>

### File-level Extensions
| Extension | Type | Base | Number | Description |
| --------- | ---- | ---- | ------ | ----------- |
| formula | string | .google.protobuf.FieldOptions | 50001 | CEL expression that describes how to derive this field. Sibling fields within the same message are referenced by name. For sub-messages (e.g. TicketSellTotalsPb), parent-scope fields (promo, discountAmount, taxe, received, items, ticketType) are supplied by the TicketPb context at evaluation time. |

 

 



<a name="common_phone-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## common/phone.proto



<a name="weebi-common-phone-Phone"></a>

### Phone



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| countryCode | [int32](#int32) |  |  |
| number | [string](#string) |  |  |





 

 

 

 



<a name="article_article-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## article/article.proto



<a name="weebi-article-ArticleBasketOnTicketPb"></a>

### ArticleBasketOnTicketPb



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| calibreId | [int32](#int32) |  |  |
| id | [int32](#int32) |  |  |
| designation | [string](#string) |  |  |
| proxies | [ProxyArticlePb](#weebi-article-ProxyArticlePb) | repeated |  |
| discountAmount | [double](#double) |  |  |
| markupAmount | [double](#double) |  | no need to mention kind here, each items has a specific attribute |






<a name="weebi-article-ArticleBasketPb"></a>

### ArticleBasketPb
a basket of several articles,  a basket cannot contain other baskets


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| calibreId | [int32](#int32) |  |  |
| id | [int32](#int32) |  |  |
| designation | [string](#string) |  |  |
| kind | [ArticleKindPb](#weebi-article-ArticleKindPb) |  |  |
| status | [bool](#bool) |  |  |
| codeShortcut | [int32](#int32) |  | Integer technical code, distinct from barcodeEAN. |
| creationDate | [string](#string) |  |  |
| updateDate | [string](#string) |  |  |
| statusUpdateDate | [string](#string) |  |  |
| proxies | [ProxyArticlePb](#weebi-article-ProxyArticlePb) | repeated |  |
| discountAmount | [double](#double) |  |  |
| markupAmount | [double](#double) |  |  |
| doNotSellProxiesSeparately | [bool](#bool) |  |  |






<a name="weebi-article-ArticleId"></a>

### ArticleId



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| calibreId | [int32](#int32) |  |  |
| id | [int32](#int32) |  |  |






<a name="weebi-article-ArticleRetailOnTicketPb"></a>

### ArticleRetailOnTicketPb
default type of article shortened on ticket


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| calibreId | [int32](#int32) |  |  |
| id | [int32](#int32) |  |  |
| designation | [string](#string) |  |  |
| price | [double](#double) |  |  |
| cost | [double](#double) |  |  |
| unitsInOnePiece | [double](#double) |  |  |
| ohada_account_code | [string](#string) | optional | SYSCOHADA wallet sub-account when kind is eMoney (e.g. 5521).

no need to mention kind here, each items has a specific attribute |






<a name="weebi-article-ArticleRetailPb"></a>

### ArticleRetailPb
default type of article


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| calibreId | [int32](#int32) |  |  |
| id | [int32](#int32) |  |  |
| designation | [string](#string) |  |  |
| kind | [ArticleKindPb](#weebi-article-ArticleKindPb) |  |  |
| status | [bool](#bool) |  |  |
| codeShortcut | [int32](#int32) |  | Integer technical code, distinct from barcodeEAN. |
| creationDate | [string](#string) |  |  |
| updateDate | [string](#string) |  |  |
| statusUpdateDate | [string](#string) |  |  |
| price | [double](#double) |  |  |
| cost | [double](#double) |  |  |
| unitsInOnePiece | [double](#double) |  |  |
| barcodeEAN | [string](#string) |  |  |
| ohada_account_code | [string](#string) | optional | SYSCOHADA wallet sub-account (e.g. 5521 Orange Money, 5522 MTN). |






<a name="weebi-article-ArticleUncountableOnTicketPb"></a>

### ArticleUncountableOnTicketPb
article uncountable only has price and cost on ticket when it cas assigned


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| calibreId | [int32](#int32) |  |  |
| id | [int32](#int32) |  |  |
| designation | [string](#string) |  |  |
| price | [double](#double) |  |  |
| cost | [double](#double) |  | no need to mention kind here, each items has a specific attribute |






<a name="weebi-article-ArticleUncountablePb"></a>

### ArticleUncountablePb
article uncountable / out of catalog, exemple : electricity bill (-) or grant (&#43;)


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| calibreId | [int32](#int32) |  |  |
| id | [int32](#int32) |  |  |
| designation | [string](#string) |  |  |
| kind | [ArticleKindPb](#weebi-article-ArticleKindPb) |  |  |
| status | [bool](#bool) |  |  |
| codeShortcut | [int32](#int32) |  | Integer technical code, distinct from barcodeEAN. |
| creationDate | [string](#string) |  |  |
| updateDate | [string](#string) |  |  |
| statusUpdateDate | [string](#string) |  |  |
| price | [double](#double) |  |  |
| cost | [double](#double) |  |  |
| unitsInOnePiece | [double](#double) |  |  |
| barcodeEAN | [string](#string) |  |  |






<a name="weebi-article-CalibreMongo"></a>

### CalibreMongo



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| calibre | [CalibrePb](#weebi-article-CalibrePb) |  | faster object read |
| calibreId | [int32](#int32) |  | unique id |
| firmId | [string](#string) |  |  |
| chainId | [string](#string) |  |  |
| userId | [string](#string) |  |  |
| creationDate | [string](#string) |  |  |
| lastTouchTimestampUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| additional_attributes | [CalibreMongo.AdditionalAttributesEntry](#weebi-article-CalibreMongo-AdditionalAttributesEntry) | repeated |  |






<a name="weebi-article-CalibreMongo-AdditionalAttributesEntry"></a>

### CalibreMongo.AdditionalAttributesEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="weebi-article-CalibrePb"></a>

### CalibrePb
Wrapping articles, using Pb to differentiate from Calibre Dart in models weebi


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [int32](#int32) |  |  |
| creationDate | [string](#string) |  |  |
| updateDate | [string](#string) |  |  |
| statusUpdateDate | [string](#string) |  |  |
| status | [bool](#bool) |  |  |
| title | [string](#string) |  |  |
| stockUnit | [CalibrePb.StockUnit](#weebi-article-CalibrePb-StockUnit) |  |  |
| kind | [ArticleKindPb](#weebi-article-ArticleKindPb) |  |  |
| articlesRetail | [ArticleRetailPb](#weebi-article-ArticleRetailPb) | repeated |  |
| articlesBasket | [ArticleBasketPb](#weebi-article-ArticleBasketPb) | repeated |  |
| articlesUncountable | [ArticleUncountablePb](#weebi-article-ArticleUncountablePb) | repeated |  |






<a name="weebi-article-ProxyArticlePb"></a>

### ProxyArticlePb
each article included in the ArticleBasket is referenced using the proxy


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| calibreId | [int32](#int32) |  |  |
| articleId | [int32](#int32) |  |  |
| id | [int32](#int32) |  |  |
| status | [bool](#bool) |  |  |
| proxyCalibreId | [int32](#int32) |  |  |
| proxyArticleId | [int32](#int32) |  |  |
| minimumUnitPerBasket | [double](#double) |  |  |
| articleWeight | [double](#double) |  |  |





 


<a name="weebi-article-ArticleKindPb"></a>

### ArticleKindPb


| Name | Number | Description |
| ---- | ------ | ----------- |
| unknown | 0 |  |
| retail | 1 |  |
| basket | 2 |  |
| uncountable | 3 |  |
| eMoney | 4 |  |



<a name="weebi-article-CalibrePb-StockUnit"></a>

### CalibrePb.StockUnit


| Name | Number | Description |
| ---- | ------ | ----------- |
| unknown | 0 |  |
| centiliter | 1 |  |
| centimeter | 2 |  |
| gram | 3 |  |
| kilogram | 4 |  |
| liter | 5 |  |
| meter | 6 |  |
| unit | 7 |  |


 

 

 



<a name="article_article_service-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## article/article_service.proto



<a name="weebi-article-service-CalibreRequest"></a>

### CalibreRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  | below in case mutiple chains, permission check will still be applied to verify |
| calibre | [weebi.article.CalibrePb](#weebi-article-CalibrePb) |  |  |






<a name="weebi-article-service-CalibresIdsResponse"></a>

### CalibresIdsResponse
include all ids so that offline device can delete objects removed by another user/device


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ids | [int32](#int32) | repeated |  |






<a name="weebi-article-service-CalibresRequest"></a>

### CalibresRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  | below in case mutiple chains, permission check will still be applied to verify |
| calibres | [weebi.article.CalibrePb](#weebi-article-CalibrePb) | repeated |  |






<a name="weebi-article-service-CalibresResponse"></a>

### CalibresResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| calibres | [weebi.article.CalibrePb](#weebi-article-CalibrePb) | repeated |  |
| total | [int32](#int32) |  |  |
| offset | [int32](#int32) |  |  |
| hasMore | [bool](#bool) |  |  |
| batchSize | [int32](#int32) |  |  |






<a name="weebi-article-service-CategoriesResponse"></a>

### CategoriesResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| categories | [weebi.category.CategoryPb](#weebi-category-CategoryPb) | repeated |  |






<a name="weebi-article-service-CategoryRequest"></a>

### CategoryRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  | below in case mutiple chains, permission check will still be applied to verify |
| category | [weebi.category.CategoryPb](#weebi-category-CategoryPb) |  |  |






<a name="weebi-article-service-DeleteAllRequest"></a>

### DeleteAllRequest
chain-scoped wipe (calibres, categories, or photos)


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |






<a name="weebi-article-service-FindCategoryRequest"></a>

### FindCategoryRequest
categories


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |
| title | [string](#string) |  |  |






<a name="weebi-article-service-FindPhotoRequest"></a>

### FindPhotoRequest
Photos


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |
| calibreId | [string](#string) |  |  |
| id | [string](#string) |  |  |






<a name="weebi-article-service-PhotoRequest"></a>

### PhotoRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |
| photo | [weebi.photo.ArticlePhotoPb](#weebi-photo-ArticlePhotoPb) |  |  |






<a name="weebi-article-service-PhotosRequest"></a>

### PhotosRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |
| photos | [weebi.photo.ArticlePhotoPb](#weebi-photo-ArticlePhotoPb) | repeated |  |






<a name="weebi-article-service-PhotosResponse"></a>

### PhotosResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| photos | [weebi.photo.ArticlePhotoPb](#weebi-photo-ArticlePhotoPb) | repeated |  |
| total | [int32](#int32) |  |  |
| offset | [int32](#int32) |  |  |
| hasMore | [bool](#bool) |  | More photos available? |
| batchSize | [int32](#int32) |  |  |






<a name="weebi-article-service-ReadAllRequest"></a>

### ReadAllRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |
| lastFetchTimestampUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  | optional used for weebi_app device back online |
| offset | [int32](#int32) |  | Portal pagination. limit == 0 means full dump (weebi_app sync). |
| limit | [int32](#int32) |  |  |
| query | [string](#string) |  | Case-insensitive match on title, designation, barcodeEAN. |
| statusFilter | [int32](#int32) |  | 0 = all, 1 = active only, 2 = inactive only |






<a name="weebi-article-service-ReadCalibreRequest"></a>

### ReadCalibreRequest
A Calibre includes Articles


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |
| title | [string](#string) |  |  |
| calibreId | [int32](#int32) |  |  |






<a name="weebi-article-service-ReadCategoriesRequest"></a>

### ReadCategoriesRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |






<a name="weebi-article-service-ReadIdsRequest"></a>

### ReadIdsRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |






<a name="weebi-article-service-ReadPhotosRequest"></a>

### ReadPhotosRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |
| lastFetchTimestampUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| offset | [int32](#int32) |  | Starting position (default 0) |
| limit | [int32](#int32) |  | Batch size (default 100) |





 

 

 


<a name="weebi-article-service-ArticleService"></a>

### ArticleService
articles are contained in calibres
/ we keep article as the service name for clarity
/ but the list of objects are Calibres and we use calibreId

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| createOne | [CalibreRequest](#weebi-article-service-CalibreRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |
| createMany | [CalibresRequest](#weebi-article-service-CalibresRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |
| readOne | [ReadCalibreRequest](#weebi-article-service-ReadCalibreRequest) | [.weebi.article.CalibrePb](#weebi-article-CalibrePb) |  |
| readAll | [ReadAllRequest](#weebi-article-service-ReadAllRequest) | [CalibresResponse](#weebi-article-service-CalibresResponse) | use [lastFetchTimestampUTC] to only read the latest changes since last fetch |
| readAllIds | [ReadIdsRequest](#weebi-article-service-ReadIdsRequest) | [CalibresIdsResponse](#weebi-article-service-CalibresIdsResponse) |  |
| updateOne | [CalibreRequest](#weebi-article-service-CalibreRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | update == upsert (replaceOne upsert) |
| deleteOne | [CalibreRequest](#weebi-article-service-CalibreRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | hard delete |
| deleteAll | [DeleteAllRequest](#weebi-article-service-DeleteAllRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | hard delete all calibres on the chain (not an id list) |
| createOneCategory | [CategoryRequest](#weebi-article-service-CategoryRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | category / |
| readOneCategory | [FindCategoryRequest](#weebi-article-service-FindCategoryRequest) | [.weebi.category.CategoryPb](#weebi-category-CategoryPb) |  |
| readAllCategories | [ReadCategoriesRequest](#weebi-article-service-ReadCategoriesRequest) | [CategoriesResponse](#weebi-article-service-CategoriesResponse) |  |
| updateOneCategory | [CategoryRequest](#weebi-article-service-CategoryRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | upsert works with replaceOne upsert true |
| deleteOneCategory | [CategoryRequest](#weebi-article-service-CategoryRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |
| deleteAllCategories | [DeleteAllRequest](#weebi-article-service-DeleteAllRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | hard delete all categories on the chain |
| createOnePhoto | [PhotoRequest](#weebi-article-service-PhotoRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | photo / |
| createManyPhotos | [PhotosRequest](#weebi-article-service-PhotosRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |
| readOnePhoto | [FindPhotoRequest](#weebi-article-service-FindPhotoRequest) | [.weebi.photo.ArticlePhotoPb](#weebi-photo-ArticlePhotoPb) |  |
| readAllPhotos | [ReadPhotosRequest](#weebi-article-service-ReadPhotosRequest) | [PhotosResponse](#weebi-article-service-PhotosResponse) | use [lastFetchTimestampUTC] to only read the latest changes since last fetch |
| updateOnePhoto | [PhotoRequest](#weebi-article-service-PhotoRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | upsert |
| deleteOnePhoto | [PhotoRequest](#weebi-article-service-PhotoRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |
| deleteAllPhotos | [DeleteAllRequest](#weebi-article-service-DeleteAllRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | hard delete all photos on the chain |

 



<a name="article_category-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## article/category.proto



<a name="weebi-category-CategoryMongo"></a>

### CategoryMongo



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| firmId | [string](#string) |  | faster object read |
| chainId | [string](#string) |  |  |
| userId | [string](#string) |  |  |
| title | [string](#string) |  |  |
| category | [CategoryPb](#weebi-category-CategoryPb) |  |  |
| lastTouchTimestampUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |






<a name="weebi-category-CategoryPb"></a>

### CategoryPb



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| calibresIds | [uint32](#uint32) | repeated |  |
| title | [string](#string) |  |  |
| color | [uint64](#uint64) |  |  |
| creationDate | [string](#string) |  |  |
| updateDate | [string](#string) |  |  |





 

 

 

 



<a name="article_photo-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## article/photo.proto



<a name="weebi-photo-ArticlePhotoMongo"></a>

### ArticlePhotoMongo



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| firmId | [string](#string) |  |  |
| chainId | [string](#string) |  |  |
| userId | [string](#string) |  |  |
| calibreId | [int32](#int32) |  |  |
| photo | [ArticlePhotoPb](#weebi-photo-ArticlePhotoPb) |  |  |
| lastTouchTimestampUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |






<a name="weebi-photo-ArticlePhotoPb"></a>

### ArticlePhotoPb



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| calibreId | [int32](#int32) |  |  |
| id | [int32](#int32) |  |  |
| data | [bytes](#bytes) |  |  |
| extension | [ArticlePhotoPb.ExtensionPb](#weebi-photo-ArticlePhotoPb-ExtensionPb) |  |  |





 


<a name="weebi-photo-ArticlePhotoPb-ExtensionPb"></a>

### ArticlePhotoPb.ExtensionPb


| Name | Number | Description |
| ---- | ------ | ----------- |
| unknown | 0 |  |
| png | 1 |  |
| jpeg | 2 |  |


 

 

 



<a name="contact_contact-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## contact/contact.proto



<a name="weebi-contact-ContactMongo"></a>

### ContactMongo
contactId is unique


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| contact | [ContactPb](#weebi-contact-ContactPb) |  |  |
| contactId | [int32](#int32) |  | unique id |
| userId | [string](#string) |  |  |
| firmId | [string](#string) |  |  |
| chainId | [string](#string) |  |  |
| creationDate | [string](#string) |  |  |
| lastTouchTimestampUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| additional_attributes | [ContactMongo.AdditionalAttributesEntry](#weebi-contact-ContactMongo-AdditionalAttributesEntry) | repeated |  |






<a name="weebi-contact-ContactMongo-AdditionalAttributesEntry"></a>

### ContactMongo.AdditionalAttributesEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="weebi-contact-ContactPb"></a>

### ContactPb



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [int32](#int32) |  |  |
| creationDate | [string](#string) |  |  |
| updateDate | [string](#string) |  |  |
| statusUpdateDate | [string](#string) |  |  |
| status | [bool](#bool) |  |  |
| firstName | [string](#string) |  |  |
| lastName | [string](#string) |  |  |
| mail | [string](#string) |  |  |
| phone | [weebi.common.phone.Phone](#weebi-common-phone-Phone) |  |  |
| addressFull | [weebi.common.address.Address](#weebi-common-address-Address) |  |  |
| overdraft | [int64](#int64) |  | legacy intt32 might be an issue |
| tags | [string](#string) | repeated |  |
| isClient | [bool](#bool) |  |  |
| isSupplier | [bool](#bool) |  |  |
| othersAttributes | [ContactPb.OthersAttributesEntry](#weebi-contact-ContactPb-OthersAttributesEntry) | repeated |  |






<a name="weebi-contact-ContactPb-OthersAttributesEntry"></a>

### ContactPb.OthersAttributesEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |





 

 

 

 



<a name="contact_contact_service-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## contact/contact_service.proto



<a name="weebi-contact-service-ContactRequest"></a>

### ContactRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |
| contact | [weebi.contact.ContactPb](#weebi-contact-ContactPb) |  |  |






<a name="weebi-contact-service-ContactsIdsResponse"></a>

### ContactsIdsResponse
include all ids so that offline device can delete objects removed by another user/device


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ids | [int32](#int32) | repeated |  |






<a name="weebi-contact-service-ContactsRequest"></a>

### ContactsRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |
| contacts | [weebi.contact.ContactPb](#weebi-contact-ContactPb) | repeated |  |






<a name="weebi-contact-service-ContactsResponse"></a>

### ContactsResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| contacts | [weebi.contact.ContactPb](#weebi-contact-ContactPb) | repeated |  |
| total | [int32](#int32) |  |  |
| offset | [int32](#int32) |  |  |
| hasMore | [bool](#bool) |  |  |
| batchSize | [int32](#int32) |  |  |






<a name="weebi-contact-service-DeleteAllContactsRequest"></a>

### DeleteAllContactsRequest
chain-scoped wipe


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |






<a name="weebi-contact-service-ReadAllContactsRequest"></a>

### ReadAllContactsRequest
optional used for weebi_app device back online


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |
| lastFetchTimestampUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  | optional used for weebi_app device back online |
| offset | [int32](#int32) |  | Portal pagination. limit == 0 means full dump (weebi_app sync). |
| limit | [int32](#int32) |  |  |
| query | [string](#string) |  | Case-insensitive match on firstName, lastName, mail, phone.number. |
| statusFilter | [int32](#int32) |  | 0 = all, 1 = active only, 2 = inactive only |






<a name="weebi-contact-service-ReadContactRequest"></a>

### ReadContactRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| contactChainId | [string](#string) |  | string firmId = 1 [json_name = &#39;firmId&#39;]; // deduced from bearer token |
| contactId | [int32](#int32) |  |  |
| firstName | [string](#string) |  | optional |
| lastName | [string](#string) |  | optional |
| mail | [string](#string) |  | optional |
| phone | [weebi.common.phone.Phone](#weebi-common-phone-Phone) |  | optional |
| address | [weebi.common.address.Address](#weebi-common-address-Address) |  | optional

will add contact created by userId someday until them below is confusing string contactUserId = 2 [json_name = &#39;contactUserId&#39;]; |






<a name="weebi-contact-service-ReadContactsIdsRequest"></a>

### ReadContactsIdsRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |





 

 

 


<a name="weebi-contact-service-ContactService"></a>

### ContactService


| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| createOne | [ContactRequest](#weebi-contact-service-ContactRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |
| createMany | [ContactsRequest](#weebi-contact-service-ContactsRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |
| readOne | [ReadContactRequest](#weebi-contact-service-ReadContactRequest) | [.weebi.contact.ContactPb](#weebi-contact-ContactPb) | use [lastFetchTimestampUTC] to only read the latest changes since last fetch |
| readAll | [ReadAllContactsRequest](#weebi-contact-service-ReadAllContactsRequest) | [ContactsResponse](#weebi-contact-service-ContactsResponse) |  |
| readAllIds | [ReadContactsIdsRequest](#weebi-contact-service-ReadContactsIdsRequest) | [ContactsIdsResponse](#weebi-contact-service-ContactsIdsResponse) |  |
| updateOne | [ContactRequest](#weebi-contact-service-ContactRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | == upsert |
| deleteOne | [ContactRequest](#weebi-contact-service-ContactRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | hard delete |
| deleteAll | [DeleteAllContactsRequest](#weebi-contact-service-DeleteAllContactsRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | hard delete all contacts on the chain (not an id list) |

 



<a name="ticket_ticket-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## ticket/ticket.proto



<a name="weebi-ticket-Counterfoil"></a>

### Counterfoil



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| firmId | [string](#string) |  |  |
| firmName | [string](#string) |  |  |
| chainId | [string](#string) |  |  |
| chainName | [string](#string) |  |  |
| deviceId | [string](#string) |  |  |
| deviceName | [string](#string) |  |  |
| boutiqueId | [string](#string) |  |  |
| boutiqueName | [string](#string) |  |  |
| userId | [string](#string) |  | userId is the user who synced the ticket, not necessarily the one who created it |
| userName | [string](#string) |  |  |






<a name="weebi-ticket-ItemCartPb"></a>

### ItemCartPb



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| articleRetail | [weebi.article.ArticleRetailOnTicketPb](#weebi-article-ArticleRetailOnTicketPb) |  |  |
| articleBasket | [weebi.article.ArticleBasketOnTicketPb](#weebi-article-ArticleBasketOnTicketPb) |  |  |
| articleUncountable | [weebi.article.ArticleUncountableOnTicketPb](#weebi-article-ArticleUncountableOnTicketPb) |  |  |
| quantity | [double](#double) |  |  |
| proxies_worth | [ProxyArticleWorthPb](#weebi-ticket-ProxyArticleWorthPb) | repeated |  |
| inventoryAbsoluteQt | [double](#double) |  |  |
| total_price | [double](#double) |  | client_computed quantity × articlePrice, where articlePrice resolves as: retail → articleRetail.price uncountable → articleUncountable.price (quantity is always 1) basket → sum(round(p.price × p.minimumUnitPerBasket) for p in proxies_worth) − articleBasket.discountAmount &#43; articleBasket.markupAmount |
| total_cost | [double](#double) |  | client_computed quantity × articleCost, where articleCost resolves as: retail → articleRetail.cost uncountable → articleUncountable.cost (quantity is always 1) basket → sum(round(p.cost × p.minimumUnitPerBasket) for p in proxies_worth) (no discount or markup on the cost side — purchase) |






<a name="weebi-ticket-ProxyArticleWorthPb"></a>

### ProxyArticleWorthPb



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| calibreId | [int32](#int32) |  |  |
| articleId | [int32](#int32) |  |  |
| id | [int32](#int32) |  |  |
| status | [bool](#bool) |  |  |
| proxyCalibreId | [int32](#int32) |  |  |
| proxyArticleId | [int32](#int32) |  |  |
| minimumUnitPerBasket | [double](#double) |  |  |
| articleWeight | [double](#double) |  |  |
| price | [double](#double) |  |  |
| cost | [double](#double) |  |  |






<a name="weebi-ticket-TaxPb"></a>

### TaxPb



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [string](#string) |  |  |
| name | [string](#string) |  |  |
| percentage | [double](#double) |  |  |






<a name="weebi-ticket-TicketCoverTotalPb"></a>

### TicketCoverTotalPb
Cover totals — set when ticketType is sellCovered, spendCovered, or rebalance.
No item computation: total equals the received amount.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| total | [double](#double) |  |  |






<a name="weebi-ticket-TicketMongo"></a>

### TicketMongo
ticketNonUniqueId is to be combined with userId
/ local ids can lead to duplicates as each sellers from its own device can create contact


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ticket | [TicketPb](#weebi-ticket-TicketPb) |  |  |
| nonUniqueId | [int32](#int32) |  |  |
| userId | [string](#string) |  |  |
| boutiqueId | [string](#string) |  |  |
| firmId | [string](#string) |  |  |
| chainId | [string](#string) |  |  |
| creationDate | [string](#string) |  |  |
| lastTouchTimestampUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| isDeleted | [bool](#bool) |  |  |
| contactId | [int32](#int32) |  |  |
| additional_attributes | [TicketMongo.AdditionalAttributesEntry](#weebi-ticket-TicketMongo-AdditionalAttributesEntry) | repeated |  |






<a name="weebi-ticket-TicketMongo-AdditionalAttributesEntry"></a>

### TicketMongo.AdditionalAttributesEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="weebi-ticket-TicketPb"></a>

### TicketPb



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| nonUniqueId | [int32](#int32) |  |  |
| counterfoil | [Counterfoil](#weebi-ticket-Counterfoil) |  | different from article and contact a ticket must include a firm/chain/boutique/user the server will check they fit the permissions |
| date | [string](#string) |  | when the ticket should be taken into account accountingly speaking |
| statusUpdateDate | [string](#string) |  |  |
| status | [bool](#bool) |  |  |
| items | [ItemCartPb](#weebi-ticket-ItemCartPb) | repeated |  |
| ticketType | [weebi.ticket_type.TicketTypePb](#weebi-ticket_type-TicketTypePb) |  |  |
| paymentType | [TicketPb.PaymentTypePb](#weebi-ticket-TicketPb-PaymentTypePb) |  |  |
| contactId | [int32](#int32) |  |  |
| taxe | [TaxPb](#weebi-ticket-TaxPb) |  |  |
| promo | [double](#double) |  |  |
| received | [double](#double) |  |  |
| discountAmount | [double](#double) |  |  |
| comment | [string](#string) |  |  |
| creationDate | [string](#string) |  | when the ticket was created |
| contactFirstName | [string](#string) |  | complementary contact fields that need to be stored on ticket in case contacts change |
| contactLastName | [string](#string) |  |  |
| contactPhone | [string](#string) |  |  |
| contactMail | [string](#string) |  |  |
| currency | [string](#string) | optional |  |
| snapshot_secondary_currency | [string](#string) | optional | ISO 4217 secondary currency (e.g. USD) shown at sale time alongside local amounts. Empty = no snapshot. |
| snapshot_local_per_secondary | [double](#double) | optional | Units of local (boutique) currency for one unit of snapshot_secondary_currency (e.g. 2800 means 1 USD = 2800 CDF). |
| sell_totals | [TicketSellTotalsPb](#weebi-ticket-TicketSellTotalsPb) |  |  |
| spend_totals | [TicketSpendTotalsPb](#weebi-ticket-TicketSpendTotalsPb) |  |  |
| cover_totals | [TicketCoverTotalPb](#weebi-ticket-TicketCoverTotalPb) |  |  |
| replaced_ticket_id | [string](#string) | optional |  |
| ohada_account_code | [string](#string) | optional | SYSCOHADA account code for hors-catalogue sell/spend (owner-classified). |
| treasury_from | [string](#string) | optional | SMT treasury pocket leaving (571 / 521 / 554) for ticketType rebalance. |
| treasury_to | [string](#string) | optional | SMT treasury pocket receiving (571 / 521 / 554) for ticketType rebalance. |
| payment_account_code | [string](#string) | optional | Specific wallet SYSCOHADA code when paymentType is mobileMoney (e.g. 5521). |






<a name="weebi-ticket-TicketSellTotalsPb"></a>

### TicketSellTotalsPb
Sell totals — set when ticketType is sell or sellDeferred.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| items_only | [double](#double) |  |  |
| promo_val | [double](#double) |  |  |
| markdowns_val | [double](#double) |  | promo_val &#43; discountAmount |
| markdowns_included_tax_excluded | [double](#double) |  | items_only minus all markdowns, before taxes |
| taxes_value | [double](#double) |  |  |
| markdowns_and_tax_included | [double](#double) |  |  |
| change | [double](#double) |  | received − markdowns_and_tax_included; 0 when sellDeferred |






<a name="weebi-ticket-TicketSpendTotalsPb"></a>

### TicketSpendTotalsPb
Spend totals — set when ticketType is spend or spendDeferred.
Same computation chain as TicketSellTotalsPb but items_only sums total_cost.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| items_only | [double](#double) |  |  |
| promo_val | [double](#double) |  |  |
| markdowns_val | [double](#double) |  |  |
| markdowns_included_tax_excluded | [double](#double) |  |  |
| taxes_value | [double](#double) |  |  |
| markdowns_and_tax_included | [double](#double) |  |  |
| change | [double](#double) |  | received − markdowns_and_tax_included; 0 when spendDeferred |





 


<a name="weebi-ticket-TicketPb-PaymentTypePb"></a>

### TicketPb.PaymentTypePb


| Name | Number | Description |
| ---- | ------ | ----------- |
| unknown | 0 |  |
| cash | 1 |  |
| nope | 2 |  |
| mobileMoney | 3 |  |
| cheque | 4 |  |
| creditCard | 5 |  |
| goods | 6 |  |


 

 

 



<a name="ticket_ticket_service-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## ticket/ticket_service.proto



<a name="weebi-ticket-service-DeleteAllTicketsRequest"></a>

### DeleteAllTicketsRequest
boutique-scoped soft wipe


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |
| boutiqueId | [string](#string) |  |  |






<a name="weebi-ticket-service-FindTicketRequest"></a>

### FindTicketRequest
consider adding isDeleted param


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ticketChainId | [string](#string) |  | mandatory |
| ticketBoutiqueId | [string](#string) |  | mandatory |
| creationDate | [string](#string) |  |  |
| ticketUserId | [string](#string) |  |  |
| nonUniqueId | [int32](#int32) |  |  |






<a name="weebi-ticket-service-ReadAllTicketsRequest"></a>

### ReadAllTicketsRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |
| boutiqueId | [string](#string) |  |  |
| lastFetchTimestampUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  | optional used for weebi_app device back online |
| isDeleted | [bool](#bool) |  | optional used for weebi_app device to remove deleted tickets |
| offset | [int32](#int32) |  | Portal pagination. limit == 0 means full dump (weebi_app sync). |
| limit | [int32](#int32) |  |  |
| query | [string](#string) |  | Case-insensitive match on comment, contact, user, item designation. |
| statusFilter | [int32](#int32) |  | 0 = all, 1 = active only, 2 = inactive only |






<a name="weebi-ticket-service-TicketRequest"></a>

### TicketRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ticket | [weebi.ticket.TicketPb](#weebi-ticket-TicketPb) |  |  |






<a name="weebi-ticket-service-TicketsRequest"></a>

### TicketsRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| tickets | [weebi.ticket.TicketPb](#weebi-ticket-TicketPb) | repeated |  |






<a name="weebi-ticket-service-TicketsResponse"></a>

### TicketsResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| tickets | [weebi.ticket.TicketPb](#weebi-ticket-TicketPb) | repeated |  |
| total | [int32](#int32) |  |  |
| offset | [int32](#int32) |  |  |
| hasMore | [bool](#bool) |  |  |
| batchSize | [int32](#int32) |  |  |





 

 

 


<a name="weebi-ticket-service-TicketService"></a>

### TicketService


| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| readAll | [ReadAllTicketsRequest](#weebi-ticket-service-ReadAllTicketsRequest) | [TicketsResponse](#weebi-ticket-service-TicketsResponse) | use [lastFetchTimestampUTC] to only read the latest changes since last fetch. / Portal pagination: set [limit] &gt; 0. limit == 0 means full dump (weebi_app sync). |
| readOne | [FindTicketRequest](#weebi-ticket-service-FindTicketRequest) | [.weebi.ticket.TicketPb](#weebi-ticket-TicketPb) |  |
| createOne | [TicketRequest](#weebi-ticket-service-TicketRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |
| createMany | [TicketsRequest](#weebi-ticket-service-TicketsRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |
| updateStatusOne | [TicketRequest](#weebi-ticket-service-TicketRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |
| deleteOne | [TicketRequest](#weebi-ticket-service-TicketRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | soft delete |
| deleteAll | [DeleteAllTicketsRequest](#weebi-ticket-service-DeleteAllTicketsRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | boutique-scoped soft delete (not an id list; never hard-deletes) |

 



<a name="ticket_ticket_type-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## ticket/ticket_type.proto


 


<a name="weebi-ticket_type-TicketTypePb"></a>

### TicketTypePb


| Name | Number | Description |
| ---- | ------ | ----------- |
| unknown | 0 |  |
| sell | 1 |  |
| sellDeferred | 2 |  |
| sellCovered | 3 |  |
| spend | 4 |  |
| spendDeferred | 5 |  |
| spendCovered | 6 |  |
| stockIn | 7 |  |
| stockOut | 8 |  |
| inventory | 9 |  |
| rebalance | 10 |  |
| inventoryClosingValue | 11 |  |


 

 

 



<a name="billing_service-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## billing_service.proto



<a name="weebi-billing-service-AccountingYearPurchase"></a>

### AccountingYearPurchase
One punctual SYSCOHADA fiscal-year purchase (not a subscription).


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| year | [int32](#int32) |  |  |
| stripeCheckoutSessionId | [string](#string) |  |  |
| stripePriceId | [string](#string) |  |  |
| paidAtUTC | [string](#string) |  |  |
| amountCents | [int32](#int32) |  |  |
| currency | [string](#string) |  |  |
| pawapayCheckoutId | [string](#string) |  | Set when paid via PawaPay (mutually exclusive with stripeCheckoutSessionId in practice). |
| paymentProvider | [weebi.license.PaymentProvider](#weebi-license-PaymentProvider) |  | Which provider processed this purchase. |






<a name="weebi-billing-service-BillingProduct"></a>

### BillingProduct
Billing product (license plan). Stored in billing_products collection.
/ Single source of truth for price mapping; replaces STRIPE_PRICE_* and STRIPE_PRODUCT_* env vars.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| productId | [string](#string) |  | e.g. &#34;entreprise&#34;, &#34;premium&#34; |
| licensePlan | [weebi.license.LicensePlan](#weebi-license-LicensePlan) |  |  |
| maxUsers | [int32](#int32) |  |  |
| amountCents | [int32](#int32) |  |  |
| currency | [string](#string) |  |  |
| stripeProductId | [string](#string) |  |  |
| stripePriceId | [string](#string) |  | Used for checkout and webhook |
| pawapayProductId | [string](#string) |  | Optional internal SKU / label for PawaPay; amounts are sent explicitly (no Stripe-like Price IDs). |
| creationDateUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| updateDateUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| deletionDateUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| isDeleted | [bool](#bool) |  |  |
| pawapayAmounts | [BillingProduct.PawapayAmountsEntry](#weebi-billing-service-BillingProduct-PawapayAmountsEntry) | repeated | Fixed PawaPay list prices by ISO 4217 (minor units): e.g. XOF→9900, CDF→39900. / Source of truth for mobile-money checkout (not derived from EUR amountCents). |






<a name="weebi-billing-service-BillingProduct-PawapayAmountsEntry"></a>

### BillingProduct.PawapayAmountsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [int32](#int32) |  |  |






<a name="weebi-billing-service-CreateCheckoutSessionRequest"></a>

### CreateCheckoutSessionRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| priceId | [string](#string) |  | Stripe Price ID (from billing_products collection, e.g. readBillingProducts). |
| successUrl | [string](#string) |  | URL to redirect after successful payment. May include {CHECKOUT_SESSION_ID}. |
| cancelUrl | [string](#string) |  | URL to redirect if customer cancels. |
| referralCode | [string](#string) |  | Optional referral code to apply. |
| creditAppliedCents | [int32](#int32) |  | Optional credit (cents) to apply. Deducted from firm balance. |
| legalTermsVersionDate | [string](#string) |  | CGV / terms version the buyer accepted before checkout (YYYY-MM-DD, one revision per day). |
| fiscalYear | [int32](#int32) |  | Fiscal/calendar year for punctual SYSCOHADA purchases (required when price is syscohada). |






<a name="weebi-billing-service-CreateCheckoutSessionResponse"></a>

### CreateCheckoutSessionResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| checkoutUrl | [string](#string) |  | Redirect customer here |






<a name="weebi-billing-service-CreateLicenseRequest"></a>

### CreateLicenseRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| license | [weebi.license.License](#weebi-license-License) |  |  |
| referralCode | [string](#string) |  | Referral code used by the buyer (e.g. from shopkeeper who referred them). |
| creditAppliedCents | [int32](#int32) |  | Amount of referral credit (cents) to apply. Deducted from buyer&#39;s firm balance. |






<a name="weebi-billing-service-CreateLicenseResponse"></a>

### CreateLicenseResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| statusResponse | [google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |  |
| license | [weebi.license.License](#weebi-license-License) |  |  |






<a name="weebi-billing-service-CreatePawapayCheckoutRequest"></a>

### CreatePawapayCheckoutRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| productId | [string](#string) |  | Weebi product id from billing_products (e.g. &#34;premium&#34;, &#34;syscohada&#34;). Not a Stripe priceId. |
| returnUrl | [string](#string) |  | URL the customer is returned to after the hosted payment page (PawaPay returnUrl). |
| referralCode | [string](#string) |  | Optional referral code to apply. |
| creditAppliedCents | [int32](#int32) |  | Optional credit (cents) to apply. Deducted from firm balance. |
| legalTermsVersionDate | [string](#string) |  | CGV / terms version the buyer accepted before checkout (YYYY-MM-DD). |
| fiscalYear | [int32](#int32) |  | Fiscal/calendar year for punctual SYSCOHADA purchases (required when productId is syscohada). |






<a name="weebi-billing-service-CreatePawapayCheckoutResponse"></a>

### CreatePawapayCheckoutResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| checkoutId | [string](#string) |  | UUIDv4 checkout id (also used as licenseId suffix: lic_pawapay_{checkoutId}). |
| redirectUrl | [string](#string) |  | Hosted payment page URL — redirect the customer here. |






<a name="weebi-billing-service-DeleteLicenseRequest"></a>

### DeleteLicenseRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| licenseId | [string](#string) |  |  |






<a name="weebi-billing-service-FulfillFromPawapayCheckoutRequest"></a>

### FulfillFromPawapayCheckoutRequest
Request to fulfill a license from a completed PawaPay checkout (e.g. after returnUrl).


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| checkoutId | [string](#string) |  |  |
| legalTermsVersionDate | [string](#string) |  | Same value as sent to createPawapayCheckout (YYYY-MM-DD). Persisted on the license. |






<a name="weebi-billing-service-FulfillFromStripeCheckoutSessionRequest"></a>

### FulfillFromStripeCheckoutSessionRequest
Request to fulfill a license from a Stripe Checkout Session (e.g. after success redirect).


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| checkoutSessionId | [string](#string) |  | e.g. cs_xxx |
| legalTermsVersionDate | [string](#string) |  | Same value as sent to createCheckoutSession (YYYY-MM-DD). Persisted on the license; not read from Stripe. |






<a name="weebi-billing-service-FulfillLicenseFromPawapayRequest"></a>

### FulfillLicenseFromPawapayRequest
productId is the source of truth; billing_service maps it via billing_products.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| firmId | [string](#string) |  |  |
| licenseId | [string](#string) |  | Deterministic license id, e.g. lic_pawapay_{checkoutId}. |
| checkoutId | [string](#string) |  | PawaPay checkout UUID (idempotency / reconciliation key). |
| productId | [string](#string) |  | Weebi product id (e.g. &#34;premium&#34;, &#34;syscohada&#34;). |
| referralCode | [string](#string) |  |  |
| creditAppliedCents | [int32](#int32) |  |  |
| legalTermsVersionDate | [string](#string) |  | CGV / terms version from checkout metadata (YYYY-MM-DD). |
| fiscalYear | [int32](#int32) |  | Fiscal year for punctual SYSCOHADA fulfill. |






<a name="weebi-billing-service-FulfillLicenseFromStripeRequest"></a>

### FulfillLicenseFromStripeRequest
priceId is the single source of truth; billing_service maps it via billing_products collection.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| firmId | [string](#string) |  |  |
| licenseId | [string](#string) |  |  |
| priceId | [string](#string) |  | Stripe price ID; billing_service looks up in billing_products |
| stripeCustomerId | [string](#string) |  |  |
| referralCode | [string](#string) |  |  |
| creditAppliedCents | [int32](#int32) |  |  |
| legalTermsVersionDate | [string](#string) |  | CGV / terms version from checkout session metadata (YYYY-MM-DD). |
| fiscalYear | [int32](#int32) |  | Fiscal year for punctual SYSCOHADA fulfill (from Checkout Session metadata). |






<a name="weebi-billing-service-GetReferralInfoResponse"></a>

### GetReferralInfoResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| referralCode | [string](#string) |  |  |
| creditBalanceCents | [int32](#int32) |  |  |
| minPayoutCents | [int32](#int32) |  | 1500 = €15 |






<a name="weebi-billing-service-ReadAccountingYearPurchasesResponse"></a>

### ReadAccountingYearPurchasesResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| purchases | [AccountingYearPurchase](#weebi-billing-service-AccountingYearPurchase) | repeated |  |






<a name="weebi-billing-service-ReadBillingProductsResponse"></a>

### ReadBillingProductsResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| products | [BillingProduct](#weebi-billing-service-BillingProduct) | repeated |  |






<a name="weebi-billing-service-ReadLicensesResponse"></a>

### ReadLicensesResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| licenses | [weebi.license.License](#weebi-license-License) | repeated |  |






<a name="weebi-billing-service-RequestReferralPayoutResponse"></a>

### RequestReferralPayoutResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| statusResponse | [google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |  |
| amountCents | [int32](#int32) |  | Amount requested for payout |






<a name="weebi-billing-service-UpdateLicenseRequest"></a>

### UpdateLicenseRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| licenseId | [string](#string) |  |  |
| license | [weebi.license.License](#weebi-license-License) |  |  |






<a name="weebi-billing-service-UpdatePaymentCustomerIdRequest"></a>

### UpdatePaymentCustomerIdRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| provider | [string](#string) |  | &#34;stripe&#34;, &#34;pawapay&#34;, etc. |
| paymentCustomerId | [string](#string) |  |  |





 

 

 


<a name="weebi-billing-service-BillingService"></a>

### BillingService
License CRUD and payment handling. Operates on Firm.licenses (embedded).
/ firmId is derived from the authenticated user&#39;s context.

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| createLicense | [CreateLicenseRequest](#weebi-billing-service-CreateLicenseRequest) | [CreateLicenseResponse](#weebi-billing-service-CreateLicenseResponse) | Create a license and append to firm.licenses. |
| readLicenses | [.weebi.common.empty.Empty](#weebi-common-empty-Empty) | [ReadLicensesResponse](#weebi-billing-service-ReadLicensesResponse) | Read all licenses for the user&#39;s firm. |
| readBillingProducts | [.weebi.common.empty.Empty](#weebi-common-empty-Empty) | [ReadBillingProductsResponse](#weebi-billing-service-ReadBillingProductsResponse) | Read available billing products (license plans). Used by webapp for checkout. |
| updateLicense | [UpdateLicenseRequest](#weebi-billing-service-UpdateLicenseRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | Update an existing license by licenseId. |
| deleteLicense | [DeleteLicenseRequest](#weebi-billing-service-DeleteLicenseRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | Remove a license from firm.licenses. |
| updatePaymentCustomerId | [UpdatePaymentCustomerIdRequest](#weebi-billing-service-UpdatePaymentCustomerIdRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | Set the customer ID for a payment provider on the firm. |
| getReferralInfo | [.weebi.common.empty.Empty](#weebi-common-empty-Empty) | [GetReferralInfoResponse](#weebi-billing-service-GetReferralInfoResponse) | Get referral code and credit balance for the user&#39;s firm. |
| requestReferralPayout | [.weebi.common.empty.Empty](#weebi-common-empty-Empty) | [RequestReferralPayoutResponse](#weebi-billing-service-RequestReferralPayoutResponse) | Request cash-out of referral credit. Requires balance &gt;= 1500 (€15). Payout to same payment customer. |
| createCheckoutSession | [CreateCheckoutSessionRequest](#weebi-billing-service-CreateCheckoutSessionRequest) | [CreateCheckoutSessionResponse](#weebi-billing-service-CreateCheckoutSessionResponse) | Create a Stripe Checkout Session for a license purchase. Returns URL to redirect the customer. |
| fulfillLicenseFromStripe | [FulfillLicenseFromStripeRequest](#weebi-billing-service-FulfillLicenseFromStripeRequest) | [CreateLicenseResponse](#weebi-billing-service-CreateLicenseResponse) | Internal: fulfill a license after Stripe payment. Called by weebi_express webhook handler. / Requires service account auth. |
| fulfillFromStripeCheckoutSession | [FulfillFromStripeCheckoutSessionRequest](#weebi-billing-service-FulfillFromStripeCheckoutSessionRequest) | [CreateLicenseResponse](#weebi-billing-service-CreateLicenseResponse) | User-facing: ensure license is created from a paid Checkout Session (e.g. after redirect). / Use when webhook may have failed or not yet run. Idempotent; validates session belongs to user&#39;s firm. |
| createPawapayCheckout | [CreatePawapayCheckoutRequest](#weebi-billing-service-CreatePawapayCheckoutRequest) | [CreatePawapayCheckoutResponse](#weebi-billing-service-CreatePawapayCheckoutResponse) | Create a PawaPay Checkout for a license / SYSCOHADA purchase. Returns hosted-page redirectUrl. |
| fulfillLicenseFromPawapay | [FulfillLicenseFromPawapayRequest](#weebi-billing-service-FulfillLicenseFromPawapayRequest) | [CreateLicenseResponse](#weebi-billing-service-CreateLicenseResponse) | Internal: fulfill a license after PawaPay checkout COMPLETED. Called by weebi_express webhook handler. / Requires service account auth. |
| fulfillFromPawapayCheckout | [FulfillFromPawapayCheckoutRequest](#weebi-billing-service-FulfillFromPawapayCheckoutRequest) | [CreateLicenseResponse](#weebi-billing-service-CreateLicenseResponse) | User-facing: ensure license is created from a completed PawaPay checkout (e.g. after returnUrl). / Use when webhook may have failed or not yet run. Idempotent; validates checkout belongs to user&#39;s firm. |
| readAccountingYearPurchases | [.weebi.common.empty.Empty](#weebi-common-empty-Empty) | [ReadAccountingYearPurchasesResponse](#weebi-billing-service-ReadAccountingYearPurchasesResponse) | Read punctual SYSCOHADA fiscal-year purchases for the user&#39;s firm (not a subscription). |

 



<a name="boutique-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## boutique.proto



<a name="weebi-boutique-BoutiqueMongo"></a>

### BoutiqueMongo



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| boutique | [BoutiquePb](#weebi-boutique-BoutiquePb) |  |  |
| boutiqueId | [string](#string) |  | assigned by the server |
| firmId | [string](#string) |  |  |
| chainId | [string](#string) |  |  |
| creationTimestampUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| name | [string](#string) |  |  |
| devices | [weebi.device.Device](#weebi-device-Device) | repeated |  |
| lastTouchTimestampUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| logo | [bytes](#bytes) |  |  |
| logoExtension | [string](#string) |  | extension here is a string, e.g. png or jpeg (!= enum in ArticlePhotoPb) |
| isDeleted | [bool](#bool) |  |  |
| deletedBy | [string](#string) |  | userId who deleted it |
| restoredBy | [string](#string) |  | userId who restored it (empty if never restored) |
| additional_attributes | [BoutiqueMongo.AdditionalAttributesEntry](#weebi-boutique-BoutiqueMongo-AdditionalAttributesEntry) | repeated |  |






<a name="weebi-boutique-BoutiqueMongo-AdditionalAttributesEntry"></a>

### BoutiqueMongo.AdditionalAttributesEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="weebi-boutique-BoutiquePb"></a>

### BoutiquePb



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| boutiqueId | [string](#string) |  |  |
| creationDate | [string](#string) |  |  |
| updateDate | [string](#string) |  |  |
| statusUpdateDate | [string](#string) |  | **Deprecated.** dont use this field, use lastTouchTimestampUTC instead |
| status | [bool](#bool) |  | **Deprecated.** dont use this field, use isDeleted instead |
| name | [string](#string) |  |  |
| phone | [weebi.common.phone.Phone](#weebi-common-phone-Phone) |  |  |
| addressFull | [weebi.common.address.Address](#weebi-common-address-Address) |  |  |
| promo | [double](#double) |  |  |
| promoStart | [string](#string) |  |  |
| promoEnd | [string](#string) |  |  |
| isDeleted | [bool](#bool) |  |  |
| deletedBy | [string](#string) |  | userId who deleted it |
| restoredBy | [string](#string) |  | userId who restored it (empty if never restored) |
| mail | [string](#string) |  |  |
| currency | [string](#string) | optional | ISO 4217 billing currency for this boutique. Empty: inherit chain then firm then platform default. |
| isDualCurrencyEnabled | [bool](#bool) | optional | When true, PoS/web clients may show amounts in secondaryDisplayCurrency (display-only; same semantics as chain/firm). |
| secondaryDisplayCurrency | [string](#string) | optional | ISO 4217 secondary display code (e.g. USD). Meaningful when isDualCurrencyEnabled is true. |
| businessRules | [BusinessRules](#weebi-boutique-BusinessRules) | optional |  |
| closed_years | [ClosedYearPb](#weebi-boutique-ClosedYearPb) | repeated | Soft-closed calendar years for SYSCOHADA SMT (client writes; server may / ignore until fence supports it). Carries résultat &#43; treasury for ranking. |
| commercial_register_number | [string](#string) | optional | RCCM / registre de commerce (optional; required at SMT year close). |
| commerce_type | [CommerceTypePb](#weebi-boutique-CommerceTypePb) | optional | SMT regime A/B/C; unknown defaults to négoce ceiling. |
| isic_code | [string](#string) | optional | ISIC code from the chosen classification (string; may keep leading zeros). |
| isic_sub_code | [string](#string) | optional | Weebi refinement when several activities share the same ISIC (e.g. coiffure). |






<a name="weebi-boutique-BusinessClassification"></a>

### BusinessClassification
One self-declared business classification (ISIC-oriented).
/ Not an enum: the authoritative list lives in protos_weebi data.
/ Composite unique key: ([isic_code], [sub_code]). [isic_code] may repeat;
/ [sub_code] distinguishes Weebi refinements (empty when ISIC alone is enough).


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| isic_code | [string](#string) |  | e.g. &#34;1071&#34;, &#34;014&#34;, &#34;0322&#34; (string keeps leading zeros) |
| sub_code | [string](#string) |  | e.g. salon_de_coiffure; empty if sole row for that ISIC |
| emoji | [string](#string) |  |  |
| label_fr | [string](#string) |  | short activity label |
| isic_label_fr | [string](#string) |  |  |
| isic_label_en | [string](#string) |  |  |
| isic_label_es | [string](#string) |  |  |
| smt_regime | [CommerceTypePb](#weebi-boutique-CommerceTypePb) |  | A/B/C |






<a name="weebi-boutique-BusinessRules"></a>

### BusinessRules
since a firm may contain different chains with different business realities. 
we prefer to put business rules at the chain level
declared here to avoid circular dependency with boutique.proto


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| isNegativeStockGuardEnabled | [bool](#bool) |  | guard against negative stocks in the chain when true |
| isRecentTicketEditEnabled | [bool](#bool) |  | allow recent ticket edit in the chain when true |
| recentTicketEditWindowMinutes | [int32](#int32) |  | e.g. 5 minutes |
| isVatSelectionEnabled | [bool](#bool) |  | OHADA: when true, show VAT selection on tickets (hidden by default for OHADA countries) |
| isAccountingCodeSelectionEnabled | [bool](#bool) |  | when true, show the ticket accounting code on checkout (hidden by default). The chart of accounts is not fixed here; SYSCOHADA is the first one offered. |






<a name="weebi-boutique-ClosedYearPb"></a>

### ClosedYearPb
One soft-closed calendar year &#43; minimal SMT snapshot (loan-potential hook).


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| year | [int32](#int32) |  |  |
| resultat | [double](#double) |  | Cash-basis SMT résultat (recettes − dépenses) for the closed year. |
| treasury_total | [double](#double) |  | Sum of treasury closing balances (571&#43;521&#43;554) at 31/12. |
| closed_at | [string](#string) |  | ISO-8601 when the year was closed (optional; client fill). |
| commercial_register_number | [string](#string) |  | Snapshot at close time (appears on SMT PDF/Excel). |
| commerce_type | [CommerceTypePb](#weebi-boutique-CommerceTypePb) |  |  |
| isic_code | [string](#string) |  |  |
| isic_sub_code | [string](#string) |  |  |





 


<a name="weebi-boutique-CommerceTypePb"></a>

### CommerceTypePb
SYSCOHADA SMT regime (A/B/C) — drives annual cash-turnover ceiling.
/ UI shows BusinessClassification rows, not these labels.
/ A = negoce (≤60M CFA), B = artisanat (≤40M), C = services (≤30M).

| Name | Number | Description |
| ---- | ------ | ----------- |
| unknown | 0 |  |
| negoce | 1 | A |
| artisanat | 2 | B |
| services | 3 | C |


 

 

 



<a name="btq_chain-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## btq_chain.proto



<a name="weebi-chain-Chain"></a>

### Chain



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |
| firmId | [string](#string) |  |  |
| name | [string](#string) |  |  |
| boutiques | [weebi.boutique.BoutiqueMongo](#weebi-boutique-BoutiqueMongo) | repeated |  |
| creationDateUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| lastUpdateTimestampUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| lastUpdatedByuserId | [string](#string) |  |  |
| isDeleted | [bool](#bool) |  |  |
| deletedBy | [string](#string) |  | userId who deleted it |
| restoredBy | [string](#string) |  | userId who restored it (empty if never restored) |
| currency | [string](#string) | optional | ISO 4217; overrides firm default_currency for boutiques in this chain when boutique.currency is empty. |
| isDualCurrencyEnabled | [bool](#bool) | optional |  |
| secondaryDisplayCurrency | [string](#string) | optional |  |
| businessRules | [weebi.boutique.BusinessRules](#weebi-boutique-BusinessRules) | optional |  |
| closed_years | [weebi.boutique.ClosedYearPb](#weebi-boutique-ClosedYearPb) | repeated | Soft-closed calendar years for SMT (waterfall with firm &#43; boutique). |
| commercial_register_number | [string](#string) | optional | RCCM / registre de commerce (optional; required at SMT year close). |
| commerce_type | [weebi.boutique.CommerceTypePb](#weebi-boutique-CommerceTypePb) | optional | SMT regime A/B/C; unknown defaults to négoce ceiling. |
| isic_code | [string](#string) | optional | ISIC code from the chosen classification (string; may keep leading zeros). |
| isic_sub_code | [string](#string) | optional | Weebi refinement when several activities share the same ISIC. |






<a name="weebi-chain-Chains"></a>

### Chains



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chains | [Chain](#weebi-chain-Chain) | repeated |  |





 

 

 

 



<a name="device-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## device.proto



<a name="weebi-device-Device"></a>

### Device
a device == cash register, assigned to a boutique, 
/ by default once enrolled there is a cashier access that can always log in


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| deviceId | [string](#string) |  | deviceId is set by the server |
| chainId | [string](#string) |  |  |
| boutiqueId | [string](#string) |  |  |
| status | [bool](#bool) |  |  |
| password | [string](#string) |  |  |
| timestamp | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| hardwareInfo | [HardwareInfo](#weebi-device-HardwareInfo) |  |  |






<a name="weebi-device-Devices"></a>

### Devices



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| devices | [Device](#weebi-device-Device) | repeated |  |






<a name="weebi-device-HardwareInfo"></a>

### HardwareInfo
come from weebi_app, not set by web


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  |  |
| serialNumber | [string](#string) |  |  |
| baseOS | [string](#string) |  |  |
| brand | [string](#string) |  |  |





 

 

 

 



<a name="evaluation_service-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## evaluation_service.proto



<a name="weebi-evaluation-service-BusinessDiagnostic"></a>

### BusinessDiagnostic
Immutable core (identity / activity) &#43; Q1–Q5 &#43; optional loan ask.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| activity_isic_code | [string](#string) |  | --- identity / activity (always asked) --- |
| activity_sub_code | [string](#string) |  |  |
| is_registered | [bool](#bool) |  |  |
| shop_tenure | [ShopTenure](#weebi-evaluation-service-ShopTenure) |  | --- Q1–Q5 --- |
| supplier_credit | [SupplierCredit](#weebi-evaluation-service-SupplierCredit) |  |  |
| cash_separation | [CashSeparation](#weebi-evaluation-service-CashSeparation) |  |  |
| customer_credit_tracking | [CustomerCreditTracking](#weebi-evaluation-service-CustomerCreditTracking) |  |  |
| restock_frequency | [RestockFrequency](#weebi-evaluation-service-RestockFrequency) |  |  |
| wants_loan | [bool](#bool) |  | --- financing ask (collection only) --- |
| requested_loan_amount | [MoneyAmount](#weebi-evaluation-service-MoneyAmount) |  | when wants_loan |
| registration | [RegistrationDetails](#weebi-evaluation-service-RegistrationDetails) |  | when is_registered |
| client_extras | [BusinessDiagnostic.ClientExtrasEntry](#weebi-evaluation-service-BusinessDiagnostic-ClientExtrasEntry) | repeated |  |






<a name="weebi-evaluation-service-BusinessDiagnostic-ClientExtrasEntry"></a>

### BusinessDiagnostic.ClientExtrasEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="weebi-evaluation-service-MoneyAmount"></a>

### MoneyAmount
ISO 4217 amount (loan request, etc.). Currency from country mapping on the client.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| amount_minor | [int64](#int64) |  |  |
| currency | [string](#string) |  | e.g. XAF, XOF, GNF, CDF |






<a name="weebi-evaluation-service-PhoneContact"></a>

### PhoneContact



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| phone | [weebi.common.phone.Phone](#weebi-common-phone-Phone) |  | REQUIRED |
| country | [weebi.common.country.Country](#weebi-common-country-Country) |  | REQUIRED (ISO-2 in code2Letters) |
| city | [string](#string) |  | REQUIRED |
| merchant_name | [string](#string) |  | optional |






<a name="weebi-evaluation-service-RegistrationDetails"></a>

### RegistrationDetails



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| commercial_register_number | [string](#string) |  | RCCM, optional |
| legal_form | [LegalForm](#weebi-evaluation-service-LegalForm) |  |  |






<a name="weebi-evaluation-service-SubmitEvaluationRequest"></a>

### SubmitEvaluationRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| contact | [PhoneContact](#weebi-evaluation-service-PhoneContact) |  |  |
| diagnostic | [BusinessDiagnostic](#weebi-evaluation-service-BusinessDiagnostic) |  |  |
| campaign_id | [string](#string) |  |  |






<a name="weebi-evaluation-service-SubmitEvaluationResponse"></a>

### SubmitEvaluationResponse
Store-only ack — no financial_health_score (computed client-side).


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| evaluation_id | [string](#string) |  |  |
| created_at | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |





 


<a name="weebi-evaluation-service-CashSeparation"></a>

### CashSeparation
Q3 — Discipline de séparation des caisses.

| Name | Number | Description |
| ---- | ------ | ----------- |
| CASH_SEPARATION_UNSPECIFIED | 0 |  |
| MIXED_HOUSEHOLD | 1 |  |
| FIXED_SALARY_OR_LOGGED | 2 |  |
| FULLY_SEPARATED | 3 |  |



<a name="weebi-evaluation-service-CustomerCreditTracking"></a>

### CustomerCreditTracking
Q4 — Suivi et maîtrise du crédit client.

| Name | Number | Description |
| ---- | ------ | ----------- |
| CUSTOMER_CREDIT_TRACKING_UNSPECIFIED | 0 |  |
| MEMORY_ONLY | 1 |  |
| PAPER_NOTEBOOK | 2 |  |
| DEDICATED_OR_APP | 3 |  |



<a name="weebi-evaluation-service-LegalForm"></a>

### LegalForm
OHADA-oriented legal form (acronyms on the wire; UI shows full labels).

| Name | Number | Description |
| ---- | ------ | ----------- |
| LEGAL_FORM_UNSPECIFIED | 0 |  |
| EI | 1 | Entreprise individuelle |
| ENTREPRENANT | 2 | Entreprenant |
| SARL | 3 | Société à responsabilité limitée |
| SA | 4 | Société anonyme |
| SAS | 5 | Société par actions simplifiée |
| GIE | 6 | Groupement d&#39;intérêt économique |
| OTHER | 7 | Autre |



<a name="weebi-evaluation-service-RestockFrequency"></a>

### RestockFrequency
Q5 — Dynamique de réapprovisionnement.

| Name | Number | Description |
| ---- | ------ | ----------- |
| RESTOCK_FREQUENCY_UNSPECIFIED | 0 |  |
| LESS_THAN_WEEKLY | 1 |  |
| ONE_TO_TWO_PER_WEEK | 2 |  |
| MORE_THAN_TWICE_WEEKLY | 3 | quotidien inclus |



<a name="weebi-evaluation-service-ShopTenure"></a>

### ShopTenure
Q1 — Ancienneté du commerce au même emplacement.

| Name | Number | Description |
| ---- | ------ | ----------- |
| SHOP_TENURE_UNSPECIFIED | 0 |  |
| UNDER_ONE_YEAR | 1 |  |
| ONE_TO_THREE_YEARS | 2 |  |
| OVER_THREE_YEARS | 3 |  |



<a name="weebi-evaluation-service-SupplierCredit"></a>

### SupplierCredit
Q2 — Confiance grossistes / crédit fournisseur.

| Name | Number | Description |
| ---- | ------ | ----------- |
| SUPPLIER_CREDIT_UNSPECIFIED | 0 |  |
| CASH_ONLY | 1 |  |
| SHORT_TERM | 2 | 1–3 jours / fin de semaine |
| REGULAR_CONSIGNMENT | 3 | tempérament / dépôt-vente |


 

 


<a name="weebi-evaluation-service-EvaluationService"></a>

### EvaluationService
Lead capture for BoutiqueScore auto-évaluation.
/ Scoring is client-side (WASM / boutiquescore); this RPC only persists structured data
/ (Turso later — not MongoDB).

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| SubmitEvaluation | [SubmitEvaluationRequest](#weebi-evaluation-service-SubmitEvaluationRequest) | [SubmitEvaluationResponse](#weebi-evaluation-service-SubmitEvaluationResponse) |  |

 



<a name="fence_service-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## fence_service.proto



<a name="weebi-fence-service-Access"></a>

### Access



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainIds | [weebi.user.permissions.ChainIds](#weebi-user-permissions-ChainIds) |  |  |
| boutiqueIds | [weebi.user.permissions.BoutiqueIds](#weebi-user-permissions-BoutiqueIds) |  |  |






<a name="weebi-fence-service-ApproveDeviceRequest"></a>

### ApproveDeviceRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| device | [weebi.device.Device](#weebi-device-Device) |  |  |






<a name="weebi-fence-service-BoutiqueRequest"></a>

### BoutiqueRequest
chainId, nested boutique, optional logo. Billing ISO 4217 is [boutique.currency] on BoutiquePb (not a top-level field).


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |
| boutique | [weebi.boutique.BoutiquePb](#weebi-boutique-BoutiquePb) |  |  |
| logo | [bytes](#bytes) |  |  |
| logoExtension | [string](#string) |  |  |






<a name="weebi-fence-service-BoutiqueResponse"></a>

### BoutiqueResponse
one boutique creation the server will assign the boutiqueId


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| boutique | [weebi.boutique.BoutiquePb](#weebi-boutique-BoutiquePb) |  |  |
| logo | [bytes](#bytes) |  |  |
| logoExtension | [string](#string) |  |  |






<a name="weebi-fence-service-ChainRequest"></a>

### ChainRequest
Patch-style chain update (not a full Chain). Omitted optional fields are left unchanged in storage.
/ Currency and business rule fields align with weebi.chain.Chain.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |
| name | [string](#string) |  |  |
| currency | [string](#string) | optional |  |
| isDualCurrencyEnabled | [bool](#bool) | optional |  |
| secondaryDisplayCurrency | [string](#string) | optional |  |
| businessRules | [weebi.boutique.BusinessRules](#weebi-boutique-BusinessRules) | optional |  |
| commercial_register_number | [string](#string) | optional |  |
| commerce_type | [weebi.boutique.CommerceTypePb](#weebi-boutique-CommerceTypePb) | optional |  |
| isic_code | [string](#string) | optional |  |
| isic_sub_code | [string](#string) | optional |  |






<a name="weebi-fence-service-CodeForPairingDevice"></a>

### CodeForPairingDevice



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| firmId | [string](#string) |  |  |
| chainId | [string](#string) |  |  |
| boutiqueId | [string](#string) |  |  |
| userId | [string](#string) |  |  |
| code | [int32](#int32) |  |  |
| timestampUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |






<a name="weebi-fence-service-CreateDeviceResponse"></a>

### CreateDeviceResponse
deviceId == userId, so front can reuse deviceId to try login in
/ remove pending


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| statusResponse | [google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |  |
| firmId | [string](#string) |  |  |
| chainId | [string](#string) |  |  |
| boutiqueId | [string](#string) |  |  |
| deviceId | [string](#string) |  |  |






<a name="weebi-fence-service-CreateWebBridgeLinkRequest"></a>

### CreateWebBridgeLinkRequest
Mint a short-lived App-&gt;Web bridge URL (authenticated).


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| productId | [string](#string) |  | Catalog product: &#34;premium&#34; or &#34;syscohada&#34;. |
| fiscalYear | [int32](#int32) |  | Required when productId is &#34;syscohada&#34;; ignored for &#34;premium&#34;. |
| returnDeepLink | [string](#string) |  | Optional future deep link for return-to-app after payment (stored, unused in v1 web). |






<a name="weebi-fence-service-CreateWebBridgeLinkResponse"></a>

### CreateWebBridgeLinkResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| url | [string](#string) |  | Full webapp URL including one-time token query params. |
| token | [string](#string) |  |  |
| expiresAtUnix | [int64](#int64) |  |  |






<a name="weebi-fence-service-Credentials"></a>

### Credentials



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mail | [string](#string) |  |  |
| password | [string](#string) |  |  |
| isWebApp | [bool](#bool) |  |  |






<a name="weebi-fence-service-DeleteChainRequest"></a>

### DeleteChainRequest
Identifies a chain for deleteOneChain only (wire-compatible with ChainRequest carrying field 1 alone).


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |






<a name="weebi-fence-service-DeleteDeviceRequest"></a>

### DeleteDeviceRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |
| device | [weebi.device.Device](#weebi-device-Device) |  |  |






<a name="weebi-fence-service-DeviceCredentials"></a>

### DeviceCredentials



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| firmId | [string](#string) |  |  |
| chainId | [string](#string) |  |  |
| boutiqueId | [string](#string) |  |  |
| deviceId | [string](#string) |  |  |
| password | [string](#string) |  |  |






<a name="weebi-fence-service-ExchangeWebBridgeTokenRequest"></a>

### ExchangeWebBridgeTokenRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| token | [string](#string) |  |  |






<a name="weebi-fence-service-HealthCheckWeebiResponse"></a>

### HealthCheckWeebiResponse
Health check response with service versions


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| status | [string](#string) |  |  |
| timestamp | [string](#string) |  |  |
| versions | [ServiceVersions](#weebi-fence-service-ServiceVersions) |  |  |
| databaseHealthy | [bool](#bool) |  |  |






<a name="weebi-fence-service-IsADeviceInChainResponse"></a>

### IsADeviceInChainResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| isADevice | [bool](#bool) |  |  |






<a name="weebi-fence-service-MailAndEncyptedPassword"></a>

### MailAndEncyptedPassword



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mail | [string](#string) |  |  |
| passwordEncrypted | [string](#string) |  |  |






<a name="weebi-fence-service-MarkEmailVerifiedRequest"></a>

### MarkEmailVerifiedRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mail | [string](#string) |  | Required - email is unique per user |
| userId | [string](#string) |  | Optional - if provided, used directly for better performance |






<a name="weebi-fence-service-PasswordResetConfirmRequest"></a>

### PasswordResetConfirmRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mail | [string](#string) |  |  |
| resetToken | [string](#string) |  |  |
| newPassword | [string](#string) |  |  |






<a name="weebi-fence-service-PasswordResetRequest"></a>

### PasswordResetRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mail | [string](#string) |  |  |






<a name="weebi-fence-service-PasswordUpdateRequest"></a>

### PasswordUpdateRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| userId | [string](#string) |  |  |
| firmId | [string](#string) |  |  |
| passwordCurrent | [string](#string) |  |  |
| passwordNew | [string](#string) |  |  |






<a name="weebi-fence-service-PendingDeviceRequest"></a>

### PendingDeviceRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| hardwareInfo | [weebi.device.HardwareInfo](#weebi-device-HardwareInfo) |  |  |
| code | [int32](#int32) |  |  |






<a name="weebi-fence-service-ReadAllBoutiquesResponse"></a>

### ReadAllBoutiquesResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| boutiques | [weebi.boutique.BoutiquePb](#weebi-boutique-BoutiquePb) | repeated |  |






<a name="weebi-fence-service-ReadAllChainsResponse"></a>

### ReadAllChainsResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chains | [weebi.chain.Chain](#weebi-chain-Chain) | repeated | google.retail.common.StatusResponse ? Note: chains contain only active boutiques (deleted ones are filtered out) |






<a name="weebi-fence-service-ReadDeviceBtqRequest"></a>

### ReadDeviceBtqRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |
| boutiqueId | [string](#string) |  |  |






<a name="weebi-fence-service-ReadDevicesRequest"></a>

### ReadDevicesRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |
| deviceId | [string](#string) | optional | When set on isADeviceInChain, compares enrollment order for this device. |






<a name="weebi-fence-service-ReadOneUserResponse"></a>

### ReadOneUserResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| statusResponse | [google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |  |
| user | [weebi.user.UserPublic](#weebi-user-UserPublic) |  |  |






<a name="weebi-fence-service-RefreshToken"></a>

### RefreshToken



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| refreshToken | [string](#string) |  |  |
| isWebApp | [bool](#bool) |  | If true, session is stored server-side (BFF mode); if false, tokens returned directly |






<a name="weebi-fence-service-ServiceVersions"></a>

### ServiceVersions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| server | [string](#string) |  |  |
| protos_weebi | [string](#string) |  |  |
| fence_service | [string](#string) |  |  |
| models_weebi | [string](#string) |  |  |






<a name="weebi-fence-service-SessionRequest"></a>

### SessionRequest
Request for internal getSessionInternal RPC (used by Envoy)


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| sessionId | [string](#string) |  |  |






<a name="weebi-fence-service-Tokens"></a>

### Tokens



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| accessToken | [string](#string) |  |  |
| refreshToken | [string](#string) |  |  |
| mustChangePassword | [bool](#bool) |  |  |
| sessionId | [string](#string) |  |  |






<a name="weebi-fence-service-UpdateDevicePasswordRequest"></a>

### UpdateDevicePasswordRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainId | [string](#string) |  |  |
| device | [weebi.device.Device](#weebi-device-Device) |  |  |






<a name="weebi-fence-service-UpdateSubscriberIdRequest"></a>

### UpdateSubscriberIdRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mail | [string](#string) |  | Required - email is unique per user |
| subscriberId | [string](#string) |  | Required - subscriber ID to link |
| userId | [string](#string) |  | Optional - if provided, used directly for better performance |






<a name="weebi-fence-service-UserId"></a>

### UserId



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| userId | [string](#string) |  |  |






<a name="weebi-fence-service-UsersPublic"></a>

### UsersPublic



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| users | [weebi.user.UserPublic](#weebi-user-UserPublic) | repeated |  |





 

 

 


<a name="weebi-fence-service-FenceService"></a>

### FenceService
boutiques &amp; users

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| healthCheck | [.weebi.common.empty.Empty](#weebi-common-empty-Empty) | [HealthCheckWeebiResponse](#weebi-fence-service-HealthCheckWeebiResponse) | Health check with version information |
| signUp | [.weebi.user.SignUpRequest](#weebi-user-SignUpRequest) | [.weebi.user.SignUpResponse](#weebi-user-SignUpResponse) |  |
| authenticateWithCredentials | [Credentials](#weebi-fence-service-Credentials) | [Tokens](#weebi-fence-service-Tokens) |  |
| authenticateWithRefreshToken | [RefreshToken](#weebi-fence-service-RefreshToken) | [Tokens](#weebi-fence-service-Tokens) |  |
| logout | [.weebi.common.empty.Empty](#weebi-common-empty-Empty) | [.weebi.common.empty.Empty](#weebi-common-empty-Empty) | Web session logout - invalidates session server-side. Envoy clears the cookie on success. |
| getSessionInternal | [SessionRequest](#weebi-fence-service-SessionRequest) | [Tokens](#weebi-fence-service-Tokens) | Internal RPC used by Envoy to retrieve session data / Called when browser presents a session cookie / Path: /weebi.fence.service.FenceService/getSessionInternal |
| requestPasswordReset | [PasswordResetRequest](#weebi-fence-service-PasswordResetRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | Password reset functionality |
| confirmPasswordReset | [PasswordResetConfirmRequest](#weebi-fence-service-PasswordResetConfirmRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |
| createWebBridgeLink | [CreateWebBridgeLinkRequest](#weebi-fence-service-CreateWebBridgeLinkRequest) | [CreateWebBridgeLinkResponse](#weebi-fence-service-CreateWebBridgeLinkResponse) | App -&gt; Web magic link: authenticated mobile client mints a short-lived one-time URL. / Supported product_id values: &#34;premium&#34;, &#34;syscohada&#34; (fiscal_year required for syscohada). |
| exchangeWebBridgeToken | [ExchangeWebBridgeTokenRequest](#weebi-fence-service-ExchangeWebBridgeTokenRequest) | [Tokens](#weebi-fence-service-Tokens) | Public: browser exchanges the one-time token for a web BFF session (Tokens.sessionId only). |
| createFirm | [.weebi.firm.CreateFirmRequest](#weebi-firm-CreateFirmRequest) | [.weebi.firm.CreateFirmResponse](#weebi-firm-CreateFirmResponse) | only one firm per &#39;company&#39; / 1. user signup and get a userId &amp; create firm permission / 2. A. user create a firm / Chain and Boutique will be created by default and will use the same firmId / Since createFirm also updates user permission, clientApp needs to reauthent using refresh right after / 2. B. user joins a firm is a different use case detailed in createPendingUser rpc |
| readOneFirm | [.weebi.common.empty.Empty](#weebi-common-empty-Empty) | [.weebi.firm.Firm](#weebi-firm-Firm) | TODO add updateFirm but with specific update fields, not the whole firm |
| createPendingUser | [.weebi.user.PendingUserRequest](#weebi-user-PendingUserRequest) | [.weebi.user.PendingUserResponse](#weebi-user-PendingUserResponse) |  |
| readOneUser | [UserId](#weebi-fence-service-UserId) | [ReadOneUserResponse](#weebi-fence-service-ReadOneUserResponse) |  |
| readAllUsers | [.weebi.common.empty.Empty](#weebi-common-empty-Empty) | [UsersPublic](#weebi-fence-service-UsersPublic) | Presumably, until 2030 firms will have max 9 users, why bother filter ? |
| updateOneUser | [.weebi.user.UserPublic](#weebi-user-UserPublic) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | real update, not an upsert, does nothing if user not found |
| updateUserPassword | [PasswordUpdateRequest](#weebi-fence-service-PasswordUpdateRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |
| deleteOneUser | [UserId](#weebi-fence-service-UserId) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |
| markEmailVerified | [MarkEmailVerifiedRequest](#weebi-fence-service-MarkEmailVerifiedRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | Email verification - marks a user&#39;s email as verified |
| updateSubscriberId | [UpdateSubscriberIdRequest](#weebi-fence-service-UpdateSubscriberIdRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | Update subscriber ID - links a user to a newsletter subscriber |
| createOneChain | [.weebi.chain.Chain](#weebi-chain-Chain) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |
| readAllChains | [.weebi.common.empty.Empty](#weebi-common-empty-Empty) | [ReadAllChainsResponse](#weebi-fence-service-ReadAllChainsResponse) |  |
| updateOneChain | [ChainRequest](#weebi-fence-service-ChainRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | only update fiels not boutiques, not upsert, do nothing if unfound |
| deleteOneChain | [DeleteChainRequest](#weebi-fence-service-DeleteChainRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | hard/complete delete (chainId only; see DeleteChainRequest) |
| createOneBoutique | [BoutiqueRequest](#weebi-fence-service-BoutiqueRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |
| readOneBoutique | [BoutiqueRequest](#weebi-fence-service-BoutiqueRequest) | [BoutiqueResponse](#weebi-fence-service-BoutiqueResponse) |  |
| updateOneBoutique | [BoutiqueRequest](#weebi-fence-service-BoutiqueRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | real update, not upsert, do nothing if unfound |
| deleteOneBoutique | [BoutiqueRequest](#weebi-fence-service-BoutiqueRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | soft delete - marks boutique as deleted |
| restoreOneBoutique | [BoutiqueRequest](#weebi-fence-service-BoutiqueRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | restore a soft-deleted boutique |
| readAllBoutiques | [.weebi.common.empty.Empty](#weebi-common-empty-Empty) | [ReadAllBoutiquesResponse](#weebi-fence-service-ReadAllBoutiquesResponse) | returns all active boutiques across all chains (filters out deleted ones) |
| isADeviceInChain | [ReadDevicesRequest](#weebi-fence-service-ReadDevicesRequest) | [IsADeviceInChainResponse](#weebi-fence-service-IsADeviceInChainResponse) | scans all firm&#39;s devices, disregarding user rights / Without deviceId: true if any active device exists (legacy clients). / With deviceId: true if another active device was enrolled earlier than / that device (second&#43; till should pull; the first enrolled till pushes). |
| readDevices | [ReadDevicesRequest](#weebi-fence-service-ReadDevicesRequest) | [.weebi.device.Devices](#weebi-device-Devices) | return only device visible according to user rights |
| generateCodeForPairingDevice | [.weebi.common.chained_ids.ChainIdAndboutiqueId](#weebi-common-chained_ids-ChainIdAndboutiqueId) | [CodeForPairingDevice](#weebi-fence-service-CodeForPairingDevice) | device enrolment follows a different process than user enrolment / generateCodeForPairingDevice is called by web app, it includes chainId and boutiqueId / A device belongs to a boutique TODO rename this create |
| readOnePendingDevice | [ReadDeviceBtqRequest](#weebi-fence-service-ReadDeviceBtqRequest) | [.weebi.device.Device](#weebi-device-Device) | webapp listens to deviceStream awaiting PoS app to createDevice by typing the code |
| createDevice | [PendingDeviceRequest](#weebi-fence-service-PendingDeviceRequest) | [CreateDeviceResponse](#weebi-fence-service-CreateDeviceResponse) | createDevice is called by mobile/desktop app / await lasts for 2 minutes (to be tested) / remove pending |
| updateDevicePassword | [UpdateDevicePasswordRequest](#weebi-fence-service-UpdateDevicePasswordRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | removed as it brings a security risk / rpc authenticateWithDevice (DeviceCredentials) returns (Tokens); |
| deleteOneDevice | [DeleteDeviceRequest](#weebi-fence-service-DeleteDeviceRequest) | [.google.retail.common.StatusResponse](#google-retail-common-StatusResponse) | hard/forever delete |

 



<a name="firm-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## firm.proto



<a name="weebi-firm-CreateFirmRequest"></a>

### CreateFirmRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  | mandatory |
| currency | [string](#string) | optional | Optional ISO 4217 default stamped on firm and first chain/boutique; server fills platform default if omitted. |
| commercial_register_number | [string](#string) | optional | Optional RCCM; copied to first chain &#43; boutique only (not stored on Firm). |
| boutique_mail | [string](#string) | optional | Optional boutique contact email; stamped on the default BoutiquePb. |
| boutique_phone | [string](#string) | optional | Optional boutique phone display string (e.g. &#34;&#43;243 999999&#34;); stamped on the default BoutiquePb. |






<a name="weebi-firm-CreateFirmResponse"></a>

### CreateFirmResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| statusResponse | [google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |  |
| firm | [Firm](#weebi-firm-Firm) |  |  |
| accessToken | [string](#string) |  | Credential minted from the permissions just saved. The caller installs it / and does not sign in again. Empty when the firm was not created. |
| refreshToken | [string](#string) |  |  |
| sessionId | [string](#string) |  | Set when the call carried x-session-id and that web session was updated. |






<a name="weebi-firm-Firm"></a>

### Firm



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| firmId | [string](#string) |  |  |
| name | [string](#string) |  |  |
| subscriptionPlan | [string](#string) |  | **Deprecated.** @deprecated Use licenses[].licensePlan instead. |
| subscriptionSeats | [int32](#int32) |  | **Deprecated.** @deprecated Use licenses[].maxUsers instead (per purchased seat).

1 seat == 1 user/device |
| subscriptionStartTimestampUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  | **Deprecated.** @deprecated Use licenses[].validFrom instead. |
| subscriptionEndTimestampUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  | **Deprecated.** @deprecated Use licenses[].validUntil and LicenseSeat.validUntil instead. |
| status | [bool](#bool) |  |  |
| statusUpdateTimestampUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  | if weebi disables date will be in UTC time not local |
| lastUpdateTimestampUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| lastUpdatedByuserId | [string](#string) |  |  |
| isMailVerified | [bool](#bool) |  |  |
| creationDateUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| stripeCustomerId | [string](#string) |  |  |
| licenses | [weebi.license.License](#weebi-license-License) | repeated | Active licenses. A firm can have multiple licenses (e.g. seat packs, renewals). |
| providerCustomerIds | [Firm.ProviderCustomerIdsEntry](#weebi-firm-Firm-ProviderCustomerIdsEntry) | repeated | Customer IDs per payment provider. Keys: &#34;stripe&#34;, &#34;pawapay&#34;, etc. |
| referralCode | [string](#string) |  | Per-firm referral code. Share with others; 20% commission on referred license sales. |
| referralCreditBalanceCents | [int32](#int32) |  | Referral credit balance in EUR cents. Auto-applied at checkout or cash-out above €15. |
| currency | [string](#string) | optional | ISO 4217 code (e.g. EUR, XOF). Default for new chains/boutiques; resolved with platform default if empty. |
| isDualCurrencyEnabled | [bool](#bool) | optional | When true, clients may show amounts in secondaryDisplayCurrency using per-ticket FX snapshot. |
| secondaryDisplayCurrency | [string](#string) | optional | ISO 4217 secondary display code (e.g. USD). Meaningful when dualCurrencyEnabled is true. |
| closed_years | [weebi.boutique.ClosedYearPb](#weebi-boutique-ClosedYearPb) | repeated | Soft-closed calendar years for SMT (waterfall with chain &#43; boutique). |






<a name="weebi-firm-Firm-ProviderCustomerIdsEntry"></a>

### Firm.ProviderCustomerIdsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |





 

 

 

 



<a name="license-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## license.proto



<a name="weebi-license-License"></a>

### License
A license purchase. One purchase can cover multiple users (seats).
/ Each seat has its own validity period.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| licenseId | [string](#string) |  | Unique id, e.g. from payment provider |
| licensePlan | [LicensePlan](#weebi-license-LicensePlan) |  |  |
| providerProductId | [string](#string) |  |  |
| providerPriceId | [string](#string) |  |  |
| maxUsers | [int32](#int32) |  |  |
| validFrom | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| validUntil | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  | Omitted = lifetime license |
| seats | [LicenseSeat](#weebi-license-LicenseSeat) | repeated |  |
| paymentProvider | [PaymentProvider](#weebi-license-PaymentProvider) |  | Which provider processed this purchase. |
| referredByFirmId | [string](#string) |  | Firm that referred this purchase (referrer). Set when buyer used referrer&#39;s code. |
| creditAppliedCents | [int32](#int32) |  | Amount of referral credit (cents) applied to this purchase. Deducted from buyer&#39;s firm. |
| legalTermsVersionDate | [string](#string) |  | CGV / terms version accepted for this purchase (YYYY-MM-DD). |






<a name="weebi-license-LicenseSeat"></a>

### LicenseSeat
Per-seat validity. Each user (seat) has its own start/end dates.
/ firmId is denormalized for efficient MongoDB queries (no joins).


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| firmId | [string](#string) |  |  |
| userId | [string](#string) |  |  |
| validFrom | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| validUntil | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  | Omitted = lifetime for this seat |





 


<a name="weebi-license-LicensePlan"></a>

### LicensePlan
License plan tiers. Maps to payment provider products (billing_products).

| Name | Number | Description |
| ---- | ------ | ----------- |
| LICENSE_PLAN_UNKNOWN | 0 |  |
| ENTERPRISE | 1 |  |
| PREMIUM | 2 |  |



<a name="weebi-license-PaymentProvider"></a>

### PaymentProvider
Payment provider that processed the purchase.

| Name | Number | Description |
| ---- | ------ | ----------- |
| PAYMENT_PROVIDER_UNKNOWN | 0 |  |
| PAYMENT_PROVIDER_STRIPE | 1 |  |
| PAYMENT_PROVIDER_PAWAPAY | 2 |  |


 

 

 



<a name="stats_service-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## stats_service.proto



<a name="weebi-stats-service-FinancialChartRequest"></a>

### FinancialChartRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| firmId | [string](#string) |  |  |
| boutiqueIds | [string](#string) | repeated |  |
| start | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| end | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| timePeriod | [ChartTimePeriod](#weebi-stats-service-ChartTimePeriod) |  |  |
| metric | [FinancialChartMetric](#weebi-stats-service-FinancialChartMetric) |  |  |
| stackedByBoutique | [bool](#bool) |  |  |






<a name="weebi-stats-service-FinancialChartResponse"></a>

### FinancialChartResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| svgContent | [string](#string) |  |  |





 


<a name="weebi-stats-service-ChartTimePeriod"></a>

### ChartTimePeriod


| Name | Number | Description |
| ---- | ------ | ----------- |
| DAY | 0 |  |
| WEEK | 1 |  |
| MONTH | 2 |  |



<a name="weebi-stats-service-FinancialChartMetric"></a>

### FinancialChartMetric


| Name | Number | Description |
| ---- | ------ | ----------- |
| CASHFLOW_INCOME | 0 |  |
| CASHFLOW_SPENDING | 1 |  |
| ALL_INCOME | 2 |  |
| ALL_SPENDING | 3 |  |


 

 


<a name="weebi-stats-service-StatsService"></a>

### StatsService


| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| getFinancialChart | [FinancialChartRequest](#weebi-stats-service-FinancialChartRequest) | [FinancialChartResponse](#weebi-stats-service-FinancialChartResponse) |  |

 



<a name="user-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## user.proto



<a name="weebi-user-PendingUserRequest"></a>

### PendingUserRequest
used by admins to create users


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mail | [string](#string) |  |  |
| firstname | [string](#string) |  |  |
| lastname | [string](#string) |  |  |
| permissions | [permissions.UserPermissions](#weebi-user-permissions-UserPermissions) |  |  |
| phone | [weebi.common.phone.Phone](#weebi-common-phone-Phone) |  |  |
| password | [string](#string) |  | Same as UserPrivate - no confusion! |
| othersAttributes | [PendingUserRequest.OthersAttributesEntry](#weebi-user-PendingUserRequest-OthersAttributesEntry) | repeated |  |






<a name="weebi-user-PendingUserRequest-OthersAttributesEntry"></a>

### PendingUserRequest.OthersAttributesEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="weebi-user-PendingUserResponse"></a>

### PendingUserResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| statusResponse | [google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |  |
| userPublic | [UserPublic](#weebi-user-UserPublic) |  |  |






<a name="weebi-user-SignUpRequest"></a>

### SignUpRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mail | [string](#string) |  |  |
| firstname | [string](#string) |  |  |
| lastname | [string](#string) |  |  |
| password | [string](#string) |  |  |
| phone | [weebi.common.phone.Phone](#weebi-common-phone-Phone) |  |  |






<a name="weebi-user-SignUpResponse"></a>

### SignUpResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| statusResponse | [google.retail.common.StatusResponse](#google-retail-common-StatusResponse) |  |  |
| userId | [string](#string) |  |  |






<a name="weebi-user-UserPrivate"></a>

### UserPrivate
this is how users are stored in db
/ this model should not be exposed / used by clients
/ because it includes password


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| userId | [string](#string) |  | string userId = 1 [json_name = &#39;userId&#39;]; |
| mail | [string](#string) |  |  |
| firstname | [string](#string) |  |  |
| lastname | [string](#string) |  |  |
| phone | [weebi.common.phone.Phone](#weebi-common-phone-Phone) |  |  |
| passwordEncrypted | [string](#string) |  |  |
| firmId | [string](#string) |  |  |
| permissions | [permissions.UserPermissions](#weebi-user-permissions-UserPermissions) |  |  |
| lastSignIn | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| lastUpdatedByuserId | [string](#string) |  |  |
| lastUpdateTimestampUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| creationDateUTC | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| mustChangePassword | [bool](#bool) |  | Forces password change on first login |
| emailVerificationSent | [bool](#bool) |  | Track if setup email was sent |
| subscriberId | [string](#string) |  | Optional - created when first subscribing to a newsletter 14 |
| othersAttributes | [UserPrivate.OthersAttributesEntry](#weebi-user-UserPrivate-OthersAttributesEntry) | repeated |  |






<a name="weebi-user-UserPrivate-OthersAttributesEntry"></a>

### UserPrivate.OthersAttributesEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="weebi-user-UserPublic"></a>

### UserPublic



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| userId | [string](#string) |  |  |
| mail | [string](#string) |  |  |
| firstname | [string](#string) |  |  |
| lastname | [string](#string) |  |  |
| phone | [weebi.common.phone.Phone](#weebi-common-phone-Phone) |  |  |
| lastSignIn | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| permissions | [permissions.UserPermissions](#weebi-user-permissions-UserPermissions) |  |  |
| mustChangePassword | [bool](#bool) |  | Client needs this to enforce password change |
| othersAttributes | [UserPublic.OthersAttributesEntry](#weebi-user-UserPublic-OthersAttributesEntry) | repeated |  |






<a name="weebi-user-UserPublic-OthersAttributesEntry"></a>

### UserPublic.OthersAttributesEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |





 

 

 

 



<a name="user_permissions-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## user_permissions.proto



<a name="weebi-user-permissions-AccessFull"></a>

### AccessFull



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| hasFullAccess | [bool](#bool) |  |  |






<a name="weebi-user-permissions-AccessLimited"></a>

### AccessLimited



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chainIds | [ChainIds](#weebi-user-permissions-ChainIds) |  |  |
| boutiqueIds | [BoutiqueIds](#weebi-user-permissions-BoutiqueIds) |  |  |






<a name="weebi-user-permissions-ArticleRights"></a>

### ArticleRights



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| rights | [Right](#weebi-user-permissions-Right) | repeated |  |






<a name="weebi-user-permissions-BillingRights"></a>

### BillingRights



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| rights | [Right](#weebi-user-permissions-Right) | repeated |  |






<a name="weebi-user-permissions-BoolRights"></a>

### BoolRights



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| canSeeStats | [bool](#bool) |  |  |
| canExportData | [bool](#bool) |  |  |
| canGiveDiscount | [bool](#bool) |  |  |
| canSetPromo | [bool](#bool) |  |  |
| canStockMovement | [bool](#bool) |  |  |
| canStockInventory | [bool](#bool) |  |  |
| canSpendOutOfCatalog | [bool](#bool) |  |  |
| canPurchase | [bool](#bool) |  |  |
| canImportTickets | [bool](#bool) |  |  |
| canSellOutOfCatalog | [bool](#bool) |  |  |
| canUpdateContactBalanceOffline | [bool](#bool) |  |  |






<a name="weebi-user-permissions-BoutiqueIds"></a>

### BoutiqueIds



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ids | [string](#string) | repeated |  |






<a name="weebi-user-permissions-BoutiqueRights"></a>

### BoutiqueRights



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| rights | [Right](#weebi-user-permissions-Right) | repeated |  |






<a name="weebi-user-permissions-ChainIds"></a>

### ChainIds



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ids | [string](#string) | repeated |  |






<a name="weebi-user-permissions-ChainRights"></a>

### ChainRights



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| rights | [Right](#weebi-user-permissions-Right) | repeated |  |






<a name="weebi-user-permissions-ContactRights"></a>

### ContactRights



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| rights | [Right](#weebi-user-permissions-Right) | repeated |  |






<a name="weebi-user-permissions-FirmRights"></a>

### FirmRights



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| rights | [Right](#weebi-user-permissions-Right) | repeated |  |






<a name="weebi-user-permissions-TicketRights"></a>

### TicketRights
there is no such a thing as updating a ticket, one can simply disable or restore it
/ but for simplicity we will use the same enum Right here, including update


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| rights | [Right](#weebi-user-permissions-Right) | repeated |  |






<a name="weebi-user-permissions-UserManagementRights"></a>

### UserManagementRights



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| rights | [Right](#weebi-user-permissions-Right) | repeated |  |
| canUpdateUserPassword | [bool](#bool) |  |  |






<a name="weebi-user-permissions-UserPermissions"></a>

### UserPermissions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| userId | [string](#string) |  |  |
| firmId | [string](#string) |  |  |
| limitedAccess | [AccessLimited](#weebi-user-permissions-AccessLimited) |  |  |
| fullAccess | [AccessFull](#weebi-user-permissions-AccessFull) |  |  |
| ticketRights | [TicketRights](#weebi-user-permissions-TicketRights) |  |  |
| contactRights | [ContactRights](#weebi-user-permissions-ContactRights) |  |  |
| articleRights | [ArticleRights](#weebi-user-permissions-ArticleRights) |  |  |
| boutiqueRights | [BoutiqueRights](#weebi-user-permissions-BoutiqueRights) |  |  |
| chainRights | [ChainRights](#weebi-user-permissions-ChainRights) |  |  |
| firmRights | [FirmRights](#weebi-user-permissions-FirmRights) |  |  |
| userManagementRights | [UserManagementRights](#weebi-user-permissions-UserManagementRights) |  |  |
| billingRights | [BillingRights](#weebi-user-permissions-BillingRights) |  |  |
| boolRights | [BoolRights](#weebi-user-permissions-BoolRights) |  |  |
| is_firm_creator | [bool](#bool) |  |  |
| has_closed_years | [bool](#bool) |  |  |





 


<a name="weebi-user-permissions-Right"></a>

### Right
user CRUD rights on base models

| Name | Number | Description |
| ---- | ------ | ----------- |
| unknown | 0 |  |
| create | 1 |  |
| read | 2 |  |
| update | 3 |  |
| delete | 4 |  |


 

 

 



<a name="weebi_app_service-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## weebi_app_service.proto



<a name="weebi-weebi_app-service-AppMinVersionRequest"></a>

### AppMinVersionRequest







<a name="weebi-weebi_app-service-AppMinVersionResponse"></a>

### AppMinVersionResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| minVersion | [int32](#int32) |  |  |
| isUpgradeImperative | [bool](#bool) |  |  |





 

 

 


<a name="weebi-weebi_app-service-WeebiAppService"></a>

### WeebiAppService


| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| readAppMinimumVersion | [AppMinVersionRequest](#weebi-weebi_app-service-AppMinVersionRequest) | [AppMinVersionResponse](#weebi-weebi_app-service-AppMinVersionResponse) |  |

 



## Scalar Value Types

| .proto Type | Notes | C++ | Java | Python | Go | C# | PHP | Ruby |
| ----------- | ----- | --- | ---- | ------ | -- | -- | --- | ---- |
| <a name="double" /> double |  | double | double | float | float64 | double | float | Float |
| <a name="float" /> float |  | float | float | float | float32 | float | float | Float |
| <a name="int32" /> int32 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint32 instead. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="int64" /> int64 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint64 instead. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="uint32" /> uint32 | Uses variable-length encoding. | uint32 | int | int/long | uint32 | uint | integer | Bignum or Fixnum (as required) |
| <a name="uint64" /> uint64 | Uses variable-length encoding. | uint64 | long | int/long | uint64 | ulong | integer/string | Bignum or Fixnum (as required) |
| <a name="sint32" /> sint32 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int32s. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="sint64" /> sint64 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int64s. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="fixed32" /> fixed32 | Always four bytes. More efficient than uint32 if values are often greater than 2^28. | uint32 | int | int | uint32 | uint | integer | Bignum or Fixnum (as required) |
| <a name="fixed64" /> fixed64 | Always eight bytes. More efficient than uint64 if values are often greater than 2^56. | uint64 | long | int/long | uint64 | ulong | integer/string | Bignum |
| <a name="sfixed32" /> sfixed32 | Always four bytes. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="sfixed64" /> sfixed64 | Always eight bytes. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="bool" /> bool |  | bool | boolean | boolean | bool | bool | boolean | TrueClass/FalseClass |
| <a name="string" /> string | A string must always contain UTF-8 encoded or 7-bit ASCII text. | string | String | str/unicode | string | string | string | String (UTF-8) |
| <a name="bytes" /> bytes | May contain any arbitrary sequence of bytes. | string | ByteString | str | []byte | ByteString | string | String (ASCII-8BIT) |

