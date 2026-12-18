# ⚠️ ALPHA ⚠️

> [!CAUTION]
> ## This is an alpha, A LOT is missing, incorrect, unbalanced, etc. If you find anything you’d like to see changed, please let me know/just leave a comment here in the repo. I read everything.

# Woff

## ⬇ Ladda ner

### 🎮 [Ladda ner spelet (Woff 0.1.3, Windows)](https://github.com/phedberg/Woff-releases/releases/download/v0.1.3/Woff-0.1.3-windows.zip)

### 🖥️ [Ladda ner servern (Woff 0.1.3, Windows)](https://github.com/phedberg/Woff-releases/releases/download/v0.1.3/WoffServer-0.1.3-windows.zip)

Servern behövs bara om du vill ha en egen server som är igång hela tiden. Finns även för Linux:
[spelet](https://github.com/phedberg/Woff-releases/releases/download/v0.1.3/Woff-0.1.3-linux.zip) och
[servern](https://github.com/phedberg/Woff-releases/releases/download/v0.1.3/WoffServer-0.1.3-linux.zip)
(filerna som slutar på `-linux.zip`). Äldre versioner finns under
[Releases](https://github.com/phedberg/Woff-releases/releases).

## Installera

### Spelet på Windows

1. Ladda ner spelet, högerklicka på zip-filen och välj **Extrahera alla**. Starta inte spelet inifrån zip-filen.
2. Öppna mappen `Woff` och dubbelklicka på `Woff.exe`.
3. Om Windows visar en blå ruta: klicka på **Mer information** och sedan **Kör ändå**. Den visas för att spelet
   är nytt och inte signerat.
4. Skapa en egen värld, eller välj **Anslut till en väns värld** och skriv serverns adress. Porten är 1414.

Det finns inget installationsprogram. Vill du ta bort spelet raderar du mappen.

### Servern på Windows

1. Ladda ner servern och packa upp zip-filen på samma sätt.
2. Öppna mappen `WoffServer` och dubbelklicka på `start_server.bat`. Fönstret som öppnas är serverns konsol.
3. Vid första starten skapas `server.cfg`. Där ändrar du världens namn, lösenord, port och annat. Skriv
   `restart` i konsolen efteråt.
4. Om Windows brandvägg frågar: tillåt åtkomst.
5. Öppna UDP-portarna 1414 och 1415 i routern om vänner utanför ditt nätverk ska kunna ansluta.
6. Stäng servern med `stopp`, så sparas allt.

### Spelet på Linux (alternativ)

Kräver 64-bitars Linux (x86_64) och ett grafikkort med Vulkan.

```sh
unzip Woff-*-linux.zip
cd Woff
./Woff.x86_64
```

### Servern på Linux (alternativ)

Kräver 64-bitars Linux (x86_64). Inget skrivbord eller grafikkort behövs.

```sh
unzip WoffServer-*-linux.zip
cd WoffServer
./start_server.sh
```

Resten fungerar som på Windows: ändra i `server.cfg`, skriv `restart` och öppna UDP-portarna 1414 och 1415. Starta
servern i `tmux` eller `screen` om den ska fortsätta när du loggar ut. Startar inte programmet: kör
`chmod +x *.x86_64 *.sh` i mappen.

## Så fungerar det

**Nya versioner kommer av sig själva**

| | Vad som händer | Vad du behöver göra |
|---|---|---|
| **Spelet** | Kollar efter en ny version vid varje start. Laddar ner, installerar och startar om. | Klicka på **Uppdatera nu** |
| **Servern** | Kollar vid start, varje timme och när någon med en nyare version ansluter. Varnar spelarna, sparar, installerar och startar om. | Ingenting |

Du behöver alltså bara ladda ner härifrån en gång. Inställningar, världar och karaktärer finns kvar efter
varje uppdatering.

## Om spelet

Woff är ett komiskt men ganska avancerat rollspel i en stor, handmålad fantasyvärld. Du börjar i en
fridfull by med en vinglig fysikgubbe som snubblar, vinglar och flyger iväg när den får en ordentlig
smäll. Sedan går färden ut i världen: från de snälla ängarna till sumpmarker, öknar, askvidder,
frostvidder och till sist Världsträdets rötter, där fienderna är på nivå 100.

- **En stor öppen värld:** 15 zoner från nivå 1 till 100. Varje zon har ett eget tema, egna fiender,
  byar, städer, läger och väder, och mitt i allt ligger huvudstaden. Världen byggs från ett frö, så
  samma frö ger samma värld.
- **Uppdrag:** byarnas uppdragsgivare har egna berättelser, och längre kedjor tar dig mellan byarna,
  till grannländerna och ända upp till kungen.
- **Grottor och bossar:** gruppgrottor med elitfiender och bossar, och mäktiga supereliter som strövar
  i världen.
- **Föremål och klasser:** föremålen finns i sex sällsyntheter, från grått till orange. Du är den
  klass som din utrustning säger: byt utrustning så byter du klass.
- **Ta dig fram:** spring, rid, kör, flyg mellan städerna, simma eller segla.
- **Upptäck:** utsiktsplatser, lyor, kapplöpningar och leder att hitta.
- **Dag och natt, väder och högtider** som ändrar hur världen ser ut.
- **Spela tillsammans:** öppna din värld för vänner, eller kör en egen server.

## Uppdateringar

**Spelet** kollar efter en ny version när det startar, visar vad som är nytt och frågar om du vill
uppdatera. Säger du ja laddas den ner och spelet startar om av sig självt. Inget installeras utan att du
säger ja.

**Dina inställningar, världar och karaktärer finns kvar efter en uppdatering**, både i spelet och på servern.
Bara programfilerna byts ut.

**Servern** visar sin version överst i fönstret, och rad 3 säger om det finns en nyare. Det finns två sätt
att uppdatera:

- **Automatiskt** (`auto_update=true` i `server.cfg`, på från början). Servern installerar en ny version när
  den startar, så fort ingen är inne, och när **någon med en nyare version av spelet försöker ansluta**. Då
  kollar servern direkt här på GitHub om det finns en ny version.
- **För hand**: skriv `uppdatera` (eller `update`) i serverns fönster och tryck Enter.

Så går en serveruppdatering till:

1. Den nya versionen laddas ner och kontrolleras medan alla spelar vidare.
2. Spelarna får veta att servern uppdateras om 30 sekunder.
3. När 15 sekunder är kvar kopplas alla ner, och allt sparas.
4. Filerna byts och servern startar igen av sig själv. Världen, karaktärerna, `server.cfg` och
   ändringar i `start_server.bat` rörs inte.

Den som kopplades ner, eller som försöker ansluta under tiden, behöver inte göra något: spelet väntar och
ansluter av sig självt när servern är tillbaka. I serverlistan står det att servern uppdateras, och vilken
version den kör. Kör servern sedan en nyare version än ditt spel säger spelet till att du också behöver
uppdatera.

Är ingen inne på servern uppdateras den direkt. Skriv `avbryt` (`cancel`) för att stoppa en uppdatering. Den
installeras då inte av sig själv igen förrän servern har startats om. Vill du aldrig att servern uppdaterar
sig själv sätter du `auto_update=false`, och med `check_updates=false` letar den inte alls efter nya
versioner. Starta alltid servern med `start_server.bat`, så stannar den i samma fönster efter uppdateringen.

Skriv `hjälp` (`help`) i serverns fönster för alla kommandon. Språket väljs med `language` i `server.cfg`.

## Release notes

### 0.1.3 – 2026-12-18
- Spelet och servern finns nu också för Linux, som ett alternativ. De uppdaterar sig själva på samma sätt som på Windows.
- Bryts anslutningen till en server försöker spelet ansluta igen av sig självt. Det gäller även om servern börjar uppdateras medan du laddar in i världen. Tidigare kunde du då hamna ensam i en tom värld.
- Mycket högre FPS. I våra tester (bärbar dator med RTX 5060, grafiknivå Låg) går spelet nu över 100 bilder per sekund i byarna, huvudstaden och ute i zonerna, och dessutom i full upplösning i stället för nedskalat. Det största lyftet syns i byar med många invånare och i strider med många fiender.
- Nytt val under Grafik: "Ritning i egen tråd". Då ritas bilden samtidigt som spelet räknar, vilket ofta ger 20–80 % fler bilder per sekund. Godot kallar läget experimentellt, så det är avstängt från början och gäller från nästa start. Kraschar spelet med valet på stängs det av automatiskt.
- Har man varit i huvudstaden och går tillbaka till startbyn tappade spelet en fjärdedel av sina bilder per sekund, eftersom staden fanns kvar i bakgrunden. Det är rättat.
- Gubben syns igen i karaktärsfönstret (I) och i porträttet uppe till vänster. Där syntes bara ögonen och manteln.
- Manteln försvann när kameran var mer än 18 meter bort och hackade när man rörde sig. Nu sitter den fast på axlarna och syns på samma avstånd som gubben.
- Båtturen hackar inte längre: skeppet och du på däck rör dig jämnt med kameran, även över 60 bilder per sekund.
- Varje ras har fått åtta egna besvärjelser med egna rörelser och effekter: till exempel kastar dvärgar krutdunkar, gnomer skjuter iväg sig själva ur en kanon, alver kallar ner stjärnfall, zombier slänger sin egen arm, drakfolket sprutar eld och varulvar ylar fram andevargar. De låses upp på nivå 2, 6, 12, 20, 28, 38, 50 och 64, kostar ingenting men har nedkylning, och fungerar i alla klasser. Använd dem med Ctrl + 1–8 eller genom att klicka.
- Gångarna i grottorna är mycket större: ungefär 70 % bredare och högre till taket.
- Rättat: rasbesvärjelser som flyttar dig (till exempel Skogsvandring, Rökpuff, Propellermössa och Drakvingar) kunde placera dig inne i berget i grottor eller inne i hus och klippor, så att allt blev mörkt och bilden hoppade. Nu stannar du före väggar och landar alltid på riktigt golv.
- Ny besvärjelsebok (P, eller boken i menyn till höger) som visar alla klassens förmågor och rasens besvärjelser med nivå, kostnad, nedkylning och beskrivning. Klicka på en ikon för att använda den.
- Rutorna i åtgärdsraden kan nu flyttas: dra en ruta till en annan för att byta plats, dra ut den ur raden för att ta bort den, eller dra en ikon från besvärjelseboken till valfri ruta. Ordningen sparas med karaktären, och "Återställ åtgärdsraden" i boken lägger tillbaka allt. Ett klick i raden verkställs nu när du släpper musknappen, så att en dragning inte råkar kasta något.
- Åtgärdsraden är ny: två rader i en utsmyckad ram med en stenvarg i varje ände. Rasens besvärjelser ligger i övre raden och klassens förmågor i den nedre. Erfarenhetsmätaren är en tunn lila rad mellan raderna, och den visar siffrorna när du håller musen över den. Kastmätaren ligger strax ovanför raden.
- Namn, titlar, livmätare och "!"/"?" ovanför figurerna blåses inte längre upp till jättetext när någon står nära kameran, och de krymper med avståndet som figurerna, så att byar och städer inte drunknar i text när man zoomar ut. "!" sitter alltid strax ovanför namnet och har inget stort sken längre. Vanliga bybor visar bara sitt namn (inte "<Bybo>"), och deras namn syns inom 25 meter.
- Värdshusvärden frågar först om byn ska bli ditt nya hem innan hemstenen flyttas dit.
- Nya fiender byggs lite i taget, så att flera läger inte bygger samtidigt och ger ryck när man springer.
- Den dynamiska upplösningen sänker bara bildkvaliteten när det faktiskt är grafikkortet som inte hinner med. Annars ritas bilden i full skärpa.

### 0.1.2 – 2026-12-17
- Servern missade nya versioner när den kollade direkt efter starten. Det är rättat.
- Spelet städar efter sig när det har uppdaterats, så att bara spelets egna filer ligger kvar i mappen.

### 0.1.0 – 2026-12-17
- Spelet kollar efter nya versioner när det startar. Finns det en ny version visas vad som är nytt, och du väljer själv om du vill uppdatera.
- Servern kan uppdatera sig själv: när den startar, när ingen är inne och när någon med en nyare version försöker ansluta. Spelarna varnas 30 sekunder i förväg och allt sparas. Det går att stänga av med auto_update=false i server.cfg.
- Medan servern uppdateras väntar spelet och ansluter av sig självt när den är tillbaka. Serverlistan visar att servern uppdateras och vilken version den kör.
- Nya kommandon på servern: uppdatera (update) installerar den senaste versionen och avbryt (cancel) stoppar uppdateringen.
- Serverfönstret visar versionen och om det finns en ny överst, och finns på svenska och engelska.
- Serverns inställningar i äldre server.cfg-filer lästes inte in. Nu gäller det som står i filen.
- Standardporten är nu 1414 för både spelet och servern. Kör du en egen server: öppna UDP 1414 och 1415 i routern. Har du anslutit till en server på den gamla porten behöver du ansluta på nytt med 1414.
- Alla fönster och texter syns nu oavsett upplösning och UI-storlek. Får ett fönster inte plats blir det mindre, och långa listor går att rulla.
- Inställningen för styrningen heter nu "Sväng med A och D".
- Simning: gubben simmar på riktigt, med crawl när den rör sig och vattentramp när den ligger still. Den simmar lite långsammare än den springer och lämnar ringar efter sig i vattnet.
- Inställningar: kryssrutorna syns och raderna står i linje. UI-storleken ändras först när du släpper reglaget. Nytt: muskänslighet och vänd musen upp/ner.
- Chatten visar texten medan du skriver.
- Karaktärsfönstret (I) blinkar inte längre.
- Flygmästaren har samma vingade häst bredvid sig som den du sedan flyger på.
- Byarna i lavazonerna står på jord och sten i stället för lava.
- Ljuset: natten och stormen märks fortfarande, men det blir aldrig kolsvart. Marken syns också när du flyger genom dimma och storm.
- Fiender på högre nivå är svårare: ju fler nivåer över dig de är, desto mindre skada gör du, desto oftare missar du och desto hårdare slår de.
- Uppdrag: leveranser stannar i zonen som passar din nivå. Nytt: ärenden till grannzonen. Du bär ett brev längs vägen till en by i grannlandet och kommer tillbaka med svaret, utan att behöva gå genom farligare trakter.
- Ny uppdragskedja för nivå 95 och uppåt: Kungens tre önskningar, med striden vid Skuggtornet, kapplöpningen på kungsvägen och Estrid i Startbyn.
- Ny handmålad stil på alla gubbar, monster, djur och riddjur, och naturen har fått samma stil som husen.
- Nya och omgjorda byggnader: hus, tavernor, väderkvarnar, slottsruiner, läger, lyktor, skyltar, staket och portaler längs vägarna. Byarna har olika storlek och form.
- Tydligare vägar med stenlagd mitt, och vägarna syns bättre på kartan.
- Livsvisningen kunde visa mer liv än max (till exempel 69 / 68). Det är rättat.
- Servern kunde krascha när den stängdes, och den tappade lite minne för varje djur som skapades. Båda felen är rättade.
