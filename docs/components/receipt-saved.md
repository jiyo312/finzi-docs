---
sidebar_position: 7
---

# ReceiptSaved

The success screen shown after a transaction is saved. It summarizes what the API stored and offers to upload another receipt.

- **Source:** `web/src/features/receipts/components/ReceiptSaved.tsx`

## Usage

```tsx
import { ReceiptSaved } from "@/features/receipts/components/ReceiptSaved"

const { savedTransaction, reset } = useReceiptFlow()

{savedTransaction && (
  <>
    <UploadHeader currentStep={4} title="Transaction saved" />
    <ReceiptSaved transaction={savedTransaction} onDone={reset} />
  </>
)}
```

## Props

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `transaction` | `Transaction` | Yes | The transaction returned by `POST /api/v1/transactions`. |
| `onDone` | `() => void` | Yes | Called by "Upload another receipt". Pass `reset` to start a new flow. |

## What it shows

- A green check and "Transaction saved".
- The merchant, transaction date and category.
- Each item as `quantity × name` with its amount.
- The total.

The values come from the API response, so they are what was stored. The category is the one the API chose, not one the user picked.

## Details

- The API sends decimals as strings. The component formats amounts with two decimals and quantities with up to three, using the browser's locale. It shows no currency symbol.
- The transaction date is shown as the ISO date the API returned.
- The layout is centered and at most `max-w-2xl` wide, the same as the step indicator in [UploadHeader](./upload-intro.md).
