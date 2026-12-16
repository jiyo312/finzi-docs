---
sidebar_position: 2
slug: /system-architecture
---
# System architecture

Finzi has five layers. The frontend talks to a FastAPI backend. The backend hands work to two components: the receipt processing pipeline and the LangChain agent. Both read and write the same database and file storage.

```text
┌─────────────────────────────────────────────────────────────┐
│ Frontend: React + TypeScript                                │
│ Receipt Upload · Receipt · Transactions · Dashboard         │
│ AI Chat · Settings                                          │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ Backend: FastAPI                                            │
│ Authentication API · Receipt API · Transaction API ·        │
│ Currency API                                                │
└───────────────┬─────────────────────────────┬───────────────┘
                ▼                             ▼
┌───────────────────────────┐   ┌─────────────────────────────┐
│ Receipt Processing        │   │ LangChain Agent             │
│ Pipeline                  │   │                             │
│                           │   │ LLM reasoning               │
│ Vision LLM                │   │        ▼                    │
│        ▼                  │   │ Tool calling                │
│ Structured extraction     │   │        ▼                    │
│        ▼                  │   │ Financial analysis          │
│ Validation + categories   │   │        ▼                    │
│        ▼                  │   │ Financial insights          │
│ User confirmation         │   │                             │
└───────────────┬───────────┘   └──────────────┬──────────────┘
                ▼                              ▼
┌─────────────────────────────────────────────────────────────┐
│ PostgreSQL + S3                                             │
│ Users · Receipts · Transactions · Categories · Currencies   │
└─────────────────────────────────────────────────────────────┘
```

## Frontend

A React and TypeScript web app. Each screen maps to one feature.

| Screen | Purpose |
|--------|---------|
| Receipt Upload | Choose or drop a receipt image and send it for processing. |
| Receipt | Review the extracted details next to the image and confirm them. |
| Transactions | Browse and edit saved transactions. |
| Dashboard | See spending summarised by category and period. |
| AI Chat | Ask questions about finances in plain language. |
| Settings | Manage account and preferences. |

The receipt upload flow is documented in [Components](/docs/category/components) and [Hooks](/docs/category/hooks).

## Backend

A FastAPI application, organised by feature. Each API owns one area of the domain.

| API | Responsibility |
|-----|----------------|
| Authentication API | Sign in users and identify who is making each request. |
| Receipt API | Accept receipt uploads, store the image, and return extracted data. |
| Transaction API | Create, read, update and delete transactions. |
| Currency API | List supported currencies. |

The code is split into `core` (shared errors), `features` (one folder per API) and `infrastructure` (database, LLM and storage), so a database or model provider can change without touching the feature code.

## Receipt processing pipeline

Turns a receipt image into a saved transaction. A person checks the result before it is saved.

1. **Vision LLM:** a model with image input reads the receipt.
2. **Structured extraction:** the text becomes typed fields such as merchant, date, total, currency and line items.
3. **Validation and categorisation:** the fields are checked, and the receipt is given a category and a currency.
4. **User confirmation:** the user reviews the fields, corrects them if needed, and saves.

Nothing is stored as a transaction until the user confirms.

## LangChain agent

Answers questions about the user's finances.

1. **LLM reasoning:** the model reads the question and decides what information it needs.
2. **Tool calling:** the agent calls tools that read the user's data, such as transactions and categories.
3. **Financial analysis:** it works out totals, comparisons and trends from the tool results.
4. **Financial insights:** it replies in plain language and points out patterns the user can act on.

**TODO:** list the tools, the step limit, and how each tool is restricted to the signed-in user's data.

## Database and storage

| Store | Contents |
|-------|----------|
| PostgreSQL | Users, Receipts, Transactions, Categories, Currencies |
| S3 | Receipt image, plain text (the text read from the image) and structured JSON (the extracted fields) |

**TODO:** add the entity-relationship diagram and the relations between these tables.

## Request flows

### Saving a receipt

1. The user picks an image in **Receipt Upload**.
2. The frontend sends it to the **Receipt API**, which stores the image in S3.
3. The **pipeline** extracts and validates the fields.
4. The user confirms in the **Receipt** screen.
5. The **Transaction API** saves the transaction in PostgreSQL.

### Asking a question

1. The user types a question in **AI Chat**.
2. The backend passes it to the **LangChain agent**, with the user's identity.
3. The agent calls tools that query PostgreSQL for that user.
4. The agent returns an answer and the chat shows it.

## Local environment

Locally, Docker Compose runs the API, PostgreSQL, Ministack (an AWS emulator providing S3) and Stackport. See the [Quick start](/docs/quick-start).
