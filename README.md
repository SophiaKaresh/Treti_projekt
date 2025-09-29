# Project_3 - Election Scraper
Tento program slouží ke stažení a zpracování výsledků voleb z portálu **volby.cz** pro zvolený **okres** a uložení do CSV. 
Vstupem programu je URL stránky typu **ps3** (seznam okresů pro dané volby) a výstupní název CSV.

## Stručné seznámení s programem
1. Načte stránku **ps3** (seznam okresů) --> najde řádek s požadovaným okresem.
2. Z tohoto řádku si uloží odkaz **ps32 – Výběr obce**.
3. Program prohledá **všechny obce** v okrese a u každé se pokusí načíst souhrnnou tabulku (voliči, obálky, platné + hlasy stran),
pokud obec obsahuje **seznam okrsků**, prohledá jednotlivé okrsky a následně **sečte** jejich výsledky.
4. Výstup uloží do **CSV** .

### Kritéria
--> Knihovna "requests" v Pythonu.
--> Knihovna "beautifulsoup4" v Pythonu.

#### Instalace

#### 1) Stažení souboru
Uložit program "main.py" do vašeho projektu.

#### 2) Vytvoření a aktivace virtuálního prostředí
```bash
python3 -m venv .venv
source .venv/bin/activate
```

#### 3) Instalace knihoven
```bash
pip install requests beautifulsoup4
```

##### Spuštění programu
Syntaxe:

```bash
python3 main.py <URL_ps3> <vystupni_soubor.csv>
```

##### Příklad:
```bash
python3 main.py "https://www.volby.cz/pls/ps2017nss/ps3?xjazyk=CZ" "vysledky_benesov.csv"
```

--> (zkrácený výstup)
```
Výchozí stránka: https://www.volby.cz/pls/ps2017nss/ps3?xjazyk=CZ
Okres 'Benešov' -> https://www.volby.cz/pls/ps2017nss/ps32?xjazyk=CZ&xkraj=2&xnumnuts=2101
Hotovo: 529303 Benešov
Hotovo: 529301 Bystřice
... (další obce)
Uloženo do: vysledky_benesov.csv
```

###### DŮLEŽITÉ!!
Oddělovačem v .csv souboru je znaménko ";".
