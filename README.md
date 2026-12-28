# ⚠️ ALPHA ⚠️

> [!CAUTION]
> ## This is an alpha, A LOT is missing, incorrect, unbalanced, etc. If you find anything you’d like to see changed, please let me know/just leave a comment here in the repo. I read everything.

# Woff

## ⬇ Ladda ner

### 🎮 [Ladda ner spelet (Woff 0.1.14, Windows)](https://github.com/phedberg/Woff-releases/releases/download/v0.1.14/Woff-0.1.14-windows.zip)

### 🖥️ [Ladda ner servern (Woff 0.1.14, Windows)](https://github.com/phedberg/Woff-releases/releases/download/v0.1.14/WoffServer-0.1.14-windows.zip)

Servern behövs bara om du vill ha en egen server som är igång hela tiden. Finns även för Linux:
[spelet](https://github.com/phedberg/Woff-releases/releases/download/v0.1.14/Woff-0.1.14-linux.zip) och
[servern](https://github.com/phedberg/Woff-releases/releases/download/v0.1.14/WoffServer-0.1.14-linux.zip)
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
3. Vid första starten skapas `server.cfg`. Där ändrar du världens namn och storlek, lösenord, port och annat. Skriv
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

### 0.1.14 – 2026-12-28
- Eliterna slår hårdare: de gör 25 % mer skada än förut, både ute i världen och i grottorna. Bossarna är som förut.
- Nybörjarzonen är inte lika lätt längre: på nivå 1–7 har fienderna 65 % av sitt liv och slår med 70 % av sin skada (förut hälften), och från nivå 16 är allt som vanligt (förut nivå 20). Erfarenheten som krävs per nivå är som förut.
- Fiender under din nivå blir inte lika ofarliga: de slår högst 25 % svagare än på din egen nivå (förut 40 %), och du gör högst 20 % mer skada mot dem (förut 30 %).
- Fiender långt under din nivå (grå) ger nu lite XP i stället för ingen alls, ungefär 2 % av vad de ger på sin egen nivå och minst 1 XP.
- Nya menyer i samma stil överallt: mörka paneler med guldkant, guldrubriker och röda huvudknappar.
- Startskärmen har en egen portal av sten med glödande runor, och genom den syns en solig sagostad med blå spiror. Runt om lyser en natthimmel med stjärnor. Världar och servrar listas till höger och Spela sitter längst ner i mitten. Menyn drar också mycket mindre kraft från grafikkortet än förut.
- När du ansluter till en server visas vad som händer och en Avbryt-knapp. Språk, helskärm, UI-skala och ljud går nu att ställa in redan på startskärmen.
- Slottet i startskärmens portal ser mer verkligt ut: murar av huggen sten med fogar, tinnar på murar och torn, blanka blå takpannor och korsvirkeshus. Sjön speglar slottet och krusar sig, solen kastar skuggor, och fönster, lyktor och guldspiror lyser med ett mjukt sken.
- Karaktärsskärmen: gubben står nu på golvet i stället för att sjunka ner med fötterna.
- Laddningsskärmen har samma stil, med en virvlande portal, ett tips och en förloppsindikator med guldram.
- Karaktärsvalet visar din gubbe i en liten scen från zonen där den är, och scenen byts när du väljer en annan gubbe. Listan med namn, nivå och zon står till höger och "Gå in i världen" i mitten längst ner.
- Nya gubbar skapas i en ljus hall: välj ras bland porträtten, klass bland ikonerna och kön, och anpassa sedan utseendet med pilknappar medan kameran glider fram till gubben. Ansiktsformen går nu också att välja.
- Enter, Esc och piltangenterna fungerar på start- och karaktärsskärmen.
- Esc-menyn i spelet är en smal panel med guldkant mitt i bilden och ligger nu ovanpå allt annat i gränssnittet. Esc går tillbaka ett steg i taget.
- Inställningarna ligger i ett större fönster med flikar till vänster och en kort förklaring vid varje inställning. Avbryt lägger tillbaka allt som det var när fönstret öppnades, även språket. Standard återställer den flik som är öppen.
- Tangenter och hjälp visas som en tabell med tangenten och vad den gör.

### 0.1.13 – 2026-12-28
- Åtta unika saker som det bara finns en av i hela världen. Var och en väcks på sitt eget sätt och slutar med en svår boss:
  - Skördeklockan i Åkermarken: ring i klockan, överlev tre vågor av fågelskrämmor och drängar och möt Kornkungen.
  - Draugkungens hög i De Odödas Land: öppna den förbannade kistan, håll ut i 75 sekunder medan de döda kryper upp ur marken, och möt Draugkungen Hamund.
  - Jättehornet i Trollbergen: blås i hornet, så kliver stenjätten Hrungner fram över bergen.
  - Nornornas källa i Dimheden: tänd Urds, Verdandis och Skulds stenar inom 30 sekunder för att väcka Ödesväktaren. Varje sten väcker sina egna vakter.
  - Fafners guldhög i Askvidderna: draken sover på guldet. Kommer du för nära, eller slår du till, vaknar han.
  - Skadis tron i Frostvidderna: sätt dig på tronen och håll ringen runt den i 75 sekunder. Står ingen i ringen går tiden bakåt. Sedan kommer Skadi själv.
  - Kungens sista slagfält i De Odödas Land: res den fallne kungens fana och möt Den döda kungen (se nedan).
  - Fenrisgrottan i Skärgården: en egen grotta på nivå 64 där Fenrisulven väntar längst in, med ulvbröder, skuggvandrare och troll i gångarna.
- Bossarna på de unika platserna tappar alltid minst ett av platsens egna föremål, ofta ett legendariskt, och flera episka. Ju fler ni är, desto tåligare blir bossen och desto fler fiender kommer. När en plats är besegrad får hela världen veta vem som gjorde det, och sedan sover platsen i sex timmar. Går alla därifrån mitt i striden somnar platsen om. Platserna syns som en stjärna på kartan när du har utforskat området.
- Tunnlarna smälter in i naturen: mynningarna är öppna (ingen stenvägg tvärs över ingången längre) och sitter i en bergvägg med en klippkant av mossiga block, stenblock, buskar och tuvor. Berget går som en rundad ås över tunneln, så att tunnelns väggar och tak aldrig sticker upp ur backen. Uppe på berget ovanför en tunnel går man nu på marken, även i branta sluttningar.
- I startbyn står fyndtavlan nu på andra sidan om anslagstavlan, så att Folkes stånd inte skymmer den. Flygmästarens vingade häst vilar på hans andra sida.
- Jämnare start: huvudstadens vanliga folk (stadsbor, vakter och de som går omkring) skapas först när man kommer nära dem. Hackandet i startbyn de första sekunderna efter start blev ungefär hälften så långt, och man ser lika mycket folk i staden som förut.
- Högre FPS vid vatten: speglingarna i vattnet ritas bara när vattnet syns i bild, och mer sällan när kameran står still. I byar och städer vid en sjö gav det 2–4 ms kortare bildrutor när vattnet inte syns.
- Mindre hack när nya personer och fiender dyker upp: det går ungefär en fjärdedel fortare att sätta ihop en gubbe, och gubbarna ser ut precis som förut.
- Högre FPS bland mycket folk i byar och städer: gubbarnas fötter och bäcken ritas nu ihop med resten av kroppen, och mantlar och tygpaneler som fladdrar kostar mindre att visa. Din egen gubbe letar också billigare efter saker att använda och kollar billigare om den har fastnat under marken. I huvudstaden blev bildrutorna ungefär 2,5 ms kortare i våra prov. Gubbarna ser ut precis som förut.
- Mattare ytor överallt: hus, gatsten, tak, tunnor och kärror, gubbarnas kläder, läder, hud och rustningar, snön, gräset och stenarna glänser inte längre som plast. Glas, metall och blöt mark har kvar lite glans.
- Lövträden behåller sina lummiga lövkronor längre bort, upp till 140 m på högsta grafikkvaliteten och kortare på de lägre. Förut blev de kala, kantiga bollar redan på 90 m håll.
- Världsträdets port syns på långt håll: zonens egna träd växer inte längre bland rötterna eller i gläntan framför porten.
- Dvärgarna är stabbigare: bredare bål, axlar och höfter, grövre hals, armar och ben, bredare benställning och ett lite större huvud. Det gäller både spelare och dvärgar i världen, med och utan rustning.
- Ny, mer naturlig grafik i världen:
  - Färgerna är mjukare och mer naturliga i stället för skrikigt mättade: mossgrönt, varmt solljus och svala, blågröna skuggor.
  - Gräset är tätare, med höga, tunna strån som har mörk botten och gyllene toppar när solen lyser igenom. Varje strå har sin egen ton.
  - Ängarna blommar i fläckar av prästkragar, smörblommor, vallmo, blåklint, lupiner och fingerborgsblommor. Blommorna lutar mot solen, så att de syns från sidan.
  - Buskarna består av stora, breda blad i en låg och bred form i stället för släta bollar, och ormbunkarna har fint delade blad.
  - Granar och tallar är täta, mörka och fylliga, även på avstånd. Lövträden har fylligare kronor, lönnarna är gröna och Ängarna har mindre höstfärger.
  - Jätteträden har rödbrun, räfflad bark i stället för en nästan svart stam med vridna strängar. Kronorna är lummiga lövmassor med trasiga kanter i stället för runda kuddar.
  - Mossa klättrar i fläckar upp på trädstammarnas skuggsida, mest nära roten.
  - Skogsbotten är mörk och mossgrön, och skogarna är lite disiga, så att stammarna längre bort bleknar. Mellan träden syns solstrålar hela dagen.
  - Även på dagen finns ett lätt dis på avstånd och lite dis i dalarna.
  - Sjöarna är klart turkosa vid stranden och djupt blågröna längre ut.
  - Vattenfall där marken stupar brant ner i sjöar och hav, med skum och dimma där vattnet slår ner.
  - Den nya grafiken är lite tyngre för grafikkortet, runt 4 % i våra prov. För att väga upp ritas gräset och blommorna billigare: på avstånd, där ett strå bara är en bildpunkt brett, visas färre men bredare strån.
- Byar och städer ser ut som gamla stenstäder:
  - Taken är mest av skiffer och fjällskiffer i gråmauve och skiffergrått, och husen är högre och smalare, oftast två eller tre våningar.
  - Gatlyktor står längs byarnas gator och lyser på kvällen.
  - Låga stenmurar med svarta järnstaket och en häck bakom står bland byarnas trästaket.
  - Träden i byarnas planteringar och i huvudstadens parker har mest höstlöv i rost, brandgult, guld och vinrött. I snön, öknen, djungeln och bland palmerna vid kusten är de gröna som förut.
  - Gatstenen är större, rundare och mörkare, med djupa fogar.
- Byborna har finare kläder: kantband i guld, kräm, silver eller vinrött på kragar, ärmslut, fållar och västar, linnehalsdukar och långa rockar med rullkrage, slag och knappar.
- Vakterna i byar och städer bär vapenrock i byns egen färg, med ett vapenmärke på bröstet (romb, kors, sparre eller stjärna) i guld eller kräm. Manteln och tygpanelerna har samma färg. Huvudstadens vakter bär kungligt blått med en guldstjärna.
- Nytt ljus och nya material:
  - Fönster, lyktor och eld glöder med mjuka glorior i skymningen och på natten.
  - Husens sten, trä, puts och tegel har djupare relief, och glansen skiljer sig mellan materialen: blank glas, metall och nött sten, matt puts och trä. Hörn och fogar har mjuka skuggor.
  - Kläder har veck, läder mjuka bulor och rustningar hamrade bucklor.
  - Solens skuggor är mjukare och tonar ut ju längre de är från det som skuggar.
  - Huden får en varm, röd ton där ljuset går över i skugga, och öron och fingrar lyser rött när solen står bakom.
- Speglingar i sjöar och hav: hus, träd, berg och himmel speglas i vattnet, krusat av vågorna. Speglingarna är bara igång nära vatten. De är på i grafikkvaliteterna Hög och Ultra, och du kan slå av eller på dem under Esc → Grafik → Effekter. Nära vatten kostar de en del FPS.
- Världens storlek går att ställa in, från halva dagens yta upp till elva gånger så stor (1000 % större). En egen server ställer in det bland sina inställningar, och när du skapar en egen värld i spelet väljer du storlek där. Zonerna blir större eller mindre, men byarna, städerna, lägren och grottorna är lika många: i en större värld är det längre mellan dem, med mer natur, fler fiender och fler platser utmed vägarna. Byter en server storlek på en värld som redan finns hamnar alla vid lägret i den zon de var i, och det de redan har utforskat på kartan följer med. Första gången en stor värld byggs kan det ta några minuter, och det står på laddningsskärmen.
- Skelettkrigare i De Odödas Land: resterna av en fallen här har rest sig ur leran, i rostiga hjälmar och ringbrynjor och urblekta vapenrockar i rött, blåsvart och senapsgult. Det finns svärdsmän med sköld, spjutbärare och bågskyttar som spänner sina långbågar och skjuter på håll. Skeletten har revben, ryggrad, bäcken, skallar med käke och tänder och svagt blå ögon. Elitkrigarna är riddare med tunnhjälm, lång brynja, trasig mantel och tvåhandssvärd.
- Gravvinge, en ny sällsynt varelse i De Odödas Land: en skelettdrake som dog för länge sedan men aldrig fick vila. Vingarna är trasiga och hålen syns mot himlen, torkad hud hänger i trasor över revbenen, och i bröstkorgen fladdrar en kall blå låga som flammar upp när den anfaller. När den är svårt skadad skriker den, och skelettkrigare reser sig ur leran. Den kan tappa två episka föremål: Gravvinges Skulderblad och Gravvinges Sista Tand.
- Kungens sista slagfält, en ny unik plats i De Odödas Land: en raserad borg med rasade murar, stormstegar och ett kärntorn med ett kallt sken i ett fönster. Framför den ligger ett fält av mörk, blöt lera med vattenfyllda hjulspår och fotspår, där svärd, spjut och pilar står kvar där de föll, bland sköldar, hjälmar, ben och söndertrasade fanor. Mitt på fältet ligger den fallne kungens fana. Res den, så klöser sig hans här upp ur leran, skelett efter skelett, i tre vågor. Sedan rider Den döda kungen ut genom borgporten på sitt hästskelett och kallar på fler. När han faller sjunker hans här tillbaka i leran. Han tappar alltid minst ett av platsens fyra egna föremål: Den Döda Kungens Klinga, Den Rostiga Kronan, Fanbärarens Tornsköld och Benhästens Sporrar.
- Bossarnas namn i "… har fallit!" och fiendernas stridsrop när de träffar dig visas nu på ditt språk.
- Slitna rustningar: Draugar och andra odöda bär mörkt, anlupet järn med stora rostfläckar, mest nertill, och små rostgropar. Vanligt stål är lite mörkare och har bara enstaka gropar, repor och smutsfläckar. Ringbrynjor har täta, små ringar i stället för stora prickar. Ben ser gamla ut: gulnade och fläckiga, med jord i skrymslena och fina sprickor på nära håll.
- De odödas krigare, som Draugarna, bär ringbrynjekragar över axlarna och sönderrivna mantlar med revor nerifrån. Eliterna och bossarna bland dem bär tunnhjälm med en taggig krona av mörkt guld, och ögonen glöder rött genom ögonspringan.
- Eliter och bossar springer nu ikapp dig när de jagar dig: det går inte längre att bara springa ifrån dem, och de hinner slå dig medan du flyr. De ger upp först när de har kommit långt från sin plats. Vill du komma undan får du bromsa dem, binda dem vid marken eller ta till en sprintförmåga eller ett riddjur.
- Grottgrupper (G eller den nya knappen med grottporten i ikonmenyn till höger): ställ dig i kön som tank, DPS eller helare till en eller flera grottor som passar din nivå. När servern har en hel grupp, en tank, tre DPS och en helare, räknar spelet ner några sekunder och teleporterar sedan in er tillsammans i samma grotta, även mitt i en flygresa.
  - Den som inte vill kan tacka nej under nedräkningen, och då står de andra kvar i kön med samma plats. Medan du köar syns en liten grottport vid minikartan som visar hur länge du har väntat.
  - Bara krigare kan köa som tank och bara helare som helare. Alla kan köa som DPS.
  - Ingen teleporteras förrän hela gruppen är redo. Är någon död väntar de andra, och rutan visar hur många som är redo, till exempel "4 av 5". Hoppar någon av, kopplar ner eller hinner inte bli redo inom två minuter blir det ingen grupp, och de som var redo står kvar i kön med samma plats.
  - Rollen följer utrustningen du bär. Byter du till utrustning som inte passar rollen medan du köar, tas du ur kön och får veta varför.
  - Grottgrupper kräver en server: öppna världen för vänner eller anslut till en server.
- Skarpare bild: på grafikkvaliteterna Hög och Ultra jämnas kanterna nu ut med MSAA 4× i stället för TAA, som gjorde bilden mjuk. Kanter, gatsten, puts, takfjäll och bark är knivskarpa även långt bort, och det kostar ungefär lika mycket som förut. Har du Hög eller Ultra med TAA får du den nya kantutjämningen automatiskt. Vill du ha TAA tillbaka väljer du det under Esc → Grafik → Effekter. Den dynamiska upplösningen sänker inte längre 3D-bilden under tre fjärdedelar av full upplösning, eftersom bilden blev grötig och disig vid hälften.
- Korparna som cirklar över fiendernas fästen har fått tillbaka vingarna och stjärten, och kråkmästarnas runristade spjut har fått tillbaka åsen mitt på bladet. De syntes inte förut.
- Spelet och servern behöver båda den här versionen för att kunna spela ihop.
- Saker man ska hitta i uppdrag (örter, kistor, fällor med flera) hamnar inte längre i träd, stenar eller branter. De ligger på öppen mark där man kan gå fram och ta dem.
- Uppdragssaker som svävande fiender tappar faller ner till marken i stället för att bli hängande i luften.
- Målramen visar inte längre 0 % liv på en fiende som fortfarande lever.
- Gubbarna har fått stora, vida mantlar som fladdrar när man springer, med ett broderat guldmärke på ryggen. Märket visar klassen, och vakterna bär sin bys färg och märke.
- Fler får mantel: redan ovanliga bröstplagg ger en, en del bybor bär en färgstark kappa, och fiendernas ledare syns på sin mantel.
- Starkare färger på kläder och rustningar, större axelskydd och lite kraftigare kroppar, så att gubbarna syns och känns igen på avstånd.
- Byar och städer i de flesta zoner har blivit ljusa och sagolika, med färgglada tegeltak, blanka blå tornhuvar, vitt korsvirke och en stor stenfontän med vattenbågar på torget.
- Huvudstaden har fått ljusa murar, blå spiror och blå banér och vimplar längs muren.
- Runt byarna växer nu blomsterängar, och slingrande jordstigar leder ut i landskapet. I de mörka zonerna (Mörka Skogen, De Odödas Land, Dimheden, Askvidderna och Frostvidderna) är städerna lika dystra som förut.
- Nya, ljusare besvärjelseeffekter: en lysande magisk cirkel med runor ritas fram i marken under den som kastar, syns tydligt även i stark sol och skärs inte av ojämn mark. Träffar gnistrar som stjärnor.
- Hugg lämnar breda ljusbågar, läkningen virvlar upp runt gubben utan att dölja den, och skyddande förmågor får en glödande sköld.
- Nivå upp ger en stor gyllene cirkel med ljusringar i marken i stället för en platt gul pelare. Nu ser även andra spelare när någon går upp i nivå, kastar eller hugger.
- Färjorna är nu stora fullriggade skepp med tre master, segel i flera våningar som buktar fyllda av vind, vimplar och flaggor, tydliga linor mot himlen och upplysta akterfönster. De ligger tungt i vattnet med vågor som slår mot skrovet.
- Havet har fått vågor som rör sig, skumkammar, en glittrande solväg och kölvatten bakom skeppen.
- Man ser mycket längre: kuster, öar och berg syns flera kilometer bort, och horisonten böjer sig mjukare.
- Klara dagar är klarare: tunnare dis, starkare sol och luftiga stackmoln.
- När man flyger lyser landskapet i skarpt, varmt guldljus med klar luft nära och dis bara i dalarna och långt bort. Skogen på avstånd är mörkare och grönare.
- Föremålens namn visas nu på ditt språk överallt: i chatten, i "[E] Plocka upp …", när du säljer och i meddelanden. Förut stod de flesta slumpade namn, som "Rostig dolk" eller "Härdad stridshammare av Björnen", kvar på svenska.
- "Du går in i …" visar nu zonens namn och nivå på ditt språk.

### 0.1.11 – 2026-12-24
- Servern klarar många fler spelare samtidigt. I våra prov höll den full takt (60 uppdateringar i sekunden) med 100 och 200 spelare, och 55–59 med 300 spelare.
- Servern sprider ut sitt arbete jämnt i stället för att göra mycket på en gång, så att spelet hackar mindre när många spelar. Fiender som tas bort, fiendernas val av mål och vilka fiender varje spelare ser sköts lite i taget. Har servern ändå för mycket att göra tänker fienderna lite mer sällan tills det lugnat sig. En enstaka lång stund, till exempel när någon loggar ut, räknas inte.
- Servern bygger fiendernas läger och städer ett i taget, det närmaste först, och tar bort dem lite i taget, så att spelet inte hackar till för alla när många spelare kommer till nya trakter samtidigt. När du närmar dig en fiendestad byggs den också i mindre bitar, så att det inte hackar till hos dig heller.
- Fienderna rör sig jämnare när ni spelar tillsammans: servern skickar deras lägen i jämn takt, och om nästa läge dröjer fortsätter fienden i samma fart i stället för att stanna upp.
- Fiender dyker upp på ungefär 145 meters håll och försvinner först när de kommit en bit längre bort, så att de inte blinkar fram och tillbaka vid gränsen.
- Andra spelare långt borta skickas inte längre till dig, bara de inom några hundra meter och dina gruppkamrater (som syns i gruppramarna och på kartan som förut). Det minskar nättrafiken mycket när många spelar.
- Högre FPS utan att grafiken har ändrats: i våra prov 8–14 % fler bilder i sekunden i byar, städer, ute i zonerna, i luften och i grottorna.
- Att räkna ut markens höjd tar ungefär 40 % kortare tid. Det ger högre FPS, världen byggs fortare runt dig när du rör dig, och servern blir klar med sin förberäkning av världen snabbare.
- Gubben i väskans fönster och föremålens bilder ritas inte längre när väskan är stängd, och meddelanden som tonat bort på skärmen göms helt i stället för att ritas osynliga.
- Skepp långt ute på havet kollas mer sällan. Skeppen nära dig seglar som förut.

### 0.1.10 – 2026-12-23
- Ny huvudberättelse, "Den svarta saven": kungens spejare Hedda Gråkappa möter dig i Startbyn och tar dig genom alla 15 zoner, från Ängarna ända ner till Rotdjupets Avgrund. Varje kapitel har tre steg i zonens byar och slutar med zonens grottboss. Hedda rider i förväg och väntar på dig där berättelsen fortsätter. På kartan och minikartan syns hon med ett orange utropstecken eller frågetecken, också i byar du inte har hittat än.
- Berättelsens steg är av många slag: samla det fienderna tappar, besegra fiender, bränn totempålar, tänd vårdkasar, bryt upp burar, öppna tunnor, leta upp en vilsen budbärare och följ henne hem, och besegra grottbossarna. Varje kapitel ger ett eget unikt föremål som passar din klass.
- Har du redan kommit långt när du träffar Hedda kan du följa med från den zon du är i, eller börja från början i Startbyn. Har du vuxit ifrån berättelsen erbjuder hon att hoppa fram, och är du för låg nivå säger hon vilken nivå du behöver.
- Byarna i varje zon har stigande nivå: den första byn du kommer till har zonens lägsta nivå, och byarna längre in blir svårare, så att du hela tiden rör dig framåt mot nästa zon.
- Fiender tappar uppdragssaker. I samlauppdrag ligger saken kvar på marken där fienden föll, under en gyllene ljusstråle med namnet ovanför, och du går fram och plockar upp den. Sakerna passar fienden: kultister tappar amuletter, bergstroll tånaglar och pirater guldmynt.
- Fienderna som ett uppdrag gäller syns oftare i uppdragsområdet och lite oftare i resten av zonen, också för dina vänner när ni spelar tillsammans.
- Ny balans för uppdragen: varje uppdragsgivare har tre uppdrag i stället för fyra, vanliga uppdrag ger mindre XP än förut (mest i början), och uppdrag som ligger flera nivåer under dig ger bara lite XP. Berättelsen ger mer XP än vanliga uppdrag. Följer du den är du lagom stark när du kommer till nästa zon, och gör du alla uppdrag på vägen hamnar du bara några nivåer över. Byarnas uppdrag ger lite mer koppar var, så att du totalt får lika mycket koppar från uppdragen som förut.
- Berättelsen och alla nya uppdragssaker finns på alla språk i spelet. Texten som dyker upp när du plockar upp en uppdragssak eller gör klart en del av ett uppdrag visar namnet på ditt språk, och långa uppdragstexter får inte längre en halvsvensk sista rad.
- Ett uppdrag på en anslagstavla kunde få samma titel som ett uppdrag hos en uppdragsgivare ute i världen. Nu har alla uppdrag egna titlar.
- Drakarna har fått en helt ny kropp. De går på bakbenen och vingarnas handleder, med fjällig hud, taggar längs ryggen och svansen, bakåtsvepta horn och glödande ögon. När de vrålar eller sprutar eld vecklar de ut vingarna och sömmarna på buken glöder, och elden kommer ur gapet och slår ner mot marken. De sveper med svansen, stampar så att marken skakar och faller med vingarna utbredda när de dör. Det gäller de vilda drakarna i Drakbranten, som nu är nästan svartröda, Urdraken Glödklo, Nidhögg Rotgnagaren och väktaren Azhur.
- All förflyttning går nu långsammare: att gå, springa, simma, rida och flyga sker i 65 % av den tidigare farten, både med och utan riddjur. Farten är densamma på alla nivåer. Tidsgränserna i tävlingarna och Elias fart i kapplöpningen är sänkta lika mycket. Flygresor med flygmästarna går lika fort som förut.
- Fallskada, som i WoW: faller du högre än ungefär 14 meter tar du skada som växer med höjden, och ett fall på ungefär 55 meter dödar även med fullt liv. Rustning hjälper inte. Vatten tar emot dig, och på en flygande mount eller under en flygresa faller du inte.
- Den som kör en egen server kan i serverns inställningsfil ställa in spelarnas fart i procent och slå av eller på fallskadan och välja hur känslig den är.
- Djur tappar inga pengar längre, som i WoW: vargar, björnar, rådjur och andra djur ger bara det de bär på (skinn, kött och liknande). Drakar tappar fortfarande guld.
- Grottornas ingångar ser olika ut och står aldrig fritt ute i världen: porten är huggen in i ett berg, en kulle eller en snöig fjällsida, eller sitter i en herrgård, ett gravkapell, en pyramid, en borg med ringmur och kärntorn, ett trappstegstempel eller stammen på världsträdet, beroende på grottan.
- Ljuspelaren över grottornas ingångar är svagare och syns bara när man kommer nära.
- Tab byter fiende även mitt i en strid, och du slåss då med den nya fienden. Fiender framför dig och fiender som slåss med dig väljs först, den närmaste först.
- Koordinater: under minikartan står det var du är, och på kartan (M) visas koordinaterna under muspekaren. En enhet är 10 meter.
- Fyndtavlor: i varje by, stad och i huvudstaden står en fyndtavla bredvid uppdragstavlan (en snedställd karttavla med röda nålar, kompassros och turkos skylt). Där kan du sätta upp en lapp med vad du har hittat och koordinaterna dit. Alla i världen läser samma lappar, du kan ta ner dina egna, och "Visa vägen" sätter en markering dit på kartan.
- Rättat ett fel i inställningsmenyn där reglaget för UI-skala gav felmeddelanden när man drog i det.
- Gubben går ner på knä för allt han plockar upp: örter och blommor, insekter och småfynd, stjärnkristaller, gömda kistor och skattkistor, grottkistor, när han gräver efter skatter, högtidernas gömda saker och uppdragens örter och kistor. Malm hackas och fisk fiskas fortfarande stående.
- Muspekaren skymmer inte längre texten: verktygstips för föremål, buffar, debuffar och knappar visas under handsken i stället för bakom den, och koordinaterna på kartan står ovanför pekaren.
- På kartan (M) ser du vilket uppdrag ett område hör till när du håller muspekaren över det: namnet, vad du ska göra och om det spåras. Klickar du på området (eller på ett gult ?) blir det uppdraget du spårar.
- Rökpelarna över fiendernas fästen är svagare och syns bara när man kommer nära (inom ungefär 450 meter).
- Nya ikoner för alla förmågor, rasbesvärjelser, vapen, buffar och debuffar: målade i dubbel upplösning med skuggning, mörk kontur, slagskugga och penseltextur, på en målad bakgrund i förmågans färg med en smal mässingsram. Symbolerna är större och tydligare, och eldbollens låga ser ut som en riktig låga.
- Katterna i knappradens ändar är utbytta mot två sittande lejon i förgylld brons med yvig man, som vaktar raden och tittar in mot den.
- Nybörjarzonen är mycket lättare: på nivå 1–7 har fienderna halva livet och slår hälften så hårt, och varje nivå kräver bara hälften så mycket erfarenhet. Sedan blir det svårare för varje nivå, och från nivå 20 är allt som förut.
- Vakterna i byar och städer hamnade ibland under marken. Nu står de alltid på marken. Detsamma gäller bybor och andra gubbar som föll genom marken medan världen laddades.
- Man kan dra in fiender i byar och städer. Fienderna ger inte längre upp vid bygränsen utan följer med in, och vakterna kommer springande och hjälper till. Vakterna ser fiender som jagar någon på upp till 65 meters håll. Dödar en vakt en fiende som du har slagit får du ändå erfarenhet, byte och uppdragskredit. Lägren saknar vakter och är fortfarande fristäder.
- Alla gubbar går att klicka på och markera. Handlare, uppdragsgivare, värdshusvärdar, flygmästare, hamnfolk, invånare och huvudstadens stadsbor får en grön ring och en målram med namn, titel och porträtt. Står man nära öppnas deras meny som förut. Vakter visar nu "Vakt" och sitt liv i målramen.
- Nytt legendariskt riddjur: Solmanen, kungens flygande lejon. Den som har utforskat hela världen får honom av Kung Aldemar III i Solborgens tronsal. Kungen har då ett gyllene utropstecken över huvudet. Solmanen har en väldig man, en guldkrona, kungens blå sadel och stora vita vingar som blir gyllene mot spetsarna, och han flyger lika fort som den legendariska flygande hästen.
- Världskartan (M) visar hur stor del av världen du har utforskat. Bara land räknas, inte hav och polaris. Kungen berättar också hur långt du har kommit när du hälsar på honom.
- Ny prestation: Världens kartläggare (100 poäng). Du får den när du har utforskat hela världen.
- Vildhästarna och gårdarnas hästar och kor har fått samma stil som stridshästen: formade kroppar med muskler, ledade ben med hovar och klövar, tjocka manar och svansar och många olika pälsar (bruna, svarta, skimlar, apelskimlar, skäckar, tigrerade, svart- och rödbrokiga kor, fjällkor med flera). De skrider, travar och galopperar, betar med mulen nere i gräset och tittar upp när du kommer. En arg vildhäst stegrar sig och slår med framhovarna, och när den faller viker sig benen och den lägger sig på sidan.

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
