# ⚠️ ALPHA ⚠️

> [!CAUTION]
> ## This is an alpha, A LOT is missing, incorrect, unbalanced, etc. If you find anything you’d like to see changed, please let me know/just leave a comment here in the repo. I read everything.

# Woff

## ⬇ Ladda ner

### 🎮 [Ladda ner spelet (Woff 0.1.9, Windows)](https://github.com/phedberg/Woff-releases/releases/download/v0.1.9/Woff-0.1.9-windows.zip)

### 🖥️ [Ladda ner servern (Woff 0.1.9, Windows)](https://github.com/phedberg/Woff-releases/releases/download/v0.1.9/WoffServer-0.1.9-windows.zip)

Servern behövs bara om du vill ha en egen server som är igång hela tiden. Finns även för Linux:
[spelet](https://github.com/phedberg/Woff-releases/releases/download/v0.1.9/Woff-0.1.9-linux.zip) och
[servern](https://github.com/phedberg/Woff-releases/releases/download/v0.1.9/WoffServer-0.1.9-linux.zip)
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

### 0.1.9 – 2026-12-22
- Bossar och andra fiender som tappar flera saker lägger allt i en hög under en gyllene ljuspelare med glitter. Högerklicka eller tryck E för att öppna bytesfönstret och klicka på det du vill ha. Med Shift + klick tar du allt på en gång, både i fönstret och direkt på högen.
- Din gubbe går ner på ett knä medan du plundrar och när du plockar upp något från marken.
- Det du får dyker upp som kort med föremålets bild och namn ovanför handlingsraden och tonar sedan bort.
- Frostkungens Gravkammare har fått ett blankt turkost isgolv med ljusa sprickor, mörka isväggar och ett kallt, klart ljus i alla salar och gångar. Fienderna syns tydligt mot isen.
- Golven i alla grottor är lite ljusare och blankare än väggarna, så att gubbarna syns bättre mot golvet.
- Fiender som slåss mot samma spelare sprider ut sig runt den i stället för att stå inuti varandra. Vargflockar och stråtrövare som cirklar runt dig byter håll i stället för att krocka.
- Fiender tittar på den de slåss mot, och en fiende som står och vaktar följer dig med blicken när du kommer nära – innan den anfaller. Bybor tittar upp när du går förbi.
- En fiende som får syn på dig stannar upp ett ögonblick och vänder sig mot dig innan den går till anfall. Resten av gruppen reagerar inte i exakt samma ögonblick.
- Fiender sätter fart och bromsar mjukt i stället för att rusa iväg och tvärstanna. Stora fiender och bossar svänger långsammare, så att man hinner ta sig runt dem.
- Fiender, monster och djur tar små steg när de vänder sig på stället i stället för att snurra runt på fötterna.
- Monstrens och djurens ben hoppar inte längre till ett annat läge när de ändrar fart. Monster lutar sig framåt när de sätter fart och in i svängarna.
- Illa skadade fiender haltar och hänger med huvudet.
- Kvinnor går med ett eget, smalare steg.
- Natten är ljusare och lättare att se i: starkare och mindre blått månljus, och ett svagt ljus runt dig så att gubbar och fiender nära dig inte blir svarta siluetter. Det känns fortfarande som natt, med stjärnor, månsken och tända fönster.
- Dimma och dis ute i världen finns bara tidigt på morgonen (ungefär 04–09). Resten av dygnet är luften klar och man ser långt, även när vädret är dimmigt. Vill man ha dimma hela dygnet finns en ny inställning under Grafik: Dimma, från 0 till 100 % av hur tjock den var förut (30 % är lagom).
- Legendariska set: varje klass har tolv egna set med sju delar var (vapen, huvud, axlar, bröst, ben, fötter och en pryl). Med 3, 5 och 7 delar av samma set på dig får du en bonus som passar klassen, till exempel mer rustning och liv för krigare, kortare nedkylning för magiker, livsstöld för häxmästare, mer läkning för helare, kritiska träffar för smygare och mer skada med pilbåge för jägare. Två set finns på nivå 20–35, tre på nivå 40–60, tre på nivå 80 och fyra på nivå 100. Det sista av dem, Evighetsseten, är det mäktigaste i världen.
- Setdelarna droppar bara från bestämda bossar: grottbossar, stadsbossar och supereliter. Chansen är liten, så man får grinda: ungefär 12 % per bossdöd på nivå 20–35, 8 % på 40–60, 5 % på 80, 3 % på 100 och 1 % för Evighetsseten. Oftast hör delen till den klass du spelar, ibland till en annan.
- Verktygstipset på en setdel visar setets namn, hur många delar du har på dig, alla tre bonusarna (de du har fått lyser grönt) och vilka bossar som tappar setet.
- Två nya grottor på nivå 100 i Världsträdets zon: Rotdjupets Avgrund, där draken Nidhögg gnager på världsträdets rötter, och Stjärnsmedjan, där Mästersmeden Brokk smider stjärnor. De syns på kartan när du har varit nära, och var och en har en egen prestation.
- Grottorna är lättare att se i: ingen dimma eller dis alls, ett neutralt ljus som visar formerna på väggar, golv och tak, och gubbar och fiender som behåller sina egna färger i stället för att smälta in i grottans ton. Lava, glödande sprickor, myzel och kristaller lyser bara här och där och bländar mindre.
- Ny inställning under Grafik: Renderavstånd (Kort, Medel, Lång, Mycket lång, Extrem). Längre sikt kostar FPS. Lång är som förut.

### 0.1.8 – 2026-12-21
- Bossarna slåss med nya krafter: de rusar mot dig, sveper med svansen eller vapnet, sprutar eld, frost, gift eller skugga och slår i marken så att skalvvågor rullar ut. Varje kraft varnas med en ring eller linje på marken, så att du hinner flytta dig.
- Bossar och elitfiender kan inte längre luras från en platå eller en trappa. Kommer de inte fram tar de ett jättesprång upp till dig.
- Elitfienderna har fått en egen specialattack var.
- Gubbarna springer mer verklighetstroget, med rörelser inspelade från riktiga människor. Krigare springer med sköld och svärd, jägare springer framåtlutade, zombier hasar fram, och alla andra springer på vanligt sätt.
- Den som dricker något står nu och dricker ur en mugg, både spelaren och stadsborna.
- Peter Larsson sitter på bryggkanten och dricker öl ur flaskan medan han metar.
- Ett nytt och mer verklighetstroget fall när man dör: man ragglar, sjunker ner på knä och faller framstupa.
- Mage och warlock dör på sitt eget sätt: de ragglar till och faller baklänges.
- Fiender dör åt det håll slaget kommer ifrån: de faller baklänges, framstupa, sjunker ner på knä eller faller åt sidan. Fiender med sköld, med pilbåge och de som kastar besvärjelser har egna fall, och zombier segnar ihop på sitt eget sätt.
- Gubbarna går också mer verklighetstroget, med längre steg, häl före tå och armar som svänger med. Det gäller spelare, stadsbor och fiender. Sköldbärare går med skölden framför sig, zombier hasar fram med armarna utsträckta, dvärgar och gnomer trampar på och varulvar och drakfolk går brett och tungt.
- Ögonen syns ordentligt nu, med färgad iris och pupill. Förut såg de ut som vita kulor.
- Hår och hud är mattare och huden har fått målade färgskiftningar, så att ansiktena inte ser ut som plast.
- Nya kläder på gubbarna: tunikan vidgar sig i en kjol med veck och mörk fållkant under bältet, skjortan har en krage med snörning, och ärmarna slutar i en manschett eller är uppkavlade med lindade underarmar. Bältena har fått stora spännen med en hängande remände.
- Många bybor går i höga stövlar med nedvikt krage. Huvorna ligger mjukt nerfällda i nacken.
- Jägare bär ett koger med pilar på ryggen, och smygare ett skärp i en dov färg med en lång hängande ände.
- Tunikor, förkläden och rockar har jämna fållar i stället för trasiga fransar, och lädervästar har inte längre ljusa fläckar där skjortan stack igenom.
- Gubbarna ser mindre ut som muskelberg: smalare axlar och armar, och färre jättebreda bybor.
- Skäggen består av mjuka tovor som hänger ner mot hakan, och mustascherna hänger ner förbi mungiporna i stället för att stå rakt ut.
- Den som står med armarna i kors håller nu armarna framför bröstet. Förut försvann underarmarna in i kroppen.
- Laddningsskärmen visar hur många procent som är klara av steget som laddas just nu.
- Kvinnor ser mer kvinnliga ut: mjukare och kortare haka, mindre näsa, välvda ögonbryn och en mörk fransrad över ögonen, smalare hals, armar, händer och axlar och en smal midja. De flesta har långt hår, flätor, knut eller hästsvans, och många bybor bär klänningar som går ner till anklarna.
- Lädervästar och remmar följer kvinnornas form, så att skjortan inte längre sticker ut som en mörk fläck på bröstet.

### 0.1.7 – 2026-12-21
- Hela spelet finns nu på engelska, finska, norska, danska, franska och tyska: menyer, uppdrag, samtal med alla som bor i världen, föremål, besvärjelser, högtider, väder och platser. Byt språk i inställningarna.
- Butikerna i husen får rätt namn på varje språk, till exempel "Bengt's Bakery" på engelska.
- En server tar nu 32 spelare som standard (förut 16). Den som kör en egen server kan höja gränsen i serverns inställningar så högt datorn och uppkopplingen orkar.
- Servern orkar många fler spelare samtidigt. Vi har provat med hundra spelare på en vanlig dator. Fiender som ingen spelare är nära vilar tills någon kommer, servern räknar inte längre ut grafik som ingen ser, och spelarnas lägen skickas samlade i stället för ett och ett.
- Fiender som servern tar bort, till exempel kistvakter när alla gått därifrån, försvinner nu också hos spelarna. Förut kunde de bli kvar och stå stilla.

### 0.1.6 – 2026-12-20
- Nivån betyder nu lika mycket på servrar som när man spelar själv. Förut gällde skillnaden i nivå bara utan server, så på en server kunde en nivå 40 besegra en nivå 55 utan problem. Nu gör du bara en bråkdel av skadan mot fiender långt över din nivå, missar ofta och tar mycket mer skada.
- Fiender under din nivå är lite lättare: du gör upp till 30 % mer skada mot dem och tar upp till 40 % mindre skada. Det märks när man går upp i nivå.
- Fönsterläget har nu ram och titelrad, så att man kan flytta spelet till en annan skärm. Byter man sedan till helskärm blir det på den skärm spelet ligger på, och spelet startar på samma skärm nästa gång.
- Vargarna har fått en ny form: större huvud, kraftig nacke med en lurvig krage, djup bröstkorg, smal midja och en yvig svans. De flesta är grå eller mörkgrå. Vita vargar och vita björnar finns kvar men är ovanliga.
- Fiender i dräkt, till exempel stråtrövare, är inte längre enfärgade från topp till tå: byxorna är mörkare, skorna är mörkt läder och huvan har en egen färg.
- Läder och hud är mattare och ser målade ut, inte lackade.
- Högre FPS utan att grafiken har ändrats, mest i huvudstaden, i byarna och där det går flockar av djur: figurer som står still eller syns på håll kostar mindre, djur och smådjur ritas i färre delar, och några små hack var fjärde sekund i byarna är borta.
- Huvudstaden har fått ett auktionshus där spelarna köper och säljer föremål av varandra. Gå in och prata med en auktionär: sök bland allt som ligger ute (efter namn, sort, sällsynthet och bara det du kan använda), lägg ut något ur väskan för ett pris du väljer i 12, 24 eller 48 timmar, och ta tillbaka det du ångrar. Pengar för det du sålt, det du köpt och det som inte såldes hämtar du hos auktionären. Auktionshuset tar 5 % när något säljs. Är du inloggad får du veta direkt när något har sålts. Handlare runt om i riket lägger också ut varor och köper det spelarna säljer till rimliga priser, så det händer något även när få spelar. På en server är auktionshuset gemensamt för alla.
- Alla hus i huvudstaden och i byarna går nu att gå in i: ställ dig vid dörren och tryck E. Inne finns möblerade rum med eldstad, lampor, hyllor, tunnor och fönster, och oftast någon som bor där. Familjernas hem, värdshus med stamgäster, rådhuset, bankvalvet (där du når din kista) och gillehuset ser alla olika ut.
- Många hus i huvudstaden är butiker med en handlare bakom disken: alkemister och örtkvinnor, bagare, slaktare, bryggare, kryddkrämare, smeder och skräddare. Krögarna på värdshusen säljer mat och dryck.
- Nya drycker hos alkemisterna och örtkvinnorna: läkedrycker i tre storlekar och manadrycker i två. De verkar direkt men delar en nedkylning på en minut.
- Nya elixir som höjer en egenskap i en timme: Björnkraftens elixir (styrka), Lodjurets elixir (smidighet), Ekhjärtats elixir (uthållighet), Ugglans elixir (intellekt) och Fyrklöverns elixir (tur). Ju högre nivå elixiret har, desto mer ger det.
- Man kan inte rida eller bli kråka inomhus. Loggar man ut inne i ett hus börjar man utanför dörren nästa gång.

### 0.1.5 – 2026-12-19
- All text och alla kanter i menyer och rutor är nu knivskarpa. Har du valt en annan upplösning än skärmens egen gäller den bara 3D-bilden, så spelet går lika snabbt som förut men texten blir inte längre suddig.
- Servern sparar nu allt i sin egen mapp: inställningarna, världarna och karaktärerna som förut, och nu även cacheminnena (i mappen "data" bredvid serverprogrammet). Hela servern kan flyttas genom att man flyttar mappen. Gamla cacheminnen i användarmappen byggs om automatiskt första gången.
- Spelarens ram med ansiktsbilden kostar mycket mindre, vilket ger högre FPS överallt.

### 0.1.4 – 2026-12-19
- Alla dungeons är inte längre grottor. Fyra av dem ligger nu under öppen himmel, var och en med egen himmel, egen sol och egen stämning:
  - Grodkungens Träsk är en dimmig sumpmark med vattenhål, sumpcypresser, vass, näckrosor och irrbloss.
  - Glödfjällets Drakborg är en borg under en blodröd skymningshimmel, med höga murar och tinnar, runda torn med glödande fönster, fanor, eldfat och drakben på borggårdarna. En vulkan syns på håll.
  - Dimmans Hjärta är en rad flytande öar högt uppe i himlen, förbundna med smala stenstigar, med svävande stenar och moln runt omkring. Faller du över kanten bär vinden dig tillbaka.
  - Apgudens Tempel är rasade ruiner i djungeln, med jätteträd, palmer, lianer över murarna och kullfallna kolonner.
  - Sjunkna Skeppet är en skärgård av klippöar i ett turkost hav, med palmer, vrak som ligger på sidan vid stränderna, drivved och bryggor. Faller du i vattnet sköljer vågorna upp dig på stranden igen.
  - Varulvslyan är en skogsglänta i månsken, med höga granar, en stencirkel kring en lägereld, lysande svampar och eldflugor.
- Ingångarna till de öppna dungeonsen ser inte längre ut som gruvor. Träsket har sumpträd, gölar och hängande mossa, borgen har torn, tinnar och fanor, ruinerna har djungelträd, lianer och kullfallna kolonner, himmelsöarna står bland moln och svävande stenar, skärgården har palmer, sand, ett ankare och last på kajen, och skogsgläntan har höga granar, lysande svampar och en vedtrave.
- Ingångarna och skylten uppe till höger säger nu vad det är för slags dungeon (grotta, träsk, borg, ruiner, himmelsöar, skärgård eller skogsglänta).
- Stridshästen rör sig mer levande: den rullar lite från sida till sida i galoppen, lutar in i svängarna och låter halsen och huvudet gå först. Ryttaren lutar med i svängen och fjädrar i sadeln i stället för att studsa lika mycket som hästen.
- Knappen "Spara nu" i menyn är borttagen. Spelet sparar allt av sig självt: med jämna mellanrum, när du byter karaktär, när du byter till ett annat fönster och när du avslutar eller stänger spelet.
- Ljuset ute i världen är mjukare och mer målat: skuggorna tar färg av området du är i (blågrönt i skogen, lila i snön, varmt i öknen) i stället för att lysa starkt blå på sand och snö.
- Färjorna man reser med är dubbelt så stora och går att gå in i: landgången leder in genom en port i skrovet till däcket under, med en salong med långbord, hängmattor och kanoner, en korridor med hytter och ett lastrum. Trappor leder upp till däck, till kaptenshytten och mässen i aktern och till kabyssen i fören, och ratten står uppe på akterkastellet.
- Ny skademätare (DPS) nere till höger. Den visar hur mycket skada du gör per sekund och sammanlagt, både i den pågående striden och totalt. I en grupp får varje gruppkamrat en egen stapel i sin klassfärg, och längst ner står hela gruppens skada. Klicka på din egen rad för att se hur mycket varje förmåga gör. Klicka på rubriken för att växla mellan striden och totalen, och på pilen för att nollställa. Mätaren räknar samma tal som skadesiffrorna över fienderna. Tryck U eller använd den nya knappen i ikonmenyn till höger för att visa eller dölja den. Det går också under Esc → Ljud & UI.
- Figurerna är billigare att rita: alla småbitar på en gubbe eller ett monster (remmar, spännen, rustningsplåtar, horn, taggar) ritas nu som en enda del som böjer sig med kroppen, i stället för ett trettiotal delar var. Det ger fler bilder per sekund där många figurer syns samtidigt, till exempel i strider med många fiender och i byar med många invånare. Monstren har dessutom fått enklare former på håll, och deras rundade delar är byggda av färre hörn. Sammanlagt ritas figurerna med mindre än hälften så många hörn som förut. Utseendet är detsamma.
- Grottbossarnas glöd, ljuskanten som visar en figurs nivå och frost- och brandglöden försvann när figuren blinkade till av en träff. Nu kommer de tillbaka när blinket slocknat. Frostglöden syns också när den kommer i samma ögonblick som träffen.
- Grottorna har fått var sin stämning: mörkare, med en tydlig färgton per grotta och ljus som kommer från lava, kristaller, sprickor och lyktor. Lavagrottorna har glödande sprickor i golvet, isgraven är kall och blålila, kristallvalvet blåsvart. Eldfaten bländar inte längre, och taggiga klipptänder hänger längs takkanterna.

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
- Striderna känns mer: skadan, siffran och blodet kommer nu när vapnet faktiskt träffar i svingen i stället för när du börjar svinga. Fienden blinkar till vid varje träff, träffen fryser bilden en kort stund, siffrorna studsar upp, och fiendens livmätare visar en ljus bit för skadan du just gjorde som sedan rinner ner.
- Rättat: när du spelar på en server sjunker fiendens livmätare nu direkt när du träffar, i stället för en stund senare.
- Varje vapensort låter olika när den träffar: svärd och sablar klingar, dolkar sticker, yxor knakar, klubbor och hammare dunsar tungt, stavar knackar och knytnävar smäller. Dödsslaget har ett eget, djupare ljud och fryser bilden lite längre. Förmågor du använder på nära håll känns nu som vapenslagen.
- När du själv blir träffad blinkar gubben rött och en röd kant sveper in från skärmens kanter, starkare ju hårdare slaget var. Under en fjärdedel liv pulserar kanten och du hör hjärtat slå, snabbare ju närmare döden du är.
- Fienderna tar emot slagen tydligare: ju större del av livet ett slag tar, desto mer viker de sig och desto längre tar det innan de rätar på sig. Dödsslaget hålls kvar ett ögonblick innan fienden faller, och kroppen glider en bit av slagets kraft (aldrig in i väggar).
- Gubbarna rör sig mjukare och mer levande: armbågarna är lätt böjda när man går och nästan i rät vinkel när man springer, armarna släpar lite efter benen, och hälen sparkas upp bakom i språnget. Stegen hackar inte längre när man ökar eller minskar farten.
- Varje ras har sin egen gång: dvärgar och gnomer tar många korta, snabba steg (gnomerna studsar), alver går raka och lätta med långa kliv, zombier haltar på ett stelt ben med en arm som hänger och huvudet på sned, drakfolket och varulvarna går tunga och breda.
- Även när de står still skiljer sig raserna: dvärgar, drakfolk och varulvar står bredbent, varulvar och drakfolk andas tungt och djupt, gnomer andas snabbt och vippar på tårna, alver står lugna, och zombier gungar sakta och rycker till med huvudet ibland.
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
