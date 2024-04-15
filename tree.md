Welcome to the kubook-backend wiki!

```

C:.
|   .coveragerc
|   .gitignore
|   Dockerfile
|   LICENSE
|   logging.conf
|   memo.md
|   README.md
|
+---.vscode
|       settings.json
|
+---requirements
|       base.txt
|       dev.txt
|       prod.txt
|
+---sql
|       create_tables.sql
|
+---src
|   |   config.py
|   |   database.py
|   |   dependencies.py
|   |   logging_config.py
|   |   main.py
|   |   models.py
|   |   utils.py
|   |   __init__.py
|   |
|   +---admin
|   |       router.py
|   |       schemas.py
|   |       service.py
|   |       utils.py
|   |       __init__.py
|   |
|   +---auth
|   |       firebase_auth.py
|   |       router.py
|   |       schemas.py
|   |       service.py
|   |       utils.py
|   |       __init__.py
|   |
|   +---books
|   |       router.py
|   |       schemas.py
|   |       service.py
|   |       utils.py
|   |       __init__.py
|   |
|   +---book_requests
|   |       router.py
|   |       schemas.py
|   |       service.py
|   |       utils.py
|   |       __init__.py
|   |
|   +---loans
|   |       router.py
|   |       schemas.py
|   |       service.py
|   |       utils.py
|   |       __init__.py
|   |
|   +---notifications
|   |       router.py
|   |       schemas.py
|   |       service.py
|   |       utils.py
|   |       __init__.py
|   |
|   +---reservations
|   |       router.py
|   |       schemas.py
|   |       service.py
|   |       utils.py
|   |       __init__.py
|   |
|   +---reviews
|   |       router.py
|   |       schemas.py
|   |       service.py
|   |       utils.py
|   |       __init__.py
|   |
|   +---tests
|   |       test_router.py
|   |
|   \---users
|           router.py
|           schemas.py
|           service.py
|           utils.py
|           __init__.py
|
\---tests
    |   conftest.py
    |
    +---data
    |       sample_data.json
    |
    +---integration
    |       test_users.py
    |
    \---unit
            test_auth.py
            test_books.py
```
