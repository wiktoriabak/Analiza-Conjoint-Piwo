# Analiza conjoint – preferencje konsumentów piwa

**Autorki:** Wiktoria Bąk, Kinga Maciasz
**Narzędzia:** R (m.in. `conjoint`, `NbClust`, `factoextra`)

## Opis

Celem projektu było zbadanie, które cechy piwa mają największy wpływ na jego ocenę
przez konsumentów.

- **Ankieta:** 25 respondentów oceniało w skali 1–10 piętnaście profili piwa opisanych
  czterema atrybutami:
  - cena (tanie / średnie / drogie),
  - zawartość alkoholu (zero / słabe / mocne),
  - rodzaj (jasne / ciemne),
  - smak (klasyczne / smakowe).

  Profile zaprojektowano tak, aby plan był bliski ortogonalnemu.
- **Analiza conjoint:** model dla całej próby i dla wybranego respondenta, użyteczności
  cząstkowe poziomów atrybutów oraz ważność atrybutów.
- **Segmentacja:** grupowanie respondentów metodą k-średnich według ważności atrybutów
  i według użyteczności cząstkowych, z charakterystyką klastrów (płeć, częstotliwość
  spożycia piwa).
- **PCA:** redukcja wymiarów preferencji i wizualizacja respondentów na biplotach.
```
