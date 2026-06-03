# VŠ efektivně static deploy

Statická verze pro Vercel bez npm/pnpm instalace.

Přidané stránky:
- `/balicky/deadline`
- `/deadline`
- `/balicky/prakticka-cast`
- `/balicky/prakticka`
- `/prakticka-cast`

Do GitHubu nahrávejte pouze obsah tohoto ZIPu. V repozitáři nemá být `package.json`, `App.jsx`, `vite.config.js`, `tailwind.config.js` ani jiné zdrojové instalační soubory.


## AI balíček v1

Přidána statická stránka balíčku `Piš s AI text jako člověk`.

Dostupné adresy:
- `/balicky/ai`
- `/ai`
- `/balicky/pis-s-ai-text-jako-clovek`
- `/pis-s-ai-text-jako-clovek`
- `/balicky/ai-text`

Projekt je stále statický, bez `package.json`, aby Vercel nic neinstaloval.


## Route fix

Opraveno `vercel.json`: konkrétní statické stránky jako `/balicky/ai` jsou nyní přesměrované na vlastní `index.html` před obecným fallbackem na hlavní stránku.


## AI button link fix

Na stránce `/balicky` opraveno tlačítko balíčku AI:
- z `#kontakt-balicky`
- na `/balicky/ai`


## Teorie balíček v1

Přidána statická stránka `Teorie na pohodu za 2 hodiny`.

Dostupné adresy:
- `/balicky/teorie`
- `/teorie`
- `/balicky/teorie-za-2-hodiny`
- `/teorie-za-2-hodiny`
- `/balicky/teorie-na-pohodu`

Na stránce `/balicky` je tlačítko balíčku teorie přesměrováno na `/balicky/teorie`.


## Metodika balíček v1

Přidána statická stránka `Metodika pro líné a dálkaře`.

Dostupné adresy:
- `/balicky/metodika`
- `/metodika`
- `/balicky/metodika-pro-line-a-dalkare`
- `/metodika-pro-line-a-dalkare`
- `/balicky/metodika-vyzkumu`

Na stránce `/balicky` je tlačítko balíčku metodiky přesměrováno na `/balicky/metodika`.


## Vše v jednom balíček v1

Přidána statická stránka `Nálož všeho v jednom`. Hlavní cesta: `/balicky/vse-v-jednom`.


## Kontakt stránka v1

Přidána statická stránka `/kontakt` a alias `/contact`.

Navigace v projektu byla přesměrována z původního anchoru `/#kontakt` na samostatnou stránku `/kontakt`.


## Detail fix v1

Úpravy:
- nové vtipné logo s dronem a textem `VŠ efektivně`
- odstraněna položka `Co najdeš` z desktopové i mobilní navigace
- položka `Blog` přejmenována na `Články pro závěrečné práce`
- sjednocena a zjemněna typografie odstavců v tmavém úvodním bloku
- upraveny čtyři úvodní karty směrem k čistšímu Fluent/Microsoft stylu


## Home cards v2 fixed

Oprava po bílé obrazovce:
- návrat ke stabilnímu JS bundlu
- bez přímého přepisování minifikovaného JS
- nové úvodní karty se aplikují bezpečným DOM enhancementem po načtení stránky
- přidány čtyři obrazové panely s metodikem


## Typography polish v1

Úpravy:
- sjednocena odstavcová typografie na Segoe UI / Microsoft styl
- zmenšené řádkování odstavců napříč webem
- mírně menší odstavcový text
- ostřejší vykreslení textu
- nadpisy ponechány výrazné, ale s kultivovanějším display font fallbackem


## Detailfix v7
- stavěno ze stabilní verze v5
- odstraněny rizikové DOM skripty, které rozbíjely horní statistické karty
- upraveno pouze lícování obrázků ve čtyřech homepage kartách
- obrázky mají malou mezeru od karty, čistý rádius a žádné další modré linky
- odkaz statistické karty vede na /balicky/statistika


## Detailfix v8
- zmenšené řádkování v horních statistikách
- zmenšené řádkování ve 4 hlavních kartách
- zmenšené řádkování v pravých blocích Pro koho


## Blog v1

Přidána samostatná stránka /blog:
- high-tech holografický carousel kategorií
- Závěrečné práce
- Články ke zkouškám
- Historicko-politologické zajímavosti
- samostatné statické HTML/CSS/JS bez build procesu
- odkazy z homepage na blog přesměrovány na /blog


## Blog v2

- úvodní obrazovka blogu nyní používá vlastní full-width background
- text hero upraven podle zadání
- carousel je posunut přirozeně pod hero sekci


## Blog v3

- zachován horní full-width hero s mozkem
- vložen bílý přechodový pás s vysvětlením rozcestníku
- původní světlý carousel nahrazen prémiovým černým futuristickým carousel modulem
- carousel má 5 modulů: závěrečné práce, zkoušky, historicko-politologické zajímavosti, AI a psaní textu, metodika a výzkum
- samostatný statický HTML/CSS/JS bez build procesu


## Blog v4

- pod bílý pás vložena full-width vesmírná sekce kolem futuristického carouselu
- hvězdné pozadí je animované čistě přes CSS pseudo-elementy, bez videa a bez knihoven
- panel carouselu má jemné modro-fialové svícení kolem hran
- animace respektuje prefers-reduced-motion


## Blog v5

- opravena chyba ve v4, kde pravidlo pro přímé děti future-frame rozbilo absolutní pozice carouselu
- stage, šipky, tečky a spodní nápověda jsou znovu správně pozicované
- vesmírné pozadí a glow efekt zůstávají zachované


## Blog v6

- upraven mezi-pásek pod hero sekcí
- nadpis „Vyberte si oblast, kterou chcete projít“ má ostřejší a méně tučné microsofťácké písmo
- pravý text byl nahrazen novým delším popisem modulů podle zadání
- pásek je vzdušnější a jemněji vizuálně oddělený


## Blog v7

- pravý odstavec v mezi-pásku je na desktopu vertikálně centrovaný vůči levému nadpisu
- ponechán vzdušný layout a microsofťácká typografie z v6


## Blog v8

- přejmenováno 5 modulů futuristického carouselu podle nové struktury:
  1. Závěrečné práce
  2. AI a život
  3. Články ke zkouškám
  4. O jednotlivých univerzitách
  5. Historicko-politologické články
- upraveny popisky karet
- doplněno jemnější typografické pravidlo, aby delší texty nepůsobily natlačeně


## Blog v9
- do futuristického carouselu přidány ikonické stavy přístupu k obsahu
- kombinace ikon: zdarma, zpoplatněno, nebo obojí
- rozdělení podle zadání uživatele


## Blog v10

- zvětšen vnitřní prostor bílého mezi-pásku nad a pod obsahem
- hero sekce ani carousel nebyly ořezány ani jinak zmenšeny


## Blog v11

- upraven velký rámeček s obrázkem na úvodní stránce
- doplněno jemné modro-fialové přechodové pozadí a světelné akcenty
- obrázek zůstává stejný, ale celý blok působí plnější a barevnější


## Premium v13

- přidána nová statická stránka /premium
- přidán alias /clenstvi
- navigace v hlavní React části doplněna o položku „Prémiový obsah“
- navigace blogu doplněna o položku „Prémiový obsah“
- stránka vysvětluje hodnotu prémiového obsahu, tarify a budoucí tok registrace / platby
- zatím bez backendu, bezpečné statické HTML/CSS


## Premium v14

- opraveno nezobrazení položky „Prémiový obsah“ v hlavní navigaci
- přidáno i výraznější tlačítko „Prémiový obsah“ vedle tlačítka balíčků
- JS bundle byl přejmenován z index-BizB1wBQ.js na index-premium-v14.js, aby se nebrala stará cache prohlížeče/Vercelu


## Premium v15

- Blog+ má přepínač Měsíční platba / Roční platba
- měsíční cena Blog+ je 399 Kč / měsíc
- roční cena Blog+ je 1 499 Kč / rok
- cena se mění přímo v kartě přes malý statický JS
- Komplet má cenu 3 999 Kč / rok
- u Kompletu je uvedena původní cena 6 587 Kč a sleva 2 588 Kč


## Premium v16

- ceny Blog+ jsou nově vidět přímo i v přepínačích
- přidán viditelný fallback řádek „Měsíčně 399 Kč“ a „Ročně 1 499 Kč“
- Komplet má výraznější hlavní cenu 3 999 Kč / rok
- změny jsou v /premium i /clenstvi


## Statistika v17

- přidána plnohodnotná stránka /balicky/statistika
- root /statistika přesměrovává na /balicky/statistika
- doplněny dva nové obrázky:
  - /statistika-hero.png
  - /statistika-mikrovlnka.png
- stránka obsahuje hero sekci, cenu 399 Kč, CTA tlačítka, vysvětlení problému a sekci s mikrovlnkou
- JS bundle přejmenován kvůli cache


## Statistika v18

- opraveno tlačítko „Chci přežít statistiku“ na stránce /balicky
- nyní vede přímo na /balicky/statistika
- JS bundle znovu přejmenován kvůli cache


## Statistikа v19
- přepracovaná obsahová sekce pod hero na prémiovější layout
- sloučeny původní dva bloky do jednoho konceptu
- integrovaný obrázek a citace v novém vizuálním uspořádání


## Statistika v20
- opraveno promíchání sekcí po v19
- horní bílá sekce vrácena na koncept se silným nástrojem a malým úkolem
- spodní tmavá sekce ponechána zvlášť pro analogii s párkem a mikrovlnkou
- doplněn lokální asset `statistika-chainsaw-card.png` vycroppovaný z referenčního návrhu


## Statistika v21
- upraveno rozložení bílé premium sekce podle posledního screenu
- zmenšen nadpis a rozvolněn blok vlevo
- hlavní text pod nadpisem jde přes větší šířku
- doladěny rozestupy, velikosti karet a spodní štítek "Méně je zde více"


## Statistika v22
- znovu vložen čistý obrázek motorovky bez rušivých artefaktů
- roztažen a pročistěn hlavní nadpis vlevo
- upraven spodní popisek na „Silný nástroj na jednoduchý úkol? Proč“
- doladěny spacing a poměry v levém bloku statistické sekce


## v23
- přeuspořádané položky v navigaci: Balíčky, Články pro závěrečné práce, O autorovi, Kontakt
- přidané druhé tlačítko v hlavičce: Koupit článek
- upravené hlavní CTA na úvodu na text „Chci mít práci hotovou“ a výraznější vzhled
- odstraněno vedlejší tlačítko s články v hero sekci
- zvýrazněné hodnoty 1000+, ČR + SR a 0 v informačních kartách


## v24
- upraven hlavní hero nadpis na úvodní stránce
- přepsán podnadpis v hero sekci
- hlavní CTA „Chci mít práci hotovou“ zvětšeno a přepracováno do výraznějšího prémiového gradientového stylu


## v25
- hlavní hero nadpis roztažen více do šířky, aby lépe využíval prostor
- zabráněno osamocenému „S“ na konci řádku pomocí nerozdělitelné vazby
- zmenšeno řádkování podnadpisového odstavce pro kompaktnější sazbu


## v26
- upravena spodní homepage sekce s články podle poznámek ze screenu
- změněn hlavní nadpis na „Články jako druhý vstup…“
- zkrácen a zpřesněn popis vlevo
- obě CTA změněny na „Prozkoumat články“
- doladěn vzhled a sazba pravé tmavé karty pro profesionálnější dojem


## v27
- opraven text ve spodní blogové sekci na „Články jako druhý vstup: rychlá pomoc s dílčími kroky či problémy“
- jemně upraveno rozložení nadpisu pro přirozenější sazbu
- lehce zpřesněn doprovodný odstavec vlevo


## v28
- sjednocena typografie čísel ve třech horních informačních kartách
- místo výrazně těžkého řezu je použit jemnější tučný řez, aby ladil s úvodním titulkem


## v29
- upraveno vertikální odsazení hlavní hero sekce na úvodní stránce
- obsah je posunut výš pod navigaci a vzniká víc vizuálního prostoru pod hlavním CTA tlačítkem


## v30
- hlavní hero sekce na úvodní stránce dostala větší horní odsazení pod navigací
- zvětšen byl i spodní volný prostor pod hlavním CTA tlačítkem, aby další sekce nezačínala příliš těsně


## v31
- úvodní hero sekce byla ještě jemně posunuta výš
- pod hlavním CTA tlačítkem byl přidán další volný prostor, aby další sekce nezačínala příliš těsně


## v32
- úvodní sekce: horní mezera pod navigací byla ještě zmenšena přibližně na polovinu
- prvky hero sekce byly posunuty výš, přitom spodní dech sekce zůstal zachovaný a byl lehce navýšen


## v33
- úvodní sekce: prvky byly posunuty ještě výš, přibližně o dvojnásobek poslední úpravy
- změněna byla jen horní mezera první sekce, ostatní části zůstaly beze změny


## v34
- úvodní sekce: všechny prvky první sekce posunuty ještě výš o stejnou vzdálenost jako v předchozí iteraci
- změněna byla jen horní mezera první sekce


## v35
- úvodní sekce: všechny prvky první sekce posunuty ještě výš o stejnou vzdálenost
- pozadí a rozdělení sekcí ponecháno beze změn


## v36
- úvodní sekce: všechny prvky první sekce posunuty ještě jednou o stejnou vzdálenost výš
- nic dalšího neměněno


## v37
- úvodní sekce: všechny prvky první sekce posunuty ještě jednou o stejnou vzdálenost výš
- nic dalšího neměněno


## v38
- sekce „Pro koho je kurz určen“ kompletně přepracována
- nahoře přidán široký horizontální banner s novou ilustrací
- dole nová mřížka 6 karet ve 2 řadách po 3 kartách
- každá karta má vlastní významovou ikonu, jemnější typografii a spodní odkaz „Prozkoumat“
- zachovány původní texty karet


## v39
- sekce Pro koho: mřížka karet upravena na 3 sloupce a 2 řady na desktopu


## v40
- sekce Pro koho: banner nahrazen novou širší ilustrací
- karty v sekci Pro koho: jemnější zaoblení rohů
- ikonky v kartách: zmenšené rámečky i samotné ikony


## v41
- statistické / důkazní karty: zvýrazněné hodnoty změněny na jemnější medium/semi-bold vzhled a tmavě břidlicovou barvu


## v56
- přidán jemný scroll reveal efekt ve stylu Microsoft/Azure
- animují se hlavní sekce, karty a větší obsahové panely od druhé obrazovky níže
- hero sekce zůstává stabilní bez animace
- použity pouze opacity a transform kvůli výkonu
- respektuje prefers-reduced-motion


## v57
- scroll reveal efekt zesílen a opraven tak, aby byl viditelný
- hero sekce zůstává bez animace
- sekce a karty se zjevují/přisouvají pomocí opacity + transform
- přidán fallback pro případ, že IntersectionObserver nezachytí první prvky


## v58
- scroll reveal opraven: animují se vnitřní bloky sekcí a karty, nikoli celé dlouhé sekce
- výraznější posun zespodu, pozdější spuštění ve viewportu
- přidán retry a MutationObserver pro jistotu po renderu Reactu
