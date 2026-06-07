# Netflix Streaming Analytics - Data Quality Rules

## Bronze Layer
Store raw records exactly as received.

Expected issues:
- Duplicate records
- Null user IDs
- Missing movie names
- Invalid genres
- Invalid device names
- Negative watch time
- Unrealistic watch time (>600 minutes)
- Future dates
- Mixed country formats

## Silver Cleansing Rules

1. Remove duplicates.
2. Remove null user IDs.
3. Remove records where watch_minutes <= 0.
4. Remove records where watch_minutes > 600.
5. Standardize device names.
6. Standardize country values.
7. Remove invalid genres.
8. Remove blank movie names.
9. Remove future dates.
10. Store rejected rows in quarantine_watch_logs.

## Gold KPIs
- Top Movies
- Genre Popularity
- Country Watch Time
- Device Usage
- Daily Active Users
- Retention Metrics
