CNC TurnSim 2D (v2.6) – CNC Eszterga G-kód Szimulátor & DXF CAM

A CNC TurnSim 2D egy Windows alapú, 2 tengelyes (X / Z) CNC eszterga szerszámpálya-ellenőrző, anyagleválasztás-szimulátor és beépített DXF CAM generátor (elsősorban Fanuc 10T / 0i-T és ROMI GL 250M vezérlőkhöz).

📥 Letöltés és Telepítés (Windows)

A program használatához nincs szükség fejlesztői környezetre:
1. Nyisd meg a Kiadások (Releases) oldalt (vagy kattints a jobb oldali sávban a Releases részre).
2. Töltsd le és futtasd a CNCSim_2.6_Telepito.exe telepítőfájlt.
3. A telepítő automatikusan elhelyezi a programot (C:\Fanuc0i), telepíti a 7-szegmenses DRO kijelző betűtípusát (DSEG14 Classic Mini), és társítja a .sim kiterjesztésű szimulációs fájlokat.
4.💡 Megjegyzés a telepítéshez (Windows SmartScreen):
Mivel ez egy független fejlesztésű, nyílt forráskódú program (és nincs rajta fizetős vállalati digitális aláírás), a Windows az első indításkor megjelenítheti a "A Windows megvédte a számítógépet" figyelmeztetést. A telepítés folytatásához kattints a További információ (More info) feliratra, majd a megjelenő Futtatás mindenképpen (Run anyway) gombra. 

✨ Főbb funkciók


🛠 Támogatott G- és M-kódok (Fanuc 10T / 0i-T)

• Alapmozgások és ívek: G00, G01 (beleértve az A szöggel és C/R letöréssel/lekerekítéssel megadott mozgásokat is), G02, G03 (R sugárral és I, K középpont-koordinátákkal).
• Nagyoló és simító ciklusok:
	• G70 – Simító ciklus
	• G71 – Hosszirányú nagyoló ciklus
	• G72 – Homlokirányú nagyoló ciklus
	• G73 – Kontúrkövető (előkovácsolt/öntött) nagyoló ciklus
• Beszúró és fúró ciklusok: G74 (homlokbeszúró / mélyfúró), G75 (külső/belső beszúró ciklus).
• Menetvágó ciklusok: G76 (kétsoros menetvágó ciklus), G92 (modális menetvágó ciklus), G32 (egysoros menetvágás).
• Szerszámsugár-kompenzáció: G40, G41, G42 valós idejű pályakövetéssel.
• Programvezérlés: M98 / M99 alprogramok, M30 / M02 programvége, valamint / mondatelhagyás (Block Skip).

🧮 Fanuc Makró B támogatás

• #1–#999 lokális és globális változók kezelése.
• Matematikai kifejezések és függvények (SIN, COS, TAN, SQRT, ABS, ROUND, FIX, FUP).
• Feltételes elágazások és ciklusok (IF [...] THEN ..., IF [...] GOTO ..., GOTO).

👁 Vizuális szimuláció és biztonság

• Valós idejű anyagleválasztás: Dinamikusan forgácsolt nyersdarab-megjelenítés, lépcsős tokmánypofákkal.
• Tükrözött nézet: A szimmetriatengely alatt (-X oldal) kirajzolja az alsó nyersdarab-felet, az alsó tokmánypofát és a letisztult kész alkatrészkontúrt.
• Automatikus nyersdarab-felismerés: A program elején található (NYERS D... L... Z...) vagy (STOCK ...) kommentből élőben méretezi az előgyártmányt, valamint egykattintásos Auto nyers funkcióval rendelkezik.
• Fotórealisztikus szerszámok és 7-szegmenses DRO: Valós idejű X / Z pozíció, előtolás (F), fordulatszám (S) és aktív szerszám (T) kijelzése.
• Ütközés- és hibavédelem: Automatikus tokmánypofa-ütközés figyelés piros riasztással és pontos koordinátákkal, valamint hiányzó F előtolás figyelmeztetés.
• Több ablakos munkavégzés: Az Új... gombbal független szimulátorablak indítható, miközben az előző program tovább fut.

📐 Beépített DXF CAM generátor & Gépkapcsolat

• 2D DXF importálás: Külső kontúr, belső kontúr és homlokfelület automatikus G-kód generálása nagyoló és simító fogásokkal.
• Soros porti (RS-232) kommunikáció: Beépített programküldés és fogadás CNC esztergagép felé.

💻 Fejlesztői környezet

• Nyelv és keretrendszer: Object Pascal / Delphi VCL
• Telepítő: Inno Setup 6
