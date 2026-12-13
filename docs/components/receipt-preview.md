---
sidebar_position: 3
---

# ReceiptPreview

A card that shows the chosen file, its upload progress, and the button that starts extraction.

- **Source:** `web/src/features/receipts/components/ReceiptPreview.tsx`

## Usage

```tsx
import { ReceiptPreview } from "@/features/receipts/components/ReceiptPreview"

const { file, receipt, isUploading, error, reset, handleExtract } = useReceiptFlow()

{file && (
  <ReceiptPreview
    file={file}
    receiptStatus={receipt?.status ?? null}
    isUploading={isUploading}
    error={error}
    onRemove={reset}
    onExtract={handleExtract}
  />
)}
```

## Props

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `file` | `File` | Yes | The selected file. Its name, size and type are shown. |
| `receiptStatus` | `ReceiptStatus \| null` | Yes | Status of the stored receipt. `null` until the upload finishes. |
| `isUploading` | `boolean` | Yes | `true` while the file uploads. |
| `error` | `string \| null` | No | Upload error shown under the card. Default `null`. |
| `onRemove` | `() => void` | Yes | Called when the user clicks the X to discard the file. |
| `onExtract` | `() => void` | Yes | Called when the user clicks "Extract receipt details". |

## States

The text under the file name and the button depend on the props.

| State | Description text | Extract button |
| --- | --- | --- |
| Uploading (`isUploading`) | `<size> · Uploading...` | Disabled |
| Failed (`error` set) | `<size> · Upload failed` | Disabled while `receiptStatus` is `null` |
| Ready (uploaded, no error) | `<size> · Ready to process` | Enabled |

The button is enabled only when `receiptStatus` is not `null` and `isUploading` is `false`.

## Details

- The icon is an image icon for image files and a document icon for PDFs.
- Sizes under 1 MB show in KB, rounded up to at least 1 KB. Larger sizes show in MB with one decimal.
- The component does not render the image itself. For a zoomable image see [ZoomableImage](./zoomable-image.md).
