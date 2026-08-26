# Frontend Pagination Display Index Bug

**Synthetic but realistic example**

This constructed example demonstrates a pagination boundary error. It is not a report from a live product.

## Problem

The row-number column displays 1–10 on every page. On page two it should display 11–20.

## Context

A Vue table receives zero-based row indexes from the component slot. Application pagination state stores a one-based current page and configurable page size. The formatter returns `rowIndex + 1` and ignores the page offset.

## Task Given to Agent

> Fix the displayed absolute row number across pagination. Preserve request parameters, row keys, selection behavior, and server data. Cover page and page-size boundaries with focused tests.

## Recipe Used

[Fix a Bug](../../recipes/debugging/fix-a-bug.md)

## Relevant Evidence

- Page 1 with size 10 displays 1–10.
- Page 2 with size 10 also displays 1–10.
- Network responses contain the correct second-page records and pagination metadata.
- The table slot index resets to zero for each rendered page.
- The display invariant is `(currentPage - 1) * pageSize + rowIndex + 1` for one-based pages.

## Workflow

1. Separate the display defect from fetching: inspect the network response and confirm page two data is correct.
2. Reproduce through the formatter/component test with current page 2, size 10, and slot index 0.
3. Trace the local index source and current-page convention; verify whether page state is one- or zero-based before choosing a formula.
4. Change only the display index calculation, using existing reactive pagination state.
5. Add cases for first row of pages 1 and 2, last row of a full page, and a different page size.
6. Check that no request offset, item key, array mutation, or selection code changed.

## Verification

| Scenario | Expected display |
|---|---:|
| Page 1, size 10, local index 0 | 1 |
| Page 1, size 10, local index 9 | 10 |
| Page 2, size 10, local index 0 | 11 |
| Page 3, size 25, local index 4 | 55 |

The affected component tests should pass, and a browser check should confirm that page navigation changes numbers without altering selected row identity. This repository does not contain an executable fixture for those checks.

## Result

The proposed patch adds the page offset only at the presentation boundary. It does not alter the API's page parameter, reorder records, or synthesize a new row key.

## Lessons Learned

- Local collection indexes and global display indexes have different contracts.
- Verify network data before modifying fetching logic for a rendering symptom.
- Boundary examples expose page-origin and off-by-one mistakes better than a single middle row.
