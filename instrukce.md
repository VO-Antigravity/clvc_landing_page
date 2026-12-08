# Vstupní stránky pro marketingové kampaně – školení ICT Pro

Projekt tvoří jednostránkové vstupní stránky (landing pages), které zvou potenciální zákazníky na školení ICT Pro. První stránka: kurz CLVC (Claude AI – vibe coding), soubor `index.html`. Pro další školení vznikají další stránky podle stejného postupu.

## Zadání a formát

- Výstup je **jeden samostatný soubor HTML** (CSS a JS uvnitř, bez externích závislostí). Má jít nahrát kamkoli (hosting, GitHub Pages).
- Jazyk stránky: **čeština**. Komunikace s uživatelem také česky.
- Zdrojem obsahu je vždy stránka kurzu na https://www.skoleni-ict.cz (zadá uživatel URL).

## Postup

1. Načti stránku kurzu (agent `web-fetch`) a vytáhni fakta: název, kód kurzu, popis, cíle, osnova, cílovka, předpoklady, délka, cena (bez DPH i s DPH), formy výuky, termíny a místa, lektoři, certifikát/materiály, kontakt, odkazy na objednávku. **Nic nevymýšlej.** Co na stránce chybí, na landing page neuváděj, případně to uživateli řekni.
2. Napiš `index.html` (u dalších kurzů pojmenuj soubor podle kódu kurzu, např. `clprg1.html`, nebo založ podsložku).
3. Ověř vzhled v prohlížeči (Browser pane), hlavně mobil (375 px) i desktop. Prohlédni celou stránku, ne jen úvod.
4. Na konci uveď, co jsi ověřil a co ne, a které údaje je třeba doplnit nebo potvrdit.

## Struktura stránky (osvědčená)

Hlavička s logem a tlačítkem „Vybrat termín“ (lepivá) → hero (nadpis s hlavním přínosem, krátký lead, 2 tlačítka, klíčová fakta, ukázka) → co si účastník odnese → pro koho je kurz → program (bloky osnovy) → tabulka termínů s odkazy „Objednat“ → cena a co zahrnuje → časté otázky → závěrečná výzva k akci → patička s kontaktem a odkazem na plnou stránku kurzu. Na mobilu přilepené spodní tlačítko „Vybrat termín“.

- **Obchodní podmínky jsou povinné na každé stránce.** Před patičku (uvnitř `<main>`) vlož celou sekci `id="obchodni-podminky"` doslova ze souboru `obchodni-podminky.fragment.html`, její CSS z `obchodni-podminky.fragment.css` přidej do `<style>` a do patičky dej odkaz `#obchodni-podminky`. Text neměň ani nezkracuj.
- Každý termín odkazuje přímo na objednávku: `https://www.skoleni-ict.cz/Objednavka_kurzu.aspx?K=<KÓD>&T=<ID_TERMÍNU>`.
- Uváděj cenu bez DPH i s DPH, pokud ji stránka kurzu obsahuje.
- Neuváděj do ceny nic, co stránka kurzu výslovně nezmiňuje (např. občerstvení). Při pochybnosti to upozorni v závěrečné zprávě.
- Nabídni uživateli doplnění UTM parametrů do odkazů (měření kampaní) nebo formulář pro zájemce.

## Vizuální styl (shodný s webem skoleni-ict.cz)

- Barvy: text a tmavé plochy `#381a0c`, pozadí `#f4f3f2`, bílé sekce `#fff`, akcent žlutá `#ecac00` (hover `#d09600`), světle žlutá `#fff0cd`, sekundární text `#563b2c`, odkazy `#6e8792`, linky `#ede8e0`.
- Text na žlutém akcentu je vždy tmavě hnědý (ne bílý, kvůli kontrastu). Tlačítka: žluté, hnědý text, velká písmena, **hranaté rohy (radius 0)**.
- Nadpisy a tlačítka: font **VAG Rounded Black** (`font-family: vag-black`), velkými písmeny. Běžný text: Arial/Helvetica 16 px.
- Nadpisy sekcí mají žluté podtržení (4 px), karty žlutý horní proužek, hlavička žlutý spodní okraj.
- Font i logo jsou **vložené přímo do souboru** (font jako base64 woff2, logo jako base64 SVG v `<img>`), aby stránka nezávisela na cizích zdrojích (font z webu ICT Pro nemá CORS hlavičku, takže by se z jiné domény nenačetl).
  - Logo: `https://www.skoleni-ict.cz/css/design/ictpro-logotype.svg`
  - Font: `https://www.skoleni-ict.cz/fonts/vag-rounded-ce-black.woff2`
  - Nejpohodlnější je zkopírovat font-face a logo z existujícího `index.html`, nestahovat znovu.
- Hotové CSS vzor: `<style>` blok v `index.html` (proměnné `--acc`, `--ink`, `--head` atd.).

## Poznámky k prostředí

- Na tomto počítači (Windows) není Python ani Node. Hromadné úpravy souborů dělej přes PowerShell nebo nástroj Edit/Write. Při zápisu HTML používej UTF-8 bez BOM.
- Dočasné soubory patří do scratchpad složky, ne do projektu.
