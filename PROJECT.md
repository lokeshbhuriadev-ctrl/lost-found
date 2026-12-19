# Campus Lost & Found

A website where college students report lost and found items, search for them, and contact each other to get things back.

## 1. Problem

Someone loses their wallet, college ID card, mobile phone or notebook in college. They don't know where to look for it or whom to contact.

## 2. Solution

A website where students can report lost and found items in one shared place, so the person who lost an item and the person who found it can reach each other.

## 3. Main Features

1. **Student registration and login**: passwords are stored hashed, never as plain text.
2. **Report a lost item**: name, category, description, place and date.
3. **Report a found item**: the same form, for items someone has picked up.
4. **Upload item photos**: an optional image on every report.
5. **Search items by name or category**: also filter by lost only or found only.
6. **Contact the person who found the item**: name, email and phone are shown to logged-in users.
7. **Admin dashboard**: totals, a table of all reports, and delete or mark-returned actions.
8. **Mark items as returned**: done by the reporter or an admin; returned items leave the public list.

## 4. Technology Used

| Part | Technology |
|---|---|
| Backend | Python, Flask |
| Database | SQLite (built into Python) |
| Frontend | HTML, CSS, Jinja2 templates |
| Security | Werkzeug password hashing, session login |
| File upload | Flask file handling (png, jpg, gif, webp, max 5 MB) |

## 5. Project Structure

```
lostfound/
├── app.py              # routes, database, login, upload logic
├── requirements.txt    # Flask
├── README.md
├── static/
│   └── style.css       # all styling
├── templates/
│   ├── base.html       # header and layout
│   ├── index.html      # home page with search
│   ├── auth.html       # login and register
│   ├── report.html     # lost / found form
│   ├── item.html       # item details and contact
│   └── admin.html      # admin dashboard
└── uploads/            # uploaded photos
```

## 6. Database Design

**users**

| Column | Type | Notes |
|---|---|---|
| id | INTEGER | primary key |
| name | TEXT | |
| email | TEXT | unique |
| phone | TEXT | |
| password | TEXT | hashed |
| is_admin | INTEGER | 1 for admin |

**items**

| Column | Type | Notes |
|---|---|---|
| id | INTEGER | primary key |
| user_id | INTEGER | reporter (links to users) |
| kind | TEXT | `lost` or `found` |
| title | TEXT | item name |
| category | TEXT | Wallet, ID card, Phone, Notebook, Keys, Bag, Other |
| description | TEXT | |
| location | TEXT | where it was lost or found |
| date | TEXT | |
| photo | TEXT | saved file name |
| returned | INTEGER | 1 once returned |
| created | TIMESTAMP | auto |

## 7. Pages and Routes

| URL | What it does | Who can use it |
|---|---|---|
| `/` | Home, list and search items | Everyone |
| `/register` | Create account | Everyone |
| `/login`, `/logout` | Sign in and out | Everyone |
| `/report/lost` | Report a lost item | Logged-in |
| `/report/found` | Report a found item | Logged-in |
| `/item/<id>` | Item details and contact info | Everyone (contact needs login) |
| `/item/<id>/returned` | Mark as returned | Reporter or admin |
| `/admin` | Dashboard | Admin |
| `/admin/delete/<id>` | Delete a report | Admin |

## 8. How to Run

```bash
pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000 in your browser.

**Default admin login:** `admin@college.edu` / `admin123`
Change this password and the `secret_key` in `app.py` before real use.

## 9. How It Works (Flow)

1. A student registers and logs in.
2. They click **I lost something** or **I found something** and fill the form, with a photo if they have one.
3. The report appears on the home page.
4. Other students search by name or category and open the item.
5. They use the contact details on the item page to reach the reporter.
6. After the item is handed over, the reporter or an admin clicks **Mark as returned**.

## 10. Future Improvements

- Email or SMS alerts when a matching item is reported.
- Show a "possible match" when a found item looks like a lost one.
- Allow only college email addresses to register.
- Add a claim-verification question so only the real owner can claim an item.
- Deploy online (for example on PythonAnywhere or Render).

## 11. Conclusion

The project solves a common campus problem with a simple, working web app. It covers user accounts, forms, file upload, search, a database and an admin panel, using Python, HTML and CSS.
