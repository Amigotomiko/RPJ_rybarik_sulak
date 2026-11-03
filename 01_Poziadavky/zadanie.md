# Zadanie a cieľ projektu: Knižnica hier

## 1. Zadanie projektu
Cieľom ročníkového projektu je vytvoriť modernú, lokálnu **jednopoužívateľskú aplikáciu na správu knižnice hier**, ktorá slúži ako osobný prehľad a organizátor videohernej knižnice. 

Aplikácia umožňuje používateľovi:
- Vyhľadávať hry v reálnom čase prostredníctvom externého **RAWG API**.
- Pridávať vybrané hry do vlastnej lokálnej databázy spolu s metadátami (názov, žáner, rok vydania, platformy).
- Spravovať stav hier (napr. *Na rade*, *Rozohrané*, *Dokončené*, *Odložené*), pridávať číselné hodnotenia (0-10) a filtrovať alebo radiť záznamy.
- Prispôsobiť si používateľské rozhranie (tmavý/svetlý režim, výber jazyka).

Aplikácia je navrhnutá ako lokálne riešenie, čo znamená, že nevyžaduje online registráciu ani správu viacerých používateľských účtov na vzdialenom serveri.

---

## 2. Cieľ projektu
Hlavným cieľom je navrhnúť, implementovať a otestovať plne funkčný softvérový produkt, ktorý prepojí externé webové rozhranie (API) s lokálnym úložiskom dát. 

**Čiastkové ciele:**
- **Analytická časť:** Zadefinovať jasné funkčné a nefunkčné požiadavky, prípady použitia (Use Cases) a štruktúru rolí systému podľa metodiky RUP.
- **Návrh a implementácia:** Vytvoriť intuitívne grafické rozhranie a prepojiť ho s backendovou logikou a databázou.
- **Testovanie a dokumentácia:** Overiť správnosť fungovania aplikácie prostredníctvom testovacích scenárov a pripraviť kompletný návod na inštaláciu a spustenie pre samostatné používanie.