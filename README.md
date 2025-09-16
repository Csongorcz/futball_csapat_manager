# Futball csapat manager alkalmazás fejlesztése Android platformra

## Alkalmazás leírása
Az alkalmazás egy **amatőr futballcsapatok** működését támogató Android-platform, amely egyszerre szolgál **csapatszervező**, **statisztikai nyilvántartó** és **kommunikációs eszközként**.  
A rendszer nyitott felépítésű, így **bárki regisztrálhat**, és **bárki létrehozhat csapatot**, amelyhez később más felhasználók is csatlakozhatnak.  

A cél egy olyan felület megteremtése, ahol az **edzők** könnyen kezelhetik a mérkőzéseket, edzéseket, játékosokat és statisztikákat, míg a **játékosok** gyorsan hozzáférhetnek minden fontos információhoz, és kapcsolatban maradhatnak egymással.

Az alkalmazás egy **végtelen csapatot támogató rendszer**, ahol:
- Az **edző (csapatkezelő)** új csapatot hozhat létre, meghívhatja a már regisztrált játékosokat, és kezelheti az eseményeket.
- A **játékosok** egyetlen aktív csapathoz csatlakozhatnak (első verzió), de bármikor kiléphetnek és másik csapatba igazolhatnak.  
- A csapatok és a játékosok **globális adatbázisban** vannak nyilvántartva, így a keresés és meghívás egyszerű és gyors.

Az alkalmazás fő előnye, hogy **egy helyen biztosít minden fontos funkciót**, amely a csapat mindennapi életét megkönnyíti: eseményszervezést, statisztikák rögzítését, jelenléti visszajelzést és azonnali kommunikációt.

---

## Fő funkciók

### 1. Felhasználói regisztráció és belépés
- Bárki regisztrálhat e-mail/jelszó vagy külső fiók (pl. Google) használatával.
- A regisztrációkor nincs kötelező szerepkör, a felhasználó később dönthet, hogy csapatot hoz létre vagy csatlakozik egyhez.

### 2. Csapat létrehozása és kezelése
- Bármely regisztrált felhasználó új csapatot alapíthat, ezzel **edző/admin** jogosultságot kap az általá létrehozott csapatban.
- A csapat profiljában megadható név, logó, rövid bemutatás.
- Az edző jogosult mérkőzések, edzések, statisztikák és meghívások kezelésére.

### 3. Játékos-meghívás rendszer
- Az edző a **globális játékoslistában** kereshet (név vagy e-mail alapján).
- Meghívást küldhet a kiválasztott játékosoknak.
- A játékos az értesítés után elfogadhatja vagy elutasíthatja a meghívást.
- Elfogadás esetén a játékos csapattaggá válik, és látja az összes csapatfunkciót.

### 4. Csapatváltás és kilépés
- Egy felhasználónak **egyszerre csak egy aktív csapata lehet** (első verzió).
- A játékos bármikor kiléphet az aktuális csapatából, majd másikhoz csatlakozhat vagy újat hozhat létre.

### 5. Mérkőzéskezelés és statisztika
- Az edző rögzítheti a közelgő meccsek adatait (ellenfél, időpont, helyszín).
- Meccs után felviheti az eredményt és a játékosok egyéni teljesítményét (gólok, asszisztok, lapok, lejátszott percek).

### 6. Edzésnaptár és jelenléti visszajelzés
- Az edző létrehozhat edzéseket dátummal, helyszínnel és leírással.
- A játékosok egy gombnyomással jelezhetik, hogy részt vesznek-e az adott edzésen.
- Az edző valós időben láthatja a tervezett részvételt.
- Edzés után az Edző visszajelzést adhat szövegesen és mértékegységgel (1-10) a játékos teljesítményét illetően.

### 7. Csevegés és csapatkommunikáció
- Beépített chat funkció biztosítja a csapaton belüli gyors üzenetváltást.
- Támogatja a teljes csapatcsevegést és kisebb csoportok (pl. védők, támadók) létrehozását.
- Push értesítések figyelmeztetnek az új üzenetekre.

### 8. Legjobb játékosok kiemelése
- Szavazási rendszer a **hét** vagy **hónap játékosa** megválasztására.
- A szavazás eredménye minden csapattag számára megjelenik, motivációt adva a jobb teljesítményhez.

### 9. Legjobb játékosok kiemelése statisztika alapján
- Táblázatos ranglista heti/havi szinten a legjobban teljesítő játéksokról az adott meccs/ edzés statisztikát alapján

### 10. Értesítések
- Automatikus push értesítések a közelgő mérkőzésekről, edzésekről, meghívásokról, új statisztikákról vagy chatüzenetekről.

### 11. Achivement rendszer
- Játékosok különböző jelvényeket (badge-eket) szerezhetnek a teljesítményük alapján, például **Gólkirály**, **Edzésbajnok**, vagy **Minden meccsen jelen**.
- Az elért achivementek megjelennek a játékos profiljában, motiválva a folyamatos fejlődést.

### 12. Média funkciók
- **Meccshez tartozó képfeltöltés**: az edzők és játékosok meccsfotókat tölthetnek fel az adott mérkőzéshez.
- **Profilkép és csapatlogó**: minden játékos saját profilképet, a csapat pedig logót adhat meg.

### 13. Csapat- és játékoskereső
- **Csapatkereső térkép**: helyalapú keresés segítségével megtekinthetők a környékbeli csapatok.
- **Játékoskeresés**: csapatok célzottan kereshetnek új játékosokat poszt vagy statisztika alapján, majd meghívást küldhetnek.

### 14. Otthoni edzésfeladatok
- Az edző otthoni edzésprogramokat oszthat meg a játékosokkal (pl. futóedzés, erősítő gyakorlatok).
- A játékosok jelezhetik az elvégzést, opcionálisan képet vagy mért adatokat (pl. idő, távolság) is feltölthetnek.

### 15. Nyilvános meccseredmények
- **Nyilvános meccseredmények**: opcionális beállítással a mérkőzések eredményei megoszthatók a nyilvánossággal, így más csapatok, barátok vagy érdeklődők is követhetik a csapat teljesítményét.

### 16. Többcsapatos tagság és váltás
- A jövőbeni verziókban lehetőség nyílik **több csapatban való egyidejű részvételre**, például baráti kispályás, nagypályás vagy futsal csapatok között.
- A játékos egyszerűen válthat az aktív csapatai között, és külön kezelheti a mérkőzéseket, edzéseket, statisztikákat minden csapatnál.
