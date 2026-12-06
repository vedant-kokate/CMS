# CMS: hired vehicles, manpower and attendance

We built this for Code Adventure 3.0, a month-long national hackathon in June–July 2021. The problem statement was:

> Hired Vehicle Count & Manpower Count and Attendance Report for Monthly Cost Provisions

An organisation hires vehicles and staff (custodians and gunmen) from outside vendors, across many branches. Each month it has to pay every vendor for the vehicles and people it actually used. CMS records who and what was used, and when, and turns that into the monthly attendance reports that the payments are based on.

## What it does

| Area | What you can do |
| --- | --- |
| **Organisation** | Regions, the branches in them, and users with roles (admin, branch in-charge) |
| **Vendors** | Vendors with their contacts, and the vehicles, custodians and gunmen each one supplies |
| **Trips** | Assign a vehicle and up to three custodians to a trip from a branch, with start and end locations and times |
| **Attendance** | Entry and exit times for each custodian and vehicle |
| **Monthly reports** | A scheduled job (`attendance/cron.py`) builds each vendor's attendance for the month as a CSV and emails it to the vendor. Attendance sheets can then be verified and matched to the vendor's invoice. |
| **Issues** | Record problems against a vendor or an attendance sheet |

## How it's built

- **API** (`server/`): Django and Django REST Framework, split into `users` (regions, branches, profiles), `vendors` (vendors, vehicles, custodians, gunmen) and `attendance` (trips, attendance, sheets, issues). Authentication uses JWTs from `djangorestframework-simplejwt`. The scheduled job runs with `django-crontab`, and the CSV export uses pandas.
- **Web app** (`client/`): React 17 with Material UI, built on the free [Minimal Material Kit](https://minimals.cc) dashboard template, plus ApexCharts for the dashboard charts and axios for API calls.

## Team

| | |
| --- | --- |
| [@Phoenix009](https://github.com/Phoenix009), [@mustankap](https://github.com/mustankap) | Django API, data model and the monthly report job |
| [@RUiNtheExtinct](https://github.com/RUiNtheExtinct) | Django API and React app |
| [@mishrakeshav](https://github.com/mishrakeshav) | React app and dashboard |
| [@vedant-kokate](https://github.com/vedant-kokate) | React screens for **trips**, **branches** and **vehicles**: listing, adding and editing them, and connecting them to the API |

This is my fork. The original repo is [Phoenix009/CMS](https://github.com/Phoenix009/CMS).

## Running it

```sh
cd server
pip install -r requirements.txt
python manage.py migrate && python manage.py runserver

cd ../client
npm install && npm start            # http://localhost:3000, talks to the API on :8000
```

The code dates from 2021 (Django 3.0, React 17, a Material UI v5 alpha), so it needs dependency versions from that time to run unchanged.
