# Table Reservation System – Restaurant XYZ

A web application for booking tables online at Restaurant XYZ. Customers can book with or without an account (as guests). Staff accept, edit and cancel reservations from their own dashboards.

## Features

- **Guest booking:** enter contact details, pick a time slot and a table, no account required.
- **Customer accounts:** registration, login and a user dashboard for making reservations.
- **Available table search** by date, time range and party size.
- **Email confirmation** sent after a reservation is placed.
- **Waiter dashboard:** accept or reject new reservations, edit and cancel active ones.
- **Manager / owner dashboard:** access to reservations and (in progress) management of staff and customer accounts.
- **Server-side validation** (Pydantic) and password hashing (scrypt).

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Python 3.10+ (developed on 3.13), Flask 3.1 |
| Database | SQLite (`sqlite3`) |
| Validation | Pydantic 2 (+ `email-validator`) |
| Security | Werkzeug (`generate_password_hash`, scrypt), Flask sessions |
| Notifications | `smtplib` (Gmail SMTP over SSL), `python-dotenv` |
| Frontend | HTML, CSS, JavaScript (Fetch API) |
| Tests | `unittest` |

## Project structure

```
system_rezerwacji/
├── app.py                        # Flask app: page views and API endpoints
├── classes.py                    # User and Reservation classes
├── database.py                   # table creation and SQLite queries
├── schemas.py                    # Pydantic validation models
├── email_notifications.py        # confirmation emails
├── errors.py                     # custom exceptions
├── unit_tests.py                 # unit tests
├── save_unittests_result.py      # runs tests and writes a failure report
├── class_acceptance_tests.py     # acceptance tests (in progress)
├── additional_sql_scripts.ipynb  # seed data scripts
├── requirements.txt
├── templates/                    # HTML views (Jinja2)
│   ├── index.html                # landing page
│   ├── login.html, register.html
│   ├── personal_data.html        # guest details
│   ├── reservation.html          # booking form and table selection
│   ├── reservation_accepted.html, reservation_fail.html
│   ├── user_account.html, waiter_account.html, manager_account.html
│   ├── new_reservations.html     # reservations awaiting approval
│   ├── active_reservations.html  # current reservations (edit, cancel)
│   └── rules.html, password_recovery.html
└── static/
    ├── css/                      # main.css + per-view styles
    ├── js/                       # form and dashboard logic
    ├── fonts/                    # BeachResort, Playfair Display
    └── images/                   # Logo.png
```

## Installation and setup

### 1. Clone the repository and create a virtual environment

```bash
git clone <repository-url>
cd system_rezerwacji

python -m venv venv
# Windows:
venv\Scripts\activate
# Linux / macOS:
source venv/bin/activate

pip install -r requirements.txt
```

### 2. Email configuration (`.env`)

Create a `.env` file in the project root:

```env
MAIL_USERNAME=your.address@gmail.com
MAIL_PASSWORD=your_gmail_app_password
```

`MAIL_PASSWORD` is a Gmail **app password**, not your regular account password. You can generate one in your Google account settings once 2-Step Verification is enabled. Without this file the app still works; emails are simply not sent and the error is printed to the console.

### 3. Create the database

```bash
python database.py
```

This creates `restauracja.db` with the `RestaurantTable`, `UserType`, `User` and `Reservation` tables.

### 4. Seed data (optional)

The app starts without any seed data, but some features depend on it. Run the cells of `additional_sql_scripts.ipynb` you need **once**, on a freshly created database:

| Cell | Needed? | Why |
|---|---|---|
| 1. User types | Optional | Role IDs (1–5) are hardcoded in the app, so it works without these rows. Recommended for consistent data. |
| 2. Tables | **Required for booking** | Without restaurant tables the search never finds an available table, and the app has no way to add them. |
| 3. Sample reservation | Not needed | Uses a hardcoded ID and a `DD-MM-YYYY` date that does not match the app's `DD/MM/YYYY` format. |
| 4. Staff accounts | Required to log in as staff | The registration form only creates customer accounts. See [Test accounts](#test-accounts). |

Running a cell again adds duplicate rows or fails on unique constraints. To start over, delete `restauracja.db` and run `python database.py` again.

### 5. Run the app

```bash
python app.py
```

The app will be available at **http://127.0.0.1:5000**.

## Test accounts

Created by `additional_sql_scripts.ipynb`:

| Role | Username | Password |
|---|---|---|
| Owner | `bbyrne` | `TajneHaslo456@` |
| Manager | `tibanez` | `TajneHaslo789$` |
| Waiter | `kolsen` | `TajneHaslo123#` |

Customer accounts are created through the registration form.

> Before deploying to production, change the test account passwords, set your own `app.secret_key` in `app.py` and turn off `debug` mode.

## User roles

| `userTypeId` | Role | Dashboard after login |
|---|---|---|
| 1 | Guest (no account) | – |
| 2 | Customer (Member) | `/user_account` |
| 3 | Waiter | `/waiter_account` |
| 4 | Manager | `/manager_account` |
| 5 | Owner | `/manager_account` |

User sessions expire after 5 minutes.

## Booking flow

**Guest:**
1. From the landing page, choose **Book a table** (`/personal_data`) and enter first name, last name, email and phone number.
2. On `/reservation`, pick a date, start and end time and party size, then click **Find tables**.
3. Click a table in the list, accept the terms and submit the booking.
4. A summary page (`/reservation_sent`) is shown and a confirmation email is sent.

**Registered customer:** register (`/register`), log in (`/login`), then go to the user dashboard and choose **New reservation**.

**Staff:**
- **Reservations to approve** (`/new_reservations`): accept or reject reservations with the *Awaiting confirmation* status.
- **Active reservations** (`/active_reservations`): filterable list, editing of date, time and party size, cancellation.

### Reservation statuses

| Status | Meaning |
|---|---|
| `Awaiting confirmation` | new reservation waiting for a staff decision |
| `Accepted` | approved |
| `Cancelled` | rejected or cancelled |

## Validation rules

**User data**
- First and last name: letters only.
- Phone number: exactly 9 digits.
- Email: must be a valid address. Email, phone number and username must be unique.
- Username: at least 5 characters, letters and digits only, with at least one letter and one digit.
- Password: at least 10 characters, no spaces, with at least one uppercase letter, one lowercase letter, one digit and one special character.

**Reservation**
- Date in `DD/MM/YYYY` format, at least one day ahead.
- Times in `HH:MM` format, end time after start time.
- Duration between 1 and 4 hours.
- Party size greater than 0.

**Table availability:** the table's capacity must be at least the party size, and it must have no other reservation overlapping the requested time on the same day.

## API

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/register` | register a customer |
| `POST` | `/api/login` | log in; returns a role-dependent `redirect_url` |
| `GET` | `/logout_button` | log out |
| `POST` | `/api/personal_data` | store guest details in the session |
| `POST` | `/api/reservation` | search for available tables |
| `POST` | `/api/get_table` | create a reservation for the selected table and send an email |
| `POST` | `/api/reservation_sent` | details of the latest reservation from the session |
| `GET` | `/api/reservations` | list of reservations with customer details |
| `GET` | `/api/reservations/<id>` | reservation details |
| `PUT` | `/api/reservations/<id>` | change date, times and party size |
| `PUT` | `/api/reservations/<id>/status` | change status (`Accepted` / `Cancelled`) |

**Example: registration**

```json
POST /api/register
{
  "first_name": "Anna",
  "last_name": "Kowalska",
  "email": "akowalska@test.pl",
  "phone_number": "123456789",
  "user_name": "annak74",
  "password": "M3p3g0#un6t1ro",
  "user_type_id": 2
}
```

**Example: table search**

```json
POST /api/reservation
{
  "date": "23/12/2026",
  "start_time": "15:00",
  "end_time": "17:00",
  "number_of_people": 4
}
```

Response:

```json
{
  "available_tables": [
    { "id": 1, "name": "Window" },
    { "id": 4, "name": "Center" }
  ]
}
```

## Database schema

```
UserType          User                         Reservation                RestaurantTable
─────────         ──────────────────           ─────────────────          ───────────────
id (PK)    ◄───── userTypeId (FK)              id (PK)                    id (PK)
typeName          id (PK)            ◄──────── userId (FK)                name
                  firstName                    restaurantTableId (FK) ──► capacity
                  lastName                     date                       status
                  email (UNIQUE)               startTime
                  phoneNumber (UNIQUE)         endTime
                  userName (UNIQUE)            numberOfPeople
                  password (hash)              status
```

Guests are stored in the `User` table without a username or password (`userTypeId = 1`).

## Tests

Run the unit tests:

```bash
python -m unittest unit_tests
```

Run the tests and save failed cases to `raport_bledow.txt`:

```bash
python save_unittests_result.py
```

The tests cover creating `User` and `Reservation` objects, the `is_staff` and `is_manager` properties, and the validation rules of `UserRegistrationModel` and `ReservationModel`.

## In progress

- Staff and customer account management (`/employers`, `/clients`).
- Password recovery (`/password_recovery`). Under the terms of service, password resets are done in person at the restaurant.
- Deleting reservations through the API.
- Acceptance tests (`class_acceptance_tests.py`).

## Terms of service

The full terms, covering booking, cancellation and data protection (GDPR), are available in the app at `/rules`.