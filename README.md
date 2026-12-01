# PFC

Remote Patient Monitoring API

REST API built with Flask and PostgreSQL to collect health measurements from patients and make them available to their doctors. Built as my final-year engineering project (Computer Engineering, Instituto Militar de Engenharia, 2022).

What it does
Patients send measurements (type, value and timestamp), which are stored as time series.
Doctors log in, see the list of patients assigned to them and query each patient's measurement history by type.
Two user roles (patient and doctor), with patients linked to doctors.
Architecture

Layered structure keeping HTTP, business logic and data access separate:

routes/         → endpoint registration (Flask Blueprint)
controllers/    → request parsing, validation, status codes
services/       → business logic and response shaping
repositories/   → SQL queries (PostgreSQL via psycopg2)
utils/          → input validation helpers
Endpoints
Method	Route	Description
POST	/cria-login	Create a user (patient or doctor)
POST	/faz-login	Log in; returns the user's role
POST	/paciente-medico	Assign a patient to a doctor
GET	/lista-pacientes?medico=<name>	List a doctor's patients
POST	/medicao	Record a measurement { paciente, tipoDados, valor, horario }
GET	/medicao?paciente=<name>&tipoDados=<type>	Measurement history for a patient, by type

Errors map to 400 (invalid input), 404 (not found), 409 (duplicate user) and 500.

Running locally

Requires Python 3.9+ and a PostgreSQL database.

bash
pip install -r requirements.txt
export DATABASE_URL=postgresql://user:password@localhost:5432/pfc
flask --app app run

Originally deployed on Heroku with Gunicorn (see Procfile).

Tech stack

Python · Flask · PostgreSQL · psycopg2 · Gunicorn · Heroku
