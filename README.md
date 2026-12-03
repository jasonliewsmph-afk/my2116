# MY 2116

A phone app for a monthly budget, savings record and savings forecast.

- Budget: salary, fixed deductions, savings % (Invest, Insurance, Future) and expenses.
- Plan changes from a chosen month (increments), keeping earlier months as they were.
- Actual savings against plan, one-off money, goals and a forecast graph.
- PIN lock: data on the device is encrypted (AES-GCM, key from the PIN via PBKDF2).
- Google sync (optional): data is encrypted with a sync password on the device before it is sent to Firebase. Firebase only stores the encrypted copy.

No personal numbers are stored in this code. Everything you type stays on your device, and in your own encrypted Google record if sync is on.

## Google sync setup
Paste the Firebase web app config into `FIREBASE_CONFIG` in `index.html`, and publish `firestore.rules` as the Firestore rules.
