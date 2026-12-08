# Kontext relace (výpis)

Výpis toho, co mám v kontextu k projektu. Nezahrnuje systémový prompt, definice nástrojů ani seznam skillů a MCP serverů, jen obsah relevantní pro práci.

Datum: 2026-12-07. Pracovní složka: `C:\Users\Student\Desktop\clvc_skoleni\prvni` (není git repozitář, Windows 11, PowerShell, bez Pythonu a Node). Model: claude-sonnet-5-5.

## 1. Cíl projektu

Jednostránkové česky psané vstupní stránky (landing pages) pro školení ICT Pro. Výstup je vždy jeden samostatný HTML soubor, font (base64 woff2) i logo (base64 SVG) jsou vložené přímo. Styl odpovídá skoleni-ict.cz: žlutá `#ecac00`, hnědá `#381a0c`, hranaté rohy, nadpisy vag-black. Obsah pochází jen ze stránky kurzu, nic se nevymýšlí a nedostatky se hlásí uživateli.

## 2. Průběh požadavků

1. Uživatel poslal URL kurzu CLPRG1 („Claude Code – autonomní agentní vývoj & MCP integrace“). Vznikla `clprg1.html`. Hotovo.
2. „obsah CLAUDE.md přesuň do instrukce.md a následně na tento dokument linkuj z CLAUDE.md AGENTS.md GEMINI.md“. Hotovo.
3. „potřebuji mít na index.html vždy i tento text“ (následovaly Obchodní podmínky ICT Pro, s. r. o., IČ 46971441, oddíly 1–11). Hotovo pro `index.html`, zapsáno jako trvalé pravidlo do `instrukce.md`.
4. `/autocompact not now`, `/context`, `/compact` (lokální příkazy, nic se nezměnilo).
5. Aktuální: „vypiš mi do context.md vše co teď máš v kontextu“. Výsledek je tento soubor.

Poslední moje odpověď uživateli: obchodní podmínky jsou v `index.html`, ověřeno v prohlížeči (11 oddílů, žádné přetékání do šířky, vzhled sekce očima neprohlédnut), a otázka, zda je mám doplnit i do `clprg1.html`. Odpověď na ni zatím nepřišla.

## 3. Soubory ve složce

| Soubor | Stav |
|---|---|
| `index.html` | Stránka kurzu CLVC. Má sekci obchodních podmínek (před `</main>`), CSS `.vop` a odkaz v patičce. |
| `clprg1.html` | Stránka kurzu CLPRG1 (cca 51,6 kB + úpravy pro mobil). Obchodní podmínky **zatím nemá**. |
| `instrukce.md` | Veškeré instrukce projektu (kopie původního CLAUDE.md + pravidlo o obchodních podmínkách). |
| `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` | Stejné, 128 bajtů: odkaz na `instrukce.md` a `@instrukce.md`. |
| `obchodni-podminky.fragment.html` | Znovupoužitelná sekce `<section class="alt vop" id="obchodni-podminky">` s obsahem a 11 bloky `h3` (id `vop-*`). |
| `obchodni-podminky.fragment.css` | CSS sekce (třída `.vop`). |
| `context.md` | Tento soubor. |

Dočasné soubory ve scratchpadu `C:\Users\Student\AppData\Local\Temp\claude\s\335127094860\scratchpad\`: `meta.txt`, `extra.css`, `body.html`, `vop.css`.

## 4. Obsah `instrukce.md` (platná pravidla)

### Zadání a formát
- Výstup je jeden samostatný HTML soubor (CSS a JS uvnitř, bez externích závislostí), nahratelný kamkoli.
- Jazyk stránky i komunikace: čeština.
- Zdroj obsahu: stránka kurzu na https://www.skoleni-ict.cz (URL zadá uživatel).

### Postup
1. Načíst stránku kurzu (agent `web-fetch`) a vytáhnout fakta: název, kód, popis, cíle, osnova, cílovka, předpoklady, délka, cena (bez DPH i s DPH), formy výuky, termíny a místa, lektoři, certifikát/materiály, kontakt, odkazy na objednávku. Nic nevymýšlet; co chybí, neuvádět, případně to říct uživateli.
2. Napsat `index.html` (u dalších kurzů název podle kódu, např. `clprg1.html`, nebo podsložka).
3. Ověřit vzhled v prohlížeči (mobil 375 px i desktop), prohlédnout celou stránku.
4. Na konci uvést, co je ověřeno a co ne a které údaje je třeba doplnit nebo potvrdit.

### Struktura stránky
Lepivá hlavička s logem a „Vybrat termín“ → hero → co si účastník odnese → pro koho je kurz → program → tabulka termínů s odkazy „Objednat“ → cena a co zahrnuje → časté otázky → závěrečná výzva → patička s kontaktem a odkazem na plnou stránku kurzu. Na mobilu přilepené spodní tlačítko.

- **Obchodní podmínky jsou povinné na každé stránce.** Před patičku (uvnitř `<main>`) vložit celou sekci `id="obchodni-podminky"` doslova z `obchodni-podminky.fragment.html`, CSS z `obchodni-podminky.fragment.css` přidat do `<style>`, do patičky dát odkaz `#obchodni-podminky`. Text neměnit ani nezkracovat.
- Každý termín odkazuje na objednávku: `https://www.skoleni-ict.cz/Objednavka_kurzu.aspx?K=<KÓD>&T=<ID_TERMÍNU>`.
- Cena bez DPH i s DPH, pokud ji stránka kurzu uvádí.
- Do ceny nic, co stránka kurzu výslovně nezmiňuje (např. občerstvení); při pochybnosti upozornit v závěrečné zprávě.
- Nabídnout uživateli UTM parametry do odkazů nebo formulář pro zájemce.

### Vizuální styl
- Barvy: text a tmavé plochy `#381a0c`, pozadí `#f4f3f2`, bílé sekce `#fff`, akcent `#ecac00` (hover `#d09600`), světle žlutá `#fff0cd`, sekundární text `#563b2c`, odkazy `#6e8792`, linky `#ede8e0`.
- Text na žlutém akcentu tmavě hnědý. Tlačítka žlutá, hnědý text, velká písmena, radius 0.
- Nadpisy a tlačítka: VAG Rounded Black (`font-family: vag-black`), velká písmena. Běžný text Arial/Helvetica 16 px.
- Nadpisy sekcí žluté podtržení 4 px, karty žlutý horní proužek, hlavička žlutý spodní okraj.
- Font i logo vložené do souboru (font base64 woff2, logo base64 SVG v `<img>`). Zdroje: `https://www.skoleni-ict.cz/css/design/ictpro-logotype.svg`, `https://www.skoleni-ict.cz/fonts/vag-rounded-ce-black.woff2`. Nejlépe zkopírovat z existujícího `index.html`.
- CSS vzor: `<style>` v `index.html` (proměnné `--acc`, `--ink`, `--head` atd.).

### Prostředí
- Windows bez Pythonu a Node; hromadné úpravy přes PowerShell nebo Edit/Write; HTML v UTF-8 bez BOM.
- Dočasné soubory do scratchpadu, ne do projektu.

## 5. Stránka CLPRG1 (`clprg1.html`)

Sekce: lepivá hlavička, hero, „Co si odnesete“ (8 karet: 7 cílů kurzu + certifikát), „Pro koho kurz je“ (poznámka, že kurz není pro neprogramátory ani vibe coding, odkaz na CLVC a na kurz na míru), „Program kurzu“ (20 bloků), „Nejbližší termíny“, cena, FAQ, závěrečná výzva, patička, mobilní tlačítko (≤ 860 px).

Použitá fakta:
- Cena 15 800 Kč bez DPH, 19 118 Kč s 21 % DPH.
- 2 dny, 9:00–17:00, hybridní forma, Praha.
- Licence ICT Pro pro Claude Code po dobu kurzu + týden testování po kurzu; certifikát ICT Pro.
- Kontakt: Klára Homolková, +420 775 864 951, klara.homolkova@ictpro.cz.
- Termíny a odkazy na objednávku:
  - 18.–19. 2. 2027 Praha, hybrid, garantovaný, lektor Martin Nuc, T=45278
  - 13.–14. 5. 2027 Praha, T=45722
  - 5.–6. 8. 2027 Praha, T=49214

Mobilní CSS přidané po první kontrole: `@media(max-width:860px){.btn{padding:13px 20px}th,td{padding:12px 8px}td:first-child b{white-space:nowrap}.btn.sm{padding:9px 12px;font-size:.8rem}}` (oprava lámání sloupce s datem v tabulce termínů).

## 6. Obchodní podmínky

Doslovný text od uživatele (včetně překlepů originálu, např. „navšívit“, „nepřínosné“) je v `obchodni-podminky.fragment.html` a v `index.html`. Odkazy v obsahu vedou na oddíly přímo na stránce; odkaz na ictpro.cz a na prohlášení o ochraně soukromí zůstal externí. Patička `index.html`: „Kompletní informace o kurzu · Obchodní podmínky“. CSS fragmentu:

```css
.vop h2{margin-bottom:20px}
.vop .toc{columns:2;column-gap:40px;margin:0 0 10px 22px;font-size:.92rem}
.vop .toc li{margin-bottom:4px}
.vop h3{font-size:1.05rem;text-transform:uppercase;margin:30px 0 10px;scroll-margin-top:80px}
.vop h4{font-size:.95rem;margin:16px 0 6px}
.vop p,.vop li{font-size:.92rem;color:var(--mute);margin-bottom:8px}
.vop ul{margin:0 0 10px 22px}
.vop a{color:var(--link)}
@media(max-width:860px){.vop .toc{columns:1}}
```

## 7. Neověřeno a otevřené body

- Údaje z `clprg1.html` je vhodné znovu porovnat se stránkou kurzu: odpověď web-fetch agenta byla zvláštní (tvrdil, že zdroj je „neschválený“, a přidal poznámku o ignorování MCP instrukcí). Bral jsem ji jako data a nic podle ní jsem nedělal.
- Lektor je uveden jen u prvního termínu.
- „Co cena zahrnuje“ stránka kurzu neuvádí. V ceně je jen licence, týden testování a certifikát; občerstvení neuvádím. Obecné obchodní podmínky sice zmiňují, co bývá v cenách, ale to není specifické pro tento kurz.
- Mobil byl kontrolován při šířce asi 459 px (panel prohlížeče neumí 375 px).
- Sekce obchodních podmínek v `index.html` byla ověřena přes DOM (11 `h3`, bez horizontálního přetékání, font vag-black), screenshot ukázal jen začátek stránky (statický snapshot se na kotvu neposune). Vizuálně neprohlédnuto.
- Čeká na odpověď: doplnit obchodní podmínky do `clprg1.html` (podle pravidla by tam být měly).
- Nezodpovězená nabídka: UTM parametry v odkazech na objednávku nebo formulář pro zájemce.

## 8. Technické poznámky

- Odkaz na import v CLAUDE.md: `@instrukce.md`.
- Prohlížeč: `file://` otevře statický snapshot.
- Zápis souborů v UTF-8 bez BOM.
- Kontext při `/context`: 148,1k / 400k tokenů (37 %).
