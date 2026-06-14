# Schema Insights

The `sqlfy insights` command analyses a reconstructed schema and reports
quality findings grouped by severity (error, warning, info).

## Finding categories

| Category | Description |
|----------|-------------|
| `structural` | Table/column structure issues (orphan tables, missing PKs, wide tables) |
| `referential` | FK relationship issues (unresolved FKs, circular FKs, nullable FKs) |
| `modelling` | Data modelling anti-patterns (varchar IDs, duplicate indexes) |
| `connectivity` | Graph-level connectivity findings (islands, god tables, cross-domain joins) |
| `migrations` | Migration-specific anti-patterns (NOT NULL without DEFAULT, SELECT * views) |

## Finding codes

| Code | Severity | Description |
|------|----------|-------------|
| `ORPHAN_TABLE` | warning | Table has no FK relationships in or out |
| `NO_PK` | error | Table has no PRIMARY KEY constraint |
| `NO_INDEXES` | info | Table has no explicit indexes |
| `WIDE_TABLE` | info | Table exceeds column-count threshold |
| `EMPTY_TABLE_COMMENT` | info | Table has no COMMENT ON TABLE |
| `MISSING_FK_CANDIDATE` | warning | Column looks like an FK but has no constraint |
| `NULLABLE_FK` | info | FK column is nullable |
| `UNRESOLVED_FK` | error | FK references a table not in the schema |
| `CIRCULAR_FK` | warning | Circular FK reference detected |
| `NULLABLE_PK` | error | PK column is nullable |
| `VARCHAR_ID` | warning | ID/key column uses a string type |
| `DUPLICATE_INDEX` | warning | Same column set indexed multiple times |
| `UNIQUE_WITHOUT_INDEX` | info | UNIQUE constraint with no explicit backing index |
| `ORPHAN_SEQUENCE` | info | Sequence with no matching table |
| `ISLAND` | warning | Group of tables isolated from the main schema |
| `GOD_TABLE` | info | Table with abnormally high FK degree |
| `SURPRISING_JOIN` | info | Cross-community FK edge |
| `ADD_NOT_NULL_NO_DEFAULT` | error | Adding NOT NULL column without DEFAULT |
| `SELECT_STAR_VIEW` | warning | View uses SELECT * |
| `TRIGGER_WITH_BUSINESS_LOGIC` | warning | Trigger contains complex business logic |
| `LARGE_DELETE_NO_WHERE` | warning | DELETE without WHERE clause |

## God-table detection

Tables with abnormally high total FK degree (in + out) are flagged as
*god tables*. A table is considered a god table when its degree exceeds
the mean by more than two standard deviations (>2σ).

These tables are single points of coupling for the entire schema and may
benefit from being split or having their relationships reviewed.

**Output format (text):**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  ♛  GOD TABLES (top 5)
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  HUB.CENTRAL
  degree=42  (in=18 out=24)
```

**Output format (JSON):**

```json
{
  "godTables": [
    {
      "tableName": "HUB.CENTRAL",
      "degree": 42,
      "inDegree": 18,
      "outDegree": 24,
      "communityId": null,
      "communityLabel": null
    }
  ]
}
```

## Surprising cross-domain join detection

When community/domain information is available (via `--detect-domains`),
FK edges between tables belonging to different communities are flagged as
*surprising joins*. Each edge is assigned a *surprise score* (0.0–1.0)
based on shared neighbours between the two tables:

```
surprise = 1.0 - (shared_neighbours / total_neighbours)
```

A score near 1.0 means the two tables share few or no neighbours
(highly surprising). A score near 0.0 means they share many neighbours
(low surprise).

**Output format (text):**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  ⚡  SURPRISING CROSS-DOMAIN JOINS (top 10)
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ORD.SHIPMENT.APPROVED_BY  →  HR.EMPLOYEE
  surprise=0.91  (Orders → HumanResources)
```

**Output format (JSON):**

```json
{
  "surprisingJoins": [
    {
      "fromTable": "ORD.SHIPMENT",
      "toTable": "HR.EMPLOYEE",
      "viaColumn": "APPROVED_BY",
      "fromCommunity": 1,
      "toCommunity": 3,
      "fromCommunityLabel": "Orders",
      "toCommunityLabel": "HumanResources",
      "surpriseScore": 0.91
    }
  ]
}
```

## Enabling domain detection

By default, `sqlfy insights` does not compute communities (it runs
faster without the additional graph clustering step). To enable
god-table community annotation and surprising-join detection, pass
`--detect-domains`:

```bash
sqlfy insights --detect-domains
```

When using `sqlfy build-graph`, communities are computed automatically
during Phase 2, and the insights engine receives them for free —
no extra flag is needed.

## Text output

```
╔══════════════════════════════════════════╗
║          SCHEMA INSIGHTS                 ║
╚══════════════════════════════════════════╝

  Schema V1 — ⚠ warnings found  (0 errors, 3 warnings, 5 info)
  Fingerprint: abcdef1234567890

  ────────────────────────────────────────────
  ⚠  WARNINGS (3)
  ────────────────────────────────────────────

  [MISSING_FK_CANDIDATE] [APP.AUDIT_LOG].RECORD_ID
  APP.AUDIT_LOG.RECORD_ID looks like a FK column but has no FOREIGN KEY constraint.
  Detail: Column type: NUMBER
  Fix    : Add: CONSTRAINT fk_audit_log_record_id FOREIGN KEY (RECORD_ID) REFERENCES <target_table>(<pk>)
```
