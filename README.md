# User Registration + Listing (Flask + MySQL)

## Folder structure
```
registration-project/
├── app.py
├── requirements.txt
├── schema.sql
├── templates/
│   ├── register.html
│   └── listing.html
└── static/
    └── uploads/        (photos get saved here automatically)
```

## Setup steps

1. **Install MySQL** if not already installed, and make sure it's running.

2. **Create the database and table**
   Open a terminal / MySQL client and run:
   ```
   mysql -u root -p < schema.sql
   ```
   (or paste the contents of `schema.sql` into MySQL Workbench / your client and execute it)

3. **Set your DB credentials**
   Open `app.py` and update the `DB_CONFIG` dict near the top with your actual MySQL username/password:
   ```python
   DB_CONFIG = {
       'host': 'localhost',
       'user': 'root',
       'password': 'YOUR_MYSQL_PASSWORD',
       'database': 'registration_db'
   }
   ```

4. **Install Python dependencies**
   ```
   pip install -r requirements.txt
   ```

5. **Run the app**
   ```
   python app.py
   ```
   It will start on `http://127.0.0.1:5000/`

6. **Flow**
   - `http://127.0.0.1:5000/` → Registration form
   - On successful submit → saves to MySQL → redirects to `/listing`
   - `http://127.0.0.1:5000/listing` → Filterable table of all registered employees

## Notes
- Only Delhi (Delhi, New Delhi) and Uttar Pradesh (Noida, Lucknow) are available as State/City options, per your requirement.
- Photos are stored in `static/uploads/` and only JPEG/PNG are accepted (both client-side and server-side).
- The listing page's Name filter does a case-insensitive "contains" search (e.g. typing "ma" matches "Manoj").
- If an employee has no email, their name in the table is shown as plain text (not a link) since there's nothing to link to.
