# Characters: Paginated List (pages 1–4)

This task queries a paginated list of characters using the `characters(page: Int)` field.  
Each query selects: `id`, `name`, `status`, and `image`.

## How to run
- Endpoint: Use the same GraphQL endpoint as Task 0 (e.g., Rick and Morty GraphQL).
- Execute each `.graphql` file and save the raw response JSON into the corresponding `*-output.json`.

## Files
- `characters-page-1.graphql` / `characters-page-1-output.json`
- `characters-page-2.graphql` / `characters-page-2-output.json`
- `characters-page-3.graphql` / `characters-page-3-output.json`
- `characters-page-4.graphql` / `characters-page-4-output.json`

# Episode: Fetch by ID

This task queries a specific episode using the `episode(id: ID!)` field.
Fields selected: `id`, `name`, `air_date`, `episode`.

## How to run
- Endpoint: Same as Task 0 and 1, e.g., the Rick and Morty GraphQL API.
- Execute each `.graphql` file and save the raw response JSON into the matching `*-output.json` file.

