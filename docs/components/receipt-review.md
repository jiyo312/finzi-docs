---
sidebar_position: 6
---

# ReceiptReview

The review step: the receipt next to an editable form of the extracted details. It is a composable component. The root holds the form state, and the parts you place inside it render the preview, the fields and the buttons.

- **Source:** `web/src/features/receipts/components/ReceiptReview.tsx`

## Usage

```tsx
import { ReceiptReview } from "@/features/receipts/components/ReceiptReview"

const { file, structured, isSaving, error, reset, handleConfirm } = useReceiptFlow()

<ReceiptReview
  file={file}
  data={structured}
  onConfirm={handleConfirm}
  onCancel={reset}
  isSaving={isSaving}
  error={error}
>
  <ReceiptReview.Preview />
  <ReceiptReview.Details>
    <ReceiptReview.Title>Transaction details</ReceiptReview.Title>
    <ReceiptReview.Fields />
    <ReceiptReview.Items />
    <ReceiptReview.Actions />
  </ReceiptReview.Details>
</ReceiptReview>
```

## Root props

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `file` | `File` | Yes | The uploaded receipt, shown by `Preview`. |
| `data` | `StructuredReceipt` | Yes | The values the form starts with. Read once, when the component mounts. |
| `onConfirm` | `(values: StructuredReceipt) => void` | Yes | Called with the edited, cleaned values when the form is submitted. |
| `onCancel` | `() => void` | Yes | Called when the user clicks Cancel. |
| `isSaving` | `boolean` | No | Disables both buttons and changes the label to "Saving...". Default `false`. |
| `error` | `string \| null` | No | Save error shown above the buttons. Default `null`. |
| `className` | `string` | No | Extra classes for the layout wrapper. |
| `children` | `ReactNode` | Yes | The parts below, in any layout. |

The root lays its children out in two columns (`1fr` and `1.3fr`) from the `md` breakpoint up.

## Parts

All parts must be used inside `<ReceiptReview>`. Using one outside throws an error.

| Part | Description |
| --- | --- |
| `ReceiptReview.Preview` | A card with the receipt. Images are zoomable with [ZoomableImage](./zoomable-image.md). Other files show their name. |
| `ReceiptReview.Details` | A card with a `<form>` around its children. Submitting it calls `onConfirm`. |
| `ReceiptReview.Title` | A heading for the form. |
| `ReceiptReview.Fields` | The merchant and transaction date inputs. |
| `ReceiptReview.Items` | The editable line items, with the total amount under the last item. |
| `ReceiptReview.Actions` | The Cancel and "Confirm & save transaction" buttons, and the save error. |

`Fields`, `Items`, `Title` and `Actions` render form content, so put them inside `Details`. `Actions` contains the submit button, which only works inside the form.

## Examples

### Without the preview

```tsx
<ReceiptReview file={file} data={structured} onConfirm={save} onCancel={cancel}>
  <ReceiptReview.Details>
    <ReceiptReview.Fields />
    <ReceiptReview.Items />
    <ReceiptReview.Actions />
  </ReceiptReview.Details>
</ReceiptReview>
```

### Single column

Pass a class that overrides the grid.

```tsx
<ReceiptReview
  file={file}
  data={structured}
  onConfirm={save}
  onCancel={cancel}
  className="md:grid-cols-1"
>
  <ReceiptReview.Preview />
  <ReceiptReview.Details>
    <ReceiptReview.Fields />
    <ReceiptReview.Items />
    <ReceiptReview.Actions />
  </ReceiptReview.Details>
</ReceiptReview>
```

## Form behavior

| Field | Input | Rules |
| --- | --- | --- |
| Merchant | Text | Required. |
| Transaction date | Date | Required. |
| Quantity | Number | Optional, at least 0.001. Empty means the receipt printed none. |
| Item name | Text | Required. |
| Item amount | Number | Required, at least 0, two decimals. |
| Total amount | Number | Required, at least 0, two decimals. |

- Amounts are kept as text while editing, so a partly typed number like `12.` stays editable.
- On submit, text is trimmed, amounts become numbers, and an empty quantity becomes `null`. The result has the shape of `StructuredReceipt`.
- The items list columns are Qty, Item and Amount.
- The total is part of the form, but the API ignores it and saves the sum of the item amounts.

## Details

- The root ignores later changes to `data`. To load new data, remount it with a `key`.
- `Fields` and `Items` use fixed element ids (`merchant`, `transaction-date`, `total-amount`). Two reviews on one page would have duplicate ids.
