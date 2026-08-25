# How Airtable Works

The visuals on this page are static SVGs, so they render directly on GitHub on phones and desktop browsers. Each one is generated from a model specific to this skill.

## System architecture

![Detailed system map for Airtable](../assets/system-map.svg)

### Components

- **1. User record request:** participates in resolve base table fields and record target.
- **2. Base and table schema:** participates in build a precise filter or mutation body.
- **3. Filter or upsert builder:** participates in preview affected records before writes.
- **4. Airtable REST API:** participates in send the smallest rest operation.
- **5. Re-read verification:** participates in re-read returned record ids and fields.

## Actor and data sequence

![Actor and data sequence for Airtable](../assets/operation-sequence.svg)

### 1. Resolve base table fields and record target

**Primary surface:** `User record request`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 2. Build a precise filter or mutation body

**Primary surface:** `Base and table schema`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 3. Preview affected records before writes

**Primary surface:** `Filter or upsert builder`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 4. Send the smallest REST operation

**Primary surface:** `Airtable REST API`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 5. Re-read returned record IDs and fields

**Primary surface:** `Re-read verification`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 6. Report exact changes and rejected rows

**Primary surface:** `User record request`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.

## Example output shape

![Illustrative output for Airtable](../assets/example-output.svg)

The example is a visual contract: a real run may look different, but it should expose comparable state, provenance, and verification information. It is not presented as evidence of a live external action.

## Decision and stop conditions

![Decision guide for Airtable](../assets/decision-guide.svg)

The workflow stops when the target is ambiguous, the relevant surface is unavailable or unauthorized, or the final artifact cannot be checked. A logged-in session or successful tool call is not by itself proof that the requested outcome is complete.

## Verification checklist

- Confirm every component shown in the system map exists in the target environment.
- Trace the actor sequence using actual tool output or artifact state.
- Compare the result with the example-output information contract.
- Re-read or reopen the final artifact instead of trusting an attempt message.
- Report omitted stages, unsupported capabilities, and remaining human decisions.
