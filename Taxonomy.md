# Taxonomy

oCMS provides two types of taxonomy for organizing content: categories and tags.

## Categories

Categories provide hierarchical content organization:
- **Nested Structure** — Create parent-child category hierarchies for tree-based navigation
- **Category Pages** — Each category has a public page listing its content at `/category/{slug}`
- **Translation** — Categories can be translated into multiple languages (see [[Multi-Language]])
- **Admin Management** — Full CRUD at `/admin/categories` with drag-and-drop reordering

## Tags

Tags provide flat (non-hierarchical) content classification:
- **Flexible Labeling** — Add multiple tags to any page
- **Tag Pages** — Each tag has a public page listing tagged content at `/tag/{slug}`
- **Translation** — Tags can be translated into multiple languages
- **Admin Management** — Full CRUD at `/admin/tags`

## API Access

Both categories and tags are accessible via the [[REST API]]:

```bash
# List categories (returns tree structure)
curl http://localhost:8080/api/v2/categories

# List tags
curl http://localhost:8080/api/v2/tags
```

## Admin Features

Both category and tag lists support:
- **Bulk Actions** — Multi-select and bulk delete (see [[Admin Interface]])
- **Sorting** — Sort by name or other columns
- **Pagination** — Configurable items per page
