###Iteration 0, Vecka 14  
* Måndag  
Ikväll satt jag 2h och 45 minuter i programmet Unity. Kände lite på det, lärde mig lite miljömässigt och gjorde en tutorial på Unitys hemsida (http://unity3d.com/learn/tutorials/projects/roll-a-ball). Det mesta flöt på bra förutom att jag stötte på ett problem då min kollidering inte funkade, men det var för att jag hade missat en inställning på objekten.  

* Onsdag  
Idag har jag färdigställt min vision genom att lägga till konkurrerande/liknande system. De andra punkterna (baskrav och slutanvändare) har jag lagt in sen tidigare.  
Jag har också påbörjat kravspecifikationen.  
Dessa två grejer har tagit mig cirka 1h och 30 minuter, där färdigställningen tog cirka 30 minuter medans kravspecifikationen tog lite mer än 1h.

* Torsdag  
Idag har jag suttit och gjort en annan tutorial av unity, den tutorial som är grundsten vad det gäller lärande till mitt projekt (http://unity3d.com/learn/tutorials/projects/space-shooter).
Detta flöt på bra då jag kunde lite nu sedan tidigare tutorial men det tog ändå 5h att genomföra denna övning. Trots tiden kände jag aldrig att jag ville sluta utan jag tyckte det var kul helt igenom.  

* Söndag  
Idag har jag skrivit tidsrapport och iterationsplan för nästa vecka. Jag har även påbörjat en 2D-modell av mitt egna skepp till spelet. Allt detta tog mig cirka 2.5h, varav modellen satt jag med i en cirka en timme.

---

###Iteration 1, Vecka 15  
* Måndag  
Idag har vi haft handledarmöte i gruppen. Där gick vi igenom vad vi gjorde förra veckan och vad som skulle hända denna veckan. Denna veckan ska vi göra tester av olika slag.  

* Torsdag  
Idag har jag skrivit en simpel testspecifikation för att testa två krav. Kraven är att styra skeppet samt att avfyra projektiler. För att testa detta ska jag låta en annan person än mig testa min applikation.  

* Fredag  
Idag har jag skrivit min testrapport efter att låtit min rumskamrat testa min applikation. Testen gick bra och det var inga svårigheter med att styra eller att skjuta. Det som kan tänkas på är att ha en instruktion i början av spelet i senare versioner, där det står hur man styr och vilken knapp som man skjuter med.
Jag fick också mail idag om att vi bör kunna skapa en virtuell maskin med windows 8 på för att installera unity i skolan. Detta har jag testat enligt de instruktioner jag fått och det verkar funka som det ska. Jag märkte dock när jag drog ner projektet från github att det var en äldre version vilket betyder att jag glömt pusha upp det nya från min egna dator. Detta ska jag göra under helgen så att jag kan sitta med unity i skolan på söndag och under nästa vecka.  

* Lördag  
Idag har jag suttit i skolan och gjort om projektet i unity så det använder sig av till exempel kroppar i 2D (rigidbody2D) och 2D colliders istället för 3D kroppar och colliders. Anledningen att jag hade 3D från början var först och främst för att jag hade inte bestämt mig om jag skulle modellera egna 3D modeller och göra spelet i en sorts 2.5D miljö. Jag bestämde mig dock tillslut för att göra allt helt i 2D med egna ritade objekt gjorda i program som till exempel Adobe Illustrator. En annan anledning var också att tutorials från unity har bara gått igenom hur man kodar och gör objekt i unity och annat i 3D. Då gjorde jag också mitt med 3D först för att lättare kunna "få hjälp" om jag skulle fastna. 

* Söndag  
Har idag skrivit en ny iterationsplan och gjort en tidsrapport för den gånga veckan.

---

###Iteration 2, Vecka 16

* Måndag  
Ikväll har jag fixat en bug jag hade med kameran. Kameran ville bara visa halva rutan viket störde mig något oehört. Tillslut hittade jag en inställning som var inställd på 0.5 på x axeln vilket gjorde att bara halva rutan användes.  

* Tisdag  
Idag har jag lagt till temporära explosioner när objekt kolliderar. Detta ger spelet en mer levande känsla och ett mer profisionellt gränssnitt. Dessa explosioner är dock lånade från internet och jag planerar i framtiden att byta ut det mot egna, självskapade explosions sprites. För att lära mig hur man gör explosioner så kollade jag på denna sidan: http://blogs.msdn.com/b/stevemaier/archive/2014/08/12/unity-2d-sprites-and-animation.aspx 

* Onsdag  
Idag har jag suttit i illustrator och gjort ett nytt fiendeskepp. Detta tog mig 3 timmar och den ligger nu som en prefab med en kropp och collider i projektet.

* Torsdag  
Idag har jag gjort så att de mindre fienderna kräver två träffar och det större fiendet 6 träffar för att förstöras. Detta var först lite krångligt då jag inte hade koll riktigt vart eller hur jag skulle skriva koden men det löste jag tillslut. Satt totalt 5.5h med detta.

* Fredag  
Idag satt jag tre timmar och fixade en poängräknare samt spawnen till när det andra fiendet ska dyka upp.

---


###Iteration 3, Vecka 17  

* Tisdag  
Idag har jag skrivit kod så att det större fiendeskeppet rör på sig i sidoled. När det nuddar kanterna av spelplanen så byter skeppet håll. Jag har också fixat så att spawnen ser bättre ut. Skeppet åker nu sakta in tills det är vid ett visst "y-värde". Då stannar den där och börjar åka i sidoled. Det sista jag gjorde för dagen var att rita en röd laser i illustrator som ska användas till det större skeppet när det skjuter. Allt som allt tog det mig 4 timmar.  

* Onsdag  
Idag har jag lagt in den röda lasern och kodat så att fiendeskeppet skjuter lasern en gång i sekunden. Detta är dock temporärt värde tills jag bestämt mig för hur snabbt skeppet ska skjuta. Just nu går bara lasern rakt ner från skeppets position. Det jag ska fixa senare i veckan är att få lasern att alltid avfyras mot spelaren, oavsett vart dennes position är. Jag har suttit med projektet i 3.5 h idag.  

* Fredag
Idag har jag försökt att få rotationen på lasern att bli rätt, dvs få fiendens laser att åka mot spelarens position oavsett vart spelaren befinner sig på spelplanen. Jag lyckades med något av en rotation med hjälp av Jonas men den blev helt fel. Jag testade också andra varianter jag hittat på olika forum och fastän jag implementerar kod enligt förklaringarna på dessa forum får jag det inte att funka som jag vill. Detta blir en bug fix jag får fixa nästa vecka. Jag satt och pillade med detta i 3 h.

---

###Iteration 4, Vecka 18  

* Måndag  
Idag har vi haft handledarmöte där vi diskuterade om föregående iteration och vad som ska hända denna veckan.
Efter mötet satte jag mig direkt i datorsalen och började fila på min bugg med lasern. Efter många svordomar så lyckades jag tillslut få rotationen rätt. När väl den var klar fick jag en ny bugg som gjorde att fienderna inte kunde åka i sidled utan stod på stället och skakade. Det visade sig att jag hade råkat flytta ner en rad kod från start funktionen till update funktionen. Detta gjorde att fienderna försökte få en ny hastighet 60 gånger i sekunden. Att lösa allt tog mig 3.5 h.  
Efter detta satt jag nästan 4 h med att fixa en ny bakgrund för att få bort den skarpa kanten som fanns på den förra, i och med att bakgrunden "scrollar". Den nya är mer intressant och passar bättre in tycker jag.  

* Tisdag  
Idag har jag suttit och försökt få in ljud till lasrarna och fiendeexplosionen. Jag hittade gratis ljud på 2 olika sidor och tog sedan dessa ljud och redigerade lite i "Audacity", ett ljudredigerarprogram som är gratis. Tillslut fick jag någorlunda önskad effekt på ljuden. Det enda som jag inte är helt nöjd med är att det ligger en liten delay på ljuden. Detta får jag kolla vidare i om hur man löser. Ljuden tog mig 3 h att fixa.

---

###Iteration 5, Vecka 19  

* Måndag  
Har idag varit på möte vid åttatiden i morse. Efter mötet satte jag mig i datorsalen och gjorde en ny skeppmodell som jag ska använda som ett fiende. Jag hann även få in skeppet i unity som en prefab och fått den att röra sig i ett mönster. Jag har suttit och brottats med hur skotten ska skjutas från detta skeppet och har försökt få så att det skjuter i salvor utan att lyckas. Just nu skjuter skeppet bara en gång var tredje sekund men detta ska ändras senare. Jag har även lagt in en temporär startskärm som väntar på spelarens input innan spelet startas. Det är också hit spelaren flyttas om man trycker 'R', för restart. Totalt har jag suttit 7 h idag!  

* Onsdag  
Idag har jag finslipat på när och hur fienden ska spawna. Jag har fått in så att de vanliga första fienderna spawnar i vågor, 10 stycken åt gången. till detta har jag gjort en räknare som räknar antalet vågor och med hjälp av denna räknare kökr jag modulus på när de andra fienderna ska spawna. Det andra fiendet spawnar varannan våg medans det tredje som jag skapade i måndags spawnar var fjärde våg. Satt i 2 timmar och 10 minuter idag.  

* Torsdag  
Idag har jag märkt en bugg med mitt tredje fiende, mönstret det åker i är fel. Skeppet studsar mot vissa väggar på ett orimligt sätt.Jag satt testade och försökte fixa i flera timmar utan att få det funka hundraprocentigt. Denna buggen ska jag försöka få bikt på senare i veckan, annars skjuts den upp till nästa iteration som hög prio för det känns som jag vill få den klar innan jag gå vidare. Jag gav tillslut upp med att försöka fixa buggen för dagen och gjorde istället en startmeny som jag är rätt nöjd med. Just nu kan man bara starta spelet ifrån den men senare ska det även gå att stänga av ljud och musik. Utöver detta fixade jag också så det går att pausa med Esc. Satt idag 4h 20min.

* Fredag  
Idag har jag lyckats fixa buggen med det tredje fiendet. Skeppet studsar nu i ett korrekt mönster. Problemet var att jag använde fel variabel i if-satserna. Jag använde speed.x och speed.y istället för velocity på dess rigibody. Utöver buggfixen så gjorde jag en pausmeny. Menyn kommer upp när man trycker esc och spelet pausas.
Total tid jag lagt på projektet idag är 4 timmar.

---

###Iteration 6, Vecka 20  

* Måndag  
Idag efter mötet så satte jag mig direkt efter kaffet och började slipa på menyerna och fixa så att musiken var kvar öven över "game over" screenen, vilket jag också skapade idag. Från game over screenen kan man välja att starta om eller gå till startmenyn. Satt idag 5 timmar och 40 minuter.

* Tisdag  
Satt idag 4 timmar och försökte få mute funktionerna att funka. Musiken var ganska lätt men när det kom till ljuden blev det lite svårare i och med att det är ljud som sitter på seperata GameObjects. Detta gjorde det lite klurigare att få ut ljudkällan för varje individuellt ljud för att sedan kunna stänga av det ljudet. Nu är dock alla ljuden mutade om jag väljer det, utom explosionerna. Detta vet jag inte riktigt än hur jag ska lösa eftersom dom ligger i och instansieras i ett annat script. Men det försöker jag vidare imorgon.

* Onsdag  
Idag la jag till en info knapp på startscenen som förklara för användaren hur spelet funkar. Hade lite krångel med knappar osv men löste sig tillslut.
Fixade också en pausmeny bug. När jag mutade ljud så fortsatte explosionsljud att spelas upp när något exploderade. Dessa är nu mutade om man trycker mute sound. Jag gjorde också pausmenyn mer användarvänlig så man förstår att man faktiskt togglar mellan mute och unmute. Detta kom fram till att jag behövde när jag lät en kamrat testa mina menyer i spelet.
Suttit totalt i 4 timmar och 30 minuter idag.

* Torsdag  
Har idag fixat lite småbuggar jag upptäckt under veckan. Bland annat så märkte jag att vissa fiender inte spawnade när jag hade mute sound inställningnen igång. Detta kom jag fram till berodde på att jag försökte komma åt ljudobjekten när de var avstängda och därför inte aktiva. Vad jag vet nu så har jag inga buggar i den senaste versionen. Satt i 4 timmar och 30 minuter.  

* Fredag  
Idag skapade jag en powerup ikon i illustrator. Denna ikonen la jag sedan in som ett objekt i spelet och kodade så att den spawnade på en fiendes position när fiendet dör. Därefter börjar den röra sig mot nederkanten. Det powerupen gör är att spelaren får två extra skott som har en vinkel vilket gör att det blir en spridning på skotten. Detta är den enda powerup jag tänkt ut än sålänge och den enda jag visste från början jag ville ha med.
Det är möjligt flera kommer läggas till senare. Med detta satt jag 4 timmar och 15 minuter.

---  

###Iteration 7, Vecka 21  

* Måndag  
Idag har jag gjort en ny powerup som ger spelaren mer hitpoints. Jag gjorde den i illustrator och använde mig gamla powerup som mall. Jag fick den också implementerad i spelet och chansen att den spawnar är en på 50 just nu när man dödar en fiende. Utöver det har jag tweakat min andra powerup som ger spelaren spread på sin laser så att den nu varar i 20 sekunder och den har en 20% chans att spawna från fiende2, men spawnar alltid från fiende tre.
Utöver det har jag gett spelaren hitpoint, skapat GUIText som visar antalet hitpoints på spelaren och en timer till powerup, samt tweakat lite värden för att få spelet att kännas mer balanserat.
Spenderat 7 timmar och 30 minuter idag.  

* Tisdag  
Idag hade vi mötet istället för igår. Efter mötet började jag finjustera min game over screen så att poängen syns när man dör. Detta var något jag påpekade på mötet. Jag hade lite problem med att få en eld effekt jag ville ha på min game over screen och lyckades inte få detta att funka. Detta var något jag tyvärr ja väldigt mycket tid på. När jag väl gav upp det och valde att ha gameover screenen som den va sålänge för att kunna gå vidare med annat, bytte jag ut fonten på all text och det ser mycket mer städat ut nu. Sist idag gjorde jag en bossmodell som jag är rätt nöjd med då jag satt 4 timmar med den.  
Utöver mötet på en timme har jag jobbat 9 timmar.

* Onsdag  
Har idag haft workshop i tre timmar på förmiddagen. Efter det jobbade jag med boss skeppet nästan hela dagen. Jag hade rätt mycket problem med hur jag skulle göra med shotspawnsen då jag behövde 15 stycken men lyckades få skotten som jag ville tillslut. Imorgon ska jag göra nya skott till bossen och förmodligen en ny explosion.
Jobbat 6 timmar utöver de tre timmarna från workshopen.

* Torsdag  
Efter föreläsningen på 3 timmar så satte jag mig och började jobba med bossen. Har suttit hela dagen med att få bossen att skjuta på det sätt jag vill och nu är jag nöjd med allt som har med bossen att göra. Jag la också in en blinkande varningstext innan bossen kommer för att varna spelaren. Jag lät lite folk testa mitt spel och säga vad dom tyckte, hur svårt det var och så vidare. De flesta tyckte det var svårt och jag fick ett tips om att powerups bör man kunna plocka på sig och spara för att kunna aktivera dessa när man vill. Detta är något jag ska fundera ut och sitta med imorgon. Har idag suttit 6 timmar.

* Fredag  
Har idag fixat problemet med powerups och man kan nu spara på sig max tre spread powerups och aktivera dessa när man vill. Har man en igång och aktiverar en ny så startas tiden om. Har också fixat en ljud bug som gjorde att vissa objekt var mutade när andra inte var det. Jag har även hjälpt Jonas med ett problem han hade med sin sköldtid. Han har en timer runt skölden som försvinner lite åt gången och när den tillslut är borta försvinner skölden. Det som inte funkade var att timern på skölden och själva skölden inte var i synk. Idag har jag suttit med projektet i 5 timmar.  

---

###Iteration 8, Vecka 22  

* Måndag  
Idag efter mötet har jag fixat de ljud som saknats till spelet. Exempelvis när man blir träffad, när man plockar upp powerups och när man dör. Jag har också fixat en explosion sprite till bossen när man besegrar den och lagt på ett passande ljud. Spriten har jag dock bara googlat fram och vet inte hur det är med rättigheterna på den. Det som saknas nu i projektet är en credit sida där jag kan rada namn på de personer som gjort den ljud och grafik jag själv inte gjort. Att göra allt jag gjort i dag tog mig 6 timmar och 30 minuter.