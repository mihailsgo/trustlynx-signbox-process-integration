# TrustLynx SignBox Process Integration

Integration guide for launching signature collection processes through Process Service.

This document answers:

> What data, in what format, must be prepared to launch a **mass signature collection process** where each employee signs a **unique employment resignation file**?

---

## 1) Key integration decision

For this use case, integration must create **one process per employee**.

- API create endpoint accepts a **single `SigningProcess` object** per request.
- Each process has one `documentId` / `documentName`.
- If you have 1,000 employees and 1,000 unique files, you send 1,000 API calls.

---

## 2) Prerequisites

Before calling Process Service, integration must complete this sequence:

1. Obtain a **Keycloak access token**.
2. Upload/store the file in the **archive**.
3. Take the returned archive document `id`.
4. Use that archive `id` as `documentId` in `POST /api/process`.

This guide does not repeat the full archive-upload flow. The prerequisite flow is documented in the upstream guide:

- [SignBox internal portal - section 2: Storing the file in the archive (prerequisite)](https://github.com/mihailsgo/sigbox-IP-URL-integration#2-storing-the-file-in-the-archive-prerequisite)
- [1) Get Keycloak Token](https://github.com/mihailsgo/trustlynx-signing-integration#1-get-keycloak-token)
- [2) Upload PDF with Document Create API (multipart)](https://github.com/mihailsgo/trustlynx-signing-integration#2-upload-pdf-with-document-create-api-multipart)

Important: `POST /api/process` does **not** upload the file to archive. It expects a `documentId` that already exists in archive.

---

## 3) API endpoint

`POST /api/process`

- Content-Type: `application/json`
- Authorization: `Bearer <token>` where `<token>` is a **Keycloak access token**
- Body: JSON object representing one signing process

Example base URL:

`https://<process-service-host>/api/process`

---

## 4) Minimal payload for one employee (one signer)

```json
{
  "documentId": "c6dc6e57-4f1b-4d56-b6ef-ae5fd7f4ef21",
  "documentName": "Resignation_John_Doe.pdf",
  "documentType": "DMSSDoc",
  "ownerGroup": "HR",
  "initiator": "HRSystem",
  "initiatorName": "HR System Integration",
  "processInitiatorEmail": "hr.integration@company.com",
  "comment": "Please review and sign your resignation agreement.",
  "signingProcessSteps": [
    {
      "processOrder": 0,
      "dueDate": "2026-03-31T23:59:59+02:00",
      "processStepSigners": [
        {
          "signerName": "John Doe",
          "signerCountry": "LV",
          "signerPersonalCode": "010190-12345",
          "signerEmail": "john.doe@company.com",
          "signerRole": "SIGNER",
          "commentForSigner": "Please sign by end of day.",
          "signerLanguage": "en"
        }
      ]
    }
  ]
}
```

---

## 5) Payload with multiple signers in one process

Use this when a single employee file requires additional participants (for example HR approver + legal reviewer).

```json
{
  "documentId": "4d6f10e0-f68f-4cf7-8d4b-cc3f709f0d53",
  "documentName": "Resignation_Jane_Doe.pdf",
  "documentType": "DMSSDoc",
  "ownerGroup": "HR",
  "initiator": "HRSystem",
  "initiatorName": "HR System Integration",
  "processInitiatorEmail": "hr.integration@company.com",
  "comment": "Employee resignation workflow",
  "signingProcessSteps": [
    {
      "processOrder": 0,
      "dueDate": "2026-03-31T23:59:59+02:00",
      "processStepSigners": [
        {
          "signerName": "Jane Doe",
          "signerCountry": "LV",
          "signerPersonalCode": "120292-12345",
          "signerEmail": "jane.doe@company.com",
          "signerRole": "SIGNER",
          "commentForSigner": "Please sign your agreement."
        }
      ]
    },
    {
      "processOrder": 1,
      "dueDate": "2026-04-02T23:59:59+02:00",
      "processStepSigners": [
        {
          "signerName": "HR Manager",
          "signerCountry": "LV",
          "signerPersonalCode": "050580-10001",
          "signerEmail": "hr.manager@company.com",
          "signerRole": "APPROVER",
          "commentForSigner": "Approve after employee signing."
        },
        {
          "signerName": "Legal Reviewer",
          "signerCountry": "LV",
          "signerPersonalCode": "110381-10002",
          "signerEmail": "legal@company.com",
          "signerRole": "VIEWER",
          "commentForSigner": "Review for record."
        }
      ]
    }
  ]
}
```

Notes:

- Signers in the same step are processed in parallel within that step.
- `processOrder` controls step sequence.

---

## 6) Field reference

### Process-level fields

| Field | Type | Required | Description |
|---|---|---|---|
| `documentId` | string | Yes | Archive document id of the file to be signed (unique per employee in your scenario). This is not an arbitrary external id and it is not created by `POST /api/process`; it must already exist in archive before calling Process Service. |
| `documentName` | string | Yes | Display name of the employee file. |
| `documentType` | string | Recommended | Typically `DMSSDoc`. |
| `ownerGroup` | string | Recommended | Business/tenant group, usually used for filtering and access. |
| `initiator` | string | Recommended | Technical/business initiator identifier (for audit/UI). |
| `initiatorName` | string | Recommended | Human-friendly initiator name. |
| `processInitiatorEmail` | string | Optional | If omitted, service uses default configured email. |
| `comment` | string | Optional | Process-level note visible in process context. |
| `status` | string enum | Optional | If `DRAFT`, process is saved as draft; otherwise service starts process immediately. |
| `signingProcessSteps` | array | Yes | Ordered list of workflow steps. Must contain at least one step for real use. |

Allowed `status` values include: `DRAFT`, `STARTED`, `ESEALED`, `PENDING`, `COMPLETED`, `CANCELED`, `DECLINED`, `FINISHED`.

### Step-level fields (`signingProcessSteps[]`)

| Field | Type | Required | Description |
|---|---|---|---|
| `processOrder` | integer | Recommended | Step order (0,1,2,...). If omitted, service may auto-assign by list order. |
| `dueDate` | string (ISO-8601 with offset) | Optional | Deadline for the step, example `2026-03-31T23:59:59+02:00`. |
| `processStepSigners` | array | Yes | Participants in this step. |

### Signer-level fields (`processStepSigners[]`)

| Field | Type | Required | Description |
|---|---|---|---|
| `signerName` | string | Yes | Full name of signer. |
| `signerEmail` | string | Yes | Email used for notifications and workflow communication. |
| `signerCountry` | string | Yes | Country code, e.g. `LV`. |
| `signerPersonalCode` | string | Recommended | Personal code/identifier. If blank, signer is treated as anonymous. |
| `signerRole` | string enum | Yes | Role in workflow: `SIGNER`, `APPROVER`, `VIEWER` (other roles exist but these are most common). |
| `commentForSigner` | string | Optional | Participant-specific note/instructions. |
| `signerLanguage` | string | Optional | Language preference for messaging/templates (e.g. `en`, `lv`). |

---

## 7) Fields you should NOT send

Do not populate these at create time; service sets them:

- `id` (process/step/signer IDs)
- `createdAt`
- `stepStatus`
- `signingStatus`
- progress counters such as `totalSigners`, `totalSigned`

---

## 8) Example `curl` request

Before this request, obtain a Keycloak access token and upload the document to archive. Use the returned archive `id` as `documentId` below.

```bash
curl -X POST "https://<process-service-host>/api/process" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "documentId": "c6dc6e57-4f1b-4d56-b6ef-ae5fd7f4ef21",
    "documentName": "Resignation_John_Doe.pdf",
    "documentType": "DMSSDoc",
    "ownerGroup": "HR",
    "initiator": "HRSystem",
    "initiatorName": "HR System Integration",
    "processInitiatorEmail": "hr.integration@company.com",
    "comment": "Please sign resignation agreement",
    "signingProcessSteps": [
      {
        "processOrder": 0,
        "dueDate": "2026-03-31T23:59:59+02:00",
        "processStepSigners": [
          {
            "signerName": "John Doe",
            "signerCountry": "LV",
            "signerPersonalCode": "010190-12345",
            "signerEmail": "john.doe@company.com",
            "signerRole": "SIGNER",
            "commentForSigner": "Please sign by end of day.",
            "signerLanguage": "en"
          }
        ]
      }
    ]
  }'
```

---

## 9) Typical response (trimmed)

```json
{
  "id": "0b2e2d71-3ddd-4f42-8904-c43eb7d0c3fd",
  "createdAt": "2026-03-16T15:00:11.321+02:00",
  "documentId": "c6dc6e57-4f1b-4d56-b6ef-ae5fd7f4ef21",
  "documentName": "Resignation_John_Doe.pdf",
  "status": "STARTED",
  "signingProcessSteps": [
    {
      "id": "2ef9d677-3ecf-4187-b4ea-7152ebf593f2",
      "processOrder": 0,
      "stepStatus": "STARTED",
      "processStepSigners": [
        {
          "id": "9ea272ec-240e-4374-a7f8-4ee98f68cb58",
          "signerName": "John Doe",
          "signingStatus": "STARTED"
        }
      ]
    }
  ]
}
```

---

## 10) Mass processing strategy (recommended)

Because there is no bulk create endpoint, the integrating system should run controlled parallel requests:

1. Build one payload per employee (with that employee's unique archive `documentId`).
2. Send `POST /api/process` in batches (for example 10-50 concurrent requests, tuned per environment).
3. Record mapping:
   - `employeeId` -> `documentId` -> returned `processId`
4. Retry transient failures with exponential backoff.
5. Persist failed payloads for re-run (dead-letter list).

Suggested idempotency approach:

- Before creating, check whether a process already exists for the same `documentId` (and optionally employee personal code) using existing search APIs in Process Service.
- Skip duplicates in retries/reruns.

---

## 11) Common integration mistakes

- Sending one process with many employees for different files (incorrect for this use case).
- Calling Process Service without first obtaining a valid Keycloak access token.
- Sending a `documentId` for a document that has not yet been stored in archive.
- Sending backend-managed fields (`id`, statuses) in create payload.
- Using non-ISO dates for `dueDate`.
- Missing `signerRole` or using unsupported role value.
- Not storing returned `processId` for tracking and troubleshooting.

---

## 12) Quick implementation checklist

- [ ] I obtain a Keycloak token and send it in `Authorization: Bearer <token>`.
- [ ] I upload the document to archive first and reuse the returned archive `id` as `documentId`.
- [ ] I prepare one JSON payload per employee file.
- [ ] Each payload has one unique `documentId`.
- [ ] `signingProcessSteps` and `processStepSigners` are present and valid.
- [ ] Date/time is ISO-8601 with timezone offset.
- [ ] I do not send IDs or statuses.
- [ ] I save `processId` from response.
- [ ] I retry failed requests safely and avoid duplicates.

---

## 13) FAQ

### Can we start thousands of signings in one API call?

No. Current API is single-process create (`POST /api/process` with one object). For mass launch, call it many times.

### What if process should not start immediately?

Set `"status": "DRAFT"` in request body. Otherwise, service starts process after creation.

### Can one process contain multiple signers?

Yes. Add multiple entries in `processStepSigners` (same step) or split into multiple ordered steps using `processOrder`.
