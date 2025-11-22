# GitHub-oppaan päivitysopas

Tämä ohje on tarkoitettu opiskelijoille ja ylläpitäjille, jotka päivittävät Lapin AMKn Git ja GitHub-opasta.
Oppaan avulla pyritään varmistamaan, että päivitykset tehdään johdonmukaisesti ja turvallisesti.

# 📁 1. Repositorion rakenne

Sivusto koostuu neljästä pääosiosta sekä yhteisistä rakenteellisista tiedostoista ja tyyleistä.  

| Kansio | Kuvaus |
|--------|--------|
| `/basics/` | Perusteet *(osio 1)* |
| `/teamwork/` | Tiimityöskentely *(osio 2)* |
| `/real-world/` | GitHub tositoimissa *(osio 3)* |
| `/advanced/` | Lisätoiminnot *(osio 4)* |
  
  
## 🧭 Sivurakenne ja navigaatio

- **Navbar (`/navbar/`)** sisältää linkit neljään pääosioon (`/basics/`, `/teamwork/`, `/real-world/`, `/advanced/`). Linkit avautuvat suoraan kunkin osion omaan `index.html`-sivuun.  

- **Jokaisen pääosion `index.html`** toimii sisällysluettelona, jossa on listaus osion omista alaluvuista ja aiheista.  

- **Alaluvuilla** (esim. Keskeiset komennot – 'basic-commands.html') on omat alisivut, jotka sijaitsevat saman nimisessä alikansiossa samassa hakemistossa.
  
| Polku | Rooli / selite |
|------|-----------------|
| `/navbar/` | Ylänavigaatio, linkit pääosioiden index.html -sivuille. 
| `/basics/index.html` | **Osion etusivu** (sisällysluettelo osion sivuille) |
| `/basics/basic-commands.html` | **Alakappaleen pääsivu** (linkit alisivuille) |
| `/basics/basic-commands/introduction.html` | Alisivu (sama kansio kuin pääsivu, polussa oma alikansio) |
| `/basics/basic-commands/basic-problems.html` | Alisivu (sama kuin yllä, sisältää sivun sisällön) |
  
  

##  Huom: Alisivuilla sijaitsee varsinainen sivun sisältö.
Jos haluat muokata jo olemassa olevaa sivua, etsi vastaava alisivu oikeasta kansiosta.
Sivun tiedostonimi ja polku löytyvät helposti suoraan selaimen URL-osoitteesta.

> 💡 **Malli muille osioille:**  
> `/OSIO/index.html` = osion etusivu/sisällysluettelo  
> `/OSIO/ALAKAPPALE.html` = alakappaleen pääsivu jossa linkkaukset alasivuille  
> `/OSIO/ALAKAPPALE/alasivu.html` = alakappaleen alasivun sisältö  

🧩 **Huom:** Jos lisäät uuden alakappaleen, muista päivittää sekä osion `index.html`, sekä tarvittavat linkit!
  
  
## 🧱 Rakenteen tukikansiot

| Kansio | Kuvaus |
|--------|--------|
| `/sidebar/` | Sivupalkin sisältö ja muistilistataulukot (komennot, workflowt) |
| `/navbar/` | Ylänavigaatio |
| `/footer/` | Sivuston alatunniste |
| `/utils/` | Sivupohjat ja include-tiedostot (esim. `head.html`, `main-page-base.html`) |
| `/accordion-element/` | Uudelleenkäytettävä haitarielementti (accordion) |

⚙️ **Huom:**  Näitä osia sivut lataavat automaattisesti `data-include`-attribuutin avulla,  
joten älä nimeä tai siirrä tiedostoja ilman ymmärrystä aiheesta.

## 🎨 Ulkoasu ja toiminnallisuus

| Kansio | Kuvaus |
|--------|--------|
| `/assets/css/` | Tyylitiedostot (`styles.css`, `sidebar.css`, `footer.css`, `nav.css`, jne.) |
| `/assets/js/` | Sivuston logiikka ja toiminnallisuus: sivupalkki, accordion, include-lataukset |
| `/assets/images/` | Kuvakansiot, jaettu pääosioiden mukaan (`/basics/`, `/teamwork/`, `/advanced/`, jne.) |

💡 **Hyvät käytännöt:**
- Käytä **.webp**-kuvia aina kun mahdollista  
- Uudet tyylit tai skriptit = oma tiedosto (`custom-…`)  
- Käytä suhteellisia polkuja (`../assets/...`)
- **Hyödynnä CodeQL-analyysiä** (Security > Code scanning) virheiden ja tietoturvaongelmien tunnistamiseen.  
  CodeQL tarkistaa automaattisesti koodin rakenteellisia virheitä ja mahdollisia haavoittuvuuksia GitHubissa.

## 🗂️ Juuren tiedostot

| Tiedosto | Kuvaus |
|-----------|--------|
| `index.html` | Sivuston etusivu |
| `info.html` | Infosivu, aukeaa footerin info-napista|
| `README.md` | Projektin kuvaus GitHubissa |
| `LICENSE` | Käyttöehdot |
| `favicon.ico` | Sivuston kuvake selaimessa |
  
--- 
 
  
# 🌿 2. Päivitysten ja uuden sisällön lisääminen

Ennen kuin päivität sivua tai lisäät uutta sisältöä, varmista että olet perehtynyt projektin rakenteeseen.  
Näin varmistat, että muutokset tehdään oikeaan paikkaan ja yhteensopivalla rakenteella.
  
  
  
## 🔀 2.1 Luo oma haara (branch)

Kaikki muutokset tehdään aina omassa haarassa, jotta pääversio (main) pysyy vakaana.

git checkout -b dev/feature

Käytä kuvaavaa nimeä, esim.  
dev/uusi-harjoitus tai dev/fix-bug23
  
  
  
## 📝 2.2 Tee tarvittavat muutokset

Jos muokkaat olemassa olevaa sivua:
- Etsi oikea tiedosto URL-osoitteen perusteella (esim. basics/basic-commands/introduction.html).
- Tee tarvittavat korjaukset tai päivitykset vain sisältöön – älä muuta rakenteellisia include-polkuja.

Jos lisäät uuden sivun:
1. Kopioi sopiva sivupohja kansiosta /utils/ (esim. sub-page-base.html tai main-page-base.html).  
2. Muokkaa otsikot ja sisältö uutta aihetta varten.  
3. Lisää:
   - osion index.html-sivun sisällysluetteloon päivitys jos tarpeen 
   - alaluvun .html -sivulle linkki alisivulle
   - alisivulle oikea _section class_
   - tarvittaessa myös linkitykset sidebar- tai navbar-tiedostoihin  
4. Tallenna kuvat polkuun /assets/images/<osio>/ ja käytä mieluiten .webp-tiedostomuotoa.
  
  
  
## 🧪 2.3 Testaa muutokset paikallisesti

Avaa projekti Visual Studio Codessa ja käynnistä Live Server.  
Tarkista, että:
- kaikki linkitykset toimii 
- kuvat ja tyylit latautuvat oikein  
- konsolissa ei ole virheilmoituksia  

💡 Testaus ennen commitointia vähentää virheitä ja turhia PR-kierroksia.
  
    
  
## 💬 2.4 Tee commit selkeällä viestillä

Kirjaa muutokset kuvaavalla commit-viestillä:

git commit -m "Lisätty uusi harjoitus osioon 1.6"

Pidä viesti lyhyenä ja informatiivisena — sen tulisi kertoa mitä teit ja mihin osioon muutos liittyy.
  
  
  
## 🚀 2.5 Tee Pull Request

Repositorion _main_-haara on suojattu _branch protection rule_:lla joka estää suoran puskemisen mainiin. Tästä syystä käytä yhdistämiseen aina PR.

1. Puske haarasi GitHubiin:
   git push -u origin dev/feature
2. Avaa GitHubissa Pull requests → New pull request  
3. Kirjoita lyhyt kuvaus muutoksista
4. Pyydä tarkistus ylläpitäjältä tai tiimikaverilta ennen yhdistämistä (merge)
  
  
  
## ✅ Muista

- Testaa muutokset aina ennen Pull Requestia  
- Käytä yhdenmukaista rakennetta ja polkuja  
- Dokumentoi isommat lisäykset päivitysoppaaseen  
- Älä tee rakenteellisia muutoksia ilman hyvää syytä ja syvällistä ymmärrystä

---

# 🧾 5. Versiointi

Oppaan versio merkitään info.html-tiedostoon ja päivitetään jokaisen isomman muutoksen yhteydessä tyylillä  
_Päivitys V1.1 xx.xx.xxxx_

---

# ⚙️ 6. Työkalut ja suositukset

### 🧰 Perustyökalut
* Visual Studio Code - ensisijainen editori koodin muokkaamiseen
* GitHub Desktop - helpottaa branchien hallintaa ja commitien tekemistä graafisesti


## 🧩 Visual Studio Code -lisäosat  


### 💻 Live Server  

Mahdollistaa HTML-sivujen **paikallisen testauksen** suoraan selaimessa.  
Kun lisäosa on asennettu, avaa projektin juuressa oleva index.html-tiedosto ja paina **Go Live** editorin alareunasta.



### 🔤 Oikoluku (Code Spell Checker)

Lisäosa Code Spell Checker auttaa havaitsemaan kirjoitusvirheitä koodissa, kommenteissa ja teksteissä.  
Suosittelemme myös Finnish-lisäosaa, joka laajentaa tarkistuksen suomen kieleen.

Oikolukuun lisätyt sanat tallennetaan tiedostoon **.vscode/settings.json** kohtaan **cSpell.words**.  
Uusia sanoja voi lisätä klikkaamalla virheelliseksi merkattua sanaa hiiren oikealla ja valitsemalla **Spelling → Add Word to Workspace Settings**.



### 💅 Koodin muotoilu (Prettier)

Projekti käyttää koodin muotoiluun **Prettieriä**, jonka asetukset löytyvät projektin juuresta tiedostosta **.prettierrc**.  

Jotta Prettier muotoilee koodin automaattisesti aina tallennuksen yhteydessä, tarvitset VS Codeen lisäosan **Prettier – Code formatter**.  

Lisäksi projektin **.vscode/settings.json**-tiedoston rivi: **"editor.formatOnSave": true** sallii Prettier muotoilla koodia automaattisesti aina tallennuksen yhteydessä.

### Prettierin konfiguraation selitykset:

| Asetus                        | Arvo     | Selitys                                                                 |
| :---------------------------- | :------- | :---------------------------------------------------------------------- |
| **printWidth**                | `100`    | Rivin enimmäispituus ennen rivinvaihtoa.                                |
| **tabWidth**                  | `2`      | Sisennystaso on 2 välilyöntiä.                                          |
| **useTabs**                   | `false`  | Käytetään välilyöntejä sarkainten sijaan.                               |
| **semi**                      | `true`   | Lisää puolipisteen jokaisen lauseen loppuun (.js).                            |
| **singleQuote**               | `true`   | Käytetään yksittäisiä lainausmerkkejä `'teksti'` (.js).                       |
| **trailingComma**             | `es5`    | Lisää pilkun viimeisenkin objektin tai taulukon jäsenen jälkeen (.js).         |
| **bracketSpacing**            | `true`   | Lisää välit aaltosulkeiden sisään: `{ foo: bar }` (.js).                      |
| **bracketSameLine**           | `true`   | HTML-elementtien sulkeva `>` pyritään pitämään samalla rivillä.         |
| **arrowParens**               | `always` | Nuolifunktioissa pidetään sulkeet (`(x) => x`) (.js).                         |
| **htmlWhitespaceSensitivity** | `strict` | HTML:n välilyöntejä tulkitaan tarkasti – vähentää turhia rivinvaihtoja. |
| **endOfLine**                 | `lf`     | Käytetään Unix-tyyppistä rivinvaihtoa (`\n`) kaikissa tiedostoissa.     |

---
# 🌐 7. Hakunäkyvyyden ja kanavien hallinta
Oppaan näkyvyyttä ja ulkoisia kanavia hallitaan kahdessa palvelussa:   
**Google Search Console** ja **YouTube-kanava**.  

Molempiin palveluihin on pääsy vain valtuutetuille ylläpitäjille.  
Jos tarvitset pääsyn, **pyydä kutsu ohjaajaltasi tai tiimiläiseltä**, jolla on ylläpitäjän oikeudet.

## 🔍 Google Search Console

Opas on lisätty Google Search Consoleen, joka seuraa sivuston näkyvyyttä ja hakutulosten kattavuutta:  
👉 [Google Search Console – lapinamk-gh-opas.github.io](https://search.google.com/search-console?utm_source=about-page&resource_id=https://lapinamk-gh-opas.github.io/) 


## 🎥 YouTube-kanava

Oppaalla on oma YouTube-kanava, jota käytetään oppaan videoiden julkaisuun:  
👉 [Lapin AMK GitHub-opas – YouTube](https://www.youtube.com/@lapinamk-gh-opas)


---

# 🔐 8. Turvallisuus ja automaatio projektissa

Repositoriossa on käytössä GitHubin automaatiotyökaluja, jotka tukevat turvallista ja ajantasaista kehitystä:

**Dependabot** valvoo käytössä olevien GitHub Actions -workflowjen versioita ja
  ehdottaa päivityksiä, kun uudempi ja turvallisempi versio on saatavilla.

**Code scanning (CodeQL)** analysoi JavaScript-koodia ja tunnistaa mahdollisia virheitä ja tietoturvariskejä.

**Secret scanning** havaitsee koodiin vahingossa päätyneitä salaisuuksia.

Nämä työkalut toimivat taustalla ja auttavat pitämään oppaan koodipohjan turvallisena ja teknisesti ajan tasalla ilman jatkuvaa manuaalista valvontaa.

---

# 📚 9. Lisämateriaalit

Gitin ja Githubin viralliset dokumentaatiot [oppaan linkit](https://lapinamk-gh-opas.github.io/advanced/further-info.html#links)-osiosta.