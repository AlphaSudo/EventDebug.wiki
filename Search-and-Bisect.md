# Search and Bisect

Navigating millions of events is complex. EventLens provides a robust search mechanism mapped against your Postgres tables.

## Searching
You can perform searches by specific `event_type` (e.g., finding all `ORDER_COMPLETED` events) or by IDs. EventLens paginates results, capped at 1,000 records per request to protect your underlying database from heavy, unchecked loads.

## Bisect and Filter
You can use time bounding to bisect states—for example, isolating events only generated between 2:00 PM and 3:00 PM during a reported system issue.

If your database utilizes JSONB indices (like `CREATE INDEX ON domain_events ((payload->>'status'))`), EventLens can leverage them for rapid deep-payload hunting.

[Return Home](Home)
