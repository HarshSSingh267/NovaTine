# NovaTine — Better Coordination. Smarter Care.

A role-based healthcare facility management prototype built with React + Vite. Data is stored in browser LocalStorage; the signed-in demo role is stored in SessionStorage.

## Run locally

1. Install Node.js (18+ recommended).
2. Open a terminal in this folder.
3. Run `npm install`.
4. Run `npm run dev` and open the local URL printed by Vite.
5. For a production build, run `npm run build`.

## Demo accounts

| Role | Email | Password |
|---|---|---|
| Administrator | admin@novatine.demo | admin123 |
| Nurse | nurse@novatine.demo | nurse123 |
| Doctor | doctor@novatine.demo | doctor123 |

The login screen also includes role buttons that autofill the demo credentials.

## Implemented workflow

- Administrator registers patients and assigns an available room.
- Nurse records one temperature per patient per calendar day and reviews temperature history.
- Doctor can review patient temperature history, record a daily visit only after today's temperature is entered, and approve eligible discharges.
- Discharge eligibility requires temperature readings below 38°C on each of the previous three complete calendar days. A fever or missing day resets the consecutive-day count.
- Administrator completes a doctor-approved discharge and the room is released.
- Reports show admission, discharge, occupancy, mortality and treatment success metrics against the 15% / 85% reference benchmarks.

## Prototype notes

- The facility capacity is fixed at 74.
- Seed records are illustrative and are saved to LocalStorage on first use. Use the browser's developer tools to clear the `novatine_patients` LocalStorage key if you want to restore the original demo data.
- This is a front-end assessment prototype, not a production clinical system. Authentication is simulated; there is no server, real patient data, or clinical decision support validation.
