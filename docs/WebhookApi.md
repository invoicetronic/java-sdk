# WebhookApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**webhookGet**](WebhookApi.md#webhookGet) | **GET** /webhook | List webhooks |
| [**webhookIdDelete**](WebhookApi.md#webhookIdDelete) | **DELETE** /webhook/{id} | Delete a webhook by id |
| [**webhookIdGet**](WebhookApi.md#webhookIdGet) | **GET** /webhook/{id} | Get a webhook by id |
| [**webhookPost**](WebhookApi.md#webhookPost) | **POST** /webhook | Add a webhook |
| [**webhookPut**](WebhookApi.md#webhookPut) | **PUT** /webhook | Update a webhook |
| [**webhookhistoryGet**](WebhookApi.md#webhookhistoryGet) | **GET** /webhookhistory | List webhook history items |
| [**webhookhistoryIdGet**](WebhookApi.md#webhookhistoryIdGet) | **GET** /webhookhistory/{id} | Get a webhook history item by id |


<a id="webhookGet"></a>
# **webhookGet**
> List&lt;WebHook&gt; webhookGet(companyId, page, pageSize, sort, description, enabled, events, url)

List webhooks

Retrieve a paginated list of webhooks. Results can be filtered by company, description, enabled status, events, and URL.  **Webhooks** allow you to receive notifications to an external service when specific events occur, such as invoice creation or status updates. You can subscribe to specific events and receive a notification when they occur.  You can also manage webhooks via the [Dashboard](https://dashboard.invoicetronic.com).  Failed deliveries (any non-2xx response except &#x60;410 Gone&#x60;, or a network error or timeout) are retried up to 7 times, about 1 minute, 5 minutes, 30 minutes, 2 hours, 6 hours, 12 hours and 24 hours after the previous attempt: 8 attempts over about 45 hours. Delivery is therefore *at least once*: use the event &#x60;Id&#x60; in the payload (webhook payloads are PascalCase) to discard duplicates. Each request carries an &#x60;Invoicetronic-Delivery-Attempt&#x60; header with the attempt number. Responding with &#x60;410 Gone&#x60; disables the webhook and stops the retries.  A webhook that fails continuously for 7 days (no successful delivery in between) is automatically disabled (&#x60;enabled&#x60; set to &#x60;false&#x60;) and the account owner is notified by email. To resume deliveries, set &#x60;enabled&#x60; back to &#x60;true&#x60; from the Dashboard or via &#x60;PATCH /webhook/{id}&#x60;.  For more information, see the **[Webhooks documentation page](https://invoicetronic.com/en/docs/webhooks/)**.

### Example
```java
// Import classes:
import com.invoicetronic.sdk.ApiClient;
import com.invoicetronic.sdk.ApiException;
import com.invoicetronic.sdk.Configuration;
import com.invoicetronic.sdk.auth.*;
import com.invoicetronic.sdk.models.*;
import com.invoicetronic.sdk.api.WebhookApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP basic authorization: Basic
    HttpBasicAuth Basic = (HttpBasicAuth) defaultClient.getAuthentication("Basic");
    Basic.setUsername("YOUR USERNAME");
    Basic.setPassword("YOUR PASSWORD");

    WebhookApi apiInstance = new WebhookApi(defaultClient);
    Integer companyId = 56; // Integer | Company id
    Integer page = 1; // Integer | Page number.
    Integer pageSize = 100; // Integer | Items per page. Cannot be greater than 200.
    String sort = "sort_example"; // String | Sort by field. Prefix with '-' for descending order.
    String description = "description_example"; // String | 
    Boolean enabled = true; // Boolean | 
    String events = "events_example"; // String | 
    String url = "url_example"; // String | 
    try {
      List<WebHook> result = apiInstance.webhookGet(companyId, page, pageSize, sort, description, enabled, events, url);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WebhookApi#webhookGet");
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
| **companyId** | **Integer**| Company id | [optional] |
| **page** | **Integer**| Page number. | [optional] [default to 1] |
| **pageSize** | **Integer**| Items per page. Cannot be greater than 200. | [optional] [default to 100] |
| **sort** | **String**| Sort by field. Prefix with &#39;-&#39; for descending order. | [optional] |
| **description** | **String**|  | [optional] |
| **enabled** | **Boolean**|  | [optional] |
| **events** | **String**|  | [optional] |
| **url** | **String**|  | [optional] |

### Return type

[**List&lt;WebHook&gt;**](WebHook.md)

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

<a id="webhookIdDelete"></a>
# **webhookIdDelete**
> WebHook webhookIdDelete(id)

Delete a webhook by id

Delete a webhook subscription by its internal id.  **Webhooks** allow you to receive notifications to an external service when specific events occur, such as invoice creation or status updates. You can subscribe to specific events and receive a notification when they occur.  You can also manage webhooks via the [Dashboard](https://dashboard.invoicetronic.com).  Failed deliveries (any non-2xx response except &#x60;410 Gone&#x60;, or a network error or timeout) are retried up to 7 times, about 1 minute, 5 minutes, 30 minutes, 2 hours, 6 hours, 12 hours and 24 hours after the previous attempt: 8 attempts over about 45 hours. Delivery is therefore *at least once*: use the event &#x60;Id&#x60; in the payload (webhook payloads are PascalCase) to discard duplicates. Each request carries an &#x60;Invoicetronic-Delivery-Attempt&#x60; header with the attempt number. Responding with &#x60;410 Gone&#x60; disables the webhook and stops the retries.  A webhook that fails continuously for 7 days (no successful delivery in between) is automatically disabled (&#x60;enabled&#x60; set to &#x60;false&#x60;) and the account owner is notified by email. To resume deliveries, set &#x60;enabled&#x60; back to &#x60;true&#x60; from the Dashboard or via &#x60;PATCH /webhook/{id}&#x60;.  For more information, see the **[Webhooks documentation page](https://invoicetronic.com/en/docs/webhooks/)**.

### Example
```java
// Import classes:
import com.invoicetronic.sdk.ApiClient;
import com.invoicetronic.sdk.ApiException;
import com.invoicetronic.sdk.Configuration;
import com.invoicetronic.sdk.auth.*;
import com.invoicetronic.sdk.models.*;
import com.invoicetronic.sdk.api.WebhookApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP basic authorization: Basic
    HttpBasicAuth Basic = (HttpBasicAuth) defaultClient.getAuthentication("Basic");
    Basic.setUsername("YOUR USERNAME");
    Basic.setPassword("YOUR PASSWORD");

    WebhookApi apiInstance = new WebhookApi(defaultClient);
    Integer id = 56; // Integer | Item id
    try {
      WebHook result = apiInstance.webhookIdDelete(id);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WebhookApi#webhookIdDelete");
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

[**WebHook**](WebHook.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **422** | Unprocessable Content |  -  |
| **400** | Bad Request |  -  |
| **409** | Conflict |  -  |
| **404** | Not Found |  -  |

<a id="webhookIdGet"></a>
# **webhookIdGet**
> WebHook webhookIdGet(id)

Get a webhook by id

Retrieve a webhook by its internal id.  **Webhooks** allow you to receive notifications to an external service when specific events occur, such as invoice creation or status updates. You can subscribe to specific events and receive a notification when they occur.  You can also manage webhooks via the [Dashboard](https://dashboard.invoicetronic.com).  Failed deliveries (any non-2xx response except &#x60;410 Gone&#x60;, or a network error or timeout) are retried up to 7 times, about 1 minute, 5 minutes, 30 minutes, 2 hours, 6 hours, 12 hours and 24 hours after the previous attempt: 8 attempts over about 45 hours. Delivery is therefore *at least once*: use the event &#x60;Id&#x60; in the payload (webhook payloads are PascalCase) to discard duplicates. Each request carries an &#x60;Invoicetronic-Delivery-Attempt&#x60; header with the attempt number. Responding with &#x60;410 Gone&#x60; disables the webhook and stops the retries.  A webhook that fails continuously for 7 days (no successful delivery in between) is automatically disabled (&#x60;enabled&#x60; set to &#x60;false&#x60;) and the account owner is notified by email. To resume deliveries, set &#x60;enabled&#x60; back to &#x60;true&#x60; from the Dashboard or via &#x60;PATCH /webhook/{id}&#x60;.  For more information, see the **[Webhooks documentation page](https://invoicetronic.com/en/docs/webhooks/)**.

### Example
```java
// Import classes:
import com.invoicetronic.sdk.ApiClient;
import com.invoicetronic.sdk.ApiException;
import com.invoicetronic.sdk.Configuration;
import com.invoicetronic.sdk.auth.*;
import com.invoicetronic.sdk.models.*;
import com.invoicetronic.sdk.api.WebhookApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP basic authorization: Basic
    HttpBasicAuth Basic = (HttpBasicAuth) defaultClient.getAuthentication("Basic");
    Basic.setUsername("YOUR USERNAME");
    Basic.setPassword("YOUR PASSWORD");

    WebhookApi apiInstance = new WebhookApi(defaultClient);
    Integer id = 56; // Integer | Item id
    try {
      WebHook result = apiInstance.webhookIdGet(id);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WebhookApi#webhookIdGet");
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

[**WebHook**](WebHook.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **404** | Not Found |  -  |

<a id="webhookPost"></a>
# **webhookPost**
> WebHook webhookPost(webHook)

Add a webhook

Create a new webhook subscription.  **Webhooks** allow you to receive notifications to an external service when specific events occur, such as invoice creation or status updates. You can subscribe to specific events and receive a notification when they occur.  You can also manage webhooks via the [Dashboard](https://dashboard.invoicetronic.com).  Failed deliveries (any non-2xx response except &#x60;410 Gone&#x60;, or a network error or timeout) are retried up to 7 times, about 1 minute, 5 minutes, 30 minutes, 2 hours, 6 hours, 12 hours and 24 hours after the previous attempt: 8 attempts over about 45 hours. Delivery is therefore *at least once*: use the event &#x60;Id&#x60; in the payload (webhook payloads are PascalCase) to discard duplicates. Each request carries an &#x60;Invoicetronic-Delivery-Attempt&#x60; header with the attempt number. Responding with &#x60;410 Gone&#x60; disables the webhook and stops the retries.  A webhook that fails continuously for 7 days (no successful delivery in between) is automatically disabled (&#x60;enabled&#x60; set to &#x60;false&#x60;) and the account owner is notified by email. To resume deliveries, set &#x60;enabled&#x60; back to &#x60;true&#x60; from the Dashboard or via &#x60;PATCH /webhook/{id}&#x60;.  For more information, see the **[Webhooks documentation page](https://invoicetronic.com/en/docs/webhooks/)**.

### Example
```java
// Import classes:
import com.invoicetronic.sdk.ApiClient;
import com.invoicetronic.sdk.ApiException;
import com.invoicetronic.sdk.Configuration;
import com.invoicetronic.sdk.auth.*;
import com.invoicetronic.sdk.models.*;
import com.invoicetronic.sdk.api.WebhookApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP basic authorization: Basic
    HttpBasicAuth Basic = (HttpBasicAuth) defaultClient.getAuthentication("Basic");
    Basic.setUsername("YOUR USERNAME");
    Basic.setPassword("YOUR PASSWORD");

    WebhookApi apiInstance = new WebhookApi(defaultClient);
    WebHook webHook = new WebHook(); // WebHook | 
    try {
      WebHook result = apiInstance.webhookPost(webHook);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WebhookApi#webhookPost");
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
| **webHook** | [**WebHook**](WebHook.md)|  | |

### Return type

[**WebHook**](WebHook.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created |  -  |
| **403** | Forbidden |  -  |
| **400** | Bad Request |  -  |
| **422** | Unprocessable Content |  -  |

<a id="webhookPut"></a>
# **webhookPut**
> WebHook webhookPut(webHook)

Update a webhook

Update an existing webhook subscription.  **Webhooks** allow you to receive notifications to an external service when specific events occur, such as invoice creation or status updates. You can subscribe to specific events and receive a notification when they occur.  You can also manage webhooks via the [Dashboard](https://dashboard.invoicetronic.com).  Failed deliveries (any non-2xx response except &#x60;410 Gone&#x60;, or a network error or timeout) are retried up to 7 times, about 1 minute, 5 minutes, 30 minutes, 2 hours, 6 hours, 12 hours and 24 hours after the previous attempt: 8 attempts over about 45 hours. Delivery is therefore *at least once*: use the event &#x60;Id&#x60; in the payload (webhook payloads are PascalCase) to discard duplicates. Each request carries an &#x60;Invoicetronic-Delivery-Attempt&#x60; header with the attempt number. Responding with &#x60;410 Gone&#x60; disables the webhook and stops the retries.  A webhook that fails continuously for 7 days (no successful delivery in between) is automatically disabled (&#x60;enabled&#x60; set to &#x60;false&#x60;) and the account owner is notified by email. To resume deliveries, set &#x60;enabled&#x60; back to &#x60;true&#x60; from the Dashboard or via &#x60;PATCH /webhook/{id}&#x60;.  For more information, see the **[Webhooks documentation page](https://invoicetronic.com/en/docs/webhooks/)**.

### Example
```java
// Import classes:
import com.invoicetronic.sdk.ApiClient;
import com.invoicetronic.sdk.ApiException;
import com.invoicetronic.sdk.Configuration;
import com.invoicetronic.sdk.auth.*;
import com.invoicetronic.sdk.models.*;
import com.invoicetronic.sdk.api.WebhookApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP basic authorization: Basic
    HttpBasicAuth Basic = (HttpBasicAuth) defaultClient.getAuthentication("Basic");
    Basic.setUsername("YOUR USERNAME");
    Basic.setPassword("YOUR PASSWORD");

    WebhookApi apiInstance = new WebhookApi(defaultClient);
    WebHook webHook = new WebHook(); // WebHook | 
    try {
      WebHook result = apiInstance.webhookPut(webHook);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WebhookApi#webhookPut");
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
| **webHook** | [**WebHook**](WebHook.md)|  | |

### Return type

[**WebHook**](WebHook.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **422** | Unprocessable Content |  -  |
| **400** | Bad Request |  -  |
| **404** | Not Found |  -  |
| **403** | Forbidden |  -  |

<a id="webhookhistoryGet"></a>
# **webhookhistoryGet**
> List&lt;WebHookHistory&gt; webhookhistoryGet(page, pageSize, sort, webhookId)

List webhook history items

Webhook history items are stored in the database and can be accessed via the API. They are preserved for 15 days in both the live and sandbox environments.  Each delivery attempt is recorded as a separate item: retries of the same event share the same &#x60;event_id&#x60; and have an increasing &#x60;attempt&#x60; number.

### Example
```java
// Import classes:
import com.invoicetronic.sdk.ApiClient;
import com.invoicetronic.sdk.ApiException;
import com.invoicetronic.sdk.Configuration;
import com.invoicetronic.sdk.auth.*;
import com.invoicetronic.sdk.models.*;
import com.invoicetronic.sdk.api.WebhookApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP basic authorization: Basic
    HttpBasicAuth Basic = (HttpBasicAuth) defaultClient.getAuthentication("Basic");
    Basic.setUsername("YOUR USERNAME");
    Basic.setPassword("YOUR PASSWORD");

    WebhookApi apiInstance = new WebhookApi(defaultClient);
    Integer page = 1; // Integer | Page number.
    Integer pageSize = 100; // Integer | Items per page. Cannot be greater than 200.
    String sort = "sort_example"; // String | Sort by field. Prefix with '-' for descending order.
    Integer webhookId = 56; // Integer | WebHook id
    try {
      List<WebHookHistory> result = apiInstance.webhookhistoryGet(page, pageSize, sort, webhookId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WebhookApi#webhookhistoryGet");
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
| **sort** | **String**| Sort by field. Prefix with &#39;-&#39; for descending order. | [optional] |
| **webhookId** | **Integer**| WebHook id | [optional] |

### Return type

[**List&lt;WebHookHistory&gt;**](WebHookHistory.md)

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

<a id="webhookhistoryIdGet"></a>
# **webhookhistoryIdGet**
> WebHookHistory webhookhistoryIdGet(id)

Get a webhook history item by id

Webhook history items are stored in the database and can be accessed via the API. They are preserved for 15 days in both the live and sandbox environments.  Each delivery attempt is recorded as a separate item: retries of the same event share the same &#x60;event_id&#x60; and have an increasing &#x60;attempt&#x60; number.

### Example
```java
// Import classes:
import com.invoicetronic.sdk.ApiClient;
import com.invoicetronic.sdk.ApiException;
import com.invoicetronic.sdk.Configuration;
import com.invoicetronic.sdk.auth.*;
import com.invoicetronic.sdk.models.*;
import com.invoicetronic.sdk.api.WebhookApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP basic authorization: Basic
    HttpBasicAuth Basic = (HttpBasicAuth) defaultClient.getAuthentication("Basic");
    Basic.setUsername("YOUR USERNAME");
    Basic.setPassword("YOUR PASSWORD");

    WebhookApi apiInstance = new WebhookApi(defaultClient);
    Integer id = 56; // Integer | Item id
    try {
      WebHookHistory result = apiInstance.webhookhistoryIdGet(id);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WebhookApi#webhookhistoryIdGet");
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

[**WebHookHistory**](WebHookHistory.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **404** | Not Found |  -  |

