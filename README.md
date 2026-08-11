# Dadaya High School Attendance System

A functional, responsive browser-based attendance application based on the supplied UI reference.

## Included
- Teacher and Admin role selection/login
- Teacher dashboard
- Location verification simulation
- Clock in / clock out
- Personal attendance history
- Admin dashboard
- Teacher management (add/remove)
- Attendance reporting and search
- CSV export
- School settings
- PIN change
- Local browser persistence via localStorage
- Responsive desktop/mobile navigation

## Demo credentials
- Teacher: select any teacher, PIN `1234`
- Admin: choose Admin, PIN `0000`

## Run
Open `index.html` in a modern browser. No build step or internet connection is required.

## Production next step
For a real school deployment, replace the localStorage data layer with a secure backend/database, real authentication, server-side authorization, and actual GPS/geofencing. Password/PINs should never be stored in plaintext.
