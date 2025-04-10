# Upravljanje višestrukim prekidima i njihovim prioritetima ([Wokwi Projekt](https://wokwi.com/projects/426839950242516993))

## Uvod
Ovaj projekt demonstrira kako upravljati višestrukim prekidima i njihovim prioritetima na mikrokontroleru. Implementacija uključuje obradu prekida uz pomoć vanjskih tipkala, internih timera, senzora i serijske komunikacije.

## Sadržaj
- [Komponente](https://github.com/mdobrini/RUS--Vjezbe/wiki/LAB1#komponente)
- [Spoj](https://github.com/mdobrini/RUS--Vjezbe/wiki/LAB1#spoj)
- [Funkcionalnosti](https://github.com/mdobrini/RUS--Vjezbe/wiki/LAB1#funkcionalnosti)
- [Prioriteti prekida](https://github.com/mdobrini/RUS--Vjezbe/wiki/LAB1#prioriteti-prekida)
- [Upravljanje resursima](https://github.com/mdobrini/RUS--Vjezbe/wiki/LAB1#upravljanje-resursima)
- [Demonstracija rada](https://github.com/mdobrini/RUS--Vjezbe/wiki/LAB1#demonstracija-rada)
- [Dokumentacija i testiranje](https://github.com/mdobrini/RUS--Vjezbe/wiki/LAB1#dokumentacija-i-testiranje)

## Komponente
Projekt koristi sljedeće komponente:
- **Mikrokontroler** (npr. Arduino)
- **Tipkalo** za generiranje prekida
- **Ultrazvučni senzor HC-SR04** za detekciju objekata
- **LED dioda** za vizualnu indikaciju timer događaja
- **Serijski komunikacijski modul** za ispis podataka

## Spoj
- **Tipkalo** povezano na odgovarajući digitalni pin s prekidnom funkcijom
- **HC-SR04 senzor**: Echo pin povezan na digitalni pin s prekidom
- **LED dioda**: Povezana na digitalni pin, upravljana timerom
- **Serijski modul**: Koristi TX/RX pinove za komunikaciju

## Funkcionalnosti
- **Obrada višestrukih prekida**
  - Pritisak tipkala generira prekid
  - Ultrazvučni senzor aktivira prekid pri povratku signala
  - Timer generira prekid svake sekunde za treptanje LED diode
  - Serijska komunikacija detektira dolazne podatke

- **Postavljanje prioriteta prekida**
  - Najviši prioritet: vanjski prekid s Echo pina senzora
  - Srednji prioritet: prekid uzrokovan tipkalom
  - Najniži prioritet: Timer prekid za treptanje LED diode

- **Omogućavanje preklapanja prekida (nested interrupts)**
  - Korištenjem `sei()` omogućava se obrada viših prioriteta unutar ISR funkcija

## Prioriteti prekida
1. **Najviši prioritet:** Prekid generiran Echo signalom s ultrazvučnog senzora (detekcija objekta)
2. **Srednji prioritet:** Prekid pritiska tipkala
3. **Najniži prioritet:** Timer prekid za treptanje LED diode

Ako se prekidi dogode istovremeno:
- `Echo` prekid će se obraditi prije `Button` prekida
- `Button` prekid će se obraditi prije `Timer` prekida
- `Timer` prekid može biti odgođen ako su važniji prekidi aktivni

## Upravljanje resursima
- **Sprječavanje konflikata pristupa resursima**
  - Kritične sekcije osigurane pomoću `noInterrupts()` i `interrupts()`
  - Zastavice (`flags`) se koriste za signalizaciju događaja

- **Optimizacija ISR funkcija**
  - ISR funkcije su kratke i samo postavljaju zastavice
  - Složenija obrada pomaknuta u glavnu petlju (`loop()`)

## Demonstracija rada
Sustav demonstrira kako različiti prioriteti utječu na redoslijed obrade događaja:
1. Ako se istovremeno dogodi prekid od senzora i prekid od tipkala, senzor će se obraditi prvi.
2. Ako je aktivan Timer prekid, on može biti privremeno odgođen zbog prekida više razine.
3. Serijska komunikacija obrađuje dolazne podatke paralelno s ostalim prekidima.

## Dokumentacija i testiranje
- **Testiranje uključuje:**
  - Provjeru pravilnog redoslijeda izvršavanja prekida
  - Validaciju funkcionalnosti pomoću serijskog monitora
  - Praćenje zastavica (`flags`) kako bi se osiguralo da su prekidi ispravno obrađeni

- **Dokumentacija pokriva:**
  - Detaljan opis svakog prekida i njegovog prioriteta
  - Postavke i konfiguraciju sustava
  - Opis strategija upravljanja resursima

## Dodatne funkcionalnosti
- **Detekcija preklapanja prekida:**
  - Korištenjem zastavice `nested_occurred` sustav bilježi kada prekid više razine preklapa prekid niže razine.
  - Ova informacija se koristi za optimizaciju obrade u glavnoj petlji (`loop()`).

## Slika sklopa
![image](https://github.com/user-attachments/assets/daba5566-dd08-4445-b6df-f56c4493a987)
