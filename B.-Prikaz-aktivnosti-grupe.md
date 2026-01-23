# Dnevnik sastajanja
1. sastanak
* Datum: 15. listopada 2025.
* Prisustvovali: L.Ražem, A.Marić, M.Maračić, L.Čekada, M.Božac, I.Marfat
* Teme sastanka:
> * uspostavljena Discord grupa svih članova  i demonstratora
> * dogovor o provođenju projekta

2. sastanak
* Datum: 29. listopada 2025.
* Prisustvovali: L.Ražem, A.Marić, M.Maračić, L.Čekada, M.Božac, I.Marfat
* Teme sastanka:
> * razrada i dogovor oko projektnih odgovornosti
> * planiranje izrade

3. sastanak
* Datum: 9. studenog 2025.
* Prisustvovali: L.Ražem, A.Marić, M.Maračić, L.Čekada, M.Božac, I.Marfat
* Teme sastanka:
> * dogovor oko 1. sprinta

4. sastanak
* Datum: 12. siječnja 2026.
* Prisustvovali: L.Ražem, A.Marić, M.Maračić, L.Čekada, M.Božac, I.Marfat
* Teme sastanka:
> * dogovor oko 2. sprinta

# Plan rada
> ![Plan rada](https://github.com/lukaznj/dish-detective/blob/main/docs/imgs/architecture-diagrams/gantt_chart.png?raw=true)

## Tablica aktivnosti
**Kontinuirano osvježavanje**

| Komponenta | Luka Ražem | Andrea Marić | Matea Maračić | Loren Čekada | Matej Božac | Ivan Marfat
|-----------|-----------|-----------|-----------|-----------|-----------|-----------|
| Upravljanje projektom | 3 | 2 | 2 | | | |
| Opis projektnog zadatka | 3 | 2 | 3 | | | |
| Funkcionalni zahtjevi | 5 | 4 | 3 | | 2 | |
| Opis pojedinih obrazaca | 2 | 2 | 2 | | | |
| Dijagram obrazaca | 3 | 4 | 6 | | | 5 |
| Sekvencijski dijagrami | 4 | | | | 3 | |
| Opis ostalih zahtjeva | 3 | | | 15 | | |
| Arhitektura i dizajn sustava | 5  | 5 | 3 | | | |
| Baza podataka | 4 | 4 | | | | |
| Dijagram razreda |  | | | | 5 | |
| Dijagram stanja | | | 4 | | | |
| Dijagram aktivnosti | | | 3 | | | |
| Dijagram komponenti | | | | 5| | |
| Dijagram razmještaja | | | | 3| | |
| Rad na backendu | 20 | 40 | | | | |
| Ogledni dizajn aplikacije | | | 27 | | | |
| Rad na frontendu | 40 | 10 | |10 | 27 | 45 |
| Izrada baze podataka | 4 | 4 | | | | |
| Ispitivanje programskog rješenja | 1 | 8 | | 4 | 2 | |
| Deployment | 10 | | | | | |
| Upute za puštanje u pogon | 3 | | | | | |
| Dnevnik sastajanja | 1 | | | | | |
| Zaključak i budući rad | | | 2 | | | |
| GitHub i dokumentacija | 5 | 5 | 6 | 4 | 5 | 1 |
| Izrada prezentacije projekta | | | 5 | | | |

# Dijagram pregleda promjena 

Prenijeti dijagram pregleda promjena nad datotekama projekta. Potrebno je na kraju
projekta generirane grafove s githuba prenijeti u ovo poglavlje dokumentacije. Dijagrami
za vlastiti projekt se mogu preuzeti s github.com stranice, u izborniku Repository, pritiskom
na stavku Contributors.

# Ključni izazovi i rješenja
### Zaključno
Tijekom izrade aplikacije Dish-Detective iskoristili smo prijašnja znanja, ali i stekli brojna nova znanja o web developmentu, puštanju stranice u pogon, vođenju projekta, timskom radu i komunikaciji. Iako je projekt uspješno završen, susreli smo se s brojnim izazovima i problemima koji su od našeg tima zahtijevali komunikaciju, snalažljivost i sposobnosti rješavanja problema. S obzirom na to da je ovaj projekt mnogim studentima prvi susret s projektom na ovoj razini, ovo će znanje zasigurno biti korisno u pravom životu i poslovnoj karijeri.

### Opis izazova
1. Držanje plana i rokovi
Imali smo mnogo odličnih ideja vezaniz za komponente i funkcionalnosti naše stranice te smo morali odlučiti koje od njih ćemo moći implementirati, a koje ćemo morati izbaciti. Nakon toga, problem je bio uspjeti završiti implementaciju svega što smo odabrali u određenom vremenskom periodu. Bilo je teško procijeniti koliko će nam vremena biti potrebno za pojedini dio projekta te smo morali optimizirati i prilagođavati se vremenskim rokovima i mogućnosti tima.
2. Tehnički problemi
Zbog toga što je Clerk sposoban upravljati cijelim profilom korisnika, morali smo promijeniti način pohrane korisničkih računa, odnosno ne spremati ih u bazu podataka te nam je to zadalo dodatnu prepreku. Također, morali smo odstupati od klasičnog MVC pristupa arhitekturi zbog Next.js-a. S obzirom na to da smo se susreli s ovim preprekama, morali smo nekoliko puta zastati i mijenjati način na koji ćemo pisati kod.

### Rješenja
1. Realno planiranje i točnija pretpostavka o potrebnom vremenu za rješavanje pojedinih zadataka
2. Zastati, komunicirati i međusobnon razraditi daljnji plan kako bi svi bili upoznati s promjenama u sustavu 