---
sidebar_position: 1
---

# useReceiptFlow

Drives the receipt upload flow: upload a receipt, extract its text (OCR), structure it with the LLM, then open the review form. It owns all the state and API calls, so the screen only renders what the hook returns.

- **Source:** `web/src/features/receipts/hooks/useReceiptFlow.ts`
- **State:** `web/src/features/receipts/state/receiptReducer.ts`
- **API calls:** `web/src/features/receipts/service/api.ts`

The hook takes no arguments. Call it once, in the component that decides which step to show. Each call has its own state, so two components calling it get two separate flows.

The hook does not style anything or validate files. It returns state, and your components decide how that state looks. File validation happens in the dropzone, and server errors come back through `error`. The examples below go from the simplest use to the full flow.

```tsx
const {
  file, receipt, isUploading, isExtracting, structured,
  reviewOpened, extractStarted, error,
  reset, handleFileAccepted, handleExtract,
} = useReceiptFlow()
```

## 1. Basic: choose a file

Use `handleFileAccepted` to start the upload. Use `file` to switch from the dropzone to the preview.

```tsx
const { file, handleFileAccepted } = useReceiptFlow()

return file ? (
  <ReceiptPreview file={file} />
) : (
  <ReceiptDropzone onFileAccepted={handleFileAccepted} />
)
```

| Property | Role here |
| --- | --- |
| `handleFileAccepted` | Uploads the file (`POST /api/v1/receipts`), then loads it (`GET /api/v1/receipts/{id}`). |
| `file` | `null` until the user picks a file. Setting it moves the screen to the preview. |

`handleFileAccepted` expects a file that already passed validation (see [section 4](#4-validation)). It does not check type or size itself.

## 2. Preview and upload progress

The preview shows the file while the upload runs, then lets the user start extraction or remove the file.

```tsx
const { file, receipt, isUploading, error, reset, handleExtract } = useReceiptFlow()

if (file) {
  return (
    <ReceiptPreview
      file={file}
      receiptStatus={receipt?.status ?? null}
      isUploading={isUploading}
      error={error}
      onRemove={reset}
      onExtract={handleExtract}
    />
  )
}
```

| Property | Role here |
| --- | --- |
| `isUploading` | `true` while the file uploads. |
| `receipt` | `null` until the upload finishes. Once set, its `status` is `uploaded`. |
| `error` | Message from a failed upload. |
| `reset` | Clears everything and returns to the dropzone. Use it for the remove button. |
| `handleExtract` | Starts extraction and structuring. Use it for the "Extract receipt details" button. |

## 3. Styling from state

Derive the look of each element from the hook's state. Two patterns are used in the app.

### Button and label in the preview

`ReceiptPreview` turns the state into a label and a disabled button. The button stays disabled until the upload has finished.

```tsx
const isUploaded = receiptStatus !== null
const statusText = isUploading
  ? "Uploading..."
  : error
    ? "Upload failed"
    : "Ready to process"

<Button disabled={!isUploaded || isUploading} onClick={onExtract}>
  Extract receipt details
</Button>
```

### Processing screen status

The hook does not return a single status value. Derive one from `structured` and `isExtracting`, then use it to pick styles:

```tsx
const status = structured ? "done" : isExtracting ? "processing" : "error"
```

| `status` | When | Ring style (`StatusRing`) |
| --- | --- | --- |
| `processing` | `isExtracting` is `true` | Blue border, spinning loader |
| `done` | `structured` is set | Green border, check icon |
| `error` | Not extracting and no `structured` | Red border, warning icon |

Each processing step has its own state, derived from `status` and `receipt.status`:

```tsx
const textExtracted =
  receipt.status === "extracted" || receipt.status === "structured"
```

| Step | `pending` | `current` | `done` | `error` |
| --- | --- | --- | --- | --- |
| Extracting text | Never | Processing and text not read yet | `textExtracted`, or `status` is `done` | `status` is `error` and text not read |
| Organizing details | Processing and text not read yet, or an error before text was read | Processing and `textExtracted` | `status` is `done` | `status` is `error` and `textExtracted` |

The scan-line animation on the receipt image shows only while `status` is `processing`.

## 4. Validation

Validation happens at three points. Only the last one uses the hook.

### File validation, before the hook

`ReceiptDropzone` uses `react-dropzone` to reject bad files. The hook is called only for files that pass.

```tsx
useDropzone({
  accept: {
    "image/jpeg": [".jpg", ".jpeg"],
    "image/png": [".png"],
    "application/pdf": [".pdf"],
  },
  maxSize: 10 * 1024 * 1024, // 10 MB
  multiple: false,
  onDropAccepted: (files) => onFileAccepted?.(files[0]),
})
```

| Rule | Value | Message shown |
| --- | --- | --- |
| Type | JPG, PNG or PDF | `<name> must be a JPG, PNG or PDF.` |
| Size | Up to 10 MB | `<name> is larger than 10 MB.` |
| Count | One file | Only the first file is used. |

Rejected files never reach `handleFileAccepted`, so `error` stays `null`. The dropzone shows the rejection message itself.

### Server validation, through the hook

The API can still refuse a file or fail on a step. The hook turns these into `error`:

```tsx
{error && <p role="alert" className="text-sm text-destructive">{error}</p>}
```

The message is the API's `detail` field when it is a string. If the server can't be reached, the message is `Can't reach the server. Please try again.` Otherwise a default message for the step is used.

### Result validation, structuring

A structuring response with status `failed` or without data is treated as an error. `structured` stays `null`, so the review form never opens with empty data.

## 5. Processing screen

Show this screen once the user clicks extract. It covers the wait, a failure, and retry.

```tsx
const {
  file, receipt, extractStarted, isExtracting, structured, error,
  reset, handleExtract,
} = useReceiptFlow()

if (file && receipt && extractStarted) {
  return (
    <ReceiptProcessing
      file={file}
      status={structured ? "done" : isExtracting ? "processing" : "error"}
      textExtracted={receipt.status === "extracted" || receipt.status === "structured"}
      error={error}
      onRetry={handleExtract}
      onCancel={reset}
    />
  )
}
```

| Property | Role here |
| --- | --- |
| `extractStarted` | `true` after the user clicks extract. It stays `true` until `reset`, so it is the condition for showing this screen. |
| `isExtracting` | `true` while OCR or structuring runs. |
| `structured` | Set when structuring succeeds. Treat it as the "done" signal. |
| `receipt.status` | Moves to `extracted` after OCR and `structured` after the LLM step. |
| `error` | Message from the failed step. |
| `handleExtract` | Retry handler. It skips OCR if the text is already extracted and repeats only structuring. |
| `reset` | Cancel handler. Returns to the dropzone and drops any request still running. |

## 6. Review form

Show the form when structuring has finished and the delay has passed.

```tsx
const { file, structured, reviewOpened, reset } = useReceiptFlow()

if (file && structured && reviewOpened) {
  return (
    <ReceiptReview
      file={file}
      data={structured}
      onConfirm={() => {}}
      onCancel={reset}
    />
  )
}
```

| Property | Role here |
| --- | --- |
| `structured` | The fields to review: `merchant`, `transaction_date`, `total_amount` and `items`. |
| `reviewOpened` | Becomes `true` 2 seconds after `structured` is set, so the user first sees both processing steps marked done. Checking `structured` alone would skip that pause. |
| `reset` | Cancel handler. Clears the flow so the user can upload another receipt. |

`onConfirm` is a placeholder. There is no save endpoint yet, so nothing is stored.

## 7. Putting it together

Check the steps from last to first. The conditions overlap: when the review form should show, the processing condition is also true.

```tsx
if (file && structured && reviewOpened) return <Review />    // step 3
if (file && receipt && extractStarted) return <Processing /> // step 2
return <UploadStep />                                         // step 1
```

## Property reference

### State

| Name | Type | Description |
| --- | --- | --- |
| `file` | `File \| null` | The file the user chose. |
| `receipt` | `ReceiptDetail \| null` | The saved receipt. Its `status` is `uploaded`, `extracted`, `structured` or `failed`. |
| `isUploading` | `boolean` | `true` while the file is uploading. |
| `isExtracting` | `boolean` | `true` from the extract click until structuring succeeds or any step fails. |
| `structured` | `StructuredReceipt \| null` | The merchant, date, total and items to review. |
| `reviewOpened` | `boolean` | `true` shortly after `structured` is set. |
| `extractStarted` | `boolean` | `true` once the user clicks extract. |
| `error` | `string \| null` | The message for the last failed step. |

### Actions

| Name | Signature | Description |
| --- | --- | --- |
| `handleFileAccepted` | `(file: File) => Promise<void>` | Uploads the file, then loads the receipt. |
| `handleExtract` | `() => Promise<void>` | Runs extraction and structuring. Does nothing if there is no receipt. |
| `reset` | `() => void` | Clears all state and cancels any pending work. |

## Flow

1. `handleFileAccepted(file)` calls `POST /api/v1/receipts`, then `GET /api/v1/receipts/{id}`. On success, `receipt` is set with status `uploaded`.
2. `handleExtract()` sets `extractStarted` and `isExtracting`, then:
   1. Calls `POST /api/v1/receipts/{id}/extract` (OCR). This step is skipped when the receipt status is already `extracted`.
   2. Calls `POST /api/v1/receipts/{id}/structure` (LLM). A response with status `failed` or without data counts as an error.
3. On success, `structured` is set and `isExtracting` becomes `false`. After 2 seconds, `reviewOpened` becomes `true`.

## Error handling and retry

- A failed upload sets `error` and leaves `receipt` empty. The user can remove the file with `reset` and try again.
- A failed extraction marks the receipt `failed`. Calling `handleExtract` again repeats extraction and structuring.
- A failed structuring keeps the receipt `extracted`. Calling `handleExtract` again repeats only structuring.

## Behavior to know

- **Stale results are ignored.** If the user calls `reset` or picks another file while a request is running, the result of the old request is dropped.
- **Cleanup on unmount.** The pending timer that opens the review form is cleared when the component unmounts.
