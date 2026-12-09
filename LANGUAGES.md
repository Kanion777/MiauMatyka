# Language versions

Production: index.html (Polish), en.html (English), same Firebase project, same PWA identity and cloud progress. The two HTML files must be kept in sync for behavior changes. English translation dictionary is in i18n-en.json. Language selection is stored in localStorage (miaumatyka-language-v1); the first-run default uses Europe/Warsaw timezone, otherwise English, with browser language fallback if the timezone is unavailable. This is a privacy-preserving location approximation, not IP or GPS geolocation. No new external service or database rules needed.
