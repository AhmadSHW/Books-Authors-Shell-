# Books & Authors - Django ORM Assignment

## Overview
A Django project that demonstrates the use of the ORM shell to manage a many-to-many relationship between Books and Authors.

---

## Project Structure
- **Project:** `books_authors_proj`
- **App:** `books_authors_app`

---

## Models

### Book
| Field | Type |
|-------|------|
| title | CharField(255) |
| desc | CharField(45) |

### Author
| Field | Type |
|-------|------|
| first_name | CharField(255) |
| last_name | CharField(255) |
| notes | TextField |

> `Book` has a **ManyToMany** relationship with `Author`.

---

## What Was Done

1. Created the Django project and app
2. Defined `Book` and `Author` models with a ManyToMany relationship
3. Ran migrations to create the database tables
4. Added a `notes` field to the Author model and re-migrated
5. Used the Django shell to run all queries:
   - Created 5 books: C#, Java, Python, PHP, Ruby
   - Created 5 authors: Jane Austen, Emily Dickinson, Fyodor Dostoevsky, Bill Shakespeare, Lau Tzu
   - Updated book title from "C Sharp" to "C#"
   - Updated 4th author's first name to "Bill"
   - Assigned authors to books using `.add()`
   - Retrieved all authors for the 3rd book
   - Removed the 1st author from the 3rd book
   - Added the 5th author to the 2nd book
   - Found all books the 3rd author contributed to
   - Found all authors of the 5th book

---

## How to Run

```bash
# Create and apply migrations
python manage.py makemigrations
python manage.py migrate

# Open Django shell
python manage.py shell
```

---

## Key ORM Commands Used

```python
# Create
Book.objects.create(title="Python", desc="Programming")

# Read
Book.objects.get(id=1)

# Update
book.title = "C#"
book.save()

# ManyToMany - Add
book.authors.add(author)

# ManyToMany - Remove
book.authors.remove(author)

# ManyToMany - Retrieve
book.authors.all()
author.book_set.all()
```