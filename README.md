# Project Milestones

## Pakistan Tourism Management System (PKTM)

**A comprehensive web application for managing and exploring tourist destinations, hotels, restaurants, bookings, and reviews across Pakistan.**
Built with **Flask**, **SQLAlchemy**, and **MySQL**, PKTM supports both tourist users and administrators.

### Features
- User and admin authentication
- Browse and search destinations, hotels, restaurants
- Book hotels and reserve restaurant tables
- Leave reviews for destinations, hotels, restaurants
- Admin dashboard for managing content
- User dashboard for bookings, favorites, and reservations

### System Requirements
- Python 3.13+
- MySQL Server
- Flask 3.1.1+
- Dependencies in `pyproject.toml`

### Installation
1. Clone the repository
   ```bash
   git clone https://github.com/your-username/pktm.git
   cd pktm
   ```

2. Create and activate a virtual environment
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

3. Install dependencies
   ```bash
   pip install .
   ```

4. Configure database connection
   - Default: `mysql+pymysql://root:password@localhost/DataBaseName`
   - Or set `DATABASE_URL` in environment variables

5. Optional: populate sample data
   ```bash
   python populate_database.py
   ```

6. Run the app
   ```bash
   python main.py
   ```

Visit `http://127.0.0.1:5000/`

### Demo Login
- Admin: `admin@tourism.pk` / `admin123`
- User: `user1@example.com` / `user123`

### Code Structure
- `app.py` / `main.py` — Application entry points
- `models.py` — Database models
- `forms.py` — WTForms form definitions
- `routes.py` / `views.py` — Route logic
- `populate.py` — Sample data population
- `templates/` — Jinja2 HTML templates
- `static/` — CSS and JS assets
- `pyproject.toml` — Dependencies

### Folder Hierarchy
```
Project Milestones/
  Milestone 3/
    dbDDL.sql
    dbDML.sql
    dbSQL.sql
  Milestone 4/
    Group#4--Data base System/
      DiscoverPakistan-- Webite Source Code/
        .gitignore
        .python-version
        app.py
        forms.py
        LICENSE
        main.py
        models.py
        populate.py
        pyproject.toml
        README.md
        requirements.txt
        routes.py
        static/
          css/
            style.css
          js/
            main.js
        templates/
          about.html
          base.html
          book_hotel.html
          contact.html
          destination_detail.html
          destinations.html
          hotel_detail.html
          hotels.html
          index.html
          login.html
          make_reservation.html
          register.html
          restaurant_detail.html
          restaurants.html
          admin/
            dashboard.html
            destinations.html
            hotels.html
            restaurants.html
          auth/
            login.html
            register.html
          destinations/
            detail.html
            index.html
          hotels/
            booking.html
            detail.html
            index.html
          legal/
            privacy_policy.html
            terms_of_service.html
          restaurants/
            detail.html
            index.html
            reservation.html
          user/
            bookings.html
            dashboard.html
            edit_profile.html
            favorites.html
      Report/
      SQL-Scripts/
        dbDDL.sql
        dbDML.sql
        dbSQL.sql
  Project_Milestone_1.pdf
  Project_Milestone_2.pdf
```

### Team Members
- **Ahmad Hassan** — Backend Development, Flask API Integration
- **Rehan Ali** — Frontend Design, User Dashboard
- **Aqsa Aziz** — Admin Features, Reviews System
- **M Ysir** — Database Design, Data Population Scripts, Deployment Configuration
