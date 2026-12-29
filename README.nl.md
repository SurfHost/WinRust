<p align="center"><img src="assets/logo.svg" alt="WinRust" width="120"></p>

<h1 align="center">WinRust</h1>

<p align="center"><b>Jouw Windows, zonder ballast.</b><br>De taakbalk, Verkenner, het zoeken naar bestanden en Taakbeheer opnieuw gebouwd in Rust: native, klein en snel.</p>

<p align="center">
  <a href="https://github.com/HuhDept/WinRust/releases/latest"><img src="https://img.shields.io/github/v/release/HuhDept/WinRust?style=for-the-badge&logo=github&label=release&color=B7410E" alt="Latest release"></a>
  <a href="https://github.com/HuhDept/WinRust/releases"><img src="https://img.shields.io/github/downloads/HuhDept/WinRust/total?style=for-the-badge&label=downloads&color=0078D4" alt="Downloads"></a>
  <a href="https://trendshift.io/repositories/364300?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-364300"><picture><source media="(prefers-color-scheme: dark)" srcset="https://trendshift.io/api/badge/trendshift/repositories/364300/daily?language=Rust&amp;theme=dark"><img src="https://trendshift.io/api/badge/trendshift/repositories/364300/daily?language=Rust" alt="WinRust | Trendshift" width="127" height="28"></picture></a>
  <a href="https://github.com/HuhDept/WinRust/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/HuhDept/WinRust/build.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=build" alt="Build"></a>
  <a href="https://discord.gg/5H4r7kBsxP"><img src="https://img.shields.io/badge/Discord-join-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4?style=flat-square" alt="Windows 10 | 11 x64">
  <img src="https://img.shields.io/badge/made%20with-Rust-B7410E?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/no-.NET%20%C2%B7%20Electron-6E5494?style=flat-square" alt="No .NET, no Electron">
  <img src="https://img.shields.io/badge/license-MIT%20%7C%20Apache--2.0-555?style=flat-square" alt="License">
  <a href="https://github.com/HuhDept/WinRust/stargazers"><img src="https://img.shields.io/github/stars/HuhDept/WinRust?style=flat-square&logo=github&color=E3B341" alt="Stars"></a>
</p>

<p align="center">
  <a href="https://github.com/HuhDept/WinRust/releases/latest"><b>WinRust.exe downloaden</b></a> ·
  <a href="#installeren">Installeren</a> ·
  <a href="#wat-wordt-er-geïnstalleerd">Wat zit erin</a> ·
  <a href="#benchmark">Benchmarks</a> ·
  <a href="#community">Community</a> ·
  <a href="https://discord.gg/5H4r7kBsxP">Discord</a> ·
  <a href="CODE_SIGNING.md">Beleid voor codeondertekening</a>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.uk.md">Українська</a> · <a href="README.ja.md">日本語</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.zh.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.ko.md">한국어</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.de.md">Deutsch</a> · <b>Nederlands</b></p>

<p align="center"><img src="docs/screenshots/taskbar.webp" alt="WinRust-bureaublad in de stijl Normaal: Rust Explorer en Instellingen op een blauw-oranje achtergrond, met onderaan de balk met app-pictogrammen, CPU en geheugen" width="100%"></p>

> [!WARNING]
> **Lees dit eerst.** WinRust schakelt Windows Search uit, verbergt de taakbalk en kan Verkenner als shell uitschakelen. De exe is niet digitaal ondertekend, dus SmartScreen waarschuwt je. Het installatieprogramma probeert eerst een herstelpunt te maken (Windows doet dit alleen als Systeembeveiliging aan staat, en hooguit één keer per 24 uur), dus probeer het eerst op een reservecomputer of in een VM.
>
> Download alleen via [GitHub Releases](https://github.com/HuhDept/WinRust/releases); `winrust.com` is niet van ons.

> [!IMPORTANT]
> **Over AI-training.** We staan Anthropic niet toe om te trainen op WinRust of op iets anders dat we maken. Dit geldt voor code, documentatie, issues, pull requests en reacties. Lees de volledige verklaring in [ANTHROPIC-AI-TRAINING-REFUSAL.md](ANTHROPIC-AI-TRAINING-REFUSAL.md).

<details>
<summary><b>Inhoudsopgave</b></summary>

- [Waarom WinRust](#waarom-winrust)
- [Bekijk het](#bekijk-het)
- [Installeren](#installeren)
- [Antiviruswaarschuwingen](#antiviruswaarschuwingen)
- [Verwijderen](#verwijderen)
- [Wat wordt er geïnstalleerd](#wat-wordt-er-geïnstalleerd)
- [Stijlen](#stijlen)
- [Benchmark](#benchmark)
- [Community](#community)
- [Stergeschiedenis](#stergeschiedenis)
- [Bijdragers](#bijdragers)
- [Voor ontwikkelaars](#voor-ontwikkelaars)
- [WinRust Store](#winrust-store)
- [Licentie](#licentie)

</details>

## Waarom WinRust

<p align="center"><b>185×</b> sneller zoeken · <b>46 MB</b> shellgeheugen · <b>13</b> stijlen · <b>16</b> talen</p>

<table>
<tr>
<td width="33%" valign="top"><b>Snel</b><br>Een mapvenster opent in 60 ms in plaats van 420 ms; zoeken op heel C: duurt 45 ms (<a href="#benchmark">metingen</a>).</td>
<td width="33%" valign="top"><b>Licht</b><br>De hele shell gebruikt 46 MB geheugen; explorer.exe gebruikte 366 MB.</td>
<td width="33%" valign="top"><b>Native</b><br>Kleine Win32-programma's: geen .NET, geen Electron.</td>
</tr>
<tr>
<td width="33%" valign="top"><b>Omkeerbaar</b><br>Elke waarde wordt opgeslagen voordat deze wordt gewijzigd en bij het verwijderen teruggezet. Eén knop verwijdert alles.</td>
<td width="33%" valign="top"><b>Van jou</b><br>Dertien stijlen plus opgeslagen uiterlijken, waaronder het Liquid Glass-dock Oxid (BETA), elke kleur, de balk aan elke rand, 16 talen.</td>
<td width="33%" valign="top"><b>Samen</b><br>Hulp, ideeën en setups in het Engels en Russisch op <a href="https://discord.gg/5H4r7kBsxP">Discord</a>.</td>
</tr>
</table>

## Bekijk het

<table>
<tr>
<td width="50%" valign="top"><img src="docs/screenshots/explorer.webp" alt="Rust Explorer in het thema Normaal met tabbladen, Snelle toegang, stations en de map WinRustDemo"><br><sub><b>Rust Explorer</b> · Tabbladen, Snelle toegang en een overzichtelijke projectmap</sub></td>
<td width="50%" valign="top"><img src="docs/screenshots/task-manager.webp" alt="De pagina Prestaties van WinRust Taakbeheer met CPU-grafiek, geheugen, schijven, ethernet en GPU in het thema Normaal"><br><sub><b>Taakbeheer</b> · De pagina Prestaties met CPU, geheugen, schijven, ethernet en GPU</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/screenshots/settings.webp" alt="Overzicht Beeldscherm en systeem van WinRust Instellingen met navigatie aan de zijkant en kaarten voor Beeldscherm, Geluid, Energie en opslag, Netwerk, Windows Update en Beveiliging"><br><sub><b>Instellingen</b> · Navigatie aan de zijkant en het overzicht Beeldscherm en systeem</sub></td>
<td width="50%" valign="top"><img src="docs/screenshots/personalization.webp" alt="De pagina Persoonlijke instellingen van WinRust Instellingen met voorbeelden van alle 13 stijlen"><br><sub><b>Persoonlijke instellingen</b> · Alle 13 stijlen, je eigen kleuren, de taal</sub></td>
</tr>
</table>

## Installeren

1. Download `WinRust.exe` van de [nieuwste release](https://github.com/HuhDept/WinRust/releases/latest) (Windows 10/11, x64).
2. Voer het uit als administrator.
3. Het venster is een klein bureaublad: elk venster erop, en de taakbalk, is een onderdeel. Klik op de onderdelen die je wilt en druk op **Installeren**. Op een systeem zonder WinRust zijn schijfanalyse, de fotoviewer en Instellingen al gekozen: die vervangen of verwijderen niets in Windows. Klik op een geïnstalleerd onderdeel om het te verwijderen. Voordat er iets in Windows wordt vervangen of verwijderd, vertelt het installatieprogramma wat er verandert en vraagt het om bevestiging. Onderdelen worden in de juiste volgorde geïnstalleerd; als er een mislukt of wordt overgeslagen, gaan de andere gewoon door, en elk venster toont aan het eind zijn eigen resultaat.

**Eerst uitproberen:** als er nog niets is geïnstalleerd, heeft het venster de optie **15 minuten uitproberen zonder te installeren**: de balk, Start en snelle instellingen draaien vanuit een tijdelijke map, sluiten daarna en de Windows-taakbalk komt terug. Er wordt niets geïnstalleerd.

<details>
<summary><b>Updates, taal en meer over de installatie</b></summary>

Windows Search is optioneel: op een uitgeklede Windows (bijvoorbeeld een LTSC-image zonder de Windows Search-service) wordt die stap met een waarschuwing overgeslagen in plaats van dat de installatie mislukt.

Als UAC om het wachtwoord van **een andere administrator** vraagt, gaan de instellingen per gebruiker (opstartitems, geplande taken, PowerShell-profiel, zoekmachtigingen) nog steeds naar de gebruiker die is aangemeld, niet naar de administrator die je hebt ingevuld. Kan het installatieprogramma niet bepalen wie dat is, dan stopt het voordat er iets is gewijzigd.

**Automatische updates:** na de eerste installatie controleert een geplande taak `WinRust-update` (draait als SYSTEM, geen UAC-prompt) bij het opstarten en elk uur als er internet is of er een nieuwe release is (en start op de achtergrond het opschonen van de 30-daagse quarantaine van `rs-du`). De taak downloadt de nieuwe `WinRust.exe` (en elk programma dat een release los meelevert) en controleert elk bestand aan de hand van een manifest dat met de sleutel van het project is ondertekend (een gemanipuleerde of niet-ondertekende release wordt geweigerd); de nieuwe `WinRust.exe` vervangt daarna de geïnstalleerde programma's die afwijken van de meegeleverde versies. Alleen bestanden die al zijn geïnstalleerd, worden vervangen. Een actief programma schakelt over op de nieuwe versie zodra het weer wordt gestart (bij aanmelden of opnieuw opstarten). Op een verbinding met datalimiet (bijvoorbeeld de hotspot van een telefoon) wordt eerst toestemming gevraagd voordat een release wordt gedownload. Logboek: `%ProgramData%\plugin-launcher\install.log` (regels met `autoupdate:`). Schakel de taak `WinRust-update` uit in Taakplanner om dit uit te zetten; **WinRust verwijderen** verwijdert de taak.

**Nieuwste samengevoegde builds:** elke push naar `main` uploadt de artefacten **`WinRust`** (x64) en **`WinRust-arm64`** onder **Actions → `build`**, voor als je bugfixes al vóór de volgende release wilt hebben. Je kunt ook **Ontwikkelaarsbuilds ontvangen** inschakelen (standaard uit) in **WinRust Instellingen → WinRust-updates** of in **WinRust Updater**. Controles zijn anoniem. Als automatisch bijwerken voor ontwikkelaarsbuilds aan staat en Alleen melden uit, installeert WinRust geverifieerde, ondertekende builds automatisch. Downloads van niet-ondertekende builds uit Actions gebruiken Git Credential Manager zonder verhoogde rechten en vragen bij elke installatie om bevestiging. Je kunt de stabiele versie terugzetten of wachten op de volgende stabiele release.

**Handmatig bijwerken:** download de nieuwe `WinRust.exe` van de releasepagina, voer het uit als administrator en druk op **Bijwerken…** op de eerste pagina (zichtbaar als minstens één geïnstalleerd onderdeel afwijkt van het installatieprogramma): afwijkende onderdelen zijn aangevinkt; haal het vinkje weg bij wat moet blijven zoals het is en druk op **Bijwerken**. Je instellingen en de opgeslagen oorspronkelijke Windows-waarden blijven behouden.

Het installatieprogramma is in het Engels. In de hoek staat een keuzelijst met talen: English, Русский, 日本語, Português (Brasil), 简体中文, Čeština, Español, Deutsch, Français, Türkçe, 繁體中文（台灣）, 한국어, Українська, العربية, Polski, Nederlands (een tekst zonder vertaling verschijnt in het Engels); dezelfde lijst vind je achter het tandwiel op de balk (**Balkinstellingen → Taal**), en in rust-settings op de pagina Persoonlijke instellingen (**Taal van de interface**). De keuze wordt opgeslagen in `%ProgramData%\WinRust\lang.txt` (`en`, `ru`, `ja`, `pt`, `zh`, `cs`, `es`, `de`, `fr`, `tr`, `zh-TW`, `ko`, `uk`, `ar`, `pl`, `nl`); elk actief WinRust-programma schakelt binnen een seconde over, zonder opnieuw te starten (een venster dat sommige teksten bij het openen opbouwt, zoals menu's of kolomkoppen, toont die in de nieuwe taal zodra het weer wordt geopend).

</details>

## Antiviruswaarschuwingen

Sommige antivirusprogramma's (Kaspersky, ESET, enkele engines op VirusTotal) merken `WinRust.exe` aan als verdacht of verwijderen een van de programma's die het uitpakt. Dit zijn heuristische inschattingen, geen bekende malwarehandtekening. WinRust lijkt verdacht omdat:

- de exe nog niet digitaal is ondertekend;
- de programma's in één bestand zitten en tijdens de installatie worden uitgepakt;
- het doet wat een vervangende shell moet doen: het start zijn programma's bij het aanmelden via geplande taken, luistert naar sneltoetsen met de Win-toets en stopt Verkenner en Windows Search.

Zo controleer je wat je hebt gedownload:

- `Get-FileHash WinRust.exe` moet overeenkomen met de hash in `manifest.txt` van dezelfde release (ondertekend met de sleutel van het project; de automatische updater controleert hetzelfde bestand);
- alle broncode staat in deze repository, en CI bouwt en test elke push.

Meldt het installatieprogramma dat een bestand is verwijderd, dan heeft je antivirusprogramma het weggehaald: zet het terug uit quarantaine en meld het bij de leverancier als fout-positief (de meeste hebben daar een webformulier voor).

## Verwijderen

- **WinRust verwijderen** op de eerste pagina van het installatieprogramma maakt alles ongedaan: Windows Search, de taakbalk, Verkenner en de services komen terug.
- Zonder het installatieprogramma (bijvoorbeeld omdat een antivirusprogramma het heeft verwijderd): **Instellingen → Apps → Geïnstalleerde apps → WinRust → Verwijderen** doet hetzelfde als WinRust verwijderen.
- Eén plugin tegelijk: `plugin-launcher uninstall <plugin>` (zie [Opdrachtregel](#opdrachtregel)).
- Als alles is verwijderd, verdwijnen ook caches en logboeken, en vraagt WinRust of je instellingen moeten worden verwijderd (`--settings` op de opdrachtregel). Mods, niet-opgeslagen tekst uit Kladblok en registerback-ups blijven altijd staan.
- **Als het scherm zonder taakbalk of bureaublad achterblijft:** druk op Ctrl+Alt+Del → Taakbeheer → Nieuwe taak uitvoeren → `explorer.exe`, start daarna het installatieprogramma en druk op WinRust verwijderen.

Bij het verwijderen herstelt `rust-explorer` de opstartwaarden van services en de drempel voor het groeperen van svchost die vóór de installatie zijn opgeslagen. Services waarvan de opstartinstellingen zijn gewijzigd, krijgen ook de status (actief of gestopt) terug die vóór de wijziging is vastgelegd. Oudere installaties kunnen alleen de waarden herstellen die ze hebben opgeslagen.

## Wat wordt er geïnstalleerd

<details>
<summary><b>rust-search</b> · Bestanden zoeken op alle NTFS-stations, Alt+Space</summary>
<br>

Met topbar opent Win+R de modus Uitvoeren: geschiedenis, mappen aanvullen (Tab), Ctrl+Shift+Enter voert uit als administrator. Win+S opent het zoekvenster; Win+Q sluit het actieve venster (instelbaar). Directe resultaten boven de bestanden: een rekenmachine (`2+2*2`, Enter kopieert), Windows-hulpprogramma's en instellingen op naam, `kill <naam>` beëindigt een programma, en de opdrachten van je mods. De **mod-store** staat vastgemaakt boven aan Start (of typ `mods`): mods van de community in de modtaal van WinRust (sneltoetsen, opdrachten voor het zoekvenster, timers, reacties op vensters / batterij / klembord, widgets op de balk, tekstvervangingen; in een sandbox, met de machtigingen zichtbaar vóór het installeren), met de markering **✓ Gecontroleerd door een moderator** als ze zijn beoordeeld en ondertekend ([maak er zelf een](mods/README.md)). Wil je mappen buiten de resultaten houden, zet ze dan in `%APPDATA%\WinRust\search-exclude.txt`, één per regel: `D:\Builds` (die map en alles erin), `W:` (het hele station) of `node_modules` (bestanden of mappen met die naam, waar dan ook); de volgende zoekopdracht gebruikt het bestand. Wil je een station niet meer indexeren, schakel dan de taak `rs-search-<letter>` uit in Taakplanner (administrator): bij opnieuw installeren en bijwerken blijft die uitgeschakeld. Zoek in bestanden met `text:woorden *.rs C:\map` (extensies en map zijn optioneel; standaard: je gebruikersprofiel): leest platte tekst, PDF en Office-documenten, recent gewijzigde bestanden eerst. Er wordt niet op de achtergrond geïndexeerd: de eerste zoekopdracht leest de bestanden en kan minuten duren (het antivirusprogramma scant elk bestand bij het openen), latere zoekopdrachten duren seconden. Wat is ingelezen, wordt bewaard in `%LOCALAPPDATA%\rs-search\content.bin` (een paar honderd MB voor honderdduizenden bestanden).

**Wat het in Windows wijzigt:** Schakelt de Windows Search-service uit, blokkeert SearchHost.exe, verbergt het zoekvak op de taakbalk

</details>

<details>
<summary><b>rtaskmgr-win32</b> · Taakbeheer (opent met Ctrl+Shift+Esc)</summary>
<br>

**Wat het in Windows wijzigt:** `taskmgr.exe` wordt ernaar omgeleid (het systeembestand blijft ongemoeid). Installeert ook de schijfopruimer **rs-du** (de 30-daagse quarantaine wordt op de achtergrond opgeschoond door de updatetaak die elk uur draait, en `--restore` / `--purge` zonder stationsletter gelden voor alle stations). In Instellingen kun je ook de bevestiging uitschakelen die verschijnt voordat meerdere processen of een processtructuur worden beëindigd. De pagina **Snelheid** heeft optionele, omkeerbare schakelaars: profielen Game / Werk (stoppen achtergrondservices, sluiten launchers of synchronisatie-apps en starten ze weer; zolang Game aan staat, krijgen achtergrondprogramma's die een CPU-kern bezet houden de efficiëntiemodus), de stand-bycache van het geheugen wissen (nu, of automatisch zolang topbar draait), geminimaliseerde programma's rustig houden (efficiëntiemodus en lagere geheugenprioriteit zolang topbar draait, volle snelheid zodra een venster wordt hersteld), de processen van het Windows-startmenu, widgets en Telefoonkoppeling blokkeren, één wekelijkse `winget upgrade` in plaats van updaters van derden, Defender-uitsluitingen voor buildcaches en gamebibliotheken, sneller NTFS (geen tijden van laatste toegang, geen 8.3-namen), een hosts-bestand dat advertenties blokkeert, minder achtergrondwerk (Store-apps niet op de achtergrond, geen updates delen via peer-to-peer, geen opstartvertraging, geplande scans van Defender met lage prioriteit), en beveiliging op basis van virtualisatie / geheugenintegriteit uitschakelen (snellere games, zwakkere bescherming van de kernel; vraagt eerst om bevestiging). **Opstarten** toont ook taken bij aanmelden/opstarten en automatisch startende services van derden, met hoeveel elk de laatste keren het opstarten vertraagde (uit het eigen opstartlogboek van Windows). **Wat is er traag** toont stuurprogrammatijd (DPC/interrupts), vastgelopen vensters, een trage schijf en opstarttijden. Verwijderen draait alles terug

</details>

<details>
<summary><b>topbar</b> · Een balk in de stijl van Windows 11: vensters, klok, volume, menu's</summary>
<br>

Pop-upmeldingen zonder Verkenner; Zoeken, Taakweergave en het tandwiel kunnen worden verborgen; een breed zoekveld, tekstgrootte en een knop voor het touchtoetsenbord. Nieuwe opties: de rij apps gecentreerd; elke balk toont alleen de vensters van de eigen monitor; voorbeelden bij klikken als er meerdere vensters zijn; PrtSc legt een gebied vast; aanwijzen in Alt+Tab en de banner van de mod-store kunnen uit. Een klik op een melding toont de volledige tekst, en de netwerklijst heeft een VPN-knop. Sinds v0.8.7: uitlijnvoorbeeld tijdens het slepen, Win+pijltoetsen zonder Verkenner, virtuele bureaubladen via de knop Taakweergave, jumplists van apps, bestanden die je op de knop van een app sleept worden daarin geopend, VPN-tegel en volumemixer in snelle instellingen, een agenda onder de datum van het eiland, een vraag vóór vergrendelen, slaapstand of afsluiten, optionele Prullenbak-knop en GPU-widget, grootte van systeemvakpictogrammen en ruimte tussen pictogrammen. Win+Shift+S opent een werkbalk: leg een gebied, een venster of het volledige scherm vast, als schermafbeelding of als video; Win+Shift+R start en stopt een opname (MP4 met het geluid van de computer en, als je dat inschakelt, de microfoon, in `Videos\Screen Recordings`).

**Wat het in Windows wijzigt:** Verbergt de standaardtaakbalk. Installeert ook **reshell** (sneltoetsen: Win+Ctrl+1/2/3 en Win+\` wisselen van bureaublad (Win+1..9 openen de app-knoppen op de balk), Win+D toont het bureaublad, Win+I opent Instellingen, Win+E het bestandsbeheer; brengt de taakbalk terug als de balk uitvalt), **rs-du** en een blok in je PowerShell-profiel (`zoxide`, `grep`=rg, `ll`=eza, `cat`=bat; doet niets als die ontbreken). Als **rust-settings** ook is geïnstalleerd, opent **Balkinstellingen** de pagina **Topbar** in WinRust Instellingen (indeling met 8 kaarten, livevoorbeelden, eigen editor voor het balkmenu en schakelaars voor de klok en het geluidspictogram). Zonder **rust-settings** opent het tandwiel (of **Balkinstellingen** in het snelmenu van de balk) het losse instellingenvenster met links de secties: Thema en kleuren (de stijl, elke kleur van de balk en de WinRust-vensters, de dekking van de balk), Opgeslagen uiterlijken (je eigen uiterlijken opslaan en ertussen wisselen), Positie en grootte (onder-, boven-, linker- of rechterrand, automatisch verbergen, grootte van balk, pictogrammen en tekst), Knoppen op de balk (gecentreerd of links zoals in Windows 10, Start uiterst links in de hoek, welke knoppen zichtbaar zijn), Vensters en meldingen (uitlijnen, tegels, een balk op elke monitor, Alt+Tab), Taal en Opnieuw instellen; wijzigingen gelden direct, en het toetsenbord werkt ook (pijltoetsen, Enter, Tab, Esc). App-knoppen orden je door ze te slepen. Verder: Start groepeert apps op hun map in het startmenu (vastgemaakte apps blijven bovenaan, de rest blijft in de lijst); met het brede zoekveld aan typ je er direct in en verschijnen de resultaten erboven; ingebouwde widgets voor CPU en geheugen; de balk van elke extra monitor kan eigen systeemvakpictogrammen tonen; een middelklik tijdens het slepen van een venster stuurt het naar de volgende monitor. Installeert ook [View Bar Spotify](plugins/view-bar-spotify/README.md), een widget op de balk die toont wat er speelt (`viewbar` opent hem, `viewbar off` sluit hem).

</details>

<details>
<summary><b>rust-explorer</b> · Bestandsbeheer met tabbladen, en het bureaublad</summary>
<br>

Prullenbak, WSL en OneDrive in het linkerdeelvenster; Openen in Terminal / VS Code; desgewenst alle mappen in één venster; bestanden kopiëren van en naar telefoons. F11 volledig scherm, Ctrl+Y opnieuw uitvoeren, op de achtergrond naar de Prullenbak verwijderen, lijsten van shares op `\\server`, netwerkmappen vastmaken, indelingen van bureaubladpictogrammen opslaan en herstellen, menu's bij slepen met de rechtermuisknop (met bevestiging voor de Prullenbak en uitvoerbare bestanden) en BitLocker-ontgrendeling voor vergrendelde stations.

**Wat het in Windows wijzigt:** Mappen en stations worden erin geopend; **Verkenner is niet langer de shell** (komt vanzelf terug als topbar uitvalt). Past bij nieuwe installaties de opstartinstellingen van InventorySvc en DoSvc en de drempel voor het groeperen van svchost aan, als er een back-up van de waarden kan worden gemaakt. Eigen kopieerfunctie (meerdere bestanden tegelijk op SSD's, zonder buffer voor grote bestanden, voortgang in de statusregel) en via rechtsklik **Comprimeren naar ZIP** (alle kernen) / **Hier uitpakken** (ZIP en 7z), onze eigen ZIP-engine; een `.zip` opent als een map (bladeren, eruit kopiëren, bestanden eruit openen). "Weergeven in map" vanuit andere programma's selecteert het bestand (voor de gangbare mappen: Downloads, Documenten, Bureaublad, Afbeeldingen, Muziek, Video's en vastgemaakte mappen, ook als er geen venster open is); de muisknoppen Terug / Vooruit werken; klik met de rechtermuisknop op het bureaublad om pictogrammen en tekst te verbergen of te schalen, of voor Beeldscherminstellingen en Aan persoonlijke voorkeur aanpassen; de menu's van bureaublad en mappen openen ook cmd of PowerShell als administrator in die map; telefoons en camera's verschijnen onder Draagbare apparaten (bladeren, bestanden openen). Vereist topbar

</details>

<details>
<summary><b>rust-explorer-app</b> · Alleen het bestandsbeheer rust-explorer, naast de gewone Windows-taakbalk ("WinRust Explorer" in Start); topbar is niet nodig</summary>
<br>

**Wat het in Windows wijzigt:** Niets, behalve het bestand en een snelkoppeling

</details>

<details>
<summary><b>wiztree</b> · Een kaart van het schijfgebruik ("WinRust Disk" in Start)</summary>
<br>

**Wat het in Windows wijzigt:** Niets, behalve het bestand en een snelkoppeling

</details>

<details>
<summary><b>photoview</b> · Een snelle fotoviewer</summary>
<br>

**Wat het in Windows wijzigt:** Voegt het toe aan "Openen met" (het wordt niet de standaard)

</details>

<details>
<summary><b>wintools</b> · Eigen Kladblok, Rekenmachine, Register-editor, Logboeken, Apparaatbeheer, Schijfbeheer, mediaspeler en pop-upmeldingen</summary>
<br>

Schijfbeheer kan alleen andere volumes dan het systeemvolume formatteren, vergroten of verkleinen, maken en verwijderen; Meldingen toont alleen de eigen meldingen

**Wat het in Windows wijzigt:** De programma's volgen de gekozen WinRust-stijl. Vervangt Kladblok, Rekenmachine, regedit, Logboeken, Apparaatbeheer, Schijfbeheer en Windows Media Player via IFEO; verwijderen brengt ze terug

</details>

<details>
<summary><b>rust-settings</b> · Instellingen in Rust</summary>
<br>

Instellingen in Rust: beeldscherm (resolutie, vernieuwingsfrequentie), geluid (volume), energiebeheerschema en schijfruimte, volume en apparaatkeuze per app, nachtlamp, instellingen voor **Topbar** (als `topbar` is geïnstalleerd), beeldschermen schikken door te slepen, netwerkadapters, wifi op elke adapter (wachtwoord of 802.1X), VPN en proxy, mobiele hotspot (naam, wachtwoord), Bluetooth, apps, Windows Update, schijfopruiming, thema, overzicht van sneltoetsen, info. De pagina **Snelmenu** schakelt uit wat programma's aan dat menu toevoegen (omkeerbaar, van kracht nadat het bestandsbeheer opnieuw is gestart). Bestandsoverdracht via Bluetooth, ontvangen en verzonden gegevens per adapter, en programma's met grootte en installatiedatum. De pagina **Beveiliging** toont de status van antivirus en firewall, voert een snelle scan, volledige scan of mapscan uit, werkt virusdefinities bij, en toont recente detecties en de status van SmartScreen, geheugenintegriteit, Beveiligd opstarten en de TPM; bescherming uitschakelen opent het eigen venster van Windows. **Live achtergronden:** de pagina Persoonlijke instellingen toont je videoabonnementen van Wallpaper Engine en speelt er een af achter de bureaubladpictogrammen (per beeldscherm, met volume, snelheid, vullen of passend, pauze in games en op volledig scherm); scènes en webachtergronden worden niet afgespeeld. Ook je eigen video's (**Een video toevoegen…**).

**Terminal in het WinRust-uiterlijk:** een schakelaar in Persoonlijke instellingen geeft cmd en PowerShell in Windows Terminal de kleuren van je stijl en laat cmd openen met het logo en een systeemoverzicht (via de waarde AutoRun; als je de schakelaar uitzet, wordt die verwijderd).

**Wat het in Windows wijzigt:** Niets, behalve het bestand en een snelkoppeling. Win+I en de balkmenu's openen dit venster in plaats van Windows-instellingen (alleen een paar zelden gebruikte pagina's openen nog die van het systeem)

</details>

<details>
<summary><b>rust-shortcuts</b> · Sneltoetsinstellingen (<code>WinRust Shortcuts</code> in het startmenu)</summary>
<br>

Sneltoetsinstellingen (`WinRust Shortcuts` in het startmenu): bekijk en wijzig algemene sneltoetsen en sneltoetsen per venster voor de 6 WinRust-hulpprogramma's in de lijst (`rust-search`, `topbar`, `rust-explorer`, `rtaskmgr-win32`, `photoview`, `wiztree`), met toetsopname, controle op conflicten, direct opnieuw laden en herstel van de standaardwaarden. Bewust niet opgenomen in `%APPDATA%\WinRust\shortcuts.txt`: standaardtoetsen van Windows, dialoogvensters en de shell (`Ctrl+C`/`X`/`V`/`A`, `Esc`, `Shift+Delete`, `Alt+Tab`, `Win+1..9`, enz.), `wintools`, `rust-settings` en sneltoetsen van `rust-search`-mods.

**Wat het in Windows wijzigt:** Niets, behalve het bestand, een snelkoppeling en `%APPDATA%\WinRust\shortcuts.txt`.

</details>

<details>
<summary><b>debloat</b> · Uit: telemetrie (ook de geplande taken), diagnostiek, Copilot, Recall, advertenties in Start, Edge op de achtergrond</summary>
<br>

**Wat het in Windows wijzigt:** Services, geplande taken en registerbeleid; oude waarden worden opgeslagen en bij het verwijderen hersteld. **Alleen via de opdrachtregel:** `install debloat --yes`

</details>

<details>
<summary><b>purge</b> · Verwijdert meegeleverde overbodige apps, zoals Tiny11 dat doet · <b>ONOMKEERBAAR, kan niet ongedaan worden gemaakt</b></summary>
<br>

Verwijdert meegeleverde overbodige apps, zoals Tiny11 dat doet: Clipchamp, Nieuws, Weer, Xbox-overlays, Cortana, Widgets, Skype en meer, plus telemetrietaken

**Wat het in Windows wijzigt:** **ONOMKEERBAAR, kan niet ongedaan worden gemaakt.** Apps worden verwijderd voor alle gebruikers en uit de installatiekopie; de Store, Instellingen, Start en runtimes blijven. Voer eerst `purge.exe` uit: dat toont alleen een lijst. **Alleen via de opdrachtregel:** `install purge --yes` (OneDrive, Edge en veelgebruikte apps zoals Outlook en Teams: `purge.exe --apply --onedrive --edge --all`)

</details>

Klik op het WinRust-bureaublad met de rechtermuisknop op een lege plek en schakel **WinRust-thema gebruiken voor pictogrammenu's** in om het bovenste niveau van snelmenu's van pictogrammen aan te passen aan het actieve uiterlijk. Dit staat standaard uit en geldt vanaf de volgende keer dat je een menu opent. Shell-opdrachten en submenu's van extensies behouden hun eigen gedrag; extensies die hun eigen items tekenen, blijven dat doen.

Elke wijziging behalve `purge` is omkeerbaar: verwijderen zet de waarden terug die er daarvoor stonden.

## Stijlen

Het tandwiel aan het linkeruiteinde van de balk opent **Balkinstellingen**; een stijl die je op de pagina **Thema** kiest, geldt direct voor de balk, het bestandsbeheer (rust-explorer) en het zoekvenster (Alt+Space):

<table>
<tr>
<td width="33%" valign="top"><img src="docs/screenshots/styles/normal.webp" alt="Normaal"><br><b>Normaal</b><br><sub>Blauw van Windows 11, de balk onderaan</sub></td>
<td width="33%" valign="top"><img src="docs/screenshots/styles/terminal.webp" alt="Terminal"><br><b>Terminal</b><br><sub>Groen op zwart, Consolas, rechte hoeken</sub></td>
<td width="33%" valign="top"><img src="docs/screenshots/styles/dock.webp" alt="Zwevend dock"><br><b>Zwevend dock</b><br><sub>Een pilvormige balk in het midden; gemaximaliseerde vensters krijgen het hele scherm, het dock schuift daarbij weg en komt terug aan de onderrand</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><img src="docs/screenshots/styles/tiling.webp" alt="Tegels"><br><b>Tegels</b><br><sub>Een dunne balk bovenaan, amberkleurig accent, afgerond zoals Normaal; "De geopende vensters als tegels schikken" verdeelt de geopende vensters over het scherm</sub></td>
<td width="33%" valign="top"><img src="docs/screenshots/styles/road.webp" alt="Witte weg"><br><b>Witte weg</b><br><sub>Licht ivoor met goud: subtiele low-polydriehoeken, sommige met gouden lijnen, achter de balk, de panelen en rust-settings</sub></td>
<td width="33%" valign="top"><img src="docs/screenshots/styles/ruby.webp" alt="Robijn"><br><b>Robijn</b><br><sub>Diep granaatrood met een helder robijnrood accent: een vloeiend verloop van boven naar beneden met een zachte glans, achter de balk en de panelen</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><img src="docs/screenshots/styles/win98.webp" alt="Windows 98"><br><b>Windows 98</b> (BETA)<br><sub>Klassiek grijs met een marineblauw accent, rechte hoeken, Tahoma. 3D-randen op de balk en in Rust Explorer</sub></td>
<td width="33%" valign="top"><img src="docs/screenshots/styles/win7.webp" alt="Windows 7"><br><b>Windows 7</b><br><sub>Glasblauw in Aero-stijl met witte tekst</sub></td>
<td width="33%" valign="top"><img src="docs/screenshots/styles/win11-light.webp" alt="Windows 11 Licht"><br><b>Windows 11 Licht</b><br><sub>De lichte grijstinten van Windows 11 met een blauw accent</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><img src="docs/screenshots/styles/win11-dark.webp" alt="Windows 11 Donker"><br><b>Windows 11 Donker</b><br><sub>De donkere grijstinten van Windows 11 met een lichtblauw accent</sub></td>
<td width="33%" valign="top"><img src="docs/screenshots/styles/oxid.webp" alt="Oxid"><br><b>Oxid</b> (BETA; door <a href="https://github.com/bloodyhill">@bloodyhill</a>)<br><sub>Liquid Glass-dock en -panelen, weergegeven door de GPU; het glas kan worden uitgeschakeld</sub></td>
<td width="33%" valign="top"><img src="docs/screenshots/styles/sakura.webp" alt="Sakura"><br><b>Sakura</b><br><sub>Lichtroze met een zacht verloop van roze naar lila</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><img src="docs/screenshots/styles/lagoon.webp" alt="Lagune"><br><b>Lagune</b><br><sub>Diep groenblauw met een verloop van groen naar blauw</sub></td>
</tr>
</table>

<details>
<summary><b>Opgeslagen uiterlijken, themabestanden en transparantie van voorbeelden</b></summary>

In het instellingenvenster stel je ook de positie van de balk in (onder, boven, links of rechts: een balk aan de zijkant toont alleen pictogrammen en de panelen openen ernaast), de pictogramgrootte en automatisch verbergen. Win+Alt+T plaatst de geopende vensters naast elkaar.

Wil je dat het uiterlijk met Windows meewisselt, open dan **Opgeslagen uiterlijken → Windows volgen** en kies een opgeslagen uiterlijk voor zowel **Licht** als **Donker**. WinRust gebruikt de modus voor **apps** van Windows, ook als Windows verschillende modi voor apps en systeem gebruikt. **Het vaste uiterlijk gebruiken** herstelt je eerdere handmatige instellingen. Ook als je direct een thema kiest of een uiterlijk toepast, stopt het automatisch wisselen.

Het optionele bestand `%ProgramData%\WinRust\windows-looks.txt` bevat `light=<naam van opgeslagen uiterlijk>` en `dark=<naam van opgeslagen uiterlijk>`, één per regel. Bij een onvolledig paar of een verwijderd uiterlijk blijft het vaste uiterlijk in gebruik. Als Windows van modus wisselt, worden de opgeslagen uiterlijken en de bestanden met het handmatige uiterlijk niet overschreven.

De keuze wordt opgeslagen in `%ProgramData%\WinRust\style.txt`.

Voor een groenblauw zwevend dock voeg je de twee regels uit [Mist Teal](assets/themes/mist-teal.txt) toe aan `%ProgramData%\WinRust\themes.txt` (een UTF-8-tekstbestand). Open **Balkinstellingen → Opgeslagen uiterlijken** en kies **Mist Teal Light** of **Mist Teal Dark**.

[Resource colors](assets/themes/resource-colors.txt) voegt er op dezelfde manier nog tien toe: **Resource Blue**, **Purple**, **Green**, **Amber** en **Red**, elk in Light en Dark. Er is één kleur voor elke resource van een pc: CPU, geheugen, schijf, netwerk en GPU. Ze kleuren de balk, het bestandsbeheer, het zoekvenster en hulpprogramma's zoals Kladblok en Rekenmachine; Taakbeheer behoudt zijn eigen kleuren. Voor een eigen uiterlijk kopieer je een regel en wijzig je de naam en de `RRGGBB`-waarden.

Schakel **Transparante achtergrond van voorbeeld** in bij de balkinstellingen (sectie over transparantie) om de randen van Alt+Tab en van venstervoorbeelden op de taakbalk doorschijnend te maken. Vensterkaarten, titels en live miniaturen blijven dekkend. Deze optie staat standaard uit en is onafhankelijk van **Dekking van de balk**.

</details>

## Benchmark

Eenmalige metingen op één computer (Windows 11 IoT Enterprise 10.0.26300, RTX 4060 Laptop, NTFS). Zie ze als orde van grootte, niet als laboratoriumcijfers.

<p align="center"><img src="docs/screenshots/benchmark.webp" alt="Benchmarkgrafiek van WinRust: 185× sneller bestanden zoeken, 64× sneller ZIP-bestanden maken, 8× minder shellgeheugen en 7× snellere mapvensters dan Windows" width="100%"></p>

| Wat | Windows | WinRust | Verschil |
|---|---:|---:|---:|
| Bestanden zoeken op heel C: (`dir /s` tegenover rust-search) | 8.340 ms | 45 ms | **185×** |
| Een mapvenster openen | 420 ms | 60 ms | **7×** |
| Shellgeheugen (vier shellprocessen tegenover explorer.exe) | 366 MB | 46 MB | **8×** |
| 5.000 bestanden in een ZIP inpakken | 48,4 s | 0,75 s | **64×** |

Kortom: **61–99% sneller of kleiner in de tests op grootte en snelheid, gelijk bij CPU in rust en bij het kopiëren van één groot bestand.**

<details>
<summary><b>Alle benchmarkresultaten, kanttekeningen en achtergrondbelasting</b></summary>

| Wat | Windows | WinRust | Verschil |
|---|---|---|---|
| Bestanden zoeken (rust-search op heel C: tegenover `dir /s` op één map) | 8.340 ms | 45 ms | **185×** · 99,5% sneller |
| Hetzelfde tegenover `Get-ChildItem -Recurse` | 16.200 – 28.600 ms | 45 ms | **360–636×** · 99,7–99,8% sneller |
| Een mapvenster openen (rust-explorer, mediaan van 5 keer) | 420 ms | 60 ms | **7×** · 86% sneller |
| Shellgeheugen (topbar + rust-explorer + rs-shell + reshell tegenover explorer.exe) | 366 MB | 46 MB | **8×** · 87% minder |
| Hetzelfde, plus de zoekindex (53 MB) | 366 MB | 99 MB | **3,7×** · 73% minder |
| Grootte van het programmabestand van bestandsbeheer (nu met ZIP en 7z erin) | 3.280 KB | 1.284 KB | **2,6×** · 61% kleiner |
| Grootte van het programmabestand van Taakbeheer | 5.791 KB | 1.186 KB | **4,9×** · 80% kleiner |
| CPU van de balk in rust (topbar na optimalisatie, % van één kern) | 0,00–0,10% (explorer) | 0,05–0,10% | gelijk aan Verkenner |
| 5.000 kleine bestanden kopiëren, ~160 MB (rust-explorer: IFileOperation, de engine van Verkenner, tegenover de eigen kopieerfunctie) | 16,3 s | 2,3 s | **7×** · 86% sneller |
| Eén bestand van 1 GB kopiëren (idem) | 0,58 s | 0,60 s | gelijk |
| Dezelfde 5.000 bestanden in een ZIP inpakken (`Compress-Archive` tegenover Comprimeren naar ZIP van rust-explorer) | 48,4 s | 0,75 s | **64×** · 98% sneller |

Kortom: **61–99% sneller of kleiner in de tests op grootte en snelheid, gelijk bij CPU in rust en bij het kopiëren van één groot bestand.** Kanttekeningen: rs doorzoekt een kant-en-klare MFT-index (en betaalt daarvoor met 53 MB geheugen), terwijl `dir` en PowerShell de schijf helemaal opnieuw doorlopen; explorer.exe draaide tijdens de test nog met zijn vensters, dus de geheugenwinst is iets te gunstig weergegeven; Windows Search en het standaard Taakbeheer zijn niet vergeleken. De kopieer- en ZIP-tests (`cargo test -p rust-explorer --release bench -- --ignored`) zijn één keer uitgevoerd op net geschreven gegevens, dus beide partijen lazen uit de geheugencache; onze ZIP was iets groter (0,9 MB tegenover 0,7 MB) omdat elk bestand op een eigen kern wordt gecomprimeerd.

### Achtergrondbelasting

De programma's die blijven draaien, vóór en na de overstap naar gebeurtenisgestuurd werken in v0.5.7, op dezelfde computer: CPU-tijd gedurende 60 s op een bureaublad in rust (de `TotalProcessorTime` van het proces), privégeheugen en open handles. "Voor" is de build die vlak vóór de overstap was geïnstalleerd.

| Programma | CPU in rust voor | CPU in rust na | Privégeheugen voor | na | Handles voor | na |
|---|---|---|---|---|---|---|
| topbar | 6,3 ms/s (0,63% van een kern) | 0,5 ms/s (0,05%) | 9,2 MB | 7,7 MB | 459 | 426 |
| rs-launcher (Alt+Space, verborgen) | 6,3 ms/s (0,63%) | 0 | 12,7 MB | 1,4 MB | 800 | 110 |
| rs-shell | 2,1 ms/s (0,21%) | 0 | 1,2 MB | 1,3 MB | 95 | 102 |
| rs (service voor de zoekindex) | 0 | 0,26 ms/s | 59,6 MB | 56,7 MB | 70 | 70 |

Wat er is veranderd: de balk volgt venstergebeurtenissen in plaats van twee keer per seconde alle vensters op te vragen, en tekent de achtergrond één keer in plaats van bij elk beeld; rs-launcher vernieuwt niet meer elke 2 s de hele proceslijst; rs-shell start geen reg.exe meer en maakt geen momentopnamen van processen meer. De rij over CPU in rust in de tabel hierboven is op een andere manier gemeten, vóór dit werk.

</details>

## Community

<p align="center">
  <a href="https://discord.gg/5H4r7kBsxP"><img src="https://img.shields.io/badge/Discord-WinRust%20community-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" height="42"></a>
</p>
<p align="center">Vragen, hulp, ideeën en je setups: chat met andere gebruikers en de ontwikkelaar, in het Engels en Russisch.</p>

- **Een bug gevonden of een wens?** [Open een issue](https://github.com/HuhDept/WinRust/issues/new). Vermeld je Windows-versie en welke plugins zijn geïnstalleerd; gaat het om het installatieprogramma, voeg dan het einde van `%ProgramData%\plugin-launcher\install.log` toe. Engels of Russisch, allebei prima.
- **Pull requests zijn welkom.** Eén bugfix of één functie per PR, gebouwd en getest (`cargo test --workspace`). Grote PR's met veel verschillende wijzigingen zijn moeilijk te beoordelen en worden gesloten.
- **Vertalingen** staan in de code: de macro's `t!` / `tf!` in `common/`. Een nieuwe taal voeg je daar toe en bij elke tekst.

## Stergeschiedenis

<p align="center">
  <a href="https://star-history.com/#HuhDept/WinRust&amp;Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=HuhDept/WinRust&amp;type=Date&amp;theme=dark">
      <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=HuhDept/WinRust&amp;type=Date">
      <img alt="Grafiek van de stergeschiedenis van HuhDept/WinRust" src="https://api.star-history.com/svg?repos=HuhDept/WinRust&amp;type=Date" width="100%">
    </picture>
  </a>
</p>

## Bijdragers

<p align="center">Dank aan iedereen die WinRust helpt bouwen.</p>
<p align="center">
  <a href="https://github.com/HuhDept/WinRust/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=HuhDept/WinRust" alt="Bijdragers aan WinRust">
  </a>
</p>

## Voor ontwikkelaars

### Hoe de onderdelen samenhangen

```mermaid
flowchart LR
  installer["WinRust.exe<br/>plugin-launcher"]

  subgraph shell["Shell"]
    topbar["topbar"]
    reshell["ReShell"]
    explorer["rust-explorer"]
    rsshell["rs-shell"]
    search["rust-search"]
    launcher["rs-launcher"]
    oxid["oxid-settings"]
    spotify["view-bar-spotify"]
  end

  subgraph tools["Apps en hulpprogramma's"]
    taskmgr["rtaskmgr-win32"]
    rsdu["rs-du"]
    wiztree["wiztree"]
    photoview["photoview"]
    wintools["wintools"]
    settings["rust-settings"]
    wallpaper["rs-wallpaper"]
    shortcuts["rust-shortcuts"]
  end

  installer --> topbar
  installer --> explorer
  installer --> search
  installer --> taskmgr
  installer --> wintools
  installer --> settings
  installer --> shortcuts
  installer --> wiztree
  installer --> photoview

  topbar --> reshell
  topbar --> rsdu
  topbar --> oxid
  topbar --> spotify
  explorer --> rsshell
  search --> launcher
  taskmgr --> rsdu
  settings --> wallpaper
```

Elk onderdeel zit in dat ene installatieprogramma en wordt geïnstalleerd in volgorde van afhankelijkheid. Elke plugin slaat de Windows-waarden op die hij wijzigt, zodat ze bij het verwijderen kunnen worden teruggezet.

### Indeling

```
src/            het installatieprogramma (plugin-launcher.exe)
  main.rs         de plugintabel PLUGINS: naam, teksten, installeren/verwijderen, pictogram
  install/        wat elke plugin wijzigt en hoe dat ongedaan wordt gemaakt (één bestand per plugin)
  cli.rs, ui.rs   de opdrachtregel en het venster; beide roepen dezelfde installatiefuncties aan
common/         winrust-common: taalkeuze (t!/tf!: 16 talen), UI-stijlen en paletten, parser voor uitvoer van reg.exe, NTFS MFT-lezer
plugins/        broncode van elke plugin, elk een eigen crate
ReShell/        reshell (sneltoetsen voor bureaubladen, vangnet voor topbar), wordt met topbar meegeleverd
payload.txt     de exe's die in het installatieprogramma zitten, en waar de build ze neerzet
payload/        die exe's na het bouwen (niet in git)
scripts/        bouwen, bijwerken, uitbrengen
```
Alles is één cargo-workspace (één `Cargo.lock`, elke exe in `target\release`). `plugins/rust-search` wordt apart gebouwd omdat het `panic = "unwind"` nodig heeft (zie `Cargo.toml`).

### Een taal toevoegen

`t!("русский", "english", ja: "日本語", pt: "português", zh: "中文", ko: "한국어", uk: "українська")` en `tf!(…)` geven elke tekst in de huidige taal. Russisch en Engels zijn verplicht; de andere zijn optioneel (`ja:`, `pt:`, `zh:`, `cs:`, `es:`, `de:`, `fr:`, `tr:`, `tw:`, `ko:`, `uk:`, `ar:`, `pl:`, `nl:`) en tonen de Engelse tekst als ze ontbreken. De talen staan in de enum `Lang` in `common/src/i18n.rs`.

### Bouwen

Vereist Windows x64 en Rust stable (1.95+) met de MSVC-toolchain.
```powershell
powershell -ExecutionPolicy Bypass -File scripts\build-all.ps1
```
Resultaat: `target\release\plugin-launcher.exe`, met elke plugin erin. Sluit eerst een geopend installatieprogramma. Tests: `cargo test --workspace` (en `cargo test` in `plugins\rust-search`). CI voert hetzelfde uit bij elke push, voor zowel x64 als ARM64 (`.github/workflows/build.yml`).

| Script | Wat het doet |
|---|---|
| `build-all.ps1` | alles: plugins → `payload\` → installatieprogramma |
| `build-plugins.ps1` | alleen plugins → `payload\` (het installatieprogramma wordt niet opnieuw gebouwd) |
| `update-plugin.ps1 <plugin>` | één geïnstalleerde plugin opnieuw bouwen en installeren zonder het installatieprogramma opnieuw te bouwen (vraagt via UAC om administratorrechten) |
| `user-mode.ps1`, `dev-update.ps1` | ontwikkelaarsmodus: topbar, rust-explorer, rs-shell en reshell vanuit `%LOCALAPPDATA%` boven op Verkenner draaien en vervangen zonder administratorrechten |
| `check.ps1` | clippy en tests van alle drie de projecten; aanwijzingen voor programmeeragents staan in [AGENTS.md](AGENTS.md) |
| `bench.ps1` | de benchmark voor zoeken en Taakbeheer |
| `publish.ps1`, `release.ps1` | committen en pushen; GitHub-release met `WinRust.exe` |

### Opdrachtregel

Vanuit een terminal **met administratorrechten**:
```
plugin-launcher list
plugin-launcher install <plugin>... --yes (een of meer namen, of `all` voor de standaardonderdelen; zonder --yes worden alleen waarschuwingen getoond)
plugin-launcher install <plugin>...|all --dry-run --json
plugin-launcher update <plugin>|all        (opnieuw installeren vanuit payload\ in een cargo-build in target\release)
plugin-launcher uninstall <plugin>
plugin-launcher rollback --yes [--settings] (alles verwijderen)
plugin-launcher try [minuten]            (de balk 15 min vanuit een tijdelijke map, daarna alles zoals het was)
plugin-launcher autoupdate               (nu één keer op updates controleren: wat de taak WinRust-update uitvoert)
```

Voer vóór het installeren `plugin-launcher install rust-explorer topbar --dry-run --json` uit. Dit schrijft één JSON-object naar stdout met een array `components`. Elk item heeft een `order` (vanaf 1), een `name` en een `warning`. Zo staat `topbar` vóór `rust-explorer`, ook als je het als tweede noemt. Dit is de volgorde waarin `install` de gekozen onderdelen behandelt. Een echte installatie slaat onderdelen over die al zijn geïnstalleerd. De proefuitvoering laat instellingen en bestanden ongemoeid, ook de taal van het installatieprogramma. Gebruik beide opties zonder `--yes` of `--lang`.

Wil je `rust-explorer` meenemen in een nieuwe installatie van alles, voer dan `plugin-launcher install all rust-explorer --yes` uit. Als `topbar` al is geïnstalleerd, kun je `rust-explorer` los installeren.
Meerdere plugins in één opdracht worden geïnstalleerd in de volgorde van de tabel (topbar vóór rust-explorer); als er een mislukt, gaat de rest door. Afsluitcodes: 0 gelukt, 1 fout (minstens één plugin mislukt), 2 onjuiste argumenten of geen `--yes`. Zonder argumenten wordt het venster geopend. Installatielogboek: `%ProgramData%\plugin-launcher\install.log`.

### Compatibiliteit met het native bureaublad

Voor wallpaperprogramma's en bureaubladorganizers die het bureaublad van Windows Verkenner nodig hebben,
ondersteunt de overlay een optionele [modus met het native bureaublad](docs/native-desktop.md).
De taakbalk en hulpprogramma's van WinRust blijven dan actief, terwijl Windows de bureaubladpictogrammen en menu's beheert.

### Een plugin toevoegen

1. Een crate in `plugins/<naam>`, toegevoegd aan `members` in de hoofd-`Cargo.toml`.
2. Een regel in `payload.txt`.
3. `src/install/<naam>.rs` met functies voor installeren en verwijderen (en een `mod`-regel in `src/install/mod.rs`). Sla de oorspronkelijke waarden op voordat je iets wijzigt, zodat ze bij het verwijderen kunnen worden teruggezet.
4. Een item in `PLUGINS` (`src/main.rs`). Het venster, de hoogte ervan en de opdrachtregel nemen het vanzelf over.

## WinRust Store

WinRust bewaart geen projectgegevens: elk project levert zijn eigen `winrust.toml`, media en downloads, en WinRust houdt alleen een index bij van goedgekeurde projecten en bestandshashes. Goedkeuringen zijn vastgelegd op een commit plus een SHA-256-hash (ook voor afbeeldingen). Installeren gebeurt per gebruiker, nooit als administrator. Zie `docs/store.md` voor de volledige specificatie en `docs/examples/winrust.toml` voor een voorbeeldmanifest.

## Licentie

Naar keuze gelicentieerd onder [MIT](LICENSE-MIT) of [Apache-2.0](LICENSE-APACHE).

---

<p align="center">
  <img src="assets/logo.svg" alt="" width="42"><br>
  <sub>Gemaakt met Rust · <a href="https://discord.gg/5H4r7kBsxP">Discord</a> · <a href="https://github.com/HuhDept/WinRust/issues/new">Een bug melden</a> · Geef de repo een ster als WinRust je helpt</sub>
</p>
