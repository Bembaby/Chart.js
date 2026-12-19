# A spike disappears at 13 samples

I plotted 100 readings. The only nonzero point is 10 at x = 98. On Chart.js 4.6.3, changing the number of LTTB samples from 12 to 13 hides that reading. Changing it to 14 brings the point back.

## Try it

1. Download [index.html](index.html) and open it in a browser. The page loads Chart.js 4.6.3 from jsDelivr.
2. Select 12, 13 and 14 samples. Watch the point just before the right end of the line and the maximum shown below the chart.
3. To try the fix, build the branch with `pnpm run build`, put `index.html` next to `dist/chart.umd.min.js` and change the script source to `./chart.umd.min.js`. Reload the page. The maximum stays at 10 for all three settings.

## Before

![At 13 samples the original line stays flat at zero](before.png)

## After

![At 13 samples the corrected chart reaches 10 at x = 98](after.png)
