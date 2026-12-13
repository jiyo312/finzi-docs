---
sidebar_position: 4
---

# ReceiptProcessing

The screen shown while the receipt is read and structured. It has a status ring, the receipt image with a scan animation, and a list of the two processing steps. It also handles failure and retry.

- **Source:** `web/src/features/receipts/components/ReceiptProcessing.tsx`

## Usage

```tsx
import { ReceiptProcessing } from "@/features/receipts/components/ReceiptProcessing"

const { file, receipt, isExtracting, structured, error, reset, handleExtract } =
  useReceiptFlow()

<ReceiptProcessing
  file={file}
  status={structured ? "done" : isExtracting ? "processing" : "error"}
  textExtracted={receipt.status === "extracted" || receipt.status === "structured"}
  error={error}
  onRetry={handleExtract}
  onCancel={reset}
/>
```

The hook doesn't return a single status value, so derive `status` as shown.

## Props

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `file` | `File` | Yes | The receipt. Images show as a preview, other files show their name. |
| `status` | `"processing" \| "done" \| "error"` | Yes | The overall state. |
| `textExtracted` | `boolean` | Yes | `true` once the text has been read, so the first step shows as done. |
| `error` | `string \| null` | No | The failure message. Falls back to "Something went wrong. Please try again." |
| `onRetry` | `() => void` | Yes | Called by "Try again". |
| `onCancel` | `() => void` | Yes | Called by "Choose another receipt". |

`ProcessingStatus` is exported from the same file.

## Status

| `status` | Ring | Heading | Extras |
| --- | --- | --- | --- |
| `processing` | Blue, spinning loader | Extracting receipt details... | Scan line on the image and a "Keep this page open" note |
| `done` | Green, check | Receipt details extracted | None |
| `error` | Red, warning icon | We couldn't read this receipt | The error message, "Try again" and "Choose another receipt" |

## Steps

Each step has its own state, worked out from `status` and `textExtracted`.

| Step | Pending | Current | Done | Error |
| --- | --- | --- | --- | --- |
| Extracting text from receipt | Never | `status` is `processing` and the text isn't read yet | `textExtracted`, or `status` is `done` | `status` is `error` and the text isn't read |
| Organizing text into transaction details | Text isn't read yet (also after an early error) | `status` is `processing` and `textExtracted` | `status` is `done` | `status` is `error` and `textExtracted` |

A failure in the first step leaves the second one pending. A failure in the second step shows an error there and keeps the first one done.

## Details

- The scan line is hidden for users who set "reduce motion" in their system.
- The object URL for the preview is created when `file` changes and released when the component unmounts.
