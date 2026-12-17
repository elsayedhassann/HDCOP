# HDCOP - Company Website

A static, responsive website for **HDCOP**, a water and wastewater engineering company.
Built with HTML, CSS and JavaScript (Bootstrap-style assets, no backend).

## Pages
- `index.html` - home page
- `about.html`, `contact.html` - company info and contact form
- `project_1.html` ... `project_6.html` - services: wastewater treatment plants, industrial wastewater treatment, desalination (RO) plants, pumping stations, pipelines, operation & maintenance
- `loginAdmin.html`, `dashboard.htm` - admin login and dashboard **UI mock-ups** (front-end only, no authentication or database behind them)

## Run
No build step. Open `index.html` in a browser, or serve the folder:
```bash
python -m http.server 8000
```

## Notes
- The admin pages are design prototypes. A real admin area needs a server-side login, sessions and a database before it is exposed publicly.
