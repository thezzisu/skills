---
name: notion
description: 'Use the Notion API to read, create, and update pages, databases (data sources), and blocks in Notion workspaces. Trigger when a user wants to: search Notion content, read page content or blocks, create or update pages, query or create databases, add blocks to pages, or manage any Notion workspace content programmatically.'
---

# notion

Use the Notion API to create/read/update pages, data sources (databases), and blocks.

## Setup

1. Create an integration at https://notion.so/my-integrations
2. Copy the API key (starts with `ntn_` or `secret_`) and store it:

```bash
mkdir -p ~/.config/notion
echo "ntn_your_key_here" > ~/.config/notion/api_key
```

3. Share target pages/databases with your integration (click "..." → "Connect to" → your integration name)

## API Basics

Every request requires three headers. Define them once:

```bash
NOTION_KEY=$(cat ~/.config/notion/api_key)
H_AUTH="Authorization: Bearer $NOTION_KEY"
H_VER="Notion-Version: 2025-09-03"
H_CT="Content-Type: application/json"
```

This skill uses API version `2025-09-03`. In this version, databases are called **data sources** — see [`references/api-v2025.md`](references/api-v2025.md) for the key ID and endpoint differences before working with databases.

Rate limit: ~3 requests/second.

## Common Operations

**Search pages and data sources:**

```bash
curl -X POST "https://api.notion.com/v1/search" \
  -H "$H_AUTH" -H "$H_VER" -H "$H_CT" \
  -d '{"query": "page title"}'
```

**Get page:**

```bash
curl "https://api.notion.com/v1/pages/{page_id}" -H "$H_AUTH" -H "$H_VER"
```

**Get page content (blocks):**

```bash
curl "https://api.notion.com/v1/blocks/{page_id}/children" -H "$H_AUTH" -H "$H_VER"
```

**Create page in a data source:**

```bash
curl -X POST "https://api.notion.com/v1/pages" \
  -H "$H_AUTH" -H "$H_VER" -H "$H_CT" \
  -d '{
    "parent": {"database_id": "xxx"},
    "properties": {
      "Name": {"title": [{"text": {"content": "New Item"}}]},
      "Status": {"select": {"name": "Todo"}}
    }
  }'
```

**Query a data source:**

```bash
curl -X POST "https://api.notion.com/v1/data_sources/{data_source_id}/query" \
  -H "$H_AUTH" -H "$H_VER" -H "$H_CT" \
  -d '{
    "filter": {"property": "Status", "select": {"equals": "Active"}},
    "sorts": [{"property": "Date", "direction": "descending"}]
  }'
```

**Create a data source (database):**

```bash
curl -X POST "https://api.notion.com/v1/data_sources" \
  -H "$H_AUTH" -H "$H_VER" -H "$H_CT" \
  -d '{
    "parent": {"page_id": "xxx"},
    "title": [{"text": {"content": "My Database"}}],
    "is_inline": true,
    "properties": {
      "Name": {"title": {}},
      "Status": {"select": {"options": [{"name": "Todo"}, {"name": "Done"}]}},
      "Date": {"date": {}}
    }
  }'
```

**Update page properties:**

```bash
curl -X PATCH "https://api.notion.com/v1/pages/{page_id}" \
  -H "$H_AUTH" -H "$H_VER" -H "$H_CT" \
  -d '{"properties": {"Status": {"select": {"name": "Done"}}}}'
```

**Add blocks to page:**

```bash
curl -X PATCH "https://api.notion.com/v1/blocks/{page_id}/children" \
  -H "$H_AUTH" -H "$H_VER" -H "$H_CT" \
  -d '{
    "children": [
      {"object": "block", "type": "paragraph", "paragraph": {"rich_text": [{"text": {"content": "Hello"}}]}}
    ]
  }'
```

## References

- [`references/properties.md`](references/properties.md) — property type formats for database items
- [`references/api-v2025.md`](references/api-v2025.md) — 2025-09-03 API differences (data sources, dual IDs, endpoint mapping)
