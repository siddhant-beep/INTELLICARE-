# IntelliCare

An early healthcare interface prototype with separate [patient](PatientDashboard.js) and [doctor](DoctorDashboard.js) views. Use synthetic demo data only.

## What works and what remains

- [Server bootstrap](server.js) reads `MONGO_URI` and starts Express on port 3000 after MongoDB connects. No patient API routes are registered there.
- The UI components still need a frontend build configuration. Some filenames differ only in capitalization, which can cause checkout conflicts on Windows.
- The symptom analysis script contains placeholder service settings and runs an example on import. It has no validated medical use.

## Local setup status

The package manifest lacks the server dependencies. Use a clean development environment with Express, Mongoose and dotenv, and supply your own local MongoDB URI through the process environment. Avoid running checked-in interpreter binaries. Keep credentials and patient records out of Git.
