---
sidebar_position: 5
---

# ZoomableImage

An image in a frame that can be zoomed and panned. [ReceiptReview](./receipt-review.md) uses it for the receipt preview.

- **Source:** `web/src/features/receipts/components/ZoomableImage.tsx`

## Usage

```tsx
import { ZoomableImage } from "@/features/receipts/components/ZoomableImage"

<ZoomableImage
  src={previewUrl}
  alt={`Preview of ${file.name}`}
  className="h-96"
/>
```

The frame has no height of its own, so pass one in `className`.

## Props

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `src` | `string` | Yes | Image source, for example an object URL from `URL.createObjectURL`. |
| `alt` | `string` | Yes | Accessible description of the image. |
| `className` | `string` | No | Extra classes for the frame, such as its height. |

## Controls

| Action | Result |
| --- | --- |
| Zoom in and zoom out buttons | Change the zoom by 50% around the center. |
| Reset button | Back to 100% and centered. |
| Ctrl or Cmd + scroll, or a trackpad pinch | Zoom toward the cursor. |
| Double-click | Zoom to 250% on the clicked spot, or back to 100% if already zoomed. |
| Drag | Move the image. Only works while zoomed in. |

Plain scrolling still scrolls the page.

## Limits

- Zoom runs from 100% to 500%.
- The image can't be moved so far that the frame's edges show.
- The zoom buttons are disabled at their limits, and Reset is disabled at 100%.

## Details

- The component owns its zoom state. It has no way to read or set the zoom from outside.
- It only handles images. For PDFs, show the file name instead, as `ReceiptReview.Preview` does.
