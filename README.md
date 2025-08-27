Channels Chat Project (styled)
=============================

Quick start (Windows):
1. Create venv and activate:
   python -m venv venv
   .\venv\Scripts\activate

2. Install requirements:
   pip install -r requirements.txt

3. Run migrations:
   python manage.py migrate

4. Run server (Daphne recommended):
   python -m daphne -p 8000 mysite.asgi:application
   OR (dev only):
   python manage.py runserver 8000

5. Open in browser:
   http://127.0.0.1:8000/

Notes:
- The project uses the in-memory channel layer by default (good for local testing).
- To use Redis, install redis and channels_redis and update CHANNEL_LAYERS in settings.py.
