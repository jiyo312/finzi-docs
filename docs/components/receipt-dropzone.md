---
sidebar_position: 2
---

# ReceiptDropzone

The area where the user drops a receipt or picks one from their device. It checks the file and calls back only for files that pass.

- **Source:** `web/src/features/receipts/components/ReceiptDropzone.tsx`
- **Library:** `react-dropzone`

## Usage

```tsx
import { ReceiptDropzone } from "@/features/receipts/components/ReceiptDropzone"

const { handleFileAccepted } = useReceiptFlow()

<ReceiptDropzone onFileAccepted={handleFileAccepted} />
```

## Props

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `onFileAccepted` | `(file: File) => void` | No | Called with the file once it passes validation. |

## Validation

| Rule | Value | Message shown |
| --- | --- | --- |
| Type | JPG, PNG or PDF | `<name> must be a JPG, PNG or PDF.` |
| Size | Up to 10 MB | `<name> is larger than 10 MB.` |
| Count | One file | Only the first file is used. |

Any other rejection shows the library's message, or "This file can't be uploaded." The message appears inside the drop area with `role="alert"`.

Rejected files never reach `onFileAccepted`.

## Behavior

- Clicking the area does nothing. Only the "Choose receipt" button opens the file picker, and keyboard presses on the area are ignored.
- While a file is dragged over the area, the border and background turn blue.
- The component has no loading state. The caller shows progress once `onFileAccepted` has run, for example with [ReceiptPreview](./receipt-preview.md).

## Styling

The component fills its parent (`h-full`) and is at least `min-h-80` tall. Put it in a grid cell to control its width.
