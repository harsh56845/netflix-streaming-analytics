# Netflix Streaming Analytics - Data Quality Rules

## Bronze Layer

The Bronze layer stores raw ingestion data exactly as received from source systems.

No transformations are applied.

Known issues expected:

* Duplicate records
* Missing user IDs
* Missing movie names
* Invalid genres
* Invalid device names
* Negative watch durations
* Unrealistic watch durations
* Invalid dates
* Future dates
* Mixed country formats

---

## Silver Layer Cleansing Rules

### Rule 1: Remove Duplicate Records

Duplicates are identified using all business columns.

Action:
Remove duplicates.

### Rule 2: Remove Null User IDs

Records without a user identifier cannot be associated with a customer.

Action:
Reject records.

### Rule 3: Remove Invalid Watch Durations

Valid watch duration range:

0 < watch_minutes <= 600

Action:
Reject invalid records.

### Rule 4: Standardize Device Names

Allowed values:

* Mobile
* TV
* Laptop
* Tablet

Action:
Correct common misspellings.

### Rule 5: Standardize Country Values

Convert to uppercase and trim whitespace.

Example:

india -> INDIA

### Rule 6: Validate Genres

Allowed genres:

* Sci-Fi
* Crime
* Drama
* Horror
* Thriller
* Fantasy

Action:
Reject invalid genres.

### Rule 7: Validate Dates

Dates must follow YYYY-MM-DD format.

Action:
Reject invalid dates.

### Rule 8: Remove Future Dates

Watch events cannot occur in the future.

Action:
Reject records.

---

## Quarantine Table

Invalid records are stored in:

quarantine_watch_logs

This enables auditing and troubleshooting without losing source data.

---

## Gold Layer

Gold tables contain only validated and business-ready data.

KPIs generated:

* Top Movies
* Genre Popularity
* Country Watch Time
* Device Usage
* Daily Active Users
* Retention Metrics
