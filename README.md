## Intro -  Django Models and Views
This a step-by-step demonstration of setting up a Django development environment, Django models and ORM, and to explore the Django admin interface.

### Development Environment Setup
- Install Django using pip: pip install django.
- Create a new Django project by running: django-admin startproject LibraryProject.
- Start the development server using: python manage.py runserver.

###  Interacting with Django Models
- In your Django project directory, use Django’s command-line utility to generate a new app: python manage.py startapp bookshelf
- Navigate to bookshelf/models.py.
- Create a Book class with the following fields: title: CharField with a maximum length of 200 characters; author: CharField with a maximum length of 100 characters; publication_year: IntegerField.
- repare your model for database integration by running python manage.py makemigrations bookshelf to create migration files.
- Apply migrations to update the database with python manage.py migrate.

### Detailed CRUD Operations and Documentation:
1. CREATE — Create a Book Instance
book = Book.objects.create(
    title="Clean Code",
    author="Robert C. Martin",
    publication_year=2008
)

2. READ — Retrieve the Created Book
Retrieve all books
Book.objects.all()

Retrieve the specific book
book = Book.objects.get(title="Clean Code")

3. UPDATE — Update the Book Title
book.title = "Clean Code (Updated Edition)"
book.save()

4. DELETE — Delete the Book Instance
book.delete()

5. VERIFY - Verify Deletion 
Book.objects.all()