Query Constraints is used to order and limit your data.

## How to use `msg.constraints`?

You can define your constraints dynamically with `msg.constraints`. This message must respect the following structure:

```ts
interface Constraint {
  endAt?: any;
  endBefore?: any;
  limitToFirst?: number; // Integer >0
  limitToLast?: number; // Integer >0
  orderBy?: Array<{ fieldPath: string; direction?: "asc" | "desc" }>;
  offset?: number; // Integer >0
  select?: string | Array<string>;
  startAfter?: any;
  startAt?: any;
  where?: Array<{ fieldPath: string; filter: '<'|'<='|'=='|'!='|'>='|'>'|'array-contains'|'in'|'not-in'|'array-contains-any'; value: any }>;
}
```

## Order your data

Below is the list and description of the methods to order your data:

### EndBefore

Creates and returns a new Query that ends before the provided fields relative to the order of the query. The order of the field values must match the order of the order by clauses of the query.

### EndAt

Creates and returns a new Query that ends at the provided fields relative to the order of the query. The order of the field values must match the order of the order by clauses of the query.

### OrderBy

Creates and returns a new Query that's additionally sorted by the specified field, optionally in descending order instead of ascending.

### Select

Creates and returns a new Query instance that applies a field mask to the result and returns only the specified subset of fields. You can specify a list of field paths to return, or use an empty list to only return the references of matching documents.

> [!WARNING]
> Only available for `JSON Private Key` authentication method.

### Where

Creates and returns a new Query with the additional filter that documents must contain the specified field and that its value should satisfy the relation constraint provided.

## Limit your data

Below is the list and description of the methods to limit your data:

### LimitToFirst

Only returns the x first matching documents.

> [!NOTE]
> Know as `limit` into the SDK.

### LimitToLast

Only returns the x last matching documents.

### Offset

Specifies the offset of the returned results.

> [!WARNING]
> Only available for `JSON Private Key` authentication method.

## Example

Coming soon