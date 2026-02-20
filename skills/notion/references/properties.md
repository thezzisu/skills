# Notion Property Types

Property value formats for creating/updating database items.

| Type | Format |
|------|--------|
| Title | `{"title": [{"text": {"content": "..."}}]}` |
| Rich text | `{"rich_text": [{"text": {"content": "..."}}]}` |
| Select | `{"select": {"name": "Option"}}` |
| Multi-select | `{"multi_select": [{"name": "A"}, {"name": "B"}]}` |
| Date | `{"date": {"start": "2024-01-15", "end": "2024-01-16"}}` |
| Checkbox | `{"checkbox": true}` |
| Number | `{"number": 42}` |
| URL | `{"url": "https://..."}` |
| Email | `{"email": "a@b.com"}` |
| Phone | `{"phone_number": "+1-555-0100"}` |
| Relation | `{"relation": [{"id": "page_id"}]}` |
| People | `{"people": [{"id": "user_id"}]}` |
| Files | `{"files": [{"name": "file.pdf", "external": {"url": "https://..."}}]}` |

## Schema definition (when creating a database)

Property schema goes under `"properties"` in `POST /v1/data_sources`:

```json
{
  "Name":   {"title": {}},
  "Notes":  {"rich_text": {}},
  "Status": {"select": {"options": [{"name": "Todo", "color": "red"}, {"name": "Done", "color": "green"}]}},
  "Tags":   {"multi_select": {"options": [{"name": "A"}]}},
  "Due":    {"date": {}},
  "Done":   {"checkbox": {}},
  "Score":  {"number": {"format": "number"}},
  "Link":   {"url": {}},
  "Owner":  {"people": {}},
  "Ref":    {"relation": {"database_id": "other_db_id"}}
}
```
