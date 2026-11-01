# SubkeyApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**subkeyGet**](SubkeyApi.md#subkeyGet) | **GET** /subkey | List restricted keys |
| [**subkeyIdDelete**](SubkeyApi.md#subkeyIdDelete) | **DELETE** /subkey/{id} | Delete a restricted key |
| [**subkeyIdGet**](SubkeyApi.md#subkeyIdGet) | **GET** /subkey/{id} | Get a restricted key by id |
| [**subkeyIdRollPost**](SubkeyApi.md#subkeyIdRollPost) | **POST** /subkey/{id}/roll | Roll the secrets of a restricted key |
| [**subkeyPost**](SubkeyApi.md#subkeyPost) | **POST** /subkey | Add a restricted key |
| [**subkeyPut**](SubkeyApi.md#subkeyPut) | **PUT** /subkey | Update a restricted key |


<a id="subkeyGet"></a>
# **subkeyGet**
> List&lt;SubKey&gt; subkeyGet(page, pageSize, companyId, active, q)

List restricted keys

Retrieve a paginated list of the restricted keys of the calling main key. Secrets are never included.  **Restricted keys** are API keys created under your main key, with the permissions and companies you choose. Use them to give each of your customers, integrations or collaborators only the access they need: a restricted key limited to one company sees only that company&#39;s invoices, updates, webhooks and events.  The [Restricted Keys documentation page](https://invoicetronic.com/en/docs/sub-keys/) covers the whole feature, including managing restricted keys from the Dashboard.  Only a main key can manage restricted keys: a restricted key calling these endpoints gets &#x60;403 Forbidden&#x60; with &#x60;code&#x60; &#x3D; &#x60;subkey_not_allowed&#x60;.  **Onboarding a company in two calls.** Create the company with &#x60;POST /company&#x60;, then create a restricted key limited to it with &#x60;POST /subkey&#x60; and &#x60;company_ids&#x60; &#x3D; &#x60;[&lt;company id&gt;]&#x60;. Hand the key to your customer: it can operate only on that company.  **Secrets are shown once.** &#x60;test_key&#x60; and &#x60;live_key&#x60; are returned only when a key is created or rolled, never by reads. Store them safely. If a secret is lost or exposed, roll the key with &#x60;POST /subkey/{id}/roll&#x60;: its id, permissions, companies and CORS origins stay the same. Pass &#x60;expires_in_hours&#x60; (up to 168) to keep the replaced secrets working while you migrate; without it they stop working at once.  **Permissions** are set per resource. &#x60;company&#x60;, &#x60;send&#x60;, &#x60;receive&#x60; and &#x60;webhook&#x60; accept &#x60;Read&#x60; or &#x60;Write&#x60;; &#x60;update&#x60;, &#x60;log&#x60;, &#x60;webhookhistory&#x60;, &#x60;export&#x60; and &#x60;status&#x60; accept only &#x60;Read&#x60;. A missing resource means no access. Each permission cannot exceed the one of your main key (&#x60;400&#x60;, &#x60;code&#x60; &#x3D; &#x60;permission_exceeds_parent&#x60;). On creation, omitted or empty &#x60;permissions&#x60; copy those of your main key at that moment.  | Resource | &#x60;Read&#x60; | &#x60;Write&#x60; | |---|---|---| | &#x60;company&#x60; | list and read companies | also create, update and delete them | | &#x60;send&#x60; | list and read outgoing invoices | also send and validate invoices | | &#x60;receive&#x60; | list and read incoming invoices | also delete them | | &#x60;webhook&#x60; | list and read webhooks | also create, update and delete them | | &#x60;update&#x60;, &#x60;log&#x60;, &#x60;webhookhistory&#x60;, &#x60;export&#x60;, &#x60;status&#x60; | read | — |  **Companies.** Omitted or empty &#x60;company_ids&#x60; give access to all the companies of your account, including the ones created later. Every id must belong to your account (&#x60;400&#x60;, &#x60;code&#x60; &#x3D; &#x60;company_not_found&#x60;). A restricted key limited to some companies cannot see the companies it creates: use your main key for onboarding.  **Limits.** An account can hold up to 1,000 restricted keys (&#x60;400&#x60;, &#x60;code&#x60; &#x3D; &#x60;subkey_limit_reached&#x60;). Operations performed with restricted keys use the credits of your account. 

### Example
```java
// Import classes:
import com.invoicetronic.sdk.ApiClient;
import com.invoicetronic.sdk.ApiException;
import com.invoicetronic.sdk.Configuration;
import com.invoicetronic.sdk.auth.*;
import com.invoicetronic.sdk.models.*;
import com.invoicetronic.sdk.api.SubkeyApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP basic authorization: Basic
    HttpBasicAuth Basic = (HttpBasicAuth) defaultClient.getAuthentication("Basic");
    Basic.setUsername("YOUR USERNAME");
    Basic.setPassword("YOUR PASSWORD");

    SubkeyApi apiInstance = new SubkeyApi(defaultClient);
    Integer page = 1; // Integer | Page number.
    Integer pageSize = 100; // Integer | Items per page. Cannot be greater than 200.
    Integer companyId = 56; // Integer | Company id
    Boolean active = true; // Boolean | Active keys only (true) or inactive only (false).
    String q = "q_example"; // String | Human-readable label: free-text search.
    try {
      List<SubKey> result = apiInstance.subkeyGet(page, pageSize, companyId, active, q);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling SubkeyApi#subkeyGet");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **page** | **Integer**| Page number. | [optional] [default to 1] |
| **pageSize** | **Integer**| Items per page. Cannot be greater than 200. | [optional] [default to 100] |
| **companyId** | **Integer**| Company id | [optional] |
| **active** | **Boolean**| Active keys only (true) or inactive only (false). | [optional] |
| **q** | **String**| Human-readable label: free-text search. | [optional] |

### Return type

[**List&lt;SubKey&gt;**](SubKey.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad Request |  -  |
| **403** | Forbidden |  -  |

<a id="subkeyIdDelete"></a>
# **subkeyIdDelete**
> SubKey subkeyIdDelete(id)

Delete a restricted key

Delete a restricted key of the calling main key. It stops authenticating at once.  **Restricted keys** are API keys created under your main key, with the permissions and companies you choose. Use them to give each of your customers, integrations or collaborators only the access they need: a restricted key limited to one company sees only that company&#39;s invoices, updates, webhooks and events.  The [Restricted Keys documentation page](https://invoicetronic.com/en/docs/sub-keys/) covers the whole feature, including managing restricted keys from the Dashboard.  Only a main key can manage restricted keys: a restricted key calling these endpoints gets &#x60;403 Forbidden&#x60; with &#x60;code&#x60; &#x3D; &#x60;subkey_not_allowed&#x60;.  **Onboarding a company in two calls.** Create the company with &#x60;POST /company&#x60;, then create a restricted key limited to it with &#x60;POST /subkey&#x60; and &#x60;company_ids&#x60; &#x3D; &#x60;[&lt;company id&gt;]&#x60;. Hand the key to your customer: it can operate only on that company.  **Secrets are shown once.** &#x60;test_key&#x60; and &#x60;live_key&#x60; are returned only when a key is created or rolled, never by reads. Store them safely. If a secret is lost or exposed, roll the key with &#x60;POST /subkey/{id}/roll&#x60;: its id, permissions, companies and CORS origins stay the same. Pass &#x60;expires_in_hours&#x60; (up to 168) to keep the replaced secrets working while you migrate; without it they stop working at once.  **Permissions** are set per resource. &#x60;company&#x60;, &#x60;send&#x60;, &#x60;receive&#x60; and &#x60;webhook&#x60; accept &#x60;Read&#x60; or &#x60;Write&#x60;; &#x60;update&#x60;, &#x60;log&#x60;, &#x60;webhookhistory&#x60;, &#x60;export&#x60; and &#x60;status&#x60; accept only &#x60;Read&#x60;. A missing resource means no access. Each permission cannot exceed the one of your main key (&#x60;400&#x60;, &#x60;code&#x60; &#x3D; &#x60;permission_exceeds_parent&#x60;). On creation, omitted or empty &#x60;permissions&#x60; copy those of your main key at that moment.  | Resource | &#x60;Read&#x60; | &#x60;Write&#x60; | |---|---|---| | &#x60;company&#x60; | list and read companies | also create, update and delete them | | &#x60;send&#x60; | list and read outgoing invoices | also send and validate invoices | | &#x60;receive&#x60; | list and read incoming invoices | also delete them | | &#x60;webhook&#x60; | list and read webhooks | also create, update and delete them | | &#x60;update&#x60;, &#x60;log&#x60;, &#x60;webhookhistory&#x60;, &#x60;export&#x60;, &#x60;status&#x60; | read | — |  **Companies.** Omitted or empty &#x60;company_ids&#x60; give access to all the companies of your account, including the ones created later. Every id must belong to your account (&#x60;400&#x60;, &#x60;code&#x60; &#x3D; &#x60;company_not_found&#x60;). A restricted key limited to some companies cannot see the companies it creates: use your main key for onboarding.  **Limits.** An account can hold up to 1,000 restricted keys (&#x60;400&#x60;, &#x60;code&#x60; &#x3D; &#x60;subkey_limit_reached&#x60;). Operations performed with restricted keys use the credits of your account. 

### Example
```java
// Import classes:
import com.invoicetronic.sdk.ApiClient;
import com.invoicetronic.sdk.ApiException;
import com.invoicetronic.sdk.Configuration;
import com.invoicetronic.sdk.auth.*;
import com.invoicetronic.sdk.models.*;
import com.invoicetronic.sdk.api.SubkeyApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP basic authorization: Basic
    HttpBasicAuth Basic = (HttpBasicAuth) defaultClient.getAuthentication("Basic");
    Basic.setUsername("YOUR USERNAME");
    Basic.setPassword("YOUR PASSWORD");

    SubkeyApi apiInstance = new SubkeyApi(defaultClient);
    Integer id = 56; // Integer | Item id
    try {
      SubKey result = apiInstance.subkeyIdDelete(id);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling SubkeyApi#subkeyIdDelete");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **Integer**| Item id | |

### Return type

[**SubKey**](SubKey.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **404** | Not Found |  -  |
| **403** | Forbidden |  -  |

<a id="subkeyIdGet"></a>
# **subkeyIdGet**
> SubKey subkeyIdGet(id)

Get a restricted key by id

Retrieve a restricted key of the calling main key. Secrets are never included.  **Restricted keys** are API keys created under your main key, with the permissions and companies you choose. Use them to give each of your customers, integrations or collaborators only the access they need: a restricted key limited to one company sees only that company&#39;s invoices, updates, webhooks and events.  The [Restricted Keys documentation page](https://invoicetronic.com/en/docs/sub-keys/) covers the whole feature, including managing restricted keys from the Dashboard.  Only a main key can manage restricted keys: a restricted key calling these endpoints gets &#x60;403 Forbidden&#x60; with &#x60;code&#x60; &#x3D; &#x60;subkey_not_allowed&#x60;.  **Onboarding a company in two calls.** Create the company with &#x60;POST /company&#x60;, then create a restricted key limited to it with &#x60;POST /subkey&#x60; and &#x60;company_ids&#x60; &#x3D; &#x60;[&lt;company id&gt;]&#x60;. Hand the key to your customer: it can operate only on that company.  **Secrets are shown once.** &#x60;test_key&#x60; and &#x60;live_key&#x60; are returned only when a key is created or rolled, never by reads. Store them safely. If a secret is lost or exposed, roll the key with &#x60;POST /subkey/{id}/roll&#x60;: its id, permissions, companies and CORS origins stay the same. Pass &#x60;expires_in_hours&#x60; (up to 168) to keep the replaced secrets working while you migrate; without it they stop working at once.  **Permissions** are set per resource. &#x60;company&#x60;, &#x60;send&#x60;, &#x60;receive&#x60; and &#x60;webhook&#x60; accept &#x60;Read&#x60; or &#x60;Write&#x60;; &#x60;update&#x60;, &#x60;log&#x60;, &#x60;webhookhistory&#x60;, &#x60;export&#x60; and &#x60;status&#x60; accept only &#x60;Read&#x60;. A missing resource means no access. Each permission cannot exceed the one of your main key (&#x60;400&#x60;, &#x60;code&#x60; &#x3D; &#x60;permission_exceeds_parent&#x60;). On creation, omitted or empty &#x60;permissions&#x60; copy those of your main key at that moment.  | Resource | &#x60;Read&#x60; | &#x60;Write&#x60; | |---|---|---| | &#x60;company&#x60; | list and read companies | also create, update and delete them | | &#x60;send&#x60; | list and read outgoing invoices | also send and validate invoices | | &#x60;receive&#x60; | list and read incoming invoices | also delete them | | &#x60;webhook&#x60; | list and read webhooks | also create, update and delete them | | &#x60;update&#x60;, &#x60;log&#x60;, &#x60;webhookhistory&#x60;, &#x60;export&#x60;, &#x60;status&#x60; | read | — |  **Companies.** Omitted or empty &#x60;company_ids&#x60; give access to all the companies of your account, including the ones created later. Every id must belong to your account (&#x60;400&#x60;, &#x60;code&#x60; &#x3D; &#x60;company_not_found&#x60;). A restricted key limited to some companies cannot see the companies it creates: use your main key for onboarding.  **Limits.** An account can hold up to 1,000 restricted keys (&#x60;400&#x60;, &#x60;code&#x60; &#x3D; &#x60;subkey_limit_reached&#x60;). Operations performed with restricted keys use the credits of your account. 

### Example
```java
// Import classes:
import com.invoicetronic.sdk.ApiClient;
import com.invoicetronic.sdk.ApiException;
import com.invoicetronic.sdk.Configuration;
import com.invoicetronic.sdk.auth.*;
import com.invoicetronic.sdk.models.*;
import com.invoicetronic.sdk.api.SubkeyApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP basic authorization: Basic
    HttpBasicAuth Basic = (HttpBasicAuth) defaultClient.getAuthentication("Basic");
    Basic.setUsername("YOUR USERNAME");
    Basic.setPassword("YOUR PASSWORD");

    SubkeyApi apiInstance = new SubkeyApi(defaultClient);
    Integer id = 56; // Integer | Item id
    try {
      SubKey result = apiInstance.subkeyIdGet(id);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling SubkeyApi#subkeyIdGet");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **Integer**| Item id | |

### Return type

[**SubKey**](SubKey.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **404** | Not Found |  -  |
| **403** | Forbidden |  -  |

<a id="subkeyIdRollPost"></a>
# **subkeyIdRollPost**
> SubKeyWithSecrets subkeyIdRollPost(id, expiresInHours)

Roll the secrets of a restricted key

Generate new &#x60;test_key&#x60; and &#x60;live_key&#x60; for a restricted key, keeping its id, permissions, companies and CORS origins. The replaced secrets stop working at once, or after &#x60;expires_in_hours&#x60; to migrate without downtime. The response carries the new secrets: store them safely.  **Restricted keys** are API keys created under your main key, with the permissions and companies you choose. Use them to give each of your customers, integrations or collaborators only the access they need: a restricted key limited to one company sees only that company&#39;s invoices, updates, webhooks and events.  The [Restricted Keys documentation page](https://invoicetronic.com/en/docs/sub-keys/) covers the whole feature, including managing restricted keys from the Dashboard.  Only a main key can manage restricted keys: a restricted key calling these endpoints gets &#x60;403 Forbidden&#x60; with &#x60;code&#x60; &#x3D; &#x60;subkey_not_allowed&#x60;.  **Onboarding a company in two calls.** Create the company with &#x60;POST /company&#x60;, then create a restricted key limited to it with &#x60;POST /subkey&#x60; and &#x60;company_ids&#x60; &#x3D; &#x60;[&lt;company id&gt;]&#x60;. Hand the key to your customer: it can operate only on that company.  **Secrets are shown once.** &#x60;test_key&#x60; and &#x60;live_key&#x60; are returned only when a key is created or rolled, never by reads. Store them safely. If a secret is lost or exposed, roll the key with &#x60;POST /subkey/{id}/roll&#x60;: its id, permissions, companies and CORS origins stay the same. Pass &#x60;expires_in_hours&#x60; (up to 168) to keep the replaced secrets working while you migrate; without it they stop working at once.  **Permissions** are set per resource. &#x60;company&#x60;, &#x60;send&#x60;, &#x60;receive&#x60; and &#x60;webhook&#x60; accept &#x60;Read&#x60; or &#x60;Write&#x60;; &#x60;update&#x60;, &#x60;log&#x60;, &#x60;webhookhistory&#x60;, &#x60;export&#x60; and &#x60;status&#x60; accept only &#x60;Read&#x60;. A missing resource means no access. Each permission cannot exceed the one of your main key (&#x60;400&#x60;, &#x60;code&#x60; &#x3D; &#x60;permission_exceeds_parent&#x60;). On creation, omitted or empty &#x60;permissions&#x60; copy those of your main key at that moment.  | Resource | &#x60;Read&#x60; | &#x60;Write&#x60; | |---|---|---| | &#x60;company&#x60; | list and read companies | also create, update and delete them | | &#x60;send&#x60; | list and read outgoing invoices | also send and validate invoices | | &#x60;receive&#x60; | list and read incoming invoices | also delete them | | &#x60;webhook&#x60; | list and read webhooks | also create, update and delete them | | &#x60;update&#x60;, &#x60;log&#x60;, &#x60;webhookhistory&#x60;, &#x60;export&#x60;, &#x60;status&#x60; | read | — |  **Companies.** Omitted or empty &#x60;company_ids&#x60; give access to all the companies of your account, including the ones created later. Every id must belong to your account (&#x60;400&#x60;, &#x60;code&#x60; &#x3D; &#x60;company_not_found&#x60;). A restricted key limited to some companies cannot see the companies it creates: use your main key for onboarding.  **Limits.** An account can hold up to 1,000 restricted keys (&#x60;400&#x60;, &#x60;code&#x60; &#x3D; &#x60;subkey_limit_reached&#x60;). Operations performed with restricted keys use the credits of your account. 

### Example
```java
// Import classes:
import com.invoicetronic.sdk.ApiClient;
import com.invoicetronic.sdk.ApiException;
import com.invoicetronic.sdk.Configuration;
import com.invoicetronic.sdk.auth.*;
import com.invoicetronic.sdk.models.*;
import com.invoicetronic.sdk.api.SubkeyApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP basic authorization: Basic
    HttpBasicAuth Basic = (HttpBasicAuth) defaultClient.getAuthentication("Basic");
    Basic.setUsername("YOUR USERNAME");
    Basic.setPassword("YOUR PASSWORD");

    SubkeyApi apiInstance = new SubkeyApi(defaultClient);
    Integer id = 56; // Integer | Item id
    Integer expiresInHours = 56; // Integer | Hours the replaced secrets keep working, from 1 to 168. When omitted, they stop working at once.
    try {
      SubKeyWithSecrets result = apiInstance.subkeyIdRollPost(id, expiresInHours);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling SubkeyApi#subkeyIdRollPost");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **Integer**| Item id | |
| **expiresInHours** | **Integer**| Hours the replaced secrets keep working, from 1 to 168. When omitted, they stop working at once. | [optional] |

### Return type

[**SubKeyWithSecrets**](SubKeyWithSecrets.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **404** | Not Found |  -  |
| **400** | Bad Request |  -  |
| **403** | Forbidden |  -  |

<a id="subkeyPost"></a>
# **subkeyPost**
> SubKeyWithSecrets subkeyPost(subKeyRequest)

Add a restricted key

Create a restricted key under the calling main key. The response is the only one carrying &#x60;test_key&#x60; and &#x60;live_key&#x60;, together with the one of a roll: store them safely.  **Restricted keys** are API keys created under your main key, with the permissions and companies you choose. Use them to give each of your customers, integrations or collaborators only the access they need: a restricted key limited to one company sees only that company&#39;s invoices, updates, webhooks and events.  The [Restricted Keys documentation page](https://invoicetronic.com/en/docs/sub-keys/) covers the whole feature, including managing restricted keys from the Dashboard.  Only a main key can manage restricted keys: a restricted key calling these endpoints gets &#x60;403 Forbidden&#x60; with &#x60;code&#x60; &#x3D; &#x60;subkey_not_allowed&#x60;.  **Onboarding a company in two calls.** Create the company with &#x60;POST /company&#x60;, then create a restricted key limited to it with &#x60;POST /subkey&#x60; and &#x60;company_ids&#x60; &#x3D; &#x60;[&lt;company id&gt;]&#x60;. Hand the key to your customer: it can operate only on that company.  **Secrets are shown once.** &#x60;test_key&#x60; and &#x60;live_key&#x60; are returned only when a key is created or rolled, never by reads. Store them safely. If a secret is lost or exposed, roll the key with &#x60;POST /subkey/{id}/roll&#x60;: its id, permissions, companies and CORS origins stay the same. Pass &#x60;expires_in_hours&#x60; (up to 168) to keep the replaced secrets working while you migrate; without it they stop working at once.  **Permissions** are set per resource. &#x60;company&#x60;, &#x60;send&#x60;, &#x60;receive&#x60; and &#x60;webhook&#x60; accept &#x60;Read&#x60; or &#x60;Write&#x60;; &#x60;update&#x60;, &#x60;log&#x60;, &#x60;webhookhistory&#x60;, &#x60;export&#x60; and &#x60;status&#x60; accept only &#x60;Read&#x60;. A missing resource means no access. Each permission cannot exceed the one of your main key (&#x60;400&#x60;, &#x60;code&#x60; &#x3D; &#x60;permission_exceeds_parent&#x60;). On creation, omitted or empty &#x60;permissions&#x60; copy those of your main key at that moment.  | Resource | &#x60;Read&#x60; | &#x60;Write&#x60; | |---|---|---| | &#x60;company&#x60; | list and read companies | also create, update and delete them | | &#x60;send&#x60; | list and read outgoing invoices | also send and validate invoices | | &#x60;receive&#x60; | list and read incoming invoices | also delete them | | &#x60;webhook&#x60; | list and read webhooks | also create, update and delete them | | &#x60;update&#x60;, &#x60;log&#x60;, &#x60;webhookhistory&#x60;, &#x60;export&#x60;, &#x60;status&#x60; | read | — |  **Companies.** Omitted or empty &#x60;company_ids&#x60; give access to all the companies of your account, including the ones created later. Every id must belong to your account (&#x60;400&#x60;, &#x60;code&#x60; &#x3D; &#x60;company_not_found&#x60;). A restricted key limited to some companies cannot see the companies it creates: use your main key for onboarding.  **Limits.** An account can hold up to 1,000 restricted keys (&#x60;400&#x60;, &#x60;code&#x60; &#x3D; &#x60;subkey_limit_reached&#x60;). Operations performed with restricted keys use the credits of your account. 

### Example
```java
// Import classes:
import com.invoicetronic.sdk.ApiClient;
import com.invoicetronic.sdk.ApiException;
import com.invoicetronic.sdk.Configuration;
import com.invoicetronic.sdk.auth.*;
import com.invoicetronic.sdk.models.*;
import com.invoicetronic.sdk.api.SubkeyApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP basic authorization: Basic
    HttpBasicAuth Basic = (HttpBasicAuth) defaultClient.getAuthentication("Basic");
    Basic.setUsername("YOUR USERNAME");
    Basic.setPassword("YOUR PASSWORD");

    SubkeyApi apiInstance = new SubkeyApi(defaultClient);
    SubKeyRequest subKeyRequest = new SubKeyRequest(); // SubKeyRequest | 
    try {
      SubKeyWithSecrets result = apiInstance.subkeyPost(subKeyRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling SubkeyApi#subkeyPost");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **subKeyRequest** | [**SubKeyRequest**](SubKeyRequest.md)|  | |

### Return type

[**SubKeyWithSecrets**](SubKeyWithSecrets.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created |  -  |
| **400** | Bad Request |  -  |
| **403** | Forbidden |  -  |

<a id="subkeyPut"></a>
# **subkeyPut**
> SubKey subkeyPut(subKeyUpdate)

Update a restricted key

Replace the description, active flag, permissions, companies and CORS origins of a restricted key. Omitted &#x60;permissions&#x60;, &#x60;company_ids&#x60; or &#x60;cors_origins&#x60; mean none. A stale &#x60;version&#x60; fails with &#x60;422&#x60;.  **Restricted keys** are API keys created under your main key, with the permissions and companies you choose. Use them to give each of your customers, integrations or collaborators only the access they need: a restricted key limited to one company sees only that company&#39;s invoices, updates, webhooks and events.  The [Restricted Keys documentation page](https://invoicetronic.com/en/docs/sub-keys/) covers the whole feature, including managing restricted keys from the Dashboard.  Only a main key can manage restricted keys: a restricted key calling these endpoints gets &#x60;403 Forbidden&#x60; with &#x60;code&#x60; &#x3D; &#x60;subkey_not_allowed&#x60;.  **Onboarding a company in two calls.** Create the company with &#x60;POST /company&#x60;, then create a restricted key limited to it with &#x60;POST /subkey&#x60; and &#x60;company_ids&#x60; &#x3D; &#x60;[&lt;company id&gt;]&#x60;. Hand the key to your customer: it can operate only on that company.  **Secrets are shown once.** &#x60;test_key&#x60; and &#x60;live_key&#x60; are returned only when a key is created or rolled, never by reads. Store them safely. If a secret is lost or exposed, roll the key with &#x60;POST /subkey/{id}/roll&#x60;: its id, permissions, companies and CORS origins stay the same. Pass &#x60;expires_in_hours&#x60; (up to 168) to keep the replaced secrets working while you migrate; without it they stop working at once.  **Permissions** are set per resource. &#x60;company&#x60;, &#x60;send&#x60;, &#x60;receive&#x60; and &#x60;webhook&#x60; accept &#x60;Read&#x60; or &#x60;Write&#x60;; &#x60;update&#x60;, &#x60;log&#x60;, &#x60;webhookhistory&#x60;, &#x60;export&#x60; and &#x60;status&#x60; accept only &#x60;Read&#x60;. A missing resource means no access. Each permission cannot exceed the one of your main key (&#x60;400&#x60;, &#x60;code&#x60; &#x3D; &#x60;permission_exceeds_parent&#x60;). On creation, omitted or empty &#x60;permissions&#x60; copy those of your main key at that moment.  | Resource | &#x60;Read&#x60; | &#x60;Write&#x60; | |---|---|---| | &#x60;company&#x60; | list and read companies | also create, update and delete them | | &#x60;send&#x60; | list and read outgoing invoices | also send and validate invoices | | &#x60;receive&#x60; | list and read incoming invoices | also delete them | | &#x60;webhook&#x60; | list and read webhooks | also create, update and delete them | | &#x60;update&#x60;, &#x60;log&#x60;, &#x60;webhookhistory&#x60;, &#x60;export&#x60;, &#x60;status&#x60; | read | — |  **Companies.** Omitted or empty &#x60;company_ids&#x60; give access to all the companies of your account, including the ones created later. Every id must belong to your account (&#x60;400&#x60;, &#x60;code&#x60; &#x3D; &#x60;company_not_found&#x60;). A restricted key limited to some companies cannot see the companies it creates: use your main key for onboarding.  **Limits.** An account can hold up to 1,000 restricted keys (&#x60;400&#x60;, &#x60;code&#x60; &#x3D; &#x60;subkey_limit_reached&#x60;). Operations performed with restricted keys use the credits of your account. 

### Example
```java
// Import classes:
import com.invoicetronic.sdk.ApiClient;
import com.invoicetronic.sdk.ApiException;
import com.invoicetronic.sdk.Configuration;
import com.invoicetronic.sdk.auth.*;
import com.invoicetronic.sdk.models.*;
import com.invoicetronic.sdk.api.SubkeyApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP basic authorization: Basic
    HttpBasicAuth Basic = (HttpBasicAuth) defaultClient.getAuthentication("Basic");
    Basic.setUsername("YOUR USERNAME");
    Basic.setPassword("YOUR PASSWORD");

    SubkeyApi apiInstance = new SubkeyApi(defaultClient);
    SubKeyUpdate subKeyUpdate = new SubKeyUpdate(); // SubKeyUpdate | 
    try {
      SubKey result = apiInstance.subkeyPut(subKeyUpdate);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling SubkeyApi#subkeyPut");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **subKeyUpdate** | [**SubKeyUpdate**](SubKeyUpdate.md)|  | |

### Return type

[**SubKey**](SubKey.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **404** | Not Found |  -  |
| **400** | Bad Request |  -  |
| **422** | Unprocessable Content |  -  |
| **403** | Forbidden |  -  |

