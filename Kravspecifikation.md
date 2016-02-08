###Bakgrund  
Ett spel ska skapas i likhet med de gamla spelen Raystorm eller Ikaruga.
För att åstadkomma detta ska programmet "Unity" användas i kombination med programmeringsspråket "C#". Förmodligen kommer spelet publiceras med hjälp av Unitys webbspelare, "Unity web player".  


###Funktionella krav

Spelet skall:

* Krav 1 - Fungera i någon webbläsare genom Unity web player.


I spelet skall:

* Krav 2 - Spelaren kunna styra sitt skepp. Styrningen ska skötas med piltangenterna.  
Baserat på baskrav 1.  
  
* Krav 3 - Fiender skapas allt eftersom spelet körs. De ska flyga mot spelaren i olika mönster.
Baserat på baskrav 2.
  
* Krav 4 - Spelaren kunna skjuta projektiler. Detta ska skötas med mellanslagstangenten.
Baserat på baskrav 3.
  
* Krav 5 - Spelaren ska kunna starta om spelet genom att trycka på 'R'.  
  
* Krav 6 - Fiendeskepp 2 ska röra sig från sida till sida på ett bestämt y-värde.
  
* Krav 7 - Fiendeskepp 2 ska skjuta laser.
  
* Krav 8 - Lasern fiendeskepp 2 skjuter ska färdas mot spelarens position.

---

###Gränssnitt krav

* Krav A - Explosioner när objekt kolliderar.  
* Krav B - Bakgrunden ska scrolla och ingen kant ska synas.  
* Krav C - Poängräknare.  
* Krav D - Få poängen att synas i Game Over screen.  
* Krav E - Hitpoints räknare för spelarens skepp.  

---

###Kravlista

|Krav|Typ|Uppgift|Status|Beroenden|
|----|---|-------|------|---------|
|1 |Funktionellt |Fungera i Unity Web Player | Klar (Funkar inte i Chrome)| Inget beroende|
|2 |Funktionellt |Styrning av spelarens skepp | Klar| Inget beroende|
|3 |Funktionellt |Fiender skapas | Klar | Inget beroende|
|4 |Funktionellt |Avfyrning av projektiler från spelare| Klar, Uppdaterad till 2 lasrar.| Inget beroende|
|5 |Funktionellt |Starta om spelet| Klar| Beroende av: Krav 1|
|6 |Funktionellt |Fiendeskepp 2 rör sig i sidled| Klar| Beroende av: Krav 3|
|7 |Funktionellt |Fiendeskepp 2 skjuter laser| Klar| Beroende av: Krav 3|
|8 |Funktionellt |Lasern från fiendeskepp 2 ska färdas mot spelarens position| Klar |Beroende av: Krav 7|
|…|…|…|…|
|A |Gränssnitt |Skapa explosioner när objekt kolliderar |Implementerad med temporära sprites| Beroende av: Krav 3|
|B |Gränssnitt |Bakgrund ska scrolla och ingen kant ska synas |Klar | Inget beroende |
|C |Gränssnitt |Poängräknare | Klar | Inget beroende|
|D |Gränssnitt |Få poängen att synas i Game Over screen | Klar| Beroende av: Krav C|
|E |Gränssnitt |Hitpoints räknare för spelarens skepp| Klar| Inget beroende|
|…|…|…|…|
