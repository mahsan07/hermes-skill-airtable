# How Airtable Works

Use Airtable REST API via curl for records CRUD, filters, and upserts.

![Detailed systems blueprint for Airtable](../assets/system-blueprint.png)

## Stages

### 1. Resolve base table fields and record target

**Primary surface:** `User record request`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.
### 2. Build a precise filter or mutation body

**Primary surface:** `Base and table schema`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.
### 3. Preview affected records before writes

**Primary surface:** `Filter or upsert builder`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.
### 4. Send the smallest REST operation

**Primary surface:** `Airtable REST API`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.
### 5. Re-read returned record IDs and fields

**Primary surface:** `Re-read verification`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.
### 6. Report exact changes and rejected rows

**Primary surface:** `Re-read verification`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.

## Failure handling

- **Authorization failure:** do not probe credentials or broaden access; report the missing authority.
- **Target ambiguity:** stop before mutation and request the minimum identifying information.
- **Tool or service failure:** retain error evidence, retry only safe transient failures, and cap retries.
- **Verification failure:** classify the run as incomplete even when the preceding operation returned success.

## Completion evidence

The handoff should contain the original request, inspection state, preview or plan, exact execution result, direct verification, and a final receipt naming limitations and withheld actions.
