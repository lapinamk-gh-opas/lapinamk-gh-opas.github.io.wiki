## 📄 Mallipohja index-sivuille (kotisivu, perusteet, tiimityoskentelu jne.)

Tämä HTML-pohja toimii jokaisen osion aloitussivuna ("section index page"). Sivun lataamisessa hyödynnetään modulaarista rakennetta, jossa komponentteja (navbar, sidebar, footer, nuolinavigaatio jne.) tuodaan sivulle dynaamisesti data-include-attribuuttien avulla. Sivun otsikko ja meta-tiedot tuodaan keskitetysti initLoader-funktiolla.

Alla ohje, jolla ymmärrät rakenteen ja pystyt luomaan uusia osiosivuja.

🧩 **Sivun modulaarinen rakenne**

**Sivun kokonaisuus koostuu näistä osista**:

**loaderInit.js** lataa sivun head-sisällön ja otsikon keskitetysti.

**seuraavat komponentit lisätään data-include attribuuttien avulla:**<br>
ylävalikko (/navbar/nav.html)<br>
sivupalkki (/sidebar/sidebar.html)<br>
nuolinavigaatio (/arrows/arrows.html)<br>
ilmoituslaatikko (/notification/notification.html)<br>
footer (/footer/footer.html)<br>

**page-layout**<br>
Rakenteessa sivupalkki, varsinainen sisältö ja navigointinuolet ovat samassa kokonaisuudessa.

### 📌 Mallipohja (HTML)

```html
<!-- Osiosivun mallipohja -->
<!-- Jos lisäät uuden osion, muista lisätä se myös navbar- ja sidebar-komponentteihin -->
<!DOCTYPE html>
<html lang="fi">
  <head>
    <!-- Latausnäytön tyylit -->
    <link rel="stylesheet" href="/assets/css/loading.css" />

    <!-- Anna sivun otsikko parametrina initLoader-funktiolle -->
    <script type="module">
      import { initLoader } from '/assets/js/loaderInit.js';
      <!-- Anna parametrina osion otsikoksi -->
      initLoader('Etusivu'); 
    </script>
  </head>

  <body>
    <!-- Latausruutu, näytetään kunnes sivun komponentit on ladattu -->
    <div id="loader">Ladataan...</div>

    <!-- Ylävalikko (navbar) ladataan dynaamisesti /navbar/nav.html -tiedostosta -->
    <div data-include="../navbar/nav.html"></div>

    <!-- page-layout sisältää sivupalkin, pääsisällön ja navigointinuolet -->
    <div class="page-layout" id="pageLayout">

      <!-- Sivupalkki ladataan /sidebar/sidebar.html -tiedostosta -->
      <div data-include="../sidebar/sidebar.html"></div>

      <!-- Varsinainen sivun pääsisältö -->
      <main class="main-container" id="mainContainer">

        <!-- Otsikko: muuta numerointi ja teksti vastaamaan osiota -->
        <h1>2 Kappaleen otsikko – mitä opit tässä osiossa</h1>

        <!-- Sisältöalue, johon osion teksti yms. elementit tulevat -->
        <main id="content" class="content-screen">
        </main>

        <!-- Navigointinuolet ladataan /arrows/arrows.html -tiedostosta -->
        <div data-include="../arrows/arrows.html"></div>

      </main>
    </div>

    <!-- Ilmoituslaatikko (kopiointiin liittyvä notifikaatio), ladataan erillisestä komponentista -->
    <div data-include="../notification/notification.html"></div>

    <!-- Sivun footer, ladataan /footer/footer.html -tiedostosta -->
    <div data-include="../footer/footer.html"></div>
  </body>
</html>
```
## 📄 Alaotsikkosivun (Sub-Page Index) mallipohja

Alaotsikkosivua käytetään silloin, kun yhden pääosion alla on yksi tai useampia erillisiä alisivuja.
Esimerkiksi osion 2.2 Git-haarat sisältö voidaan jakaa omiin alisivuihinsa, kuten Git-haarojen perusteet, git stash, harjoitukset jne.

Sivu toimii niin, että:

Käyttäjä valitsee alisivun sivun yläosassa olevista linkeistä.

```html
        <a
          class="page-selection"
          href="/teamwork/branches.html?section=branches"
          data-page="branches"
          >Git-haarojen perusteet</a
        >
```

JavaScript lataa valitun alisivun HTML-sisällön dynaamisesti tähän saman sivun elementtiin:

```html
<main id="content" class="content-screen"></main>
```
Näin kaikille alisivuille ei tarvitse tehdä erillisiä HTML-runkoja vain sisältötiedostot.

### 🧩 Alisivun sisällön lisäämien ja tiedoston sijainti

Alisivun sisältö ladataan JS-logiikan avulla hakemalla tiedosto, jonka nimi vastaa data-page-arvoa. Polku alisivuihin siis määritetään tämän tiedoston nimen ja linkin data-page attribuutilla. data-page attribuuttiin annetaan tiedostonnimi ilman .html päätettä ja tiedoston on oltava samannimisessä kansiossa kuin tämä tiedosto on.

esim.<br>
tämä tiedosto:<br>
**/teamwork/branches.html**<br>
tiedosto jossa on alisivun sisältö:<br>
**/teamwork/branches/how-to-branches.html**<br>

### 📌 Mallipohja (HTML)

```html
<!-- Alaotsikkosivun mallipohja (sub-page index) -->
<!-- Tämä sivu näyttää linkit alisivuihin ja lataa varsinaisen sisällön dynaamisesti -->
<!-- Jos lisäät uuden osioon uuden alaotsikon, muista lisätä se myös sidebar-komponenttiin -->
<!DOCTYPE html>
<html lang="fi">
  <head>
    <!-- Latausruudun tyylit -->
    <link rel="stylesheet" href="/assets/css/loading.css" />

    <!-- Yhteisten head-tiedostojen lataus -->
    <script type="module">
      import { initLoader } from '/assets/js/loaderInit.js';
      <!-- Anna parametrina osion otsikoksi -->
      initLoader('Etusivu'); 
    </script>
  </head>

  <body>
    <!-- Latausruutu -->
    <div id="loader">Ladataan...</div>

    <!-- Ylävalikko -->
    <div data-include="../navbar/nav.html"></div>

    <!-- Sivun kokonaisrakenne -->
    <div class="page-layout" id="pageLayout">

      <!-- Sivupalkki -->
      <div data-include="../sidebar/sidebar.html"></div>

      <main class="main-container" id="mainContainer">
        <!-- Vaihda osion numero ja nimi -->
        <h1>2.2 Git-haarat</h1>

        <!-- Alisivujen linkit (lataa sisällön tähän samaan HTML-sivuun) -->
        <!-- data-page attribuuttiin annetaan sisältötiedoston nimi ilman .html päätettä
             Sisältö tiedoston on oltava samannimisessä kansiossa kuin tämä tiedosto on.-->
        <a
          class="page-selection"
          href="/teamwork/branches.html?section=branches"
          data-page="branches">
          Git-haarojen perusteet
        </a>
        /
        <a
          class="page-selection"
          href="/teamwork/branches.html?section=how-to-branches"
          data-page="how-to-branches">
          Git-haarat käytännössä
        </a>
        /
        <a
          class="page-selection"
          href="/teamwork/branches.html?section=update-and-stash"
          data-page="update-and-stash">
          Haaran päivitys ja git stash
        </a>
        /
        <a
          class="page-selection"
          href="/teamwork/branches.html?section=practice-branches"
          data-page="practice-branches">
          Harjoitus
        </a>

        <!-- Tänne ladataan alisivujen sisältö -->
        <main id="content" class="content-screen"></main>

        <!-- Navigointinuolet -->
        <div data-include="../arrows/arrows.html"></div>
      </main>
    </div>

    <!-- Kopiointi-ilmoitukset -->
    <div data-include="../notification/notification.html"></div>

    <!-- Footer -->
    <div data-include="../footer/footer.html"></div>
  </body>
</html>
```
## 📄 Alisivun (Sub Page) Rakenne

Alisivut ovat sisältötiedostoja, jotka ladataan dynaamisesti alaotsikkosivun sisältöalueeseen (elementtiin #content).
Niillä ei ole omia html, head tai body -tageja, vaan ne ovat pelkkiä sisältöblokkeja. Alisivu voi koostua mistä tahansa HTML-elementeistä.
Alisivun sisältö lisätään DOM:iin JavaScriptin avulla ja otsikko (h1) asetetaan samalla myös selainvälilehden titleksi.

**Alisivu perusrakenne koostuu:**<br>
sisältää yhden pääelementin (yleensä section), jonka sisällä kaikki sisältö on.

Pääelementissä on ensimmäisenä header-alueen, jossa määritetään mm. alisivun otsikko h1-tagissa. h1-tagi on tärkeä sillä se ladataan JavaScriptin avulla myös sivun head-osioon page-titleksi eli välilehdessä näytettäväksi sivun otsikoksi. 

header-alueen jälkeen tulee kaikki muu näkyvä materiaali, joka voi olla käytännössä mitä vain html-elementtejä, mutta oppaassa käytetään pääasiassa div, p, ol, ul, table, img, figure, yms. perus elementeitä.

### 📌 Mallipohja (HTML)
```html
<!-- Tämä on alisivun mallipohja -->
<!-- Alisivussa ei ole <html>, <head> tai <body> tageja, koska se lisätään dynaamisesti pääsivuun -->

<section class="introduction">
  <header>
    <!-- Alisivun otsikko -->
    <!-- Käytä h1-tägiä. JS asettaa tämän myös selaimen sivun titleksi. -->
    <h1>Otsikko</h1>
  </header>

  <!-- Lisää varsinainen sisältö tähän -->
</section>
```

## 📁 Haitarielementin lisääminen sivulle

Haitarielementti lisätään sivulle käyttämällä valmista mallipohjaa.  
Elementti koostuu `<div>`-elementistä, jolle annetaan accordionin "rungon" tiedoston polku, otsikko sekä sisältö.

### 📌 Mallipohja (HTML)

```html
<!-- Haitarielementin mallipohja -->
<!-- Haitarielementin otsikko annetaan data-title atribuuttiin -->
<div
  class="accordion"
  data-include="/accordion-element/accordion.html"
  data-title="HAITARIN OTSIKKO">
  
  <div class="contentToAccordion open">
    <!-- Lisää varsinainen sisältö tämän divin sisälle -->
    <!-- **HUOM!** Anna luokka "open" **VAIN**, jos haluat haitarin olevan auki sivun latautuessa -->
    
    <!-- Haitarin sisältö tulee tähän -->
  </div>
</div>
```

## 🔁 Uudelleen käytettävien haitarielementtien lisääminen

Jos samaa sisältöä käytetään useassa kohdassa opasta, haitarielementti kannattaa toteuttaa **uudelleen käytettävällä sisällöllä**.  
Tällöin sisältö sijaitsee yhdessä erillisessä tiedostossa jotta muutoksien tekeminen on helpompaa.

### 📌 Mallipohja (HTML)

```html
<!-- Uudelleen käytettävä haitarielementti -->
<!-- Haitarielementin otsikko annetaan data-title atribuuttiin -->
<!-- Sisältö tehdään erilliseen tiedostoon ja polku tiedostoon annetaan data-include atribuuttiin -->
<div
  class="accordion"
  data-include="/accordion-element/accordion.html"
  data-title="Haitarin otsikko">
  
  <div
    class="contentToAccordion reused-accordion"
    data-include="/reused-accordion-content/polku-tiedostoon.html">
    <!-- Varsinainen sisältö haetaan erillisestä tiedostosta -->
  </div>
</div>
```
## 🎨 Oppaan erikoiselementit

Oppaan sivuilla voidaan käyttää useita valmiita komponentteja ja tyylejä. Alla esimerkkejä ja ohjeita niiden käyttöön.

###🔗 Linkit oppaan sisällä

Käytä suhteellista polkua ja määritä aina section-parametri, jotta oikea alisivu latautuu.

```html
<!-- Linkki oppaan sisällä toiseen alisivuun -->
<a href="/teamwork/how-to-teamwork.html?section=commit-messages">
  2.1 Selkeät commit-viestit
</a>
```

### 🌐 Linkki ulkoiselle sivulle

Ulkoisiin sivuihin lisätään aina:<br>
target="_blank" → avaa uuden välilehden<br>
rel="noopener noreferrer" → tietoturva<br>

```html
<!-- Linkki ulkoiselle sivulle -->
<a href="https://git-scm.com/doc"
   target="_blank"
   rel="noopener noreferrer">
  https://git-scm.com/doc
</a>
```

### 🖼️ Kuvat ja kuvatekstit

Kuvan yhteydessä käytetään <figure>–elementtiä ja sisälle <figcaption>:<br>
alt kertoo kuvan sisällön tiiviisti ja informatiivisesti<br>
figcaption antaa lisätietoa tai kontekstia<br>

```html
<figure>
  <img
    class="wide-image"
    src="../../assets/images/basics/IDE-and-usage/pycharm/pycharm 1.webp"
    alt="PyCharmin asetukset-valikko avattuna" />
  <figcaption>Asetusvalikon avaaminen PyCharmissa</figcaption>
</figure>
```

### 📦 Huomautuslaatikot (Note box)

Note box tärkeälle tiedolle saadaan luokalla note-box ja voidaan käyttää joko p tai div elementeissä.

```html
<p class="note-box">
  Tässä yhteydessä Git Credential Manager luo käyttöjärjestelmän tunnistetietojen hallintaan
  GitHubille tunnisteen. Näin ollen jatkossa GitHub-toiminnot eivät vaadi tunnistautumista, ellet
  itse vaihda GitHubiin käytettäviä kirjautumistietoja tai poista tunnistetta tunnistetietojen
  hallinnasta.
</p>
```

### ⚠️ Varoitusmerkinnät listassa

Lista, joka sisältää varoituselementin:<br>
käyttää li-elementissä luokkaa warning<br>
näyttää automaattisesti punaisen huutomerkki–ikonin CSS:n kautta<br>

```html
<div class="note-box">
  <ul>
    <li class="warning">
      Haarojen yhdistämistä tässä esitellyllä tavalla voi käyttää pienissä projekteissa
      ja kehitystyötä yksin tehdessä.
    </li>
  </ul>
</div>
```

### 🧩 Yhteenveto

Nämä erikoiselementit voidaan käyttää millä tahansa oppaan sivulla, ja ne:<br>
toimivat sellaisenaan ilman lisäskriptiä<br>
noudattavat projektin yhtenäistä visuaalista tyyliä<br>
toimivat responsiivisesti eri näytöillä<br>