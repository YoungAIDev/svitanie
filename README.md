# Svitanie

Denník nálady ako web. Netreba nič inštalovať ani zostavovať.

## Zapnutie prihlásenia cez Firebase

1. Na https://console.firebase.google.com vytvorte projekt.
2. Pridajte webovú appku (ikona `</>`) a skopírujte hodnoty `firebaseConfig` do súboru `firebase-config.js`.
3. **Authentication > Sign-in method**: zapnite **Google** a **Email/Password**.
4. **Authentication > Settings > Authorized domains**: pridajte `youngaidev.github.io`.
5. **Firestore Database**: vytvorte databázu v európskej lokalite a v produkčnom režime.
6. **Firestore Database > Rules**: vložte obsah súboru `firestore.rules` a zverejnite ho. Bez týchto pravidiel sa záznamy neuložia.
7. Nahrajte zmeny na GitHub.

Kým je `apiKey` prázdny, web funguje bez účtu a záznamy ukladá len v prehliadači.

## Súkromie

- Používateľ vidí len vlastné záznamy, stará sa o to `firestore.rules`.
- Správca projektu Firebase záznamy v konzole vidí. Nie sú šifrované medzi koncovými zariadeniami.
- Ide o údaje o zdraví. Pred ponúknutím webu ďalším ľuďom doplňte zásady ochrany osobných údajov a overte si povinnosti podľa GDPR.
- Súbory `svitanie-zaloha-….json` na GitHub nenahrávajte.

## Súbory

- `index.html`: celý web vrátane vzhľadu a funkcií
- `firebase-config.js`: nastavenie vášho projektu Firebase
- `firestore.rules`: pravidlá prístupu k databáze
- `manifest.webmanifest`, `icons/`: názov a ikona na ploche
- `sw.js`: fungovanie bez internetu

Svitanie nie je zdravotnícka pomôcka a nenahrádza lekára.
