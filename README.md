Interaktive lærebøker i matematikk for videregående skole
Dette depotet inneholder interaktive lærebøker, oppgaver og eksamensverktøy utviklet i Python og Jupyter Notebook.

Ressursene er laget for elever og lærere i videregående skole. Elevene kan endre verdier, undersøke matematiske sammenhenger, tegne grafer og kontrollere beregninger direkte i læreboka.

Fag og nivåer
1P
1P-Y
2P
2P-Y
S1 og S2
R1 og R2
Teknologi
Ressursene bruker blant annet:

Python
Jupyter Notebook
NumPy
pandas
matplotlib
SymPy
ipywidgets
Pedagogisk mål
Målet er å gjøre matematikk mer utforskende, visuelt og praktisk. Programmeringen skal ikke erstatte matematisk forståelse, men gi elevene et verktøy for å oppdage mønstre, teste hypoteser og forstå sammenhengen mellom formler, tabeller og grafer.# Matematikk – Interaktive Lærebøker

Dette repository-et inneholder interaktive matematikkressurser for videregående skole, laget med Python og Jupyter Notebook.

Målet er å gjøre matematikk mer utforskende, praktisk og visuelt ved hjelp av kode, forklaringer, oppgaver og interaktive aktiviteter.

Prosjektet er under utvikling og brukes som et digitalt verksted for å lage egne, programmerbare undervisningsressurser.

Sponsing er frivillig støtte til videre utvikling av prosjektet.

Det gir ikke automatisk krav på support, tilgang, spesialtilpasninger eller prioriterte leveranser.

---

## Innhold

Repository-et inneholder foreløpig interaktive notebooks for flere matematikkfag og elevgrupper:

- 1P
- 1P-Y SR,HS og IM
- 1T
- 2P
- 2P-Y
- R1
- R2
- S1
- S2
- yrkesfaglige varianter
- matematikk for HS
- matematikk for IM
- matematikk for SR

Filene er laget som Jupyter Notebooks, slik at elever og lærere kan lese forklaringer, kjøre kode, endre verdier og utforske matematiske sammenhenger direkte.

---

## Hovedidé

Matematikk blir ofte lettere å forstå når man kan undersøke den selv.

I dette prosjektet brukes Python og Jupyter Notebook til å gjøre matematiske ideer mer konkrete.

Elever kan for eksempel:

- endre tallverdier
- kjøre kode på nytt
- se hvordan grafer endrer seg
- undersøke mønstre
- teste hypoteser
- sammenligne metoder
- bruke digitale verktøy til å kontrollere egne beregninger

Målet er ikke at programmering skal erstatte matematisk forståelse.

Målet er at programmering skal støtte matematisk forståelse.

---

## Hvorfor Jupyter Notebook?

Jupyter Notebook passer godt til matematikkundervisning fordi teori, kode, tekst, utregninger, grafer og refleksjon kan ligge på samme sted.

En notebook kan inneholde:

- forklarende tekst
- kodeceller
- regneeksempler
- grafer
- tabeller
- simuleringer
- interaktive oppgaver
- utforsk-selv-aktiviteter

Dette gjør formatet godt egnet til både lærerforberedelse, elevaktivitet og eksamenstrening.

---

## Fag og filer

Repository-et inneholder blant annet disse notebookene:

```text
Matematikkboka 1HS - Interaktiv.ipynb
Matematikkboka 1IM - Interaktiv.ipynb
Matematikkboka 1P - interaktiv.ipynb
Matematikkboka 1SR - Interaktiv.ipynb
Matematikkboka 1T.ipynb
Matematikkboka 2P - Interaktiv.ipynb
Matematikkboka 2P-Y - interaktiv.ipynb
Matematikkboka R2 - Interaktiv.ipynb
Matematikkboka S1.ipynb
Matematikkboka S2.ipynb
Matematikkboka SR.ipynb
```

Over tid kan strukturen bli ryddet videre i mapper etter fag og tema.

---


## Pedagogisk mål

Prosjektet bygger på en enkel idé:

> Elever lærer matematikk bedre når de får utforske sammenhenger selv.

En god interaktiv matematikkressurs bør gjøre det mulig å:

- se sammenhenger mellom formel, tabell og graf
- gjøre raske endringer og observere resultatet
- koble teori til praktiske situasjoner
- få støtte til mellomregning og metode
- arbeide utforskende uten å miste faglig presisjon
- bruke digitale verktøy på en meningsfull måte

---

## Eksempler på temaer

Ressursene kan dekke temaer som:

- prosentregning
- vekstfaktor
- rente
- annuitetslån
- serielån
- lineære funksjoner
- andregradsfunksjoner
- eksponentialfunksjoner
- modellering
- statistikk
- sannsynlighet
- derivasjon
- integrasjon
- trigonometri
- følger og rekker
- differensiallikninger
- vektorer

---

## Eksempel: vekstfaktor

Et enkelt eksempel på hvordan Python kan brukes til å utforske vekst:

```python
def vekstfaktor(prosent):
    return 1 + prosent / 100


startverdi = 12_500
prosent = 8
år = 5

sluttverdi = startverdi * vekstfaktor(prosent)**år

print(f"Etter {år} år er verdien {sluttverdi:.2f} kr.")
```

Elevene kan endre `startverdi`, `prosent` og `år`, og undersøke hvordan sluttverdien endrer seg.

---

## Eksempel: norsk tallformat

I norsk matematikkundervisning er det ofte nyttig å vise tall med mellomrom som tusenskille og komma som desimaltegn.

```python
def norsk_tall(x):
    return f"{x:,.2f}".replace(",", " ").replace(".", ",")


beløp = 18371.6416

print(norsk_tall(beløp))
```

Output:

```text
18 371,64
```

Dette gjør at utskrifter i Python ligner mer på norsk matematisk skrivemåte.

---

## Eksempel: lineær funksjon

```python
def f(x):
    return 2*x + 3


for x in range(6):
    print(f"x = {x}, f(x) = {f(x)}")
```

Dette kan brukes til å koble sammen:

- funksjonsuttrykk
- tabell
- graf
- praktisk tolkning

---

## Eksempel: graftegning

```python
import matplotlib.pyplot as plt


def f(x):
    return 2*x + 3


xverdier = list(range(0, 11))
yverdier = [f(x) for x in xverdier]

plt.plot(xverdier, yverdier, marker="o")
plt.xlabel("x")
plt.ylabel("f(x)")
plt.title("Grafen til f(x) = 2x + 3")
plt.grid(True)
plt.show()
```

Ved å kombinere kode og graf kan elever lettere se sammenhengen mellom algebra og visuell representasjon.

---

## Teknologi

Prosjektet bruker hovedsakelig:

```text
Python
Jupyter Notebook
NumPy
pandas
matplotlib
SymPy
ipywidgets
```

Andre biblioteker kan bli lagt til etter hvert.

---

## Installasjon

Hvis du vil kjøre notebookene lokalt, trenger du Python og Jupyter Notebook.

Installer nødvendige pakker med:

```bash
pip install numpy pandas matplotlib sympy jupyter notebook ipywidgets openpyxl scipy
```

Start Jupyter Notebook med:

```bash
jupyter notebook
```

Deretter kan du åpne ønsket `.ipynb`-fil i nettleseren.

---

## Anbefalt `requirements.txt`

På sikt kan prosjektet ha en egen `requirements.txt` med for eksempel:

```text
numpy
pandas
matplotlib
sympy
scipy
jupyter
notebook
ipywidgets
openpyxl
```

Da kan pakkene installeres med:

```bash
pip install -r requirements.txt
```

---

## Mulige fellesmoduler

Et framtidig mål er å lage gjenbrukbare Python-moduler for vanlige matematiske temaer.

Eksempel på en modul for formatering:

```python
def norsk_tall(x):
    return f"{x:,.2f}".replace(",", " ").replace(".", ",")


def norsk_kronebeløp(x):
    return norsk_tall(x) + " kr"
```

Eksempel på en modul for økonomi:

```python
def vekstfaktor(prosent):
    return 1 + prosent / 100


def prosentvis_endring(gammel_verdi, ny_verdi):
    return (ny_verdi - gammel_verdi) / gammel_verdi * 100
```

Slike moduler kan gjøre notebookene ryddigere og lettere å vedlikeholde.

---

## Prinsipper for innhold

Ressursene i dette prosjektet skal være:

- skrevet på norsk
- elevvennlige
- faglig presise
- ryddige og oversiktlige
- praktiske å bruke i undervisning
- enkle å endre og bygge videre på
- basert på egne forklaringer
- basert på egne oppgaver
- basert på egen kode

Prosjektet skal ikke være en kopi av eksisterende lærebøker.

Målet er å lage egne, interaktive og programmerbare matematikkressurser fra bunnen av.

---

## Opphavsrett og bruk

Dette prosjektet er et personlig utviklingsprosjekt for interaktive matematikkressurser.

Dersom deler av prosjektet etter hvert gjøres offentlig, bør alt innhold kontrolleres slik at det ikke inneholder direkte kopiert tekst, oppgaver, figurer eller annet materiale fra lærebøker eller andre beskyttede kilder uten tillatelse.

Trygg offentlig publisering bør bygge på:

- egne forklaringer
- egne eksempler
- egne oppgaver
- egen kode
- åpne datasett eller egenproduserte data
- tydelig kildebruk der det er relevant

---

## Status

Prosjektet er under utvikling.

Noen notebooks kan være eksperimentelle, mens andre kan være mer ferdige undervisningsopplegg.

Arbeidet videre handler om å:

1. rydde struktur
2. forbedre forklaringer
3. gjøre kode mer elevvennlig
4. lage felles funksjoner
5. kvalitetssikre faglig innhold
6. lage tydeligere dokumentasjon
7. forberede eventuell offentlig deling

---

## Mulige neste steg

Planlagte forbedringer:

- lage `requirements.txt`
- lage `.gitignore`
- samle felles kode i `fellesmoduler/`
- lage en standard notebook-mal
- organisere filer etter fag
- lage bedre dokumentasjon
- lage en offentlig showcase-versjon
- kvalitetssikre innhold før eventuell publisering

---

## Forslag til arbeidsflyt

En mulig arbeidsflyt for videre utvikling:

```text
1. Lag eller forbedre en notebook
2. Test alle kodeceller
3. Sjekk at forklaringene er tydelige
4. Sjekk at oppgaver og eksempler er egenproduserte
5. Rydd filnavn og struktur
6. Commit endringer til GitHub
7. Dokumenter hva som er nytt
```

---

## Målgruppe

Ressursene er laget med tanke på:

- elever i videregående skole
- lærere i matematikk
- lærere som vil bruke Python i undervisningen
- elever som vil utforske matematikk mer praktisk
- kolleger som ønsker digitale og tilpassbare undervisningsopplegg

---

## Læringsfilosofi

God matematikkundervisning bør kombinere:

- presis faglig forklaring
- praktiske eksempler
- visuelle representasjoner
- utforskende aktivitet
- elevens egen utprøving
- mulighet for å gjøre feil og prøve igjen
- digitale verktøy der de faktisk gir merverdi

Python og Jupyter Notebook gjør det mulig å bygge slike læringsmiljøer.

---

## Kort sagt

Dette prosjektet er et digitalt matematikkverksted for videregående skole.

Et sted der matematikk kan:

- leses
- utforskes
- visualiseres
- programmeres
- testes
- diskuteres
- forstås

Matematikk skal ikke bare være noe man pugger.

Det skal være noe man undersøker.
