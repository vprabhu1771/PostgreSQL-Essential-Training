In PostgreSQL, use **single quotes (**`'`**)** for string values instead of double quotes.

```
INSERT INTO brands (name)
VALUES ('Dell');
```

To insert multiple brands:

```
INSERT INTO brands (name)
VALUES
    ('Dell'),
    ('HP'),
    ('Lenovo'),
    ('Acer'),
    ('Asus');
```

To view records:

```
SELECT * FROM brands;
```
