

# Permissions

Permissions of a restricted key, per resource. A missing property means no access to that resource. Each permission cannot exceed the one of the main key the restricted key belongs to.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**company** | [**CompanyEnum**](#CompanyEnum) | Companies: &#x60;Read&#x60; lists and reads them, &#x60;Write&#x60; also creates, updates and deletes them. |  [optional] |
|**send** | [**SendEnum**](#SendEnum) | Outgoing invoices: &#x60;Read&#x60; lists and reads them, &#x60;Write&#x60; also sends and validates invoices. |  [optional] |
|**receive** | [**ReceiveEnum**](#ReceiveEnum) | Incoming invoices: &#x60;Read&#x60; lists and reads them, &#x60;Write&#x60; also deletes them. |  [optional] |
|**webhook** | [**WebhookEnum**](#WebhookEnum) | Webhooks: &#x60;Read&#x60; lists and reads them, &#x60;Write&#x60; also creates, updates and deletes them. |  [optional] |
|**update** | [**UpdateEnum**](#UpdateEnum) | SDI status updates of outgoing invoices. |  [optional] |
|**log** | [**LogEnum**](#LogEnum) | Event log. |  [optional] |
|**webhookhistory** | [**WebhookhistoryEnum**](#WebhookhistoryEnum) | Webhook delivery history. |  [optional] |
|**export** | [**ExportEnum**](#ExportEnum) | Invoice export. |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) | Account status (remaining operations and signatures). |  [optional] |



## Enum: CompanyEnum

| Name | Value |
|---- | -----|
| READ | &quot;Read&quot; |
| WRITE | &quot;Write&quot; |



## Enum: SendEnum

| Name | Value |
|---- | -----|
| READ | &quot;Read&quot; |
| WRITE | &quot;Write&quot; |



## Enum: ReceiveEnum

| Name | Value |
|---- | -----|
| READ | &quot;Read&quot; |
| WRITE | &quot;Write&quot; |



## Enum: WebhookEnum

| Name | Value |
|---- | -----|
| READ | &quot;Read&quot; |
| WRITE | &quot;Write&quot; |



## Enum: UpdateEnum

| Name | Value |
|---- | -----|
| READ | &quot;Read&quot; |



## Enum: LogEnum

| Name | Value |
|---- | -----|
| READ | &quot;Read&quot; |



## Enum: WebhookhistoryEnum

| Name | Value |
|---- | -----|
| READ | &quot;Read&quot; |



## Enum: ExportEnum

| Name | Value |
|---- | -----|
| READ | &quot;Read&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| READ | &quot;Read&quot; |


## Implemented Interfaces

* Serializable


