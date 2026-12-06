SZÁMLAKEZELŐ – ANDROID PROJEKT (1.0)

Ez a csomag Android Studio-val vagy GitHub Actions segítségével fordítható APK-vá.

MIT TUD A JELENLEGI VÁLTOZAT?
- Magyar nyelvű számlalista.
- Számlák kézi rögzítése, befizetettként jelölése és törlése.
- Helyi telefonos tárolás.
- JSON biztonsági export.
- Kezdő adatok hat korábban összegyűjtött számlához.

FONTOS KORLÁTOK
- Ez még nem kész, telepíthető APK; a forrásprojektet kell lefordítani.
- A Gmail automatikus olvasása nincs bekötve. Ehhez Google OAuth és Gmail API-integráció szükséges.
- Banki fizetés nem történik. A „Befizetve jelölöm” csak a helyi nyilvántartást módosítja.
- A kezdő számlaadatok korábbi e-mail-ellenőrzésből származnak; telepítés után ellenőrizd a szolgáltatói felületeken, hogy aktuálisak-e.
- Az adatok az alkalmazás helyi tárhelyén maradnak. Alkalmazásadatok törlése vagy eltávolítás előtt exportálj biztonsági másolatot.

APK KÉSZÍTÉSE GITHUBON KERESZTÜL
1. Hozz létre egy új, üres repository-t a github.com oldalon.
2. Töltsd fel ennek a ZIP-nek a KICSOMAGOLT tartalmát úgy, hogy a settings.gradle.kts a repository gyökerében legyen.
3. A feltöltött fájlok között legyen .github/workflows/android.yml is.
4. Nyisd meg a repository Actions lapját, válaszd az „Android APK build” munkafolyamatot, majd a „Run workflow” lehetőséget.
5. Ha a build sikeres, a futás oldalának alján az „Artifacts” részből töltsd le a „Szamlakezelo-debug-APK” csomagot.
6. Csomagold ki, másold a telefonra az app-debug.apk fájlt, majd nyisd meg és engedélyezd az ismeretlen alkalmazások telepítését, ha a telefon kéri.

APK KÉSZÍTÉSE ANDROID STUDIO-VAL
1. Nyisd meg a Szamlakezelo mappát Android Studio-ban.
2. Várd meg a Gradle szinkronizálását és az Android SDK 35 telepítését.
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Az APK helye: app/build/outputs/apk/debug/app-debug.apk

A GitHub Actions munkafolyamat a projekt gyökeréből futtatja a Gradle 8.9-es buildet, Android SDK 35-tel és Java 17-tel.
