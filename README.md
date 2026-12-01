# Library_Manager
A web application to managelibrary books,members,issue book and return book records easily. also keep tracking of library records efficiently.
## ✨ Features
- Issue Book Form - Student Roll No, Library Card No, Book Title, Author Name, Issue Date
- Confirmation Page before saving
- Success Page after issuing
- Data saved in the database using the `IssuedBook` model
- Session-based temporary data handling

## 🛠️ Tech Stack
- Language: [Python  ]
- Framework: [Django  ]
- Database: [SQLite ]
- Frontend: HTML, CSS, JavaScript

  ## 📂 Project Structure
  LibraryManager/
├── issue_app/
│   ├── templates/issue_app/
│   │   ├── issue_book.html
│   │   ├── issue_confirmation.html
│   │   └── issue_success.html
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── LibraryManager/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
├── db.sqlite3
├── manage.py
└── README.md
## 🚀 How to Run
```bash
# Go to project folder
cd LibraryManager

# Apply migrations
python manage.py migrate

# Run server
python manage.py runserver
