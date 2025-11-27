# 🧩 Oppaan modulaarinen rakenne & event-Ketjutus

Oppaan toiminta perustuu **uudelleenkäytettäviin moduuleihin**, jotka latautuvat vaiheittain ja kommunikoivat keskenään **custom eventtien** avulla.  
Rakennetta voidaan kuvata seuraavasti:

### 1. 🧠 Modulaarinen head (head.html) & latausruutu<br>
**initLoader.js** + **includeHead.js** lataavat:<br>
metatiedot<br>
scriptit<br>
CSS-tiedostot<br>

**Eventit**:<br>
➡️ Laukaisee:<br>
**content:loaded**<br>
➡️ Käyttää:<br>
**subContent:loaded** — piilottaa latausruudun<br><br>

### 2. 🧱 Uudelleenkäytettävien komponenttien lataaminen
**includes.js** lisää DOM-puuhun:<br>
Navigaation<br>
Sivupalkin<br>
Footerin<br>
Sivunvaihtonuolet<br>
Notification-komponentin<br>

**Eventit**:<br>
➡️ Laukaisee:<br>
**sidebar-component:loaded**<br>
**sidebar:loaded**<br><br>

### 3. 📚 Sidebarin toiminnallisuudet
**sidebar.js** vastaa:<br>
avaamisesta & sulkemisesta<br>
alasvetovalikoista<br>
automaattisen sulkemisen logiikasta mobiilissa<br>
muistilistojen lataamisesta / txt-tiedostoina tallentamisesta<br>
korostaa aktiivisen sivun<br>

**Eventit**:<br>
➡️ Käyttää: <br>
**sidebar-component:loaded** — piilottaa latausruudun<br>
**sidebar:changed** – käytetään sidebarin omiin animaatioihin ja elementtien piilottamiseen / näyttämiseen<br>
➡️ Laukaisee: <br>
**sidebar:changed**<br><br>

### 4. 📄 Alisivujen lataus (subContent)
**includeSubContent.js** + **navigationHelpers.js** hoitavat:<br>
parametrien lukemisen<br>
oikean tiedoston hakemisen<br>
sisällön kirjoittamisen <div id="content"><br>

**Eventit**:<br>
➡️ Käyttää: <br>
**content:loaded** - aloittaa sisällön lisäämisen näkyville<br>
➡️ Laukaisee: <br>
**subContent:loaded**<br><br>

### 5. 📦 Haitarielementtien (accordion) lisääminen</h1>
**accordion.js** hakee haitarin rungon (yhteinen template)<br>
kirjoittaa otsikon ja sisällön paikalleen<br>
hoitaa avaus/sulku-logiikan<br>
hallitsee haitarin kuvien zoomauksen erikoistapaukset<br>
lisää pitkille haitareille ”Sulje”-napin elementin alaosaan<br>

**Eventit**:<br>
➡️ Käyttää: <br>
**subContent:loaded** - Tuo haitarin rungon domiin<br>
**accordion:loaded** - Lisää toiminnallisuudet ja sisällön<br>
**accordion:loaded**, **reusedAccordion:loaded** - kuvien erikoistilanteiden käsittely<br>
**sidebar:changed**, **resize** - kuvien erikoistilanteiden käsittely<br>
**accordion:loaded** - pitkien elementtien ”Sulje”-nappi<br>
➡️ Laukaisee: <br>
**accordion:loaded**<br><br>

### 6. 🔁 Uudelleen käytettävät haitarit
**includeReusableAccordion.js**:<br>
etsii kaikki .reused-accordion elementit<br>
hakee sisällön annettua polkua pitkin<br>
lisää sen DOM:iin<br>

**Eventit**:<br>
➡️ Käyttää: <br>
**accordion:loaded** - lisää uudelleen käytettävän sisällön näkyville<br>
➡️ Laukaisee: <br>
**reusedAccordion:loaded**<br><br>

### 7. 🔍 Kuvien zoomaus
**touchZoom.js** huolehtii:<br>
hiiren osoittimella zoomaamisesta<br>
kosketusnäytön sormella zoomaamisesta<br>
animaatioista<br>

**Eventit**:<br>
➡️ Käyttää: <br>
**subContent:loaded**, **accordion:loaded**, **reusedAccordion:loaded** - lisää zoomaus logiikan kuville<br>
**touchstart**, **touchmove**, **touchend**, **touchcancel**, **mousedown**, **mousemove**, **mouseup** - zoomauksen aktivointi ja deaktivointi<br><br>

### 8. 🗺️ Navigointi nuolet
**arrows.js** käyttää apunaan **navigationHelpers.js** tiedoston funktioita ja se huolehtii:<br>
sivun alaosan navigointinuolien logiikka<br>
niissä näytettävät tekstit<br>
navigointi nuolinäppäimillä<br>

**Eventit**:<br>
➡️ Käyttää: <br>
**content:loaded** - tarkastaa millä sivulla ja osassa ollaan<br>
**sidebar:loaded** - hakee sidebarista kaikki linkit ja niiden nimet<br>
**links:loaded** - hakee alisivujen nimet<br>
**subContent:loaded** - lisää muotoilun aktiivisen sivun linkkiin<br>
**pages:loaded** - muotoilee nappien tekstit ja piilottaa napin tarvittaessa<br>
**pages:loaded**, **keyup **- aktivoi navigointi logiikan<br>
➡️ Laukaisee: <br>
**links:loaded**<br>
**pages:loaded**<br>
**sidebar:loaded** (jos epäonnistunut aikaisemmins)<br><br>

### 9. 📋 Code-elementtien kopiointi
**copyCodeElements.js**:<br>
löytää kaikki <code>-tagit<br>
lisää niihin titlen kopioi
lisää niihin klikkauskopioinnin<br>
näyttää käyttöliittymäilmoituksen<br>

**Eventit:**<br>
➡️ Käyttää: <br>
**subContent:loaded** - lisää titlen kun code-elementit on ladattu<br>
**click** - käynnistää kopiointi logiikan<br>
**beforeunload **- sulkee ilmoituksen<br><br>

**JavaScript**-tiedostot sisältävät myös kommentointia joilla niiden toimintaa on pyritty avaamaan.
Esimerkkejä modulaarisista komponenteista löytyy projektin kansiosta **/utils/models/**
