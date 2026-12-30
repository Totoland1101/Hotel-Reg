# Haunted Hotel (โรงแรมผีสิง เข้าพักมีนางรำ)

A desktop app for a hotel front desk. Staff sign in, fill in the guest's stay, and the booking is saved to MySQL. It was a university team project in 2022, and my first program in Python.

![The booking form and the sign-in window](docs/screens.png)

## What it does

- Records the guest's name, phone, nationality and address
- Room type, bed type, number of rooms, and check-in and check-out dates
- Room price, payment status and deposit
- Warns when a required field is empty

## Built with

Python, Tkinter, MySQL

## Run it

You need Python 3 with Tkinter, and a MySQL server on your computer.

1. Install the font `4711_AtNoon_Regular.ttf`, which the Thai labels use.
2. Install the MySQL connector:

   ```bash
   pip install -r requirements.txt
   ```

3. The scripts connect as `root` with the password `1234567890`. Change it in `create_database.py`, `create_table.py` and `MainMaster.py` to match your server.
4. Create the database and table, then start the app:

   ```bash
   python create_database.py
   python create_table.py
   python Master.py
   ```

The demo sign-in is `root` / `root`.

## Files

| File | What it is |
|---|---|
| `Master.py` | Sign-in and room selection |
| `MainMaster.py` | Booking form |
| `create_database.py`, `create_table.py` | One-time database setup |
| `drafts/` | Early experiments, kept for reference |
