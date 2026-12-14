# 📄 Netfly Peppol REST API – Documentation v 4.0

Welcome to the Netfly Peppol REST API documentation. This API is designed to allow secure and efficient exchange of business documents (such as invoices) with the Peppol network. In addition to sending and receiving documents, it also allows clients to manage their own list of Peppol participants through a RESTful interface.

## ✨ Features

- 🔐 Token-based authentication via Auth0 (OAuth 2.0 Client Credentials)
- 📤 Send UBL-based XML documents into the Peppol network
- 📥 Retrieve incoming Peppol documents assigned to your organization
- 📃 Get a list of all sent and received documents
- 👥 Manage your own Peppol participants (create, update, delete, list)
- 🔔 Push data to your ERP (Webhook)

## 🏗️ Architecture

The API is built on modern programing languages and is protected by Auth0 Authorization Server with OAuth2 flow (JWT tokens). All endpoints accept and return data in JSON or XML format, depending on the operation. The system is designed to interoperate with ERP systems via REST calls, making integration flexible and secure.

## 🧾 Version

- API Version: 4.0
- Last Update: July 20, 2026

## 🧰 Requirements

- Auth0 Client ID and Secret (provided by Netfly)
- Proper Peppol-compliant XML document format (UBL 2.1 or equivalent)
- HTTPS connectivity to the Netfly API host

> ℹ️ Each request to the API must be authenticated using a valid JWT token obtained from the Auth0 token endpoint. See Authentication section for details.


---
# 🌍 API Environments: Test & Production

The Netfly Peppol REST API is available in two distinct environments:

- ✅ TEST Mode — for development, integration, and validation purposes.
- 🚀 PRODUCTION Mode — for live usage in production workflows.

Each environment has its own base URL, authentication domain, and credentials. Users will receive separate Client ID and Client Secret values for each mode.

## 🔐 Authentication Settings

When authenticating with Auth0, you must use the correct audience and token URL depending on the environment.

| Environment | Auth0 Domain                  | Audience URL                                             |
|-------------|-------------------------------|-----------------------------------------------------------|
| TEST        | https://netfly-test.eu.auth0.com | https://netfly-test.eu.auth0.com/api/v2/                |
| PRODUCTION  | https://netfly-go.eu.auth0.com  | https://netfly-go.eu.auth0.com/api/v2/                  |

> 🧠 Note: The audience must match exactly. Incorrect values will result in authentication failure.

## 🌐 REST API Base URLs

All endpoints are prefixed by a base URL that depends on the selected environment.

| Environment | API Base URL                          |
|-------------|----------------------------------------|
| TEST        | https://peppol2.netfly.be              |
| PRODUCTION  | https://service.netfly.eu.com          |

> ⚠️ Only use the Production environment once your integration has been approved by Netfly and is ready for live operations.

## 📋 Credentials Management

You will receive two sets of credentials:

- One Client ID and Client Secret for the TEST environment
- A separate Client ID and Client Secret for the PRODUCTION environment

Never mix credentials or use TEST credentials in production or vice versa.

## 🧪 Best Practices

- Test thoroughly in the TEST environment before switching to PRODUCTION.
- Validate all participant identifiers, payload formats, and headers.
- Ensure your server uses HTTPS for all requests.


---
# 🔐 Authentication via Auth0

Before accessing any Netfly Peppol API endpoints, you must authenticate via Auth0 using the OAuth 2.0 Client Credentials Flow.
This will provide you with a JWT (JSON Web Token) that must be included in the Authorization header of your API requests.

## ✅ Sample Authentication Request (curl)

Here is an example of how to retrieve your access token using curl:

```bash
curl --request POST \
  --url https://netfly-test.eu.auth0.com/oauth/token \
  --header 'Content-Type: application/json' \
  --data '{
    "client_id": "YOUR_CLIENT_ID",
    "client_secret": "YOUR_CLIENT_SECRET",
    "audience": "https://netfly-test.eu.auth0.com/api/v2/",
    "grant_type": "client_credentials"
  }'
```

Replace:

- YOUR_CLIENT_ID with the actual Client ID assigned to your application
- YOUR_CLIENT_SECRET with your corresponding secret

> 🔐 Note: Ensure you are using the correct audience and Auth0 domain that matches your environment (TEST or PRODUCTION). See [API Environments](#🌍-api-environments-test--production) for reference.

## 📥 Sample JSON Response

If the request is successful, Auth0 will return a JSON response like the following:

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...Abc123XYZ",
  "expires_in": 86400,
  "token_type": "Bearer"
}
```

Only the access_token is required for calling the API.

## 🔄 Token Expiration

- The token is valid for 24 hours (86400 seconds).
- When it expires, you must request a new token using the same authentication request.

## 📎 Usage in API Calls

Once you have the token, include it in the Authorization header of your HTTP requests like this:

```http
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...Abc123XYZ
```

This ensures that your client is authenticated and authorized to interact with Netfly’s API endpoints.


---
# 📤 Send Business Document to Peppol Network

This endpoint allows an authenticated client to send a business document (e.g., Invoice or Credit Note) to the Peppol network.
The document must be conformant with the Peppol BIS Billing 3.0 standard and encoded in XML.
Authentication is required via a Bearer token issued by the Netfly Auth0 server.

### 🌐 Endpoint
`POST /netfly/sendDocument`

### Headers
- `Authorization: Bearer YOUR_ACCESS_TOKEN`
- `Content-Type: application/xml`

### Request Body
Binary XML file (UBL Invoice or Credit Note conformant with Peppol BIS Billing 3.0).

### 🧪 cURL Example
```bash
curl -X POST https://peppol2.netfly.be/netfly/sendDocument \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/xml" \
  --data-binary @path/to/invoice.xml
```

### ✅ Successful Response
```json
{
  "success": true,
  "message": "document approuved for sending",
  "code": "SA001"
}
```

### ❌ Unsuccessful Response
```json
{
  "success": false,
  "message": "undetermined UBL (unable to determine UBL)",
  "code": "SE003"
}
```

📘 This method is ideal for clients wishing to integrate their ERP system directly with the Peppol infrastructure using standardized UBL documents.


---
# 📄 Retrieve List of Business Documents

This endpoint allows a client to retrieve a list of business documents that have been sent to or received from the Peppol network.

The response contains detailed information for each document, such as:

- Internal ID
- Submission/Reception date
- Sender and Recipient Peppol Identifiers
- Original document ID
- Document type and VESID
- Country of origin
- Submission status
- Retry count and feedback
- Internal file name (used to retrieve the full XML document later)

⚠️ The internal document ID is required for fetching the full XML file via the receiveDocument endpoint.

### 🌐 Endpoint
`GET /netfly/documentsList`

### 🔧 Required Parameters

This endpoint supports the following query parameters:

| Parameter   | Description                              | Format              | Required |
|-------------|------------------------------------------|---------------------|----------|
| `startDate` | Start of search interval (UTC timestamp) | `yyyyMMddHHmmss`    | Yes      |
| `endDate`   | End of search interval (UTC timestamp)   | `yyyyMMddHHmmss`    | Yes      |
| `flow`      | Flow direction                           | `in` or `out`       | Yes      |

### 🧪 cURL Example

```bash
curl -X GET "https://peppol2.netfly.be/netfly/documentsList?startDate=20250201000000&endDate=20250430235959&flow=out" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### ✅ Successful Response

```json
[
  {
    "id": 6,
    "inputDate": "2025-03-16T09:16:40Z",
    "clientNumber": "0001",
    "sender": "9925:BE0475689186",
    "recipient": "9925:BE0426616985",
    "documentId": "Snippet_001",
    "documentType": "urn:fdc:peppol.eu:2017:poacc:billing:01:1.0",
    "documentVesid": "eu.peppol.bis3:invoice:latest-active",
    "country": "BE",
    "status": "OK",
    "feedback": "SUCCESSFULLY SUBMITTED TO AP",
    "retries": 1,
    "lastTry": "2025-03-16T09:18:56Z",
    "fileName": "fc7b5afc-173c-412e-ac66-0d27415a30f7.xml",
    "apMessage": ""
  }
]
```

### ❌ Sample Error or Retry Status

```json
[
  {
    "id": 7,
    "inputDate": "2025-04-12T20:03:25Z",
    "clientNumber": "0001",
    "sender": "9925:BE0475689186",
    "recipient": "9925:BE0426616985",
    "documentId": "Snippet1",
    "documentType": "urn:fdc:peppol.eu:2017:poacc:billing:01:1.0",
    "documentVesid": "eu.peppol.bis3:invoice:latest-active",
    "country": "BE",
    "status": "RETRY",
    "feedback": "SUBMISSION TO AP FAILED",
    "retries": 2,
    "lastTry": "2025-04-12T20:12:27Z",
    "fileName": "2d77c966-c85a-4a34-9d69-4ad063f0cffd.xml",
    "apMessage": "Failed to resolve 'ht2raww3yfofj35goyqz6zavl3qxesvbpv4qkdnroovk64keyfoq.iso6523-actorid-upis.acc.edelivery.tech.ec.europa.eu' and service 'Meta:SMP' to a DNS U-NAPTR"
  }
]
```

### 📝 Notes

- The endpoint is read-only and supports only GET requests.
- If no documents match the criteria, an empty list is returned.
- This endpoint is useful to identify document submission status and track errors if any.


---
# 📥 Receive Business Document from Peppol Network

This endpoint allows a client to retrieve a previously received (or sent) Peppol BIS Billing 3.0 document in XML format from the Netfly Access Point.
Netfly’s Access Point (AP) can only receive documents on behalf of participants that are registered in an SMP (Service Metadata Publisher) pointing to Netfly. Optionally, clients can configure email notifications to be sent when a new document arrives.
This endpoint can also be used to retrieve a previously sent document by specifying the appropriate document ID and flow direction (`in` or `out`).

### 🌐 Endpoint
`GET /netfly/receiveDocument`

### 📥 Parameters

| Name     | Type   | Required | Description                                 |
|----------|--------|----------|---------------------------------------------|
| docId    | int    | Yes      | Internal file ID (as returned by documentsList) |
| flow     | string | Yes      | Either `in` or `out`                        |

### 🧪 cURL Example

```bash
curl -X GET "https://peppol2.netfly.be/netfly/receiveDocument?docId=1234&flow=in" \ 
     -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### ✅ Successful Response
Returns the full XML document in Peppol BIS Billing 3.0 format. Here’s a truncated example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Invoice xmlns="urn:oasis:names:specification:ubl:schema:xsd:Invoice-2">
    <cbc:ID>Snippet1</cbc:ID>
    <cbc:IssueDate>2017-11-13</cbc:IssueDate>
    ...
</Invoice>
```

> ℹ️ Full XML structure is omitted in the documentation for brevity.

### ❌ Error Response

If the document is not found or does not belong to the authenticated client:

```json
{
  "success": false,
  "message": "no document found with the provided ID",
  "code": "RE000"
}
```


---
# 📌 Add Participant

This endpoint allows the API user to register their own participants, who can then be declared as **senders** in Peppol-compliant business documents. For instance, the "supplier party" in a Peppol invoice must correspond to a participant previously declared by the user.
Netfly validates that each participant is registered in the Peppol network before allowing its creation via this endpoint.

### 🌐 Endpoint
`POST /netfly/participantManagement`

### 📥 Request Format

The request must be sent as JSON and include the following headers:

- `Authorization: Bearer YOUR_ACCESS_TOKEN`
- `Content-Type: application/json`

### 🧪 cURL Example

```bash
curl -X POST https://peppol2.netfly.be/netfly/participantManagement \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Company SA",
    "street": "Rue de la Station",
    "streetNr": "212",
    "zip": "4219",
    "city": "Wasseiges",
    "country": "BE",
    "participantId": "0123456789",
    "participantScheme": "0208",
    "participantPrefix": "iso6523-actorid-upis",
    "webURI": "https://www.company.be",
    "contactType": "CEO",
    "contactName": "John Doe",
    "contactPhone": "+32 475 123456",
    "contactEmail": "john@company.be",
    "documentTypes": [
      "PEPPOL_BIS_BILLING_UBL_INVOICE_V3",
      "PEPPOL_BIS_BILLING_UBL_CREDITNOTE_V3",
      "PEPPOL_INVOICE_RESPONSE_3",
      "PEPPOL_ORDER_TRANSACTION_3",
      "EN_16931_CII_INVOICE",
      "PEPPOL_BIS_SELF_BILLING_UBL_INVOICE_V3",
      "PEPPOL_BIS_SELF_BILLING_UBL_CREDIT_NOTE_V3"
    ]
}'
```

### ✅ Successful Response

```json
{
  "success": true,
  "message": "Participant created successfully",
  "code": "PMC00"
}
```

### ❌ Error Response Example

```json
{
  "success": false,
  "message": "Duplicate participant identifier",
  "code": "PMC06"
}
```

💡 Note: Ensure that all required fields are correctly formatted and that the participant already exists in the Peppol network (Netfly will perform this validation automatically).

Before creating a participant, Netfly checks where it is registered in the Peppol network:

- A participant already registered with another Peppol service provider is refused with `PMC14` (HTTP 400). The message names the other SMP. A migration from that provider is needed first.
- `PMC17` (HTTP 503) means this check could not be done at that moment. Nothing was created: send the same request again after a few seconds.
- `PMC18` (HTTP 500) means the Netfly SMP could not register the participant. Nothing was created.

Maximum lengths, in characters: `name` and `street` 250; `streetNr` and `zip` 20; `city`, `participantId`, `webURI`, `contactType`, `contactName`, `contactPhone` and `contactEmail` 125. A longer value is refused with `PMC19` (HTTP 400) when creating and `PMU18` (HTTP 400) when updating; the message names each field, for example `too long: zip (33 characters, maximum 20)`. Nothing is created or changed, and values are never shortened.


---
# 📝 Update a Participant

This endpoint allows the API user to update an existing participant record. It is used when information such as the contact person, company name, or website needs to be changed. Netfly API verifies that the participant still exists and is valid in the Peppol network.

Just like the Add Participant endpoint, this API requires all participant information and validates it against the Peppol registry.

🔁 The participant must already exist in the database and must belong to the authenticated client.

### 🌐 Endpoint  
`PUT /netfly/participantManagement`

### 🧪 cURL Example

```bash
curl -X PUT https://peppol2.netfly.be/netfly/participantManagement \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Company SA",
    "street": "Rue de la Station",
    "streetNr": "212",
    "zip": "4219",
    "city": "Wasseiges",
    "country": "BE",
    "participantId": "be0123456789",
    "participantScheme": "9925",
    "participantPrefix": "iso6523-actorid-upis",
    "webURI": "https://www.company.be",
    "contactType": "OWNER",
    "contactName": "John Doe",
    "contactPhone": "+32 475 123456",
    "contactEmail": "john@company.be",
    "documentTypes": [
      "PEPPOL_BIS_BILLING_UBL_INVOICE_V3",
      "PEPPOL_ORDER_TRANSACTION_3"
    ]
}'
```

### ✅ Successful Response

```json
{
  "success": true,
  "code": "PMU00",
  "message": "Participant updated successfully",
  "addedDocumentTypes": ["PEPPOL_ORDER_TRANSACTION_3"],
  "deletedDocumentTypes": ["PEPPOL_BIS_BILLING_UBL_CREDITNOTE_V3"]
}
```

### ❌ Unsuccessful Response

```json
{
  "success": false,
  "message": "Participant prefix is incorrect - must be iso6523-actorid-upis",
  "code": "PMU05"
}
```


---
# 🔍 Participants List

This endpoint allows an API user to retrieve a list of their registered participants. It is especially useful to verify or manage participant metadata such as contact information and registration identifiers.

### 🌐 Endpoint
`GET /netfly/participantsList`

### 📥 Optional Query Parameters

You can use any combination of the following parameters:

- `name` — Partial or full name of the participant (e.g., "Netfly")
- `contactName` — Partial or full contact person name (e.g., "Robert")
- `contactEmail` — Email address of the contact person
- `participantId` — Participant identifier (e.g., "be0475689186")

If no parameters are provided, all participants belonging to the authenticated client will be returned.

### 🧪 cURL Example

```bash
curl -X GET "https://peppol2.netfly.be/netfly/participantsList?name=Netfly&contactName=Robert&contactEmail=robert@netfly.be&participantId=be0475689186" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### ✅ Successful Response

```json
[
  {
    "id": 1,
    "name": "Netfly Srl",
    "country": "BE",
    "countryName": "BE",
    "participantId": "be0475689186",
    "participantScheme": "9925",
    "participantPrefix": "iso6523-actorid-upis",
    "webURI": "www.netfly.eu.com",
    "contactType": "Owner",
    "contactName": "Robert Kowinski",
    "contactPhone": "+32 486 243 141",
    "contactEmail": "robert@netfly.eu.com",
    "inputDate": "2025-02-14T06:50:58Z",
    "clientNumber": "0001"
  }
]
```

The `inputDate` is returned as an array: `[year, month, day, hour, minute, second]`.

### ❌ Unsuccessful Response 

If something goes wrong (e.g., unauthorized request), a standard error object will be returned:

```json
{
  "success": false,
  "message": "internal server error",
  "code": "PL501"
}
```


---
# 🗑️ Delete a Participant

This endpoint allows the API client to delete a participant that belongs to him, by specifying the participant’s `id`.

⚠️ Only participants that belong to the authenticated client can be deleted.

### 🌐 Endpoint
`DELETE /netfly/participantManagement?id={id}`

### 📥 Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| id   | int  | Yes      | ID of the participant to be deleted |

### 🧪 cURL Example

```bash
curl -X DELETE "https://peppol2.netfly.be/netfly/participantManagement?id=5" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### ✅ Successful Response

```json
{
  "success": true,
  "message": "Participant deleted successfully",
  "code": "PMD00"
}
```

### ❌ Unsuccessful Response

```json
{
  "success": false,
  "message": "Participant not found or not owned by your client",
  "code": "PMD03"
}
```

`PMD06` (HTTP 503) means the registration status of the participant could not be checked at that moment. Nothing was deleted: send the same request again after a few seconds.


---
# 🔎 Participant Lookup (existence + document types)

Check if a participant exists in the Peppol network and, if found, retrieve the supported document types.

### 🌐 Endpoint
`GET //netfly/participantLookup?scheme={scheme}&participant_id={participant_id}`

### 📥 Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| scheme   | string  | Yes      | Scheme code of the paticipant |
| participant_id   | string  | Yes      | Paticipant's Peppol Id (party endpoint) |

### 🧪 cURL Example

```bash
curl -X GET "https://peppol2.netfly.be/netfly/participantLookup?scheme=0208&participant_id=0475689186" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Accept: application/json"
```

### ✅ Successful Response (found)

```json
{
  "success": true,
  "code": "PLK00",
  "participantID": "iso6523-actorid-upis::0208:0475689186",
  "environment": "digittest",
  "exists": true,
  "sml": "digittest",
  "smpHostURI": "http://smp.netfly.eu.com",
  "documentTypes": [
    {
      "documentTypeID": "busdox-docid-qns::urn:oasis:names:specification:ubl:schema:xsd:Invoice-2::Invoice##urn:cen.eu:en16931:2017#compliant#urn:fdc:peppol.eu:2017:poacc:billing:3.0::2.1",
      "niceName": "Peppol BIS Billing UBL Invoice V3",
      "state": "act",
      "isDeprecated": false
    }
  ],
  "queryDurations": { "helgerMillis": 48, "smpToolMillis": 799 }
}
```

### ❌ Unsuccessful Response (not found)

```json
{
  "success": true,
  "code": "PLK00",
  "participantID": "iso6523-actorid-upis::9925:BE0000000000",
  "environment": "digitprod",
  "exists": false,
  "documentTypes": [],
  "queryDurations": { "helgerMillis": 42, "smpToolMillis": 0 }
}
```

---
# 🔎 Belgian Company Search (`GET /kbo/enterprise`)

Verify a Belgian company against the **official KBO/BCE register** (FPS Economy) and
read its full public record — useful before onboarding a trading partner or
registering a participant.

### 🌐 Endpoint
`GET /kbo/enterprise?number={enterpriseNumber}&language={fr|nl}`

### 🧪 cURL Example
```bash
curl "https://peppol2.netfly.be/netfly/kbo/enterprise?number=0475689186&language=fr" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### 📄 What you get back
On success (`200`), the body is the register's `ReadEnterpriseReply` XML **verbatim**:
denominations (per language), registered office address, juridical form and situation,
status, NACE-BEL activities, establishments, and more. Three response headers matter:

| Header | Meaning |
|---|---|
| `X-Kbo-Status` | Register status code: `00001` found · `00014` cancelled number · `00016` future active |
| `X-Kbo-Status-Description` | The register's own wording (in the requested language) |
| `X-Netfly-Kbo-Quota-Remaining` | Your remaining lookups for today |

### 📝 Rules & notes
- `number` accepts 9 or 10 digits; dots, spaces and a `BE` prefix are tolerated.
  The modulo-97 check digits are verified **before** the register is called, so a
  typo costs you nothing (`400 KB400`).
- `404 KB404` means the number is simply **not assigned** — the normal "does this
  company exist?" negative answer.
- A **cancelled** enterprise number still returns `200` (the record exists) with
  `X-Kbo-Status: 00014` — check the header and the XML's juridical situation before
  treating the company as active.
- **Quota:** 100 lookups per client per day; `429 KB429` when exhausted, reset at
  midnight (Belgian register day). Contact Netfly if you need more.
- `language` only changes the descriptions inside the reply, not the data itself.
- Source: KBO/BCE Public Search web service v18 — data is the official register,
  updated by FPS Economy.



---
# 💼 Business Card Management

The Business Card API allows you to view, publish, update, or delete a participant’s Peppol Directory Business Card.
Each Business Card corresponds to one participant in your organization and is managed directly through the Netfly's SMP.

## 🧾 Overview
- Each Business Card corresponds to a Peppol participant (e.g. iso6523-actorid-upis::0208:0475689186).
- Business Card data (name, contact info, address, etc.) comes from the participant’s record in the Netfly database.
- Only participants belonging to your organization can be managed.
- The Business Card is published through the Netfly's SMP.

## 📖 Retrieve an Existing Business Card
Retrieve the XML representation of an existing Business Card in the SMP.

### 🌐 Endpoint
`GET /netfly/businessCard?scheme={scheme}&participant_id={participantId}`

### 📥 Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| scheme   | string  | Yes      | Participant scheme (e.g. 0208) |
| participantId   | string  | Yes      | Participant identifier (e.g. 0475689186) |

### 🧪 cURL Example

```bash
curl -X GET "https://peppol2.netfly.be/netfly/businessCard?scheme=0208&participantId=0475689186" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### ✅ Successful Response

```json
{
  "success": true,
  "participant": "iso6523-actorid-upis::0208:0475689186",
  "businessCardXml": "<?xml version=\"1.0\" encoding=\"UTF-8\"?><BusinessCard xmlns=\"http://www.peppol.eu/schema/pd/businesscard/20180621/\">...</BusinessCard>"
}
```

### ❌ Unsuccessful Response

```json
{
  "success": false,
  "message": "Business card not found in SMP",
  "code": "BCG404"
}
```

## 🏗️ Publish or Update a Business Card
You can publish or update a Business Card for a participant. Uses participant data already stored in the Netfly database.
Returns 409 (BC409) when a custom business card (published via PUT) exists for this participant; repeat with force=true to replace it with the database-generated card.

### 🌐 Endpoint
`POST /netfly/businessCard?scheme={scheme}&participantId={participantId}`

### 🧪 cURL Example

```bash
curl -X POST "https://peppol2.netfly.be/netfly/businessCard?scheme=0208&participantId=0475689186" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### ✅ Successful Response

```json
{
  "success": true,
  "message": "Business card published successfully",
  "code": "BCP00"
}
```

### ❌ Unsuccessful Response

```json
{
  "success": false,
  "message": "Failed to publish business card to SMP",
  "code": "BCP01"
}
```

## 🪪 Custom Business Card (`PUT /businessCard`)

For full control over your Peppol Directory entry, publish the **standard BusinessCard XML**
directly — the same structure as the [phoss-smp REST API](https://github.com/phax/phoss-smp/wiki/REST-API).
The simple `POST` (card built from your participant data) remains available for everyday use.

### 🌐 Endpoint
`PUT /businessCard?scheme={scheme}&participantId={participantId}` — `Content-Type: application/xml`

### 🧪 cURL Example
```bash
curl -X PUT "https://peppol2.netfly.be/netfly/businessCard?scheme=0208&participantId=0475689186" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/xml" \
  --data-binary @businesscard.xml
```

### 📄 Example `businesscard.xml` (3 websites, 2 contacts)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<BusinessCard xmlns="http://www.peppol.eu/schema/pd/businesscard/20180621/">
  <ParticipantIdentifier scheme="iso6523-actorid-upis">0208:0475689186</ParticipantIdentifier>
  <BusinessEntity registrationDate="2026-01-01">
    <Name language="fr">Exemple SA</Name>
    <Name language="en">Example Corp</Name>
    <CountryCode>BE</CountryCode>
    <GeographicalInformation>Rue de l'Exemple 1, 1000 Bruxelles</GeographicalInformation>
    <Identifier scheme="VAT">BE0475689186</Identifier>
    <Identifier scheme="GLN">5410000000003</Identifier>
    <WebsiteURI>https://www.example.be</WebsiteURI>
    <WebsiteURI>https://shop.example.be</WebsiteURI>
    <WebsiteURI>https://support.example.be</WebsiteURI>
    <Contact>
      <Type>Billing</Type>
      <Name>Comptabilité</Name>
      <PhoneNumber>+32 2 000 00 00</PhoneNumber>
      <Email>invoices@example.be</Email>
    </Contact>
    <Contact>
      <Type>Support</Type>
      <Name>Helpdesk</Name>
      <Email>support@example.be</Email>
    </Contact>
    <AdditionalInformation>Opening hours: Mon-Fri 9-17.
Second line of free text goes in the SAME element.</AdditionalInformation>
  </BusinessEntity>
</BusinessCard>
```

### 📝 Rules & notes
- **Namespace `20180621` required** — older BusinessCard namespaces are rejected (`400 BC420`).
- The `ParticipantIdentifier` must match the participant in the URL (`400 BC421`).
- Each `BusinessEntity` needs at least a `Name` and a `CountryCode` (`400 BC422`).
- Repeatable: `Name` (per language), `BusinessEntity`, `Identifier`, `WebsiteURI`, `Contact`.
  **Not repeatable:** `AdditionalInformation` — put multiple lines inside the single element.
- The XML is published **verbatim**: what you send is what the Peppol Directory shows
  (Directory indexing may take a while to reflect changes).
- Recommended workflow: `GET /businessCard` → edit the returned XML → `PUT` it back.
  The XML returned by `GET` is the authoritative reference for the exact element shapes
  your SMP stores — when in doubt, start from it rather than from this example.
- After a custom card is published, `POST /businessCard` answers `409 BC409` instead of
  overwriting it; use `POST ...&force=true` to deliberately return to the database-generated card.
- Max 1 MB.

## 🗑️ Delete a Business Card
Deletes an existing Business Card from the Peppol directory.

### 🌐 Endpoint
`DELETE /netfly/businessCard?scheme={scheme}&participantId={participantId}`

### 🧪 cURL Example

```bash
curl -X DELETE "https://peppol2.netfly.be/netfly/businessCard?scheme=0208&participantId=0475689186" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### ✅ Successful Response

```json
{
  "success": true,
  "message": "Business card deleted successfully",
  "code": "BCD00"
}
```

### ❌ Unsuccessful Response

```json
{
  "success": false,
  "message": "Business card not found or failed to delete",
  "code": "BCD01"
}
```


---
# 💼 Participant Document Types

This endpoint allows to manage SMP Service Metadata for an existing participant, so that other participants in Peppol network will see what types of document the participant can receive.

## 💼 Add document types

### 🌐 Endpoint
`POST /netfly/participantDocuments`

### 📥 Request Format

The request must be sent as JSON and include the following headers:

- `Authorization: Bearer YOUR_ACCESS_TOKEN`
- `Content-Type: application/json`

### 🧪 cURL Example

```bash
curl -X POST https://peppol2.netfly.be/netfly/participantDocuments \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "participantPrefix": "iso6523-actorid-upis",
    "participantScheme": "0208",
    "participantId": "0475689186",
    "documentTypes": [
      "PEPPOL_BIS_BILLING_UBL_INVOICE_V3",
      "PEPPOL_BIS_BILLING_UBL_CREDITNOTE_V3"
    ]
}'
```

### ✅ Successful Response

```json
{
  "success": true,
  "code": "DTM00",
  "message": "Document types added",
  "addedDocumentTypes": [
    "PEPPOL_BIS_BILLING_UBL_INVOICE_V3",
    "PEPPOL_BIS_BILLING_UBL_CREDITNOTE_V3"
  ]
}
```


## 💼 Delete document types

### 🌐 Endpoint
`POST /netfly/participantDocuments`

### 📥 Request Format

The request must be sent as JSON and include the following headers:

- `Authorization: Bearer YOUR_ACCESS_TOKEN`
- `Content-Type: application/json`

### 🧪 cURL Example

```bash
curl -X DELETE https://peppol2.netfly.be/netfly/participantDocuments \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "participantPrefix": "iso6523-actorid-upis",
    "participantScheme": "0208",
    "participantId": "0475689186",
    "documentTypes": [
      "PEPPOL_BIS_BILLING_UBL_INVOICE_V3",
      "PEPPOL_BIS_BILLING_UBL_CREDITNOTE_V3"
    ]
}'
```

### ✅ Successful Response

```json
{
  "success": true,
  "code": "DTD00",
  "message": "Document types deleted",
  "deletedDocumentTypes": [
    "PEPPOL_BIS_BILLING_UBL_INVOICE_V3",
    "PEPPOL_BIS_BILLING_UBL_CREDITNOTE_V3"
  ]
}
```

## 💼 Delete All document types

### 🌐 Endpoint
`POST /netfly/participantDocuments`

### 📥 Request Format

The request must be sent as JSON and include the following headers:

- `Authorization: Bearer YOUR_ACCESS_TOKEN`
- `Content-Type: application/json`

### 🧪 cURL Example

```bash
curl -X DELETE https://peppol2.netfly.be/netfly/participantDocuments?all=true \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "participantPrefix": "iso6523-actorid-upis",
    "participantScheme": "0208",
    "participantId": "0475689186",
}'
```

### ✅ Successful Response

```json
{
  "success": true,
  "code": "DTD00",
  "message": "Document types deleted",
  "deletedDocumentTypes": [
    "PEPPOL_BIS_BILLING_UBL_INVOICE_V3",
    "PEPPOL_BIS_BILLING_UBL_CREDITNOTE_V3"
  ]
}
```


---
# 🔔 Webhook 

A webhook lets your ERP receive immediate notifications from Netfly about incoming business documents sent over the Peppol network. After you register an endpoint, Netfly pushes the documents straight to it.
When the webhook is created, Netfly automatically generates a unique webhook secret. Netfly uses this secret to produce a digital signature, which it adds to an HTTP header in every request it sends to your ERP.
Your ERP can use the same secret to verify the signature, confirming that each request genuinely comes from Netfly.

## Webhook Delivery & Retry

### Delivery semantics

When a document is received for your account, Netfly sends a notification to
your registered webhook URL as an HTTP POST. A delivery is considered
**successful only when your endpoint responds with an HTTP 2xx status code**.
Any other response (4xx, 5xx), a timeout, or a connection failure counts as a
failed delivery and triggers the retry mechanism described below.

Webhook delivery is **at-least-once**: in rare cases (for example, when your
endpoint processed a notification but the 2xx response was lost in transit),
the same notification may be delivered more than once. Your endpoint MUST
therefore be idempotent: deduplicate on the `internalId` (or `documentId`)
field contained in every notification payload.

Your endpoint should respond within 30 seconds; slower responses are treated
as a timeout.

### Retry schedule

If a delivery fails, Netfly automatically retries on a slow backoff schedule,
giving your team time to fix the problem on your side:

| Attempt | Time after previous attempt |
|---------|-----------------------------|
| 1       | immediately at reception    |
| 2       | ~15 minutes                 |
| 3       | ~1 hour                     |
| 4       | ~6 hours                    |
| 5       | ~24 hours                   |
| 6       | ~24 hours                   |

In total: up to 6 attempts over roughly 2 days. After the final attempt
fails, delivery for that document is abandoned and its webhook status is
marked as failed.

A failed or abandoned webhook delivery never affects the document itself:
the document was received by Netfly, remains stored, and stays available for
retrieval regardless of webhook delivery problems.

### Email notifications on delivery problems

If a technical contact email is registered for your webhook (see below),
Netfly notifies it in two situations:

- **Warning** — after delivery to your endpoint has failed 3 times in a row
  for a document (about 1 hour of sustained failure). Retries continue.
- **Final failure** — when delivery of a document is abandoned after the
  last attempt.

To avoid flooding your inbox during an outage that affects many documents,
at most **one such email per 4 hours** is sent per client, even if many
documents are affected. The email names one affected document as an example;
others may be affected as well.

A copy of these notifications is also sent to Netfly's operations team.

## Registering a technical contact email

### The `technicalEmail` field

The webhook registration endpoint (`POST /webhook`) accepts an optional
`technicalEmail` field alongside `url` and `includeXmlPayload`:

```json
{
  "url": "https://your-server.example/peppol-webhook",
  "includeXmlPayload": true,
  "technicalEmail": "ops@your-company.example"
}
```

This address receives the delivery-problem notifications described above.
We strongly recommend registering one — without it, webhook failures are
only visible in your own monitoring.

When you register or change the address, a short informational email is
immediately sent to it, confirming that it will receive webhook failure
notifications for your account. No action is required on that email; it also
serves as an immediate check that the address is reachable.

`GET /webhook` returns the currently registered address in the
`technicalEmail` field of the response.

### Update semantics (the three-state rule)

Because `technicalEmail` is optional, updates follow a three-state rule:

| In your POST body                      | Effect on the stored address    |
|----------------------------------------|---------------------------------|
| Field **absent**                       | Unchanged (kept as it is)       |
| Field present, value `null` or `""`    | **Cleared** (no more emails)    |
| Field present with a value             | Validated and stored            |

In short: **omit the field to keep your current address**. You only need to
include `technicalEmail` when you want to set, change, or remove it. This
means an update that only changes your webhook URL will never accidentally
erase your registered contact address.

An invalid address (bad format, or longer than 255 characters) is rejected
with HTTP 400 and error code `WH004`; nothing is changed in that case.


## 📥 Register or Update Webhook

### 🌐 Endpoint
`POST /netfly/webhook`

### 🧪 cURL Example

```bash
curl -X POST https://peppol2.netfly.be/netfly/webhook \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "url": "https://client.example.com/peppolWebhook",
        "includeXmlPayload": true
        "technicalEmail": "technical@client.be"
      }'
```

### ✅ Successful Responses

**Webhook Created**

```json
{
  "success": true,
  "message": "webhook successfully created",
  "code": "WHC00"
}
```

**Webhook Updated**

```json
{
  "success": true,
  "message": "webhook successfully updated",
  "code": "WHU00"
}
```

### ❌ Unsuccessful Responses

**Missing URL**

```json
{
  "success": false,
  "message": "missing 'url' parameter",
  "code": "WH001"
}
```

**Invalid URL**

```json
{
  "success": false,
  "message": "invalid webhook URL",
  "code": "WH002"
}
```

## 📤 Get Webhook Info

### 🌐 Endpoint
`GET /netfly/webhook`

### 🧪 cURL Example

```bash
curl -X GET https://peppol2.netfly.be/netfly/webhook \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### ✅ Successful Response

```json
{
  "success": true,
  "webhookUrl": "https://client.example.com/peppolWebhook",
  "includeXmlPayload": true,
  "inputDate": "2025-05-09T14:32:55",
  "webhookSecret": "abc123xyz456"
}
```

### ❌ Unsuccessful Response

```json
{
  "success": false,
  "message": "no webhook registered for the client 123456",
  "code": "WH003"
}
```

## 🗑️ Delete Webhook

### 🌐 Endpoint
`DELETE /netfly/webhook`

### 🧪 cURL Example

```bash
curl -X DELETE https://peppol2.netfly.be/netfly/webhook \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### ✅ Successful Response

```json
{
  "success": true,
  "message": "webhook deleted successfully",
  "code": "WHD00"
}
```

### ❌ Unsuccessful Response

```json
{
  "success": false,
  "message": "no webhook registered for the client 123456",
  "code": "WH003"
}
```

## 📤 Webhook Notification
When a new document is received by Netfly, the API automatically dispatches a webhook notification to the URL you registered.

### 🔧 HTTP Method & Headers
- Method: `POST`
- Headers:
  - `Content-Type: application/json`
  - `X-Webhook-Signature`: Base64-encoded HMAC-SHA256 signature of the request body, generated using your **webhook secret**.
  - `X-Webhook-Timestamp`: Current time
  - `X-Webhook-Event`: Type of event (e.g. "documentReceived")

### 📥 Example JSON Payload
```json
{
  "event": "documentReceived",
  "timestamp": "2025-08-14T09:34:15Z",
  "sender": "9925:BE0475689186",
  "senderCountry": "BE",
  "recipient": "0208:0486243141",
  "documentId": "1234",
  "documentType": "urn:fdc:peppol.eu:2017:poacc:billing:01:1.0",
  "vesid": "eu.peppol.bis3:invoice:2024.5",
  "downloadUrl": "SFTP_SERVER",
  "internalId": "123"
}
```

If the user enabled `includeXmlPayload=true` when registering, then the payload additionally contains:

```json
"xmlBase64": "PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGlu... (base64-encoded full UBL XML)"
```

### ✅ Verifying the Signature
1. Retrieve the body as a raw string.
2. Compute `HMAC_SHA256(body, webhookSecret)` with your secret.
3. Base64-encode the result.
4. Compare it with the value of the `X-Webhook-Signature` header.

Only if the values match should the notification be trusted.

---
# 📄✅ Validate a Peppol BIS Billing 3.0 Document

This special endpoint is a powerful tool for API users, enabling them to verify the compliance of their business documents—especially invoices—before submitting them to the Peppol network. It helps validate Peppol BIS Billing 3.0 (UBL format) against the applicable XML Schema and Schematron rulesets.

## Endpoint Description

The endpoint is used to validate Peppol BIS Billing 3.0 (latest version) documents in XML format.

- URL: `https://peppol2.netfly.be/netfly/validate/eu.peppol.bis3:invoice:latest`
- Method: `POST`
- Content-Type: `application/xml`
- Authorization: `Bearer YOUR_ACCESS_TOKEN`
- Body: Raw XML invoice document

### 🌐 Endpoint
`POST /netfly/validate/{vesid}`

### Path Parameters

| Name   | Type   | Required | Description |
|--------|--------|----------|-------------|
| vesid  | string | Yes      | Validation identifier (e.g. `eu.peppol.bis3:invoice:latest`) |

### 🧪 cURL Example

```bash
curl -X POST https://peppol2.netfly.be/netfly/validate/eu.peppol.bis3:invoice:latest \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/xml" \
  -d @Path/To/invoice_from.xml
```

### ✅ Response (Success)

```json
{
  "validationSource": {
    "sourceTypeID": "xml",
    "systemID": "uploaded content",
    "partialSource": false,
    "payloadBase64": "PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0i... (truncated for readability)"
  },
  "ves": {
    "vesid": "eu.peppol.bis3:invoice:2024.11",
    "name": "OpenPeppol UBL Invoice (2024.11) (aka BIS Billing 3.0.18)",
    "deprecated": false,
    "status": {
      "lastModification": "2025-04-13T23:07:42.075+02:00",
      "type": "valid",
      "validFrom": "2025-02-17T00:00:00Z"
    }
  },
  "success": true,
  "interrupted": false,
  "mostSevereErrorLevel": "SUCCESS",
  "results": [
    {
      "success": "TRUE",
      "artifactType": "xsd",
      "artifactPathType": "classpath",
      "artifactPath": "external/schemas/ubl21/maindoc/UBL-Invoice-2.1.xsd",
      "items": [],
      "durationMS": 2
    },
    {
      "success": "TRUE",
      "artifactType": "schematron-xslt",
      "artifactPathType": "classpath",
      "artifactPath": "external/schematron/openpeppol/2024.11/xslt/CEN-EN16931-UBL.xslt",
      "items": [],
      "durationMS": 17
    },
    {
      "success": "TRUE",
      "artifactType": "schematron-xslt",
      "artifactPathType": "classpath",
      "artifactPath": "external/schematron/openpeppol/2024.11/xslt/PEPPOL-EN16931-UBL.xslt",
      "items": [],
      "durationMS": 13
    }
  ],
  "durationMS": 33,
  "invocationDateTime": "2025-04-13T21:17:36.838910456Z",
  "invocationDurationMillis": 38
}
```

The validation report confirms compliance with Peppol standards if all rulesets pass successfully.

---
# 📒 Ledger Report

## `GET /ledgerReport`

Returns an account statement for your client account over a chosen period:
every message you sent or received through Netfly, and every billing entry
booked on your account. The report lets you reconcile your Netfly invoices
against your actual usage.

The report is always scoped to the authenticated client. Authentication
works as for the other list endpoints (Bearer token); there is no
`clientNumber` parameter.

## Parameters

| Parameter   | Required | Format           | Description                                              |
|-------------|----------|------------------|----------------------------------------------------------|
| `startDate` | yes      | `yyyyMMddHHmmss` | Start of the period (inclusive). Cannot be before `20260101000000`. |
| `endDate`   | yes      | `yyyyMMddHHmmss` | End of the period (inclusive). Must be >= `startDate`.   |
| `format`    | no       | `json` \| `csv`  | Response format. Default: `json`.                        |

Example:

```
curl -X GET "https://peppol2.netfly.be/netfly/ledgerReport?startDate=20260101000000&endDate=20260731235959&format=csv" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

## Report content

Each row of the report is one of three entry types, identified by `flag`:

| `flag`     | Meaning                              | `quantity`                          | `sender` / `recipient` | `invoiceNumber` / `formula` |
|------------|--------------------------------------|-------------------------------------|------------------------|------------------------------|
| `outbound` | A document you sent via Netfly       | always `-1`                         | filled                 | empty                        |
| `inbound`  | A document you received via Netfly   | always `-1`                         | filled                 | empty                        |
| `billing`  | A billing entry booked on your account | as booked (see below)             | empty                  | filled (see below)           |

Notes on the content:

- **Message rows count every transmission attempt handled by Netfly**,
  including documents that ultimately could not be delivered due to
  network or counterparty problems. Billing follows the same rule.
- **Billing rows** correspond to the debit entries of your account. Their
  `quantity` is the booked value: positive for usage billing and package
  purchases, `0` for subscription fees (a fixed periodic price, unrelated
  to any quantity), and positive or negative for manual adjustments and
  corrections.
- `invoiceNumber` is filled when the billing entry relates to an issued
  invoice; it may be empty (for example on adjustments).
- `formula` indicates the commercial formula or entry origin. Possible
  values: `ASYOUGO_USAGE_BILLED`, `PACKAGE_PURCHASE`, `SUBSCRIPTION_FEE`,
  `MANUAL_ADJUSTMENT`, `CORRECTION`.
- Rows are ordered chronologically (`dateTime` ascending).

## JSON response (`format=json`, default)

`Content-Type: application/json`

```json
{
  "success": true,
  "clientNumber": "0989",
  "startDate": "20260101000000",
  "endDate": "20260731235959",
  "rowCount": 4,
  "entries": [
    {
      "dateTime": "2026-02-03 09:15:22",
      "clientNumber": "0989",
      "flag": "outbound",
      "quantity": -1,
      "sender": "0208:0686548776",
      "recipient": "0208:0707851560",
      "invoiceNumber": null,
      "formula": null
    },
    {
      "dateTime": "2026-02-28 23:59:59",
      "clientNumber": "0989",
      "flag": "billing",
      "quantity": 250,
      "sender": null,
      "recipient": null,
      "invoiceNumber": "INV-2026-0042",
      "formula": "PACKAGE_PURCHASE"
    }
  ]
}
```

## CSV response (`format=csv`)

`Content-Type: text/csv`, returned as a file download
(`Content-Disposition: attachment`). Recommended for long periods and for
opening in a spreadsheet.

The first line is a header row; fields are comma-separated and quoted per
RFC 4180 when needed:

```
dateTime,clientNumber,flag,quantity,sender,recipient,invoiceNumber,formula
2026-02-03 09:15:22,0989,outbound,-1,0208:0686548776,0208:0707851560,,
2026-02-28 23:59:59,0989,billing,250,,,INV-2026-0042,PACKAGE_PURCHASE
```

## Response codes

On success, HTTP 200 with header `Netfly-Code: LR100`.

| Netfly-Code | HTTP | Meaning                                                        |
|-------------|------|----------------------------------------------------------------|
| `LR100`     | 200  | Report returned                                                |
| `CE001`     | 403  | Unknown client                                                 |
| `CE002`     | 403  | Multiple APIs assigned to the client                           |
| `CE003`     | 403  | Client API inactive                                            |
| `LR000`     | 400  | Missing required parameter (`startDate`, `endDate`)            |
| `LR001`     | 400  | Date format must be `yyyyMMddHHmmss`                           |
| `LR002`     | 400  | `endDate` must be greater than or equal to `startDate`         |
| `LR003`     | 400  | `startDate` cannot be before `20260101000000`                  |
| `LR004`     | 400  | `format` must be one of `json`, `csv`                          |
| `LR500` / `LR501` | 500 | Internal error while building the report                 |

Error responses are JSON with the usual structure
(`{"success": false, "message": "...", "code": "..."}`), and the code is
also exposed in the `Netfly-Code` response header.

## Practical notes

- Both period bounds are inclusive: to cover a full month, use
  `startDate=20260201000000` and `endDate=20260228235959`.
- For long periods, prefer `format=csv`: the JSON response contains the
  entire report in one document.
- When opening the CSV in Excel with a European locale, use
  "Data > From Text/CSV" and select the comma as delimiter if the file is
  not split into columns automatically.

---
# 🚦 API Operation Result Codes

## Client Authentication/Authorization

| Code | Message | HTTP Status |
|------|---------|--------------|
| `AUTH001` | unauthorized: missing or invalid token | 401 |
| `AUTH002` | unauthorized: missing client_id claim | 401 |
| `AUTH501` | internal authentication error | 500 |
| `CE000` | client authentication failed | 403 |
| `CE001` | unknown client_id | 403 |
| `CE002` | multiple APIs assigned to your client_id | 403 |
| `CE003` | inactive client_id | 403 |
| `CE004` | organization not found for client_id | 403 |
| `CE005` | multiple organizations assigned to your client_id | 403 |

## Send Business Document to Peppol Network

| Code | Message | HTTP Status |
|------|---------|--------------|
| `SA001` | document approuved for sending | 200 |
| `SE000` | invalid HTTP Content-Type | 400 |
| `SE001` | not well-formed XML document | 400 |
| `SE002` | unsupported UBL | 400 |
| `SE003` | undetermined UBL (unable to determine UBL) | 400 |
| `SE004` | document validation failed | 400 |
| `SE005` | document Id is already used | 400 |
| `SE006` | participant not found in organization | 400 |
| `SE500` | Internal server error | 500 |
| `SE501` | failed to process request | 500 |
| `SE502` | failed to add to outgoing queue | 500 |
| `SE503` | failed to check document Id | 500 |
| `SE504` | unable to validate document | 500 |


## Receive Business Document from Peppol Network

| Code | Message | HTTP Status |
|------|---------|--------------|
| `RA000` | file returned to client | 200 |
| `RE000` | no document found with the provided ID | 404 |
| `RE001` | file not found on server | 404 |
| `RE002` | missing or empty 'docId' parameter | 400 |
| `RE003` | missing or empty 'flow' parameter | 400 |
| `RE500` | internal error | 500 |
| `RE501` | failed to process request | 500 |


## Retrieve List of Business Documents

| Code | Message | HTTP Status |
|------|---------|--------------|
| `LA000` | list returned to client | 200 |
| `LE000` | missing one or more required parameters: startDate, endDate, flow | 400 |
| `LE001` | date format must be yyyyMMddHHmmss | 400 |
| `LE002` | endDate must be greater than or equal to startDate | 400 |
| `LE003` | parameter flow must be one of [in, out] | 400 |
| `LE500` | internal error | 500 |
| `LE501` | failed to process request | 500 |


## Add Participant

| Code | Message | HTTP Status |
|------|---------|--------------|
| `PMC00` | participant created successfully | 200 |
| `PMC01` | missing required fields | 400 |
| `PMC02` | invalid ISO country code | 400 |
| `PMC03` | invalid email format | 400 |
| `PMC04` | participant scheme is inactive or unknown (example correct values: 0208, 9925, ...) | 400 |
| `PMC05` | participant prefix is incorrect (must be iso6523-actorid-upis) | 400 |
| `PMC06` | duplicate participant identifier | 400 |
| `PMC07` | failed to create participant; nothing was created | 500 |
| `PMC08` | at least one document type is required | 400 |
| `PMC09` | unknown document type(s) | 400 |
| `PMC14` | the participant is already registered in the Netfly SMP, or in another SMP (the message names it) | 400 |
| `PMC15` | participant created, but already registered in another SMP; the administrator has been notified | 202 |
| `PMC16` | participant is already managed by another client | 400 |
| `PMC17` | the Peppol registration status of the participant could not be verified; nothing was created, try again in a moment | 503 |
| `PMC18` | the participant could not be registered in the Netfly SMP; nothing was created | 500 |
| `PMC19` | a value is too long (the message names each field and its maximum); nothing was created | 400 |
| `PM500` | internal error | 500 |


## Update Participant

| Code | Message | HTTP Status |
|------|---------|--------------|
| `PMU00` | participant updated successfully | 200 |
| `PMU01` | missing required fields | 400 |
| `PMU02` | invalid ISO country code | 400 |
| `PMU03` | invalid email format | 400 |
| `PMU04` | participant scheme is inactive or unknown (example correct values: 0208, 9925, ...) | 400 |
| `PMU05` | participant prefix is incorrect (must be iso6523-actorid-upis) | 400 |
| `PMU06` | participant not found or not owned by specified client | 404 |
| `PMU07` | failed to update participant | 500 |
| `PMU18` | a value is too long (the message names each field and its maximum); nothing was changed | 400 |
| `PM500` | internal error | 500 |


## Delete a Participant

| Code | Message | HTTP Status |
|------|---------|--------------|
| `PMD00` | participant deleted successfully | 200 |
| `PMD01` | missing participant ID for deletion | 400 |
| `PMD02` | invalid participant ID format | 400 |
| `PMD03` | participant not found or not owned by specified client | 404 |
| `PMD04` | failed to delete participant | 500 |
| `PMD05` | failed to delete participant from SMP; nothing was deleted | 500 |
| `PMD06` | the Peppol registration status of the participant could not be verified; nothing was deleted, try again in a moment | 503 |
| `PM500` | internal error | 500 |


## Participants List

| Code | Message | HTTP Status |
|------|---------|--------------|
| `PLA00` | list returned to client | 200 |
| `PL501` | failed to retrieve list | 500 |

## Webhook Create/Update

| Code | Message | HTTP Status |
|------|---------|--------------|
| `WHC00` | webhook successfully created | 200 |
| `WHU00` | webhook successfully updated | 200 |
| `WH001` | missing 'url' parameter | 400 |
| `WH002` | invalid 'url' parameter | 400 |
| `WH003` | no webhook registered for the client | 404 |
| `WHC01` | failed to create the webhook | 500 |
| `WHU01` | failed to update the webhook | 500 |
| `WH500` | internal error | 500 |

## Webhook Get Information

| Code | Message | HTTP Status |
|------|---------|--------------|
| `WHI00` | info returned to client | 200 |
| `WH003` | no webhook registered for the client | 404 |
| `WH500` | internal error | 500 |

## Webhook Delete

| Code | Message | HTTP Status |
|------|---------|--------------|
| `WHD00` | webhook deleted successfully | 200 |
| `WH003` | no webhook registered for the client | 404 |
| `WH500` | internal error | 500 |


---
# ✉️ Peppol Documents Types

| display_name | simplified_name | peppol_doc_type_id  | process_id |
|--------------|-----------------|---------------------|------------|
| `Peppol BIS Billing UBL Invoice V3` | PEPPOL_BIS_BILLING_UBL_INVOICE_V3 | urn:oasis:names:specification:ubl:schema:xsd:Invoice-2::Invoice##urn:cen.eu:en16931:2017#compliant#urn:fdc:peppol.eu:2017:poacc:billing:3.0::2.1 | cenbii-procid-ubl::urn:fdc:peppol.eu:2017:poacc:billing:01:1.0 |
| `Peppol BIS Billing UBL Credit Note V3` | PEPPOL_BIS_BILLING_UBL_CREDITNOTE_V3 | urn:oasis:names:specification:ubl:schema:xsd:CreditNote-2::CreditNote##urn:cen.eu:en16931:2017#compliant#urn:fdc:peppol.eu:2017:poacc:billing:3.0::2.1 | cenbii-procid-ubl::urn:fdc:peppol.eu:2017:poacc:billing:01:1.0 |
| `Peppol Invoice Response transaction 3.0` | PEPPOL_INVOICE_RESPONSE_3 | urn:oasis:names:specification:ubl:schema:xsd:ApplicationResponse-2::ApplicationResponse##urn:fdc:peppol.eu:poacc:trns:invoice_response:3::2.1 | cenbii-procid-ubl::urn:fdc:peppol.eu:poacc:bis:invoice_response:3 |
| `Peppol Order transaction 3.0` | PEPPOL_ORDER_TRANSACTION_3 | urn:oasis:names:specification:ubl:schema:xsd:Order-2::Order##urn:fdc:peppol.eu:poacc:trns:order:3::2.1 | cenbii-procid-ubl::urn:fdc:peppol.eu:poacc:bis:ordering:3 |
| `EN 16931 CII Invoice` | EN_16931_CII_INVOICE | urn:un:unece:uncefact:data:standard:CrossIndustryInvoice:100::CrossIndustryInvoice##urn:cen.eu:en16931:2017::D16B | cenbii-procid-ubl::urn:fdc:peppol.eu:poacc:en16931:any |
| `Peppol BIS Self-Billing UBL Invoice V3` | PEPPOL_BIS_SELF_BILLING_UBL_INVOICE_V3 | urn:oasis:names:specification:ubl:schema:xsd:Invoice-2::Invoice##urn:cen.eu:en16931:2017#compliant#urn:fdc:peppol.eu:2017:poacc:selfbilling:3.0::2.1 | cenbii-procid-ubl::urn:fdc:peppol.eu:2017:poacc:selfbilling:01:1.0 |
| `Peppol BIS Self-Billing UBL Credit Note V3` | PEPPOL_BIS_SELF_BILLING_UBL_CREDIT_NOTE_V3 | urn:oasis:names:specification:ubl:schema:xsd:CreditNote-2::CreditNote##urn:cen.eu:en16931:2017#compliant#urn:fdc:peppol.eu:2017:poacc:selfbilling:3.0::2.1 | cenbii-procid-ubl::urn:fdc:peppol.eu:2017:poacc:selfbilling:01:1.0 |

# 🇫🇷 French E-Invoicing (Mandate 2026)

Netfly extends the same API to the French domestic B2B e-invoicing mandate, in partnership
with a registered French **Plateforme Agréée** (Approved Platform). Same authentication, same
endpoints — French entities and flows are handled automatically.

## 🏷️ Register a French Legal Entity

### 🌐 Endpoint
`POST /fr/legalEntities`

### 🧪 cURL Example
```bash
curl -X POST https://service.netfly.eu.com/netfly/fr/legalEntities \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "partner": "ADEMICO",
        "siren": "850183062",
        "displayName": "WATERDROP FRANCE SAS",
        "contactEmail": "finance@example.fr"
      }'
```

### ✅ Response (202 — pending approval)
```json
{
  "partner": "ADEMICO",
  "siren": "850183062",
  "participantId": "0225:850183062",
  "displayName": "WATERDROP FRANCE SAS",
  "status": "PENDING_APPROVAL",
  "active": false,
  "sendingOnly": false
}
```

### 📝 Notes
- The request creates the entity in **PENDING_APPROVAL**. Activation follows the French
  regulatory onboarding: a signed opt-in mandate (*accord formel*) and KYB/KYC verification.
  Your Netfly contact provides the mandate template and the list of required documents.
- Once **ACTIVE** and published in the French Annuaire, the entity receives domestic French
  invoices automatically and can send through `/sendDocument`.
- Check status anytime: `GET /fr/legalEntities?siren=850183062` (omit `siren` to list all).
- Cancel with `DELETE /fr/legalEntities?siren=...` — refused (409, `FR032`) once documents
  exist, to protect invoice reception.
- If you hold several registrations for one SIREN (for example a normal and a sending-only
  one), `GET` and `DELETE` answer `409 FR005`; add `&participantId=0225:...` to say which one.

## 📮 Sending Only (the company keeps its current platform for receiving)

A French company that already receives its invoices through another Approved Platform can
still **send** through Netfly — typically the customers of a billing software integrated with
this API. Add `"sendingOnly": true` to the registration request:

### 🧪 cURL Example
```bash
curl -X POST https://service.netfly.eu.com/netfly/fr/legalEntities \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "partner": "ADEMICO",
        "siren": "123456789",
        "displayName": "EXAMPLE COMPANY SAS",
        "sendingOnly": true
      }'
```

### ✅ Response (202 — pending approval)
```json
{
  "partner": "ADEMICO",
  "siren": "123456789",
  "participantId": "0225:123456789_netfly",
  "electronicAddress": "0225:123456789_netfly",
  "displayName": "EXAMPLE COMPANY SAS",
  "status": "PENDING_APPROVAL",
  "active": false,
  "sendingOnly": true
}
```

### 📝 Notes
- Netfly registers a **dedicated sending address** for the company, returned in
  `electronicAddress`. The company's receiving address is untouched: nothing is created or
  changed in the French Annuaire and no platform migration starts.
- **No opt-in mandate** (*accord formel*) is needed. Before approval Netfly still needs the
  KYB/KYC documents of the company and its written authorisation to send invoices on its
  behalf. Your Netfly contact provides the list.
- Once **ACTIVE**, every invoice of this company must carry the returned address as **seller
  electronic address (BT-34)**, exactly as returned:
  ```xml
  <cac:AccountingSupplierParty>
    <cac:Party>
      <cbc:EndpointID schemeID="0225">123456789_netfly</cbc:EndpointID>
      ...
      <cac:PartyLegalEntity>
        <cbc:CompanyID schemeID="0002">123456789</cbc:CompanyID>   <!-- legal id: the bare SIREN -->
  ```
  An invoice of this company with another seller address (its bare SIREN, a SIRET...) is
  refused with `422 FR060`; the message gives the address to use. With `/fr/sendDocument`
  (Factur-X) the same address goes in the `sender` header and in the document.
- The buyer's statuses (refusal, approval...) and the tax platform's outcome come back as
  usual through the `frDocumentStatus` webhook.
- The sending address cannot receive invoices; suppliers keep using the company's own address.

## 🔎 Looking Up a French Recipient (Annuaire)

Before sending to a French customer, you can ask which invoicing addresses it has in the
**Annuaire**, the national directory of the French mandate.

### 🌐 Endpoint
```
GET /netfly/fr/annuaire?siren=996158478
GET /netfly/fr/annuaire?siret=99615847867544
```

| Parameter | Required | Description |
|---|---|---|
| `siren` | one of the two | SIREN of the company, 9 digits |
| `siret` | one of the two | SIRET of one establishment, 14 digits |
| `date` | no | Situation on this day (`yyyy-MM-dd`). Default is today |

Spaces and dots in the number are accepted.

### ✅ Successful Response (200)
```json
{
  "siren": "996158478",
  "siret": null,
  "date": "2026-12-08",
  "found": true,
  "routable": true,
  "count": 2,
  "routableCount": 1,
  "addresses": [
    {
      "participantId": "0225:996158478_99615847867544",
      "level": "SIRET",
      "routable": true,
      "siren": "996158478",
      "siret": "99615847867544",
      "routingCode": null,
      "suffix": null,
      "startDate": "2026-07-08",
      "endDate": null,
      "effectiveEndDate": null
    },
    {
      "participantId": "0225:996158478",
      "level": "SIREN",
      "routable": false,
      "siren": "996158478",
      "siret": null,
      "routingCode": null,
      "suffix": null,
      "startDate": "2026-07-08",
      "endDate": null,
      "effectiveEndDate": null
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `participantId` | The address to use as recipient of your invoice |
| `level` | `SIREN` (the company), `SIRET` (an establishment), `ROUTING_CODE` (a routing code inside an establishment) or `SUFFIX` |
| `routable` | `true` when an approved platform has taken charge of the address. An invoice sent to an address with `false` is **not delivered** |
| `endDate` / `effectiveEndDate` | Announced and effective end of the registration, when there is one |

Addresses that can receive come first, the most general one on top.

### ❌ Unsuccessful Responses

| Code | HTTP | Meaning |
|---|---|---|
| `FR070` | 400 | give either `siren` (9 digits) or `siret` (14 digits); `date` must be `yyyy-MM-dd` |
| `FR071` | 422 / 502 | the French directory refused the lookup (its reason is included), or could not be reached |
| `FR072` | 503 | the lookup is not available on this server |

### 📝 Notes
- **An unknown company is not an error**: the answer is `200` with `"found": false` and an
  empty list.
- Nothing is stored: every call asks the directory.
- On the **TEST** environment the directory contains generated test data; real companies are
  generally not found there.
- The platform that serves an address is not disclosed by the directory.

## 📤 Sending to France

Nothing changes in how you call `/sendDocument` — routing is automatic per document:

| Your document | Routed via |
|---|---|
| French supplier (registered ACTIVE) → French recipient (`0225:`) | French Approved Platform |
| French supplier registered **sending only**, invoice carries its dedicated address → French recipient | French Approved Platform |
| French supplier registered **sending only**, invoice carries another seller address → French recipient | ❌ rejected `422 FR060` (message gives the address to use) |
| French supplier **not registered** → French recipient | ❌ rejected `422 FR060` |
| Any other combination (e.g. Belgian supplier → French recipient) | Classic Peppol |

### 📝 French document rules
- French CTC identifiers in the UBL (regulated CustomizationID/ProfileID).
- Invoice number: **unique per (number, year, seller SIREN)** — the French tax platform (PPF)
  rejects duplicates (`REJ_UNI`) — and **max 20 characters**.
- Orders are outside the French mandate and always travel classic Peppol.

## 📄 Sending Factur-X (`/fr/sendDocument`)

If your software generates **Factur-X** (the hybrid PDF + XML format, the most widely used
in France), you can submit it directly — no conversion to UBL needed.

### 🌐 Endpoint
`POST /fr/sendDocument` — French **domestic** flows only (French supplier → French recipient).

### 🧪 cURL Example
```bash
curl -X POST https://peppol2.netfly.be/netfly/fr/sendDocument \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/pdf" \
  -H "X-Netfly-Fr-Sender: 0225:850183062" \
  -H "X-Netfly-Fr-Recipient: 0225:123456789" \
  --data-binary @invoice.pdf
```

### ✅ Response (200)
```json
{
  "success": true,
  "code": "SA001",
  "message": "Factur-X accepted for sending",
  "outboundId": 10234,
  "documentId": "INV-2026-001"
}
```

### 📝 Rules & notes
- **Profiles accepted: BASIC WL, EN 16931, EXTENDED.** MINIMUM and BASIC are rejected
  (`422 FR063`) — they don't carry enough data for the French mandate.
- The seller in the embedded XML **must match** `X-Netfly-Fr-Sender` (`422 FR061` otherwise).
  The supplier must be one of your **ACTIVE** French entities (`422 FR060` — see
  `POST /fr/legalEntities`).
- Max 20 MB. Invoice number: max 20 characters, unique per (number, year, seller SIREN).
- Confirmations and lifecycle arrive through the **same webhooks** as UBL: `documentSent`,
  `documentSendingFailed`, `frDocumentStatus` (including PPF rejections such as
  `fr:REJECTED:REJ_UNI:G1.45`).
- For non-domestic flows (foreign recipient, or a supplier outside the French mandate),
  submit UBL via `/sendDocument` (`422 FR065` here).
- Receiving is already format-preserving: incoming Factur-X is delivered to you as the
  original PDF (`documentVesid: fr:facturx`) — Netfly is format-symmetric for France.

## 📥 Receiving from France

Identical to Peppol reception (`documentReceived` webhook, `/documentsList`,
`/receiveDocument`). French documents are delivered in their **original format**:
`documentVesid` is `fr:ubl`, `fr:cii`, or `fr:facturx` (Factur-X arrives as PDF/A-3).

## ❌ Refusing a Received French Invoice (buyer statuses)

French regulation requires the buyer to send an official **Refusée** status through the
e-invoicing circuit whenever an invoice is refused. Nothing is required on the normal
processing path. The same call also carries the optional buyer statuses (approved, in
dispute, ...).

### 🌐 Endpoint
`PUT /fr/documents/{internalId}/status`

`internalId` is the identifier of the received document: you get it in the
`documentReceived` webhook, and as `id` in `/documentsList?flow=in`.

### 📥 Request Format

| Field | Required | Description |
|---|---|---|
| `status` | yes | `REFUSED`, or one of `IN_HAND`, `APPROVED`, `PARTIALLY_APPROVED`, `DISPUTED`, `SUSPENDED`, `COMPLETED` |
| `rejectionReason` | for `REFUSED` and `DISPUTED` | Reason code — for a refusal, one of the 13 codes below |
| `message` | for `REFUSED` | Your explanation for the seller (free text) |

Refusal reason codes (there is no "other" reason for a B2B refusal):

| Code | Meaning |
|---|---|
| `TX_TVA_ERR` | Incorrect VAT rate |
| `MONTANTTOTAL_ERR` | Incorrect invoice total |
| `CALCUL_ERR` | Invoice calculation error |
| `NON_CONFORME` | Required legal information is missing |
| `DOUBLON` | Duplicate invoice: same supplier, invoice number and year |
| `DOUBLE_FACT` | The goods or services were already billed on a different invoice |
| `DEST_ERR` | The wrong legal entity was billed |
| `TRANSAC_INC` | The buyer does not recognize the transaction |
| `EMMET_INC` | The buyer does not recognize the invoice issuer |
| `CONTRAT_TERM` | The contract has ended |
| `CMD_ERR` | Missing or incorrect purchase order number (valid only if the buyer supplied the number before invoicing) |
| `ADR_ERR` | Missing or incorrect electronic invoicing address |
| `REF_CT_ABSENT` | A contractually required reference is missing (name the missing reference in `message`) |

### 🧪 cURL Example
```bash
curl -X PUT "https://service.netfly.eu.com/netfly/fr/documents/12345/status" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "status": "REFUSED",
    "rejectionReason": "DOUBLON",
    "message": "We already received invoice 1842 from this supplier."
  }'
```

### ✅ Successful Response (202 — queued)
```json
{
  "success": true,
  "code": "FR000",
  "message": "status REFUSED queued for transmission; delivery is confirmed by a frDocumentStatus event"
}
```

The status is **queued**, not yet delivered. The delivery to the seller is confirmed a few
minutes later by a `frDocumentStatus` webhook event (see below): `fr:FR_REFUSED:SENT` when
it is done, or `fr:FR_REFUSED:SEND_FAILED` — in that case, send the status again.

### ❌ Unsuccessful Responses

| Code | HTTP | Meaning |
|---|---|---|
| `FR020` / `FR021` / `FR022` | 400 | `status` missing, unknown, or not a status a receiver may set |
| `FR023` | 400 | `rejectionReason` missing (`REFUSED`, `DISPUTED`) or `message` missing (`REFUSED`) |
| `FR029` | 400 | unknown `rejectionReason` for `REFUSED` (the allowed codes are listed in the message) |
| `FR025` / `FR026` | 404 | malformed path, or no French document with this `internalId` for your client |
| `FR028` | 409 | a status is still being transmitted, is already set, or the document was refused |
| `FR024` | 422 / 502 | the French platform rejected the status change (its message is included), or is unavailable |
| `FR027` | 422 | status not supported for this document |
| `FR035` | 422 | not a French domestic invoice — seller and buyer must both have a French `0225` address |

### 📝 Notes
- **A refusal is final**: any later status on the same document returns `409 FR028`.
- `GET /fr/documents/{internalId}/status` returns the current state: `RECEIVED` until you
  send a status, then `FR_REFUSED_QUEUED` → `FR_REFUSED` (or `FR_REFUSED_SEND_FAILED`).
- Payment statuses are not available through this call yet.
- Statuses exist only for **French domestic invoices**. An invoice received from abroad on a
  French address (for example from a Belgian seller) has no French lifecycle: `GET` returns
  `"lifecycleSupported": false` for it and a `PUT` answers `422 FR035`.

## 🔔 French Lifecycle Statuses — `frDocumentStatus` Webhook

Your webhook receives a new event type for French lifecycle updates
(`X-Webhook-Event: frDocumentStatus`). The status travels in the `documentVesid` field:

| Status value | Meaning |
|---|---|
| `fr:FR_DEPOSITED` | Invoice deposited (buyer side lifecycle) |
| `fr:FR_RECEIVED` | Invoice you sent was received by the buyer's platform (reception checks passed) |
| `fr:FR_MADE_AVAILABLE` | Invoice you sent was made available to the buyer |
| `fr:FR_FLUX_RECEIVABLE` / `fr:C5_DOCUMENT_PROCESSED` | Accepted/processed by the French tax platform |
| `fr:REJECTED:REJ_UNI:G1.45` | **Rejected by the PPF** — reason code included |
| `fr:FR_REFUSED` | **Refused by the buyer** (invoice you sent) — the buyer's reason is in the status details |
| `fr:FR_REFUSED:SENT` | A status **you sent** for a received invoice (here: refusal) was delivered to the seller |
| `fr:FR_REFUSED:SEND_FAILED` | A status you sent could not be delivered — send it again |

On a PPF rejection the document also appears with `transferStatus: FAILED` in
`/documentsList`, with the full French reason text in the feedback — e.g.
*Échec du contrôle de l'unicité du F1 ...* Monitor `frDocumentStatus` to catch rejections
of invoices that were already transmitted successfully.

# 📁 SFTP Channel (alternative to the REST API)

For systems that prefer file exchange over REST calls, Netfly offers a per-client **SFTP
channel**: you upload UBL files to send, and (optionally) fetch received documents, read
per-document status files, or have incoming invoices forwarded to a mailbox. Functionally
it is equivalent to `/sendDocument` + `/receiveDocument` + webhooks — same validation, same
routing (including automatic French-mandate routing), same guarantees.

## 🗂️ Folder Contract

| Folder | Direction | Purpose |
|---|---|---|
| `OUT/` | you → Netfly | Drop UBL 2.1 files (`*.xml`) to send |
| `OUT/archives/` | — | Accepted files, renamed `name_yyyyMMdd-HHmmss.xml` |
| `OUT/errors/` | — | Rejected files + `name.err.txt` with the validation message |
| `IN/` | Netfly → you | Received documents (uploaded atomically — never a partial file) |

## 📝 Conventions
- Only `*.xml` in `OUT/`; a file is picked up ~30 seconds after its last modification, so
  upload-then-rename is safe (and recommended for large files).
- "Accepted" means validated and queued for sending — the same moment the API returns 200.
  Send confirmations and failures arrive via your webhooks (`documentSent`,
  `documentSendingFailed`, `frDocumentStatus`), exactly as for API submissions.
- Rejections (validation errors, or the French `FR060` onboarding gate) land in
  `OUT/errors/` with the same message the API would return.
- Fetch-and-delete from `IN/` — files are not removed automatically.

## 🔑 Connection

| | |
|---|---|
| Host / port | provided at activation, port 22 |
| User | `client_<yourClientNumber>` |
| Authentication | password, or **SSH public key (recommended)** — send us your public key (`ssh-ed25519`, `ecdsa`, or `ssh-rsa`) and we disable the password |
| Your folder tree | `/OUT`, `/OUT/archives`, `/OUT/errors`, `/STATUS`, `/IN` |

The account is isolated (chrooted): you only ever see your own folders.

## 📤 Sending documents

Upload **Peppol BIS Billing 3.0 UBL** files (Invoice or CreditNote, `.xml`, UTF-8) into
`/OUT`. Recommendations: one document per file, a unique file name (e.g.
`<entity>_<documentNumber>.xml`), and finish the upload before the file is picked up —
files are only read ~30 seconds after their last modification, so partial uploads are never
processed.

Every file goes through the **same validation as the API** (XSD + the official EN 16931 /
Peppol BIS rules). The folder a file ends up in is your "API response":

- **Accepted** → moved to `/OUT/archives/<name>_<yyyyMMdd-HHmmss>.xml` and queued for
  sending. French domestic documents (French seller entity + French buyer) are routed
  automatically through our French partner platform; everything else goes over Peppol.
- **Rejected** → moved to `/OUT/errors/<name>_<yyyyMMdd-HHmmss>.xml`, with a report
  `<same name>.err.txt` beside it containing the exact rule violations:

```
[BR-CO-17] VAT category tax amount = VAT category taxable amount x (VAT category rate / 100),
rounded to two decimals.
```

A file that stays in `/OUT` was not processed yet (or a temporary infrastructure problem
occurred — it is retried automatically).

## 📊 Status files (`/STATUS`)

Every document event produces one small JSON file — the SFTP equivalent of the webhooks:

```
20261111-101502_INV-2026-1042_SENT.json
```
```json
{
  "filename": "waterdrop-fr_INV-2026-1042.xml",
  "documentNumber": "INV-2026-1042",
  "sender": "0225:850183062",
  "recipient": "0225:350441630",
  "network": "FR",
  "status": "SENT",
  "timestamp": "2026-11-11T10:15:02+01:00",
  "reason": null
}
```

`sender` is **your own entity** that issued the document — use it to dispatch statuses when
several of your entities share the account.

| Status | Meaning |
|---|---|
| `ACCEPTED` | validation passed, document queued for sending |
| `SENT` | delivered (Peppol) or confirmed transmitted (French platform) |
| `FAILED` | sending failed after retries — `reason` contains the error |
| `FR_REJECTED` | a French platform rejected the document — `reason` contains the official French reason text |
| `FR_REFUSED` | the French buyer formally refused the invoice through the e-invoicing circuit |
| `FR_<other>` | other French lifecycle statuses, informational (e.g. `FR_DEPOSITED`) |
| `INVOICE_RESPONSE` | a buyer sent a formal Peppol Invoice Response (the document itself is delivered to `/IN`) |
| `STATUS_SENT` | a status you sent for a received French invoice (e.g. a refusal) was delivered to the seller — `reason` names the status; a failed delivery appears as `FAILED` |

Status files are kept 90 days; your automation may read and delete them, or ignore them.
Files are written atomically (never read half-written). Statuses are **in addition to**
webhooks — both channels fire when both are configured.

## 🚨 Alert e-mails

Optionally, give us a technical contact address: every rejection (`/OUT/errors`), `FAILED`,
`FR_REJECTED` and `FR_REFUSED` then also triggers an e-mail, so your team is notified
actively instead of polling folders.

## 📥 Receiving documents

Two options, combinable:

- **`/IN` folder**: every document received for your participants is uploaded into `/IN`
  (atomic writes — a visible file is always complete). Fetch and archive them on your side.
- **E-mail forwarding**: per receiving entity, we forward each received document to a
  mailbox of your choice (e.g. an invoice-processing mailbox). The e-mail carries the
  **original document** (XML, or PDF for Factur-X receptions) and, when the supplier
  embedded a readable PDF inside the UBL, **that PDF as a second attachment**.

## 📝 Notes

- One SFTP account per client; multiple legal entities share it. Your UBL files identify
  the issuing entity themselves (seller `EndpointID`), routing is per document, and the
  `sender` field in status files tells you which entity each event belongs to.
- Only `*.xml` files in `/OUT` are processed; anything else is ignored.
- Document types accepted via SFTP: Invoice and CreditNote (other BIS document types go
  through the API).
- Maximum practical file size: 20 MB (embedded attachments included).


