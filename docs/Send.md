

# Send

A sent invoice.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **Integer** | Unique identifier. For POST requests, leave it at &#x60;0&#x60; — the server will assign one automatically. For PUT requests, set it to the id of the record you want to update. |  [optional] |
|**created** | **OffsetDateTime** | Creation date. It is set automatically. |  [optional] [readonly] |
|**version** | **Integer** | Row version, for optimistic concurrency. It is set automatically. |  [optional] [readonly] |
|**userId** | **Integer** | User id. It is set automatically based on the authenticated user. |  [optional] [readonly] |
|**companyId** | **Integer** | Company id. It is set automatically based on the VAT number extracted from the invoice payload (the sender for &#x60;send&#x60;, the recipient for &#x60;receive&#x60;). |  [optional] [readonly] |
|**committente** | **String** | VAT number of the Cessionario/Committente (customer). This is automatically set based on the recipient&#39;s VAT number. |  [optional] [readonly] |
|**prestatore** | **String** | VAT number of the Cedente/Prestatore (vendor). This is automatically set based on the sender&#39;s VAT number. |  [optional] [readonly] |
|**identifier** | **String** | SDI identifier. This is set by the SDI and is guaranteed to be unique within the SDI system. |  [optional] [readonly] |
|**fileName** | **String** | Xml file name. If not provided on send, it will be auto-generated. |  [optional] |
|**format** | **String** | SDI format (FPA12, FPR12, FSM10, ...) |  [optional] |
|**payload** | **String** | Invoice file content, as plain XML text or Base64 of the original file bytes, as described by &#x60;encoding&#x60;. On send, it can be Base64 encoded or plain XML. Received signed files (.p7m) and XML files in an encoding other than UTF-8 are returned in Base64. It is guaranteed to be encrypted at rest. |  |
|**lastUpdate** | **OffsetDateTime** | Last update from SDI. |  [optional] [readonly] |
|**dateSent** | **OffsetDateTime** | When the invoice was sent to SDI. |  [optional] [readonly] |
|**documents** | [**List&lt;DocumentData&gt;**](DocumentData.md) | The invoices included in the payload. This is set by the system, based on the xml content. |  [optional] [readonly] |
|**encoding** | [**EncodingEnum**](#EncodingEnum) | Whether the payload is Base64 encoded or a plain XML (text). |  [optional] |
|**nomeCommittente** | **String** | Business name of the committente (client/buyer) extracted from the invoice XML. |  [optional] [readonly] |
|**metaData** | **Map&lt;String, String&gt;** | Optional metadata, as json. |  [optional] |
|**latestState** | [**LatestStateEnum**](#LatestStateEnum) | Current SDI state of the invoice. Reflects the most recent update received from SDI. Null when no update has been received yet. |  [optional] [readonly] |
|**company** | [**Company**](Company.md) |  |  [optional] |



## Enum: EncodingEnum

| Name | Value |
|---- | -----|
| XML | &quot;Xml&quot; |
| BASE64 | &quot;Base64&quot; |



## Enum: LatestStateEnum

| Name | Value |
|---- | -----|
| INVIATO | &quot;Inviato&quot; |
| CONSEGNATO | &quot;Consegnato&quot; |
| NON_CONSEGNATO | &quot;NonConsegnato&quot; |
| SCARTATO | &quot;Scartato&quot; |
| ACCETTATO_DAL_DESTINATARIO | &quot;AccettatoDalDestinatario&quot; |
| RIFIUTATO_DAL_DESTINATARIO | &quot;RifiutatoDalDestinatario&quot; |
| IMPOSSIBILITA_DI_RECAPITO | &quot;ImpossibilitaDiRecapito&quot; |
| DECORRENZA_TERMINI | &quot;DecorrenzaTermini&quot; |
| ATTESTAZIONE_TRASMISSIONE_FATTURA | &quot;AttestazioneTrasmissioneFattura&quot; |


## Implemented Interfaces

* Serializable


