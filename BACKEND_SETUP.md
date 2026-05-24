# The Cake Theory Backend Setup

This adds a Python Flask checkout API with MySQL order storage.

## 1. Install Python Packages

From this folder:

```powershell
pip install -r requirements.txt
```

## 2. Check MySQL Login

MySQL settings are stored in `.env`.

Do not share this file publicly because it contains your local database password.

## 3. Create MySQL Database and Tables

Make sure MySQL is running, then run:

```powershell
python init_db.py
```

## 4. Start the Server

```powershell
python app.py
```

Then open:

```text
http://127.0.0.1:5000
```

Use the website from this local server, not by double-clicking `index.html`, for the smoothest checkout flow.

## API

- `POST /api/orders` creates an order.
- `GET /api/orders` lists orders for the admin panel.
