# Search and filters in Django admin

Search for a person by name or by an alternate name stored in a related record. The type filter keeps the original search term when you narrow the results.

*Django admin example, 2013.*

## How it works

- [Admin search](app/admin.py) matches related names and returns the corresponding people.
- [Filter template](templates/admin/filter.html) carries the query into each filter link.
