# Upravljanje potrošnjom energije mikrokontrolera korištenjem Sleep moda ([Wokwi Projekt](https://wokwi.com/projects/427769447037708289))

## Uvod
Ovaj projekt demonstrira kako upravljati potrošnjom energije mikrokontrolera. Implementacija uključuje obradu prekida uz pomoć vanjskih tipkala, watchdog timera i sleep moda radi uštede energije.

## Sadržaj
- [Komponente](#komponente)
- [Spoj](#spoj)
- [Funkcionalnosti](#funkcionalnosti)
- [Prioriteti prekida](#prioriteti-prekida)
- [Upravljanje resursima](#upravljanje-resursima)
- [Demonstracija rada](#demonstracija-rada)
- [Dokumentacija i testiranje](#dokumentacija-i-testiranje)
- [Dodatne funkcionalnosti](#dodatne-funkcionalnosti)

## Komponente
Projekt koristi sljedeće komponente:
- **Arduino Uno**
- **Tipkalo**
- **LED dioda**

| Komponenta         | Količina | Pin na Arduino Mega |
|--------------------|----------|---------------------|
| Arduino Uno        | 1        | -                   |
| Tipkalo            | 1        | 2                   |
| LED dioda          | 1        | 13                  |

## Spoj
- **Tipkalo** povezano na pin 2 (INT0), koristi interni pull-up otpornik
- **LED dioda** povezana na digitalni pin 13

## Funkcionalnosti
- **Sleep mode**: Uređaj ulazi u `SLEEP_MODE_PWR_DOWN` radi štednje energije
- **Watchdog prekid**: Mikrokontroler se budi automatski nakon otprilike 8 sekundi
- **Eksterni prekid**: Tipkalo na INT0 pinu može trenutno probuditi uređaj iz sleep moda
- **LED dioda** svijetli 5 sekundi nakon svakog buđenja i potom se uređaj ponovno uspava

## Prioriteti prekida
1. **Vanjski prekid (INT0):** Brzo reagira na korisnički unos putem tipkala
2. **Watchdog prekid:** Osigurava da se uređaj automatski budi čak i bez korisničke akcije

Ako se oba prekida dogode približno u isto vrijeme:
- **INT0** prekid (tipkalo) ima prednost jer se brže aktivira
- **Watchdog** prekid se koristi kao sigurnosna mreža za buđenje


## Demonstracija rada
Sustav demonstrira kako pravilno koristiti sleep mode i prekide za postizanje energetski učinkovite implementacije:
1. LED dioda svijetli 5 sekundi
2. Uređaj se uspava
3. Budi se na tipkalo ili nakon watchdog timeouta
4. Ciklus se ponavlja

## Dokumentacija i testiranje
- **Testiranje uključuje:**
  - Provjeru ispravnog buđenja iz oba prekida
  - Praćenje ponašanja LED diode i zastavice `wakeUpFlag`


## Sklop (Shema)
![image](https://github.com/user-attachments/assets/d9005cc2-69a6-4a0e-aaa2-2ba1e2f67c0b)

