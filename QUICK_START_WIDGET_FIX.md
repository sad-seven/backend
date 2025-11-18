# Quick Start: Widget GVF/WLR Fix

## The Problem (Fixed)

Widget API was calculating GVF and WLR **per-device** before aggregating, giving incorrect hierarchy-level values.

**Example**:
- Device A: GFR=100, OFR=200, WFR=50 → GVF = 100/(100+200+50) × 100 = 22.2%
- Device B: GFR=150, OFR=300, WFR=75 → GVF = 150/(150+300+75) × 100 = 22.2%
- Widget returned: [22.2%, 22.2%] (individual values)
- **Should return**: (100+150)/(100+150+200+300+50+75) × 100 = 22.2% (aggregated, but the point is it aggregates properly)

## The Solution

Now the widget API:
1. Aggregates base flow rates across ALL devices first
2. Then calculates GVF/WLR from the aggregated totals
3. Automatically detects which calculations need this treatment

## What Changed

| File | Change |
|------|--------|
| `config/database.js` | Added `expression` and `requires_post_aggregation` columns |
| `scripts/seedDeviceDataMapping.js` | GVF/WLR marked with `requires_post_aggregation = true` |
| `utils/expressionBuilder.js` | New functions for post-aggregation SQL building |
| `routes/widgets.js` | Auto-detects and applies post-aggregation for ratio calculations |

## To Deploy

```bash
# 1. Seed the database with new mappings
npm run seed

# 2. Start the application
npm start

# 3. Verify the fix works
# Run validation queries from:
# docs/GVF_WLR_WIDGET_VALIDATION_README.md
```

## To Test

```javascript
// Call widget API with hierarchyId filter
GET /api/widgets/widget-data/[widgetId]?hierarchyId=22&timeRange=24h

// Response will include GVF/WLR with isAggregated: true
{
  "success": true,
  "data": {
    "Gas Volume Fraction": {
      "data": [
        {
          "timestamp": "2025-11-18T07:23:00Z",
          "serialNumber": "aggregated",  // ← indicates aggregated data
          "value": 22.5
        }
      ],
      "isAggregated": true,  // ← indicates post-aggregation was applied
      "unit": "%"
    }
  }
}
```

## Key Points

✅ **Automatic** - No configuration needed, expressions are database-driven
✅ **Dynamic** - Add new ratio calculations just by updating the database
✅ **Backward Compatible** - Single-device queries work exactly as before
✅ **Debuggable** - Check logs for `[WIDGET DATA] Using post-aggregation for...`

## Validation Queries

See `docs/GVF_WLR_WIDGET_VALIDATION_README.md` for 7 comprehensive test queries that verify:

1. Schema is updated correctly
2. Expressions are seeded properly
3. Aggregation logic works as expected
4. Widget API matches Device API results

## Formula Reference

**GVF (Gas Volume Fraction)**:
```
GVF = SUM(GFR) / (SUM(GFR) + SUM(OFR) + SUM(WFR)) × 100
```

**WLR (Water Liquid Ratio)**:
```
WLR = SUM(WFR) / (SUM(OFR) + SUM(WFR)) × 100
```

Where: GFR=Gas Flow Rate, OFR=Oil Flow Rate, WFR=Water Flow Rate

## Support

- **Implementation Details**: See `WIDGET_GVF_WLR_FIX_SUMMARY.md`
- **Concepts & Formulas**: See `docs/GVF_WLR_CALCULATION_GUIDE.md`
- **Testing & Validation**: See `docs/GVF_WLR_WIDGET_VALIDATION_README.md`

## Common Questions

**Q: Will this break existing widgets?**
A: No, single-device queries continue to work as before. Post-aggregation only applies when hierarchyId is used.

**Q: How do I add another ratio calculation?**
A: Just add a new entry to `device_data_mapping` with `requires_post_aggregation = true` and the formula as the expression. No code changes needed.

**Q: Are the calculations now correct?**
A: Yes, they now match exactly what the device API calculates for the same hierarchy and time range.

**Q: Where is the logic implemented?**
A: In `routes/widgets.js` endpoints `/widget-data` and `/widget-data/latest`. Search for "post-aggregation" to find the logic.
