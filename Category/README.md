In PostgreSQL, use **single quotes (**`'`**)** for string values instead of double quotes.

```
INSERT INTO Category (name)
VALUES ('Fashion & Apparel');
```

To insert multiple Category:

```
INSERT INTO Category (name)
VALUES
    ('Fashion & Apparel'),
    ('Electronics & Tech'),
    ('Home, Kitchen & Furniture'),
    ('Beauty, Health & Personal Care'),
    ('Groceries & Food');
```

To view records:

```
SELECT * FROM Category;
```
