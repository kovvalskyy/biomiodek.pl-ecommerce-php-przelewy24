# Biomiódek — sklep internetowy pasieki

[English](README.md)

Komercyjny sklep internetowy dla pasieki z Warmii i Mazur. Klienci mogą przeglądać ofertę, wybrać pojemność produktu, dodać go do koszyka i opłacić zamówienie online.

**[Otwórz działający sklep](https://biomiodek.pl/)**

![Strona główna Biomiódka z prezentacją pasieki i przejściem do sklepu](docs/screenshots/strona-glowna.png)

## Zakres realizacji

Realizację wykonano samodzielnie, od ustalenia wymagań z klientem po uruchomienie sklepu pod docelową domeną. Zakres obejmował projekt i budowę interfejsu klienta, backendu, bazy danych i panelu administracyjnego, integracje płatności i dostaw, a także wybór hostingu i konfigurację środowiska serwerowego.

## Zakupy i obsługa zamówień

![Katalog Biomiódka z filtrami kategorii i kartami miodów](docs/screenshots/katalog-produktow.png)

- **Katalog i koszyk** umożliwiają filtrowanie produktów według kategorii, wybór wariantu pojemności i złożenie zamówienia z wybraną metodą dostawy.
- **Panel administracyjny** umożliwia zarządzanie produktami, zdjęciami, wariantami, dostępnością i kodami rabatowymi. Panel służy również do przeglądania zamówień i aktualizacji ich statusów.
- **Przelewy24** obsługuje płatności online. Backend weryfikuje transakcję i aktualizuje status płatności zamówienia.
- **Furgonetka.pl** udostępnia mapę punktów odbioru podczas składania zamówienia. Integracja synchronizuje zamówienia do wysyłki i odbiera numery śledzenia oraz aktualizacje statusów przesyłek.

![Karta miodu akacjowego z wyborem pojemności, ceną i przyciskiem dodania do koszyka](docs/screenshots/karta-produktu.png)

### Panel administracyjny

![Widok produktów w panelu administracyjnym z wariantami, widocznością i dostępnością](docs/screenshots/panel-admin-produkty.png)

![Szczegóły zamówienia z ukrytymi danymi klienta, metodą dostawy, płatnością i zmianą statusu](docs/screenshots/panel-admin-zamowienie.png)

## Zadania cykliczne

Cron uruchamia skrypt, który sprawdza zamówienia oczekujące na płatność w Przelewy24 i zwalnia rezerwacje magazynowe po anulowaniu nieopłaconych zamówień. Ten sam skrypt przetwarza kolejki e-mail z potwierdzeniami zamówień oraz powiadomieniami o nadaniu i doręczeniu. Nieudane wysyłki są ponawiane.

## Technologie

React i JavaScript obsługują interfejs sklepu oraz panel administracyjny. Backend działa w PHP i zapisuje dane w MariaDB. Zewnętrzne integracje obejmują Przelewy24 i Furgonetka.pl.

## Zobacz w działaniu

- [Katalog produktów](https://biomiodek.pl/sklep)
- [Karta produktu z wyborem pojemności](https://biomiodek.pl/produkt/akacjowy)
