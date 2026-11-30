# Chart screen-reader announcements

## Summary

Mantine's Recharts-based charts support keyboard navigation, but screen readers did not announce the active data point as users moved through a chart. The implementation adds a persistent, visually hidden live region that reports the active label and series values while the chart has focus.

## Problem

Charts use Recharts' `accessibilityLayer`, enabled by default, to make the chart keyboard-navigable. Recharts' default tooltip content adds live-region semantics when this feature is enabled. Mantine replaces that content with its own `ChartTooltip`, which does not provide a live region. As a result, arrow-key navigation updates the tooltip visually but produces no screen-reader announcement.

Adding `role="status"` directly to the tooltip is not sufficient. The tooltip can be absent until a point is active, so its live region is mounted with content already present. Also, the first data update can coincide with focus entering the chart and be missed by assistive technology.

## Requirements

- Keep the existing keyboard-navigation behavior.
- Keep the announcement region mounted independently of the conditional tooltip.
- Announce keyboard navigation only while focus is inside the chart; do not announce mouse hover.
- Include the active label and formatted series values.
- Allow consumers to customize the spoken text.

## Implementation plan

1. Add a shared announcement component rendered with Recharts chart context.
2. Subscribe to Recharts' active tooltip label and data-point hooks.
3. Format labels and values using the chart's series configuration, `valueFormatter`, and unit.
4. Render a visually hidden, persistent `role="status"` region beside the chart.
5. Track focus within the chart and clear the announcement when focus leaves.
6. Delay the initial announcement by about 300 ms and later updates by about 100 ms to reduce collisions with focus announcements.
7. Expose a formatter prop and add focused regression coverage.

## Solution

The shared [ChartAccessibilityAnnouncement component](./packages/@mantine/charts/src/ChartAccessibilityAnnouncement/ChartAccessibilityAnnouncement.tsx) derives the current label and values from Recharts, formats the announcement, and updates the hidden status region only while the chart is focused. The formatter API is declared in [types.ts](./packages/@mantine/charts/src/types.ts).

The component is wired into the chart wrappers that use the Recharts accessibility layer, including [LineChart](./packages/@mantine/charts/src/LineChart/LineChart.tsx). A LineChart regression test checks that the status region is rendered when accessibility is enabled and removed when it is disabled: [LineChart.test.tsx](./packages/@mantine/charts/src/LineChart/LineChart.test.tsx). The chart documentation is in [line-chart.mdx](./apps/mantine.dev/src/pages/charts/line-chart.mdx).

## Validation

- Focused test: `npx jest packages/@mantine/charts/src/LineChart/LineChart.test.tsx --runInBand` — 44 tests passed.
- The charts package built successfully.
- The local LineChart documentation route returned HTTP 200.
- VoiceOver with Chrome was not available for verification. The live-region behavior still needs confirmation with an actual screen reader.

## Separate docs-app startup issue

The docs app initially could not resolve `@docs/demos/styles.css` because the workspace-generated package styles were missing. Building the demos package generated the stylesheet. The sponsor-data generator could not reach its external API because of a certificate-chain error; a local ignored empty sponsor-data file was used to start the app, so the homepage sponsor section may be blank in this checkout.
