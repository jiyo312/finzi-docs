---
sidebar_position: 0
slug: /overview
---
# Project overview

Finzi is a personal finance app with two parts:

- **Tracking:** a user uploads a photo of a receipt, a language model extracts the transaction details, and the user reviews and saves them as a transaction.
- **Asking:** the user asks questions about their finances in plain language, and an AI agent answers by calling tools that read the user's data.

## The problem

Entering expenses by hand is tedious, so people stop tracking them. Receipts hold all the information, but it is locked in paper and photos.

- **Audience:** busy parents who want to know where their money goes but have no time or energy to record it.
- **Problem:** manual entry is slow, so they don't track spending at all.
- **Solution:** upload a receipt, check what the model extracted, and save it. Then ask the agent questions such as "How much did I spend on groceries last month?" and get a quick answer without clicking through many screens.

## Audience research

### Who they are

Parents with many responsibilities at home. Their spending is frequent, small and spread across many places:

- **Weekend routines:** laundry every weekend, trips to the mall, meals at restaurants.
- **Cravings:** eating out or buying coffee when they want something different.
- **No food at home:** ordering delivery when there is no cooked food at home.
- **Household needs:** groceries when the stock runs low, and hardware store visits when something in the house needs fixing or replacing.
- **Online orders:** clothing and household goods such as dresses, shirts, shoes, bed sheets and stock of soap.
- **Work from home:** digital needs such as a mouse, keyboard, monitor, storage drives and chairs.
- **Exercise:** equipment such as dumbbells, barbells, a bench and a jumping rope.
- **Leisure and play:** instruments such as a guitar or piano, and toys for kids.
- **Cleaning the house:** detergent, brushes, a mop, a bucket and similar supplies.
- **Monthly bills:** electricity, water, internet and cable, and house rent.
- **Occasions:** gifts for loved ones on special days.
- **Small costs:** paid parking.

Most of these purchases produce a receipt, an order confirmation or a bill, which is why a flow that reads a document fits them.

### How they track spending today

They mostly don't. They are busy and tired after work, and household responsibilities come first. Tracking spending is a task that never gets time.

Those who do keep some record use whatever is already on their phone. One example is the author's wife, who writes expenses in the notes app or pins messages in Messenger. These are quick to open, but the entries are unstructured, so totals and patterns can't be read from them.

### What they dislike

- Spending effort at the end of a long day on something that feels like extra work.
- Typing in every purchase, especially small ones such as parking or a quick meal.
- Building reports or spreadsheets to see the total.

### What this means for the product

| Need | Product answer |
|------|----------------|
| Little effort | Photograph a receipt. The model fills in the fields and the user only reviews. |
| Spending spread over many places | Every receipt becomes a transaction with a category, so different kinds of spending sit in one place. |
| Clarity without analysis work | Ask the agent and receive a quick answer without clicking through many screens in the app. |

## Success criteria

Finzi succeeds when a busy parent can **track their finances with low effort and gain clarity on their spending, so they can change course when needed.**

| Criterion | What it means | How to measure |
|-----------|---------------|----------------|
| Low effort | Saving a transaction from a receipt takes little time and few steps. | **TODO:** set a target, for example under 30 seconds from upload to saved, with only a quick review. |
| Accurate extraction | The model reads receipts correctly, so review is a check and not a rewrite. | **TODO:** set a target, for example the share of fields the user does not edit, measured on the sample receipts. |
| Consistent tracking | Users keep recording over weeks, not just once. | **TODO:** set a target, for example receipts saved per week per user. |
| Clarity | Users can find out where their money goes. | **TODO:** set a target, for example share of agent questions answered correctly on the fixed question set. |
| Ability to change course | Users see a pattern, such as high spending on eating out, and can act on it. | **TODO:** decide how to show this, for example a user story where the agent surfaces a category that grew. |

## Objectives

| # | Objective | Status |
|---|-----------|--------|
| 1 | [LLM integration](#1-llm-integration) | In progress |
| 2 | [AI agent](#2-ai-agent) | TODO |
| 3 | [UI/UX design](#3-uiux-design) | TODO |
| 4 | [User interface development](#4-user-interface-development) | In progress |
| 5 | [API and database design](#5-api-and-database-design) | In progress |
| 6 | [Authentication and authorization](#6-authentication-and-authorization) | TODO |
| 7 | [Reproducibility](#7-reproducibility) | In progress |
| 8 | [AI in the daily workflow and AI skills](#8-ai-in-the-daily-workflow-and-ai-skills) | TODO |
| 9 | [Codebase architecture](#9-codebase-architecture) | In progress |
| 10 | [Documentation](#10-documentation) | In progress |
| 11 | [Audience and problem](#11-audience-and-problem) | In progress |

### 1. LLM integration

**Goal:** use a language model as a working part of the product, not a demo.

The API calls an LLM through LangChain (`langchain`, `langchain-openai`) to read a receipt and return structured fields such as merchant, date, total, currency and line items. The model code lives in `finzi-api/src/finzi_api/infrastructure/llm`.

The same model integration also powers the agent in objective 2.

**Show:** the prompt, the output schema, how invalid output is handled, and the cost and latency per receipt.

### 2. AI agent

**Goal:** let the user ask questions about their finances and have an agent answer them by choosing and calling tools, beyond a single model call.

Example questions: "What did I spend on food last month?", "Which category grew the most this quarter?", "How much was my biggest purchase in EUR?"

**TODO:** document the agent:
- **Tools:** for example, search transactions, sum by category or date range, list categories, convert currencies. Give each tool's name, inputs and output.
- **Loop:** how the agent picks a tool, reads the result, and decides to call another tool or answer.
- **Data access:** every tool must be limited to the signed-in user's data (see [Authentication and authorization](#6-authentication-and-authorization)).
- **Limits:** read-only or not, maximum steps, how it responds when it cannot answer, and how answers are checked against the data.
- **Evaluation:** a fixed set of questions with known answers, so results can be compared between runs.

### 3. UI/UX design

**Goal:** design the experience before building it.

The receipt flow is upload, preview, processing, review, saved. The agent needs its own design: a chat view, how tool use is shown to the user, and how answers point to the transactions behind them. **TODO:** add wireframes or mockups, the design decisions behind them, and the states you designed for (loading, error, low-confidence extraction).

### 4. User interface development

**Goal:** build the design as a maintainable front end.

The web app uses React 19, TypeScript, Vite and Tailwind CSS. Receipt upload is built from composable components and one hook that holds the flow state. See [Components](/docs/category/components) and [Hooks](/docs/category/hooks).

### 5. API and database design

**Goal:** design a clear API and a database that fits the domain.

The API is built with FastAPI and organised by feature: `receipts`, `transactions`, `categories` and `currencies`. Data is stored in PostgreSQL through SQLAlchemy, and receipt images go to S3-compatible storage through boto3.

**TODO:** add the entity-relationship diagram, the endpoint list (or link the generated OpenAPI page at `/docs`), and the reasons for the main schema choices.

### 6. Authentication and authorization

**Goal:** make sure each user can only see and change their own data.

**TODO:** choose and document the approach: how users sign in, how the API verifies a request, and how each query, including every agent tool call, is limited to the owner's data. Include the threat model in a few lines.

### 7. Reproducibility

**Goal:** let anyone run the whole system from a clean machine and get the same result.

`finzi-infrastructure` holds a `docker-compose.yml` for local services, a Dockerfile for the API, database init scripts, and Terraform. Python dependencies are locked with `uv` (`uv.lock`) and front-end dependencies with `package-lock.json`.

See the [Quick start](/docs/quick-start) for the exact commands to run everything locally. **TODO:** add a fixed set of sample receipts so LLM results can be compared between runs.

### 8. AI in the daily workflow and AI skills

**Goal:** show how AI tools speed up the work, and package repeatable tasks as skills.

**TODO:** describe how you use AI assistants for planning, coding, review and documentation. List the skills or steering files you wrote, what each one does, and one before-and-after example.

### 9. Codebase architecture

**Goal:** keep the code easy to change.

The project is four repositories:

| Repository | Role |
|------------|------|
| `finzi-web` | React front end |
| `finzi-api` | FastAPI back end, LLM and storage code |
| `finzi-infrastructure` | Docker, database setup and Terraform |
| `finzi-docs` | This documentation site |

Both the front end and the API group code by feature rather than by file type. The API also separates `core` (errors), `features` (business logic) and `infrastructure` (database, LLM, storage), so external services can be replaced without touching the feature code.

**TODO:** add a system diagram and the rules for how the layers may depend on each other.

### 10. Documentation

**Goal:** make the project understandable without the author in the room.

This site is the documentation. It currently covers the front-end components and hooks. **TODO:** add API reference, architecture, setup, and decision records for the main trade-offs.

### 11. Audience and problem

**Goal:** show that the product choices follow from a real need.

See [The problem](#the-problem), [Audience research](#audience-research) and [Success criteria](#success-criteria). **TODO:** link each major feature to the user problem it solves, and list what you chose not to build and why.
