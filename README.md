# Star Investigator

[Open the interactive demo](https://abhishekkumar009988.github.io/star-investigator-demo/)

A motor claim reviewer needs to check the vehicle number and registration date before copying them into a report. This public example shows what the report extractor returned before and after a change to the OCR workflow. Every example is fictional.

## Try a review

1. Start on image 02. Compare the reference vehicle number with the earlier and updated extractions. Use the arrow buttons to inspect the other images.
2. Switch the loss date between October 2025 and October 2026. The two example policies cover different calendar years. A loss in October 2027 has no matching policy and triggers manual review.
3. Choose **Print summary** to print or save the selected example as a PDF.

To run offline, download [index.html](index.html) and open it in a browser. The entire demo fits in one file. It has no upload form, account, database, third-party scripts or analytics. No customer documents or private application code are included.

## What changed in the original workflow

The reporting pipeline used a second OCR pass and vehicle state-code checks to recover registration numbers. It kept the registration date separate from the number. The table counts exact field matches on the same generated images before and after the update.

| Report field | Earlier run | Updated run |
| --- | ---: | ---: |
| Vehicle number | 14 / 84 | 84 / 84 |
| Registration date | 20 / 84 | 84 / 84 |

Six fictional registration and date pairs were rendered in three typefaces at two resolutions. Another twelve pairs used two typefaces at two resolutions, with the date first. That gives 36 + 48 images from 18 distinct registrations. The test images were small printed text blocks. The illustrated card in the demo is a reconstruction of the reference fields.

**Limits.** The page replays saved field values. It does not perform live OCR or reproduce the private extractor. The date matching example runs in the browser and illustrates a separate review step. These tests establish no accuracy rate for real claims, handwriting or damaged documents.

## Verify the counts

The data in [index.html](index.html) contains only the expected number and date, typeface, resolution and the two pairs of recorded output fields. An empty value means the extraction returned no value. Run the following from the repository root with Node.js to check the counts independently.

```sh
node <<'JS'
const assert = require('node:assert/strict');
const html = require('node:fs').readFileSync('index.html', 'utf8');
const data = html.split('const rows = ')[1].split(';')[0];
const rows = JSON.parse(data);
assert.equal(rows.length, 84);
for (const [columns, expected] of [[2, 18], [4, 84]]) {
  const distinct = new Set(rows.map(r => JSON.stringify(r.slice(0, columns))));
  assert.equal(distinct.size, expected);
}
const counts = [4, 5, 6, 7].map(i => rows.filter(r => r[i] === r[i % 2]).length);
assert.deepEqual(counts, [14, 20, 84, 84]);
console.log('Exact matches in earlier and updated runs', counts);
JS
```

This check recomputes the totals from the published records. It does not call a server or require a document sample.
