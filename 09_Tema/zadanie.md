# Carfresh – mobilné čistenie áut na Orave

## 1. Účel
Jednostránkový web pre mobilné čistenie a tepovanie áut na celej Orave, hlavne v okresoch Tvrdošín a Námestovo. V 1. verzii si zákazník na webe pozrie základné služby s orientačným cenníkom, fotografie realizovaných prác pred/po a nájde kontaktné údaje na rezerváciu. *(Sekcia Recenzie je plánovaná až do ďalšej verzie.)*

## 2. Hlavný návštevník stránky a CTA
- **Návštevník:** majiteľ auta z Oravy, ktorý chce príležitostne alebo pravidelne vyčistiť auto a nechce ho odvážať do čistiarne, servisu alebo umyvárky.
- **Hlavné CTA:** Zavolať na telefónne číslo XXX alebo prejsť na kontaktné údaje (v 1. verzii smeruje na sekciu Kontakt bez funkčného odosielania formulára na server).

## 3. Používateľské príbehy
1. Ako majiteľ auta chcem vidieť ponúkané balíky služieb a ich ceny.
2. Ako nový potenciálny zákazník chcem vidieť realizované práce (fotografie pred/po).
3. Ako návštevník stránky chcem rýchlo zistiť, ako služba prebieha a ako môžem firmu kontaktovať.

## 4. Štruktúra sekcií
- [ ] Hlavička
- [ ] Hero sekcia s 1 CTA (Zavolajte na XXX / preklik na kontakt)
- [ ] Služby a cenník
- [ ] Ako to funguje
- [ ] Fotografie pred/po
- [ ] *(Plánované v ďalšej verzii: Recenzie)*
- [ ] Kontakt + päta

## 5. Postup tvorby webu
1. Pôjdeme postupne krok po kroku.
2. Najprv logo a dizajn, až potom samotné kódenie.
3. Sekcie budeme tvoriť postupne.
4. Prvá verzia bude statická – žiadne prihlasovanie, online platba kartou ani backendové odosielanie formulára (CTA odkáže na kontaktné údaje).

## 6. Inšpirácia
- Web: https://www.madmonq.gg/cs/ (slúži ako inšpirácia, nie ako presná kópia – štýl treba prispôsobiť auto-detailingu)
- Čo si z neho zobrať ako príklad:
  - farebná paleta a kontrastný moderný vzhľad
  - vizuálne spracovanie obrázkových ukážok (u nás sekcia Fotografie pred/po) a plynulé prechody
  - rozloženie a štýl päty

## 7. Technicky
- Web v HTML + CSS.
- JavaScript použiť na interaktívne porovnanie fotografií pred/po (prípadne na klientskú validáciu/ukážku formulára v sekcii Kontakt v neskoršej alebo statickej podobe).