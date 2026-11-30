# Ändringar och läge

## 2026-11-30 — RS485-kortet med RSE, och verktyg för Windows

**Kort sagt:** sensorkoden ligger på ESP32-kortet, men inga givare är inkopplade
än. Mätlogiken, registerkartan och nyttolasten är oförändrade.

### Ändrat i koden

| Fil | Ändring | Påverkar körningen? |
|---|---|---|
| `firmware/modbus.py` | Kommentarer: RSE går till GPIO 16, GPIO 15 är okopplad | Nej |
| `firmware/main.py` | En kommentar: `"fake"` gäller tills bussen är inkopplad | Nej |
| `firmware/fakebus.py` | En kommentar, samma sak | Nej |
| `firmware/README.md` | RSE-kopplingen, kontrollmätning, läget för steg 1, hänvisning till `kortet.py` | Nej |
| `laptop/kortet.py` | **Ny.** Sköter kortet över USB, skriven för Windows men utan Windows-beroenden | Nej, fristående |

`Makefile` är inte ändrad. `make esp32` och övriga mål fungerar som förut.

### Koppling mellan ESP32 och RS485-kortet

| ESP32 | RS485-kortet |
|---|---|
| GPIO 17 | DI |
| GPIO 18 | RO |
| GPIO 16 | RSE |
| GPIO 15 | okopplad |
| 3V3 / GND | VCC / GND |

### Så används `laptop/kortet.py`

Installera en gång: `pip install mpremote esptool`. Kör sedan i `laptop/`
(`python3` på Mac):

    python kortet.py port       visa vilken port kortet sitter på
    python kortet.py backup     kopiera hela flashminnet till en fil
    python kortet.py flash      RADERA kortet och installera MicroPython
    python kortet.py kopiera    lägg in firmwaren
    python kortet.py config     skriv in WiFi, bara på kortet
    python kortet.py scan       se vem som svarar på bussen
    python kortet.py adress     flytta grumlighetsgivaren till adress 2
    python kortet.py las        läs båda givarna, utan WiFi
    python kortet.py logg       starta om och visa utskriften

### Provat

- Firmwarens 14 tester går igenom (Python 3.13, Windows).
- MicroPython 1.29.0 flashat och verifierat: 32 MB flash, 16,6 MB fritt RAM.
- Alla 8 filer på kortet är identiska med repots (SHA-256).
- `kortet.py`: `port`, `flash`, `kopiera` och `scan` körda mot kortet.
- `adress` och `las` körda bara mot en simulerad buss. `adress` vägrade skriva
  när flera givare eller fel givare svarade.

### Inte provat

- Bussen mot riktiga givare. `scan` utan bekräftad inkoppling gav bara korta
  slumpmässiga byte, även från en adress där ingen givare finns. Det är inte
  ett svar från en givare.
- `kortet.py` på Mac, och kommandona `backup`, `config` och `logg` mot kortet.
- Att RSE-stiftet verkligen är DE och RE ihop. Mät mot ben 2 och 3 på SP3485.
- Uppvärmningstid, strömförbrukning och grumlighetsgivarens fabriksadress
  (1 eller 50).

### Nästa steg

1. Koppla in allt utom pH-givarens A och B. Kör `config`, sedan `adress`.
   Skriv upp vilken fabriksadress grumlighetsgivaren hade.
2. Bryt 12 V, koppla in pH-givaren, slå på, vänta 30 s och kör `las`.
3. Kör `logg` och kontrollera att hela mätcykeln går med `"bus": "rtu"`.
4. Mät uppvärmningstiden.
