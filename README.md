# Visual review demos

## Before and after screenshots

[**Compare two screenshots in your browser**](https://macouinea-web.github.io/visual-review-demos/) · No sign-up or installation. Images are processed locally. For confidential work, download the offline copy and review reports before sharing.

Select **Try sample**, then **Changes**. The browser sample flags 8,430 changed pixels. Decide which changes matter, choose a verdict and export an HTML report with your notes.

**Can we ship this page?** In this [two-page example (PDF)](Orbit-review.pdf), a longer title gets cut off at 390 px and the second line of the label spills below the buy button. Turn to page two to see the fixes.

[Download the free offline version · ZIP](https://github.com/macouinea-web/visual-review-demos/releases/download/demo-2026-12-20/Release-Pair.zip)

Reviewing one pair at a time? The free version includes the report. For a release with several pages or screen sizes, group up to 20 pairs in one workspace with [Release Pair Studio · USD 39](https://macouinea.gumroad.com/l/jqavly?utm_source=github&utm_medium=readme&utm_campaign=visual_review)

To work offline, extract the ZIP and open **Release-Pair.html**.

## Thumbnail comparison

**Which draft still reads at sidebar size?** Here’s the recommendation from the [sample report (ZIP)](https://github.com/macouinea-web/visual-review-demos/releases/download/demo-2026-12-20/Client-review.zip) for *48 hours alone*.

> B keeps the horizon clear and the headline easy to read. Which direction feels closest to the episode?

[Try Glanceboard free · one video](https://github.com/macouinea-web/visual-review-demos/releases/download/demo-2026-12-20/Glanceboard.zip)

[Glanceboard Studio · USD 19](https://macouinea.gumroad.com/l/gmjqwy?utm_source=github&utm_medium=readme&utm_campaign=visual_review)

Open **Glanceboard.html**, compare three drafts and switch to grayscale. Ask a fresh viewer what they remember after one second. The PNG export keeps the original colors. This exercise cannot predict click-through rates.

Studio saves projects and combines recommendations for up to 12 videos in a client report.

## TakeShape migration checklist for a product page

[TakeShape’s shutdown notice](https://www.takeshape.io/shutdown) lists **15 January 2027** as the last export day. The ZIP contains asset records, not the image files. A page can look perfect today while still loading images from the old service.

1. **Match the product.** Check the SKU, title and pack size. Two variants can share a title.
2. **Check three widths.** At 390, 768 and 1440 CSS pixels, look for missing images, hidden units and clipped buttons.
3. **Verify the image host.** Ask a developer to check which image the browser selects at each width. A mobile image can still depend on the old host even when the desktop version works.
4. **Retest each width.** Compare the same views after changes. Keep the source marked as unconfirmed until someone verifies the host.

## Before sharing

Save exports before closing or refreshing the tab. Use images you have permission to process and inspect reports for private details before sharing. You can share your exports. The apps are for your own use and may not be redistributed or resold. See **Start.txt** in each demo. Store links open Gumroad.

GitHub issues are public. Use fictional examples for bug reports.
