# GVF and WLR Widget Calculation Validation Guide

## Overview

This document provides PostgreSQL validation queries to verify that GVF (Gas Volume Fraction) and WLR (Water Liquid Ratio) calculations in the widget API are now correctly implemented with post-aggregation logic.

**Key Fix**: GVF and WLR calculations now aggregate base flow rates (GFR, OFR, WFR) across all devices FIRST, then apply the ratio formulas - exactly matching the device API approach.

## Database Setup

The following changes have been applied to support dynamic expressions:

1. **device_data_mapping table** now includes:
   - `expression` TEXT column - stores the calculation formula
   - `requires_post_aggregation` BOOLEAN column - flags ratio calculations (GVF, WLR)

2. **Data mappings updated**:
   - GVF: `expression = 'GFR / (GFR + OFR + WFR) * 100'`, `requires_post_aggregation = true`
   - WLR: `expression = 'WFR / (WFR + OFR) * 100'`, `requires_post_aggregation = true`

## Validation Queries

### 1. Verify Database Configuration

Check that the schema has been properly updated:

```sql
-- Verify device_data_mapping table structure
SELECT
  column_name,
  data_type,
  is_nullable
FROM information_schema.columns
WHERE table_name = 'device_data_mapping'
ORDER BY ordinal_position;

-- Expected columns: id, device_type_id, variable_name, variable_tag, data_type,
-- unit, ui_order, expression, requires_post_aggregation, created_at
```

### 2. Verify Expressions Are Correctly Seeded

Check that GVF and WLR have the correct expressions and post-aggregation flags:

```sql
SELECT
  variable_name,
  variable_tag,
  expression,
  requires_post_aggregation,
  unit
FROM device_data_mapping
WHERE variable_tag IN ('GVF', 'WLR', 'GFR', 'OFR', 'WFR')
ORDER BY ui_order;

-- Expected results:
-- GFR: expression=NULL, requires_post_aggregation=false
-- OFR: expression=NULL, requires_post_aggregation=false
-- WFR: expression=NULL, requires_post_aggregation=false
-- GVF: expression='GFR / (GFR + OFR + WFR) * 100', requires_post_aggregation=true
-- WLR: expression='WFR / (WFR + OFR) * 100', requires_post_aggregation=true
```

### 3. Validate Raw Device Data (Individual Devices)

Verify that raw device data contains the expected base flow rates:

```sql
-- Check raw device data for a specific device
SELECT
  created_at,
  serial_number,
  (data->>'GFR')::numeric AS gfr,
  (data->>'OFR')::numeric AS ofr,
  (data->>'WFR')::numeric AS wfr,
  (data->>'GVF')::numeric AS stored_gvf,
  (data->>'WLR')::numeric AS stored_wlr,
  -- Calculate what GVF should be
  CASE
    WHEN ((data->>'GFR')::numeric + (data->>'OFR')::numeric + (data->>'WFR')::numeric) > 0
    THEN ((data->>'GFR')::numeric / ((data->>'GFR')::numeric + (data->>'OFR')::numeric + (data->>'WFR')::numeric)) * 100
    ELSE 0
  END AS expected_gvf,
  -- Calculate what WLR should be
  CASE
    WHEN ((data->>'OFR')::numeric + (data->>'WFR')::numeric) > 0
    THEN ((data->>'WFR')::numeric / ((data->>'OFR')::numeric + (data->>'WFR')::numeric)) * 100
    ELSE 0
  END AS expected_wlr
FROM device_data
WHERE serial_number = 'MPFM-SHR-A1'  -- Replace with your device serial
  AND created_at >= NOW() - INTERVAL '1 hour'
ORDER BY created_at DESC
LIMIT 30;

-- Replace 'MPFM-SHR-A1' with an actual device serial from your database
```

### 4. Validate Hierarchy Aggregation (1-Minute Intervals)

This query shows the correct way to calculate GVF and WLR for a hierarchy - aggregate first, then calculate:

```sql
-- Validate hierarchy aggregation with correct GVF and WLR calculations
WITH RECURSIVE hierarchy_cte AS (
    SELECT id
    FROM hierarchy
    WHERE id = 22  -- Replace with your hierarchy_id
    UNION ALL
    SELECT h.id
    FROM hierarchy h
    JOIN hierarchy_cte c ON h.parent_id = c.id
),
device_data_minute AS (
    SELECT
      dd.serial_number as device_id,
      date_trunc('minute', dd.created_at) AS minute,
      AVG((dd.data->>'GFR')::numeric) AS avg_gfr,
      AVG((dd.data->>'OFR')::numeric) AS avg_ofr,
      AVG((dd.data->>'WFR')::numeric) AS avg_wfr
    FROM device_data dd
    JOIN device d ON d.serial_number = dd.serial_number
    WHERE d.hierarchy_id IN (SELECT id FROM hierarchy_cte)
      AND dd.created_at >= NOW() - INTERVAL '1 hour'
    GROUP BY dd.serial_number, date_trunc('minute', dd.created_at)
),
summed AS (
    SELECT
      minute,
      SUM(avg_gfr) AS total_gfr,
      SUM(avg_ofr) AS total_ofr,
      SUM(avg_wfr) AS total_wfr,
      COUNT(DISTINCT device_id) as device_count,
      -- Calculate GVF from summed values (CORRECT approach)
      CASE
        WHEN (COALESCE(SUM(avg_gfr), 0) + COALESCE(SUM(avg_ofr), 0) + COALESCE(SUM(avg_wfr), 0)) > 0
        THEN (COALESCE(SUM(avg_gfr), 0) / (COALESCE(SUM(avg_gfr), 0) + COALESCE(SUM(avg_ofr), 0) + COALESCE(SUM(avg_wfr), 0))) * 100.0
        ELSE 0
      END AS calculated_gvf,
      -- Calculate WLR from summed values (CORRECT approach)
      CASE
        WHEN (COALESCE(SUM(avg_ofr), 0) + COALESCE(SUM(avg_wfr), 0)) > 0
        THEN (COALESCE(SUM(avg_wfr), 0) / (COALESCE(SUM(avg_ofr), 0) + COALESCE(SUM(avg_wfr), 0))) * 100.0
        ELSE 0
      END AS calculated_wlr
    FROM device_data_minute
    GROUP BY minute
)
SELECT
  minute,
  total_gfr,
  total_ofr,
  total_wfr,
  calculated_gvf,
  calculated_wlr,
  device_count
FROM summed
ORDER BY minute DESC
LIMIT 60;

-- Replace hierarchy_id = 22 with your actual hierarchy ID
```

### 5. Test Widget API Expression Builder Output

This query simulates the post-aggregation expression building that happens in the widget API:

```sql
-- Simulate widget API post-aggregation expression building
WITH RECURSIVE hierarchy_cte AS (
    SELECT id FROM hierarchy WHERE id = 22  -- Replace with your hierarchy_id
    UNION ALL
    SELECT h.id FROM hierarchy h JOIN hierarchy_cte c ON h.parent_id = c.id
),
device_data_minute AS (
    SELECT
      dd.serial_number as device_id,
      date_trunc('minute', dd.created_at) AS minute,
      AVG((dd.data->>'GFR')::numeric) AS GFR,
      AVG((dd.data->>'OFR')::numeric) AS OFR,
      AVG((dd.data->>'WFR')::numeric) AS WFR
    FROM device_data dd
    JOIN device d ON d.serial_number = dd.serial_number
    WHERE d.hierarchy_id IN (SELECT id FROM hierarchy_cte)
      AND dd.created_at >= NOW() - INTERVAL '1 hour'
    GROUP BY dd.serial_number, date_trunc('minute', dd.created_at)
),
summed AS (
    SELECT
      minute,
      SUM(GFR) AS GFR,
      SUM(OFR) AS OFR,
      SUM(WFR) AS WFR
    FROM device_data_minute
    GROUP BY minute
)
SELECT
  minute,
  GFR,
  OFR,
  WFR,
  -- This matches the buildPostAggregationExpression output
  (COALESCE(SUM(GFR), 0) / (COALESCE(SUM(GFR), 0) + COALESCE(SUM(OFR), 0) + COALESCE(SUM(WFR), 0)) * 100) as widget_gvf,
  (COALESCE(SUM(WFR), 0) / (COALESCE(SUM(WFR), 0) + COALESCE(SUM(OFR), 0)) * 100) as widget_wlr
FROM summed
ORDER BY minute DESC
LIMIT 30;
```

### 6. Comparison: Widget API vs Device API Results

Compare results from both approaches to ensure they now match:

```sql
-- Test that widget API calculations now match Device API
-- (Replace hierarchy_id = 22 with your actual hierarchy ID)

-- Device API approach (from models/Device.js)
WITH RECURSIVE hierarchy_cte AS (
    SELECT id FROM hierarchy WHERE id = 22
    UNION ALL
    SELECT h.id FROM hierarchy h JOIN hierarchy_cte c ON h.parent_id = c.id
),
device_api_data AS (
    SELECT
      date_trunc('minute', dd.created_at) AS minute,
      SUM(AVG((dd.data->>'GFR')::numeric)) OVER (
        PARTITION BY date_trunc('minute', dd.created_at)
      ) as total_gfr,
      SUM(AVG((dd.data->>'OFR')::numeric)) OVER (
        PARTITION BY date_trunc('minute', dd.created_at)
      ) as total_ofr,
      SUM(AVG((dd.data->>'WFR')::numeric)) OVER (
        PARTITION BY date_trunc('minute', dd.created_at)
      ) as total_wfr
    FROM device_data dd
    JOIN device d ON d.serial_number = dd.serial_number
    WHERE d.hierarchy_id IN (SELECT id FROM hierarchy_cte)
      AND dd.created_at >= NOW() - INTERVAL '1 hour'
    GROUP BY dd.serial_number, date_trunc('minute', dd.created_at)
)
SELECT DISTINCT
  minute,
  total_gfr,
  total_ofr,
  total_wfr,
  CASE
    WHEN (total_gfr + total_ofr + total_wfr) > 0
    THEN (total_gfr / (total_gfr + total_ofr + total_wfr)) * 100
    ELSE 0
  END AS device_api_gvf,
  CASE
    WHEN (total_ofr + total_wfr) > 0
    THEN (total_wfr / (total_ofr + total_wfr)) * 100
    ELSE 0
  END AS device_api_wlr
FROM device_api_data
ORDER BY minute DESC
LIMIT 30;
```

### 7. Sample Test Data Loading (Optional)

If you need to generate test data for validation:

```sql
-- Insert sample device data for testing (replace serial numbers)
INSERT INTO device_data (device_id, serial_number, created_at, data)
SELECT
  d.id,
  d.serial_number,
  NOW() - (generate_series(0, 59) * INTERVAL '1 minute'),
  jsonb_build_object(
    'GFR', ROUND((100 + random() * 50)::numeric, 2),
    'OFR', ROUND((200 + random() * 100)::numeric, 2),
    'WFR', ROUND((50 + random() * 30)::numeric, 2),
    'GOR', ROUND((0.5 + random() * 2)::numeric, 2),
    'PressureAvg', ROUND((50 + random() * 20)::numeric, 2),
    'TemperatureAvg', ROUND((80 + random() * 30)::numeric, 2)
  )
FROM device d
WHERE d.serial_number IN ('MPFM-SHR-A1', 'MPFM-SHR-A2')  -- Replace with your device serials
  AND NOT EXISTS (
    SELECT 1 FROM device_data dd
    WHERE dd.serial_number = d.serial_number
    AND dd.created_at >= NOW() - INTERVAL '2 hours'
  )
LIMIT 120;

-- Verify inserted data
SELECT COUNT(*) as total_records FROM device_data
WHERE created_at >= NOW() - INTERVAL '2 hours';
```

## Validation Testing Checklist

Use these queries in order to validate the fix:

- [ ] **Query 1**: Run "Verify Database Configuration" - Ensure schema has been updated with `expression` and `requires_post_aggregation` columns
- [ ] **Query 2**: Run "Verify Expressions Are Correctly Seeded" - Confirm GVF and WLR have expressions and `requires_post_aggregation = true`
- [ ] **Query 3**: Run "Validate Raw Device Data" - Check that raw device data has GFR, OFR, WFR values
- [ ] **Query 4**: Run "Validate Hierarchy Aggregation" - Verify aggregation logic sums flow rates before calculating ratios
- [ ] **Query 5**: Run "Test Widget API Expression Builder Output" - Confirm expression building generates correct SQL
- [ ] **Query 6**: Run "Comparison: Widget API vs Device API Results" - Ensure both approaches now produce matching results
- [ ] **Manual Test**: Call widget API endpoint with hierarchyId filter and verify GVF/WLR values match expected calculations

## Key Points on the Fix

### What Changed

1. **database.js**: Added `expression` and `requires_post_aggregation` columns to device_data_mapping table schema
2. **seedDeviceDataMapping.js**: Updated to set `requires_post_aggregation = true` for GVF and WLR
3. **expressionBuilder.js**: Added `buildPostAggregationExpression()` function to handle ratio calculations
4. **widgets.js** `/widget-data` endpoint: Added logic to detect post-aggregation expressions and use hierarchy aggregation for ratios
5. **widgets.js** `/widget-data/latest` endpoint: Added same post-aggregation logic for latest values

### How It Works

**For hierarchy queries with GVF or WLR:**

1. Detect that the mapping requires post-aggregation
2. Extract dependent variables from the expression (e.g., GFR, OFR, WFR from GVF expression)
3. Group device data by device and time period (minute), averaging values
4. Sum the averaged values across all devices
5. Apply the expression formula to the aggregated sums
6. Return the calculated ratio value

**For other calculations or single-device queries:**

1. Apply expressions directly to individual device data (existing behavior)
2. No change to how base flow rates or other properties are calculated

## Dynamic Expression Support

The solution remains fully dynamic:

- Expressions are defined in `device_data_mapping` table
- The `requires_post_aggregation` flag tells the API which expressions need special handling
- New ratio-based calculated fields can be added by:
  1. Adding an expression to `device_data_mapping`
  2. Setting `requires_post_aggregation = true`
  3. No code changes needed in the widget API

## Troubleshooting

### GVF/WLR Values Still Incorrect

1. Run Query 2 to verify expressions are seeded correctly
2. Check that `requires_post_aggregation = true` for both GVF and WLR
3. Run Query 4 to manually verify the aggregation logic produces expected results
4. Check browser console for debug logs in `[WIDGET DATA]` prefix

### Widget API Not Using Post-Aggregation Logic

1. Verify hierarchyId is being passed to widget endpoint
2. Check server logs for log lines like: `[WIDGET DATA] Using post-aggregation for Gas Volume Fraction with hierarchy filter`
3. Run Query 5 to verify expression builder is generating valid SQL
4. Ensure `device_data_mapping` table was updated (Query 1)

### Performance Issues

1. Ensure indexes exist on device_data table (create index on created_at and device_id)
2. Run device data queries with EXPLAIN ANALYZE to see execution plans
3. Consider time range limitations for large datasets
4. Archive old device_data records regularly

## Contact & Support

For issues with the GVF/WLR calculation validation queries or implementation details, refer to:
- GVF_WLR_CALCULATION_GUIDE.md - Detailed explanation of formulas
- routes/widgets.js - Widget API implementation
- models/Device.js - Device API implementation for comparison
