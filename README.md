# iFocus – Kalendár tímu

Jednoduchý zdieľaný kalendár neprítomností (dovolenka, PN/OČR, home office, náhradné voľno, služobná cesta) a firemných akcií. Beží zadarmo na **GitHub Pages** – netreba server ani databázu.

## Ako to spustiť (cca 5 minút)

1. Prihlás sa na **github.com** → vpravo hore **+** → **New repository**.
2. Názov napr. `kalendar` → zvoľ **Public** → **Create repository**.
3. Na stránke repozitára klikni **uploading an existing file** (alebo *Add file → Upload files*).
4. Pretiahni tam súbory **index.html**, **udalosti.json** a **README.md** → dole **Commit changes**.
5. V repozitári choď na **Settings → Pages**.
   V časti *Build and deployment* nastav **Source: Deploy from a branch**, **Branch: main**, priečinok **/ (root)** → **Save**.
6. Po 1–2 minútach sa hore zobrazí odkaz, napr. `https://tvoje-meno.github.io/kalendar/`. Ten pošli kolegom.

## Ako pridávať záznamy

- V aplikácii klikni **+ Pridať** (alebo na konkrétny deň) a vyplň formulár. Pri dovolenke ukáže počet pracovných dní bez víkendov a sviatkov.
- Zmeny sa najprv uložia **iba v tvojom prehliadači** (zobrazí sa žltý pruh).
- Aby ich videli všetci: klikni **Stiahnuť udalosti.json** → na GitHube otvor repozitár → **Add file → Upload files** → nahraj stiahnutý súbor (prepíše starý) → **Commit changes**. Do 1–2 minút ho uvidia všetci.

Odporúčanie: záznamy nech spravuje jedna osoba (napr. HR), ostatní kalendár len pozerajú.

## Úprava priamo na GitHube

Súbor `udalosti.json` sa dá upraviť aj priamo na GitHube (ikona ceruzky). Formát záznamu:

```json
{ "typ": "dovolenka", "zamestnanec": "miska", "od": "2026-12-22", "do": "2026-12-31", "poznamka": "nepovinné" }
```

Typy: `dovolenka`, `pn`, `homeoffice`, `volno`, `sluzobna`, `akcia` (pri akcii namiesto `zamestnanec` použi `"nazov": "..."`).

Členovia tímu: Miška (`miska`), Peter (`peter`), Michal (`michal`), Lenka (`lenka`), Mária (`maria`), Bianka (`bianka`), Zuzana (`zuzana`), Matúš (`matus`). Do poľa `zamestnanec` píš kód v zátvorke.

## Sviatky

Aplikácia sama počíta slovenské dni pracovného pokoja (vrátane Veľkej noci) a zohľadňuje, že v roku 2026 nie sú voľnom 8. máj a 15. september. Ak sa zákon zmení, uprav v `udalosti.json`:

```json
"sviatky": {
  "pridat": [ { "datum": "2027-09-01", "nazov": "Deň Ústavy SR" } ],
  "zrusit": [ "2027-05-08" ]
}
```

## Ďalšie

- **⋯ → Exportovať .ics** – stiahne záznamy na import do Google / Outlook kalendára.
- Filter hore umožní zobraziť len jedného zamestnanca alebo len firemné akcie.
- Pozor: repozitár typu Public je verejný – nedávaj do poznámok citlivé údaje (napr. diagnózy pri PN).
