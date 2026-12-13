---
sidebar_position: 1
---

# UploadHeader and WhatHappensNext

The page header with the step indicator, and the side card that explains the flow. Both are in one file and have no state.

- **Source:** `web/src/features/receipts/components/UploadIntro.tsx`

## UploadHeader

Shows the "Receipt workflow" label, a title, a description and a three-step indicator: Upload, Extract, Review.

```tsx
import { UploadHeader } from "@/features/receipts/components/UploadIntro"

// Defaults: step 1, "Upload receipt"
<UploadHeader />

<UploadHeader
  currentStep={2}
  title="Processing receipt"
  description="We're turning your receipt into organized transaction data."
/>
```

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `currentStep` | `number` | `1` | The active step. Steps before it show a check mark. |
| `title` | `string` | `"Upload receipt"` | The page heading. |
| `description` | `string` | `"Add a receipt and let AI organize the details for you."` | The line under the heading. |

### Step states

| `currentStep` | Upload | Extract | Review |
| --- | --- | --- | --- |
| `1` | Current | Pending | Pending |
| `2` | Done | Current | Pending |
| `3` | Done | Done | Current |
| `4` | Done | Done | Done |

Use `4` for the screen after saving, so all three steps show as done.

## WhatHappensNext

A card that lists what the three steps do, with a privacy note. It takes no props and sits beside the dropzone or preview on the upload step.

```tsx
import { UploadHeader, WhatHappensNext } from "@/features/receipts/components/UploadIntro"

<UploadHeader />
<div className="grid gap-5 md:grid-cols-[1.3fr_1fr]">
  <ReceiptDropzone onFileAccepted={handleFileAccepted} />
  <WhatHappensNext />
</div>
```
