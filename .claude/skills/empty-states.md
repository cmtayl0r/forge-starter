# Empty States Audit

Scan the current prototype or feature for missing empty state handling.

## What is an empty state

Any view, list, table, feed, search result, or data-driven surface that can contain zero items.

## What to look for

For every component that renders a list, table, feed, grid, or collection:
1. What happens when the data array is empty?
2. Is there a designed empty state (message + illustration/icon + optional CTA)?
3. Or does it just render nothing, a blank container, or crash?

Also check:
- Search results with no matches
- Filtered views with no results matching current filters
- First-use states (user has not yet created any items)
- Error states where data failed to load (different from empty — should be handled separately)
- Loading states before data arrives

## Output format
```
Empty States Audit
==================
Component/View | Has Empty State | Notes
---------------|-----------------|------
[ComponentName] | ✅ Yes | Shows "No items yet" + Add button
[ComponentName] | ❌ No | Renders blank — needs empty state
[ComponentName] | ⚠️ Partial | Has message but no CTA

Missing empty states to design/implement:
1. [ComponentName] — context: [when it occurs]
2. [ComponentName] — context: [when it occurs]

Recommendation: [prioritised list of what to address first]
```
