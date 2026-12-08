# MiauMatyka 0.10.0 — konta (wersja robocza)

Nie wdrażać na main przed konfiguracją i testami. Brak konfiguracji blokuje dostęp do wersji roboczej.

1. Wejdź na https://console.firebase.google.com/ i utwórz projekt MiauMatyka (Spark; bez Google Analytics).
2. Dodaj aplikację Web, skopiuj publiczny obiekt firebaseConfig do firebase-config.js. Nie kopiuj klucza konta usługi ani haseł.
3. Authentication > Sign-in method: włącz Email/Password. Settings > Authorized domains: dodaj kanion777.github.io. Ustaw polskie szablony e-maili.
4. Firestore Database: utwórz bazę w trybie produkcyjnym, wybierz region UE, wklej i opublikuj firestore.rules.
5. W Authentication utwórz konto administratora, potwierdź e-mail. Skopiuj UID, w Firestore utwórz dokument admins/{UID} z polem active typu boolean = true. Nie przypisuj tej roli w kodzie klienta.
6. Użyj oddzielnego konta ucznia: rejestracja, potwierdzenie e-maila, akceptacja przez admina, logowanie, zmiana nicku, reset hasła, blokada, wylogowanie. Sprawdź również odmowę dostępu dla innego UID i zakaz samodzielnego zatwierdzenia. Przetestuj reguły w emulatorze przed publikacją.
7. Usunięcie konta: zablokuj w panelu, w konsoli Authentication usuń użytkownika, w Firestore usuń dokument profilu oraz przyszłe dane ucznia. Panel klienta nie używa uprawnień Admin SDK.

## Zakres tej gałęzi
Logowanie, rejestracja, potwierdzenie e-maila, reset hasła, zatwierdzanie/blokowanie, nick i izolowany lokalny postęp według UID. Stare lokalne dane nie są importowane. Zapis postępu w chmurze, synchronizacja wielu urządzeń i dashboard rodzica są następnym etapem; obecne statystyki pozostają lokalne. Wymagana konfiguracja projektu i testy end-to-end. Nie uruchamiać z rzeczywistymi danymi dzieci przed sprawdzeniem reguł, polityki prywatności i przepływu zgody rodzica.
