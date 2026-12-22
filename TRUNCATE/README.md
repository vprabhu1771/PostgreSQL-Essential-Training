## 1. Delete all rows (Keep the table structure)

If you want to clear out all the data inside the table so it's completely empty, use `TRUNCATE` or `DELETE`.

Fastest method (also resets auto-incrementing IDs in most databases):

```
TRUNCATE TABLE "Category";
```

Alternative method (if foreign keys prevent TRUNCATE):
```
DELETE FROM "Category";
```

(Note: In SQLite, PostgreSQL, or MySQL, `DELETE` alone might not reset your auto-incrementing primary key counter back to 1.)
