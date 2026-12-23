PublisherAK2

Prywatna aplikacja dla jednego sprzedawcy · Windows · wersja 3.0.0

## Cel i zakres pilotażu

Program służy do sprawdzania produktów magazynowych przed przygotowaniem ofert na rynkach polskim i słowackim. Operator uruchamia zadanie ręcznie. Program zestawia dane produktu z katalogiem Allegro, sprawdza wymagania kategorii i pozwala przygotować lokalny podgląd w języku słowackim.

Na etapie pilotażu integracja odczytuje dane z Allegro. Program nie wysyła zdjęć, nie tworzy ani nie aktywuje ofert. Nie przetwarza zamówień ani płatności. Nie udostępnia usług innym sprzedawcom.

## Autoryzacja

Aplikacja korzysta z OAuth 2.0 Device Flow. Operator otrzymuje kod w lokalnym oknie, loguje się bezpośrednio w Allegro i zatwierdza dostęp. Program porównuje login i identyfikator sprzedawcy z wybranym kontem. Przed wygaśnięciem tokenu dostępu odświeża go podczas pracy.

## Uprawnienia i wykorzystanie API

| Uprawnienie | Cel |
| --- | --- |
| `allegro:api:profile:read` | Potwierdzenie konta sprzedawcy i rynku bazowego przez GET /me. |
| `allegro:api:sale:offers:read` | Weryfikacja produktów, proponowanych kategorii i wymagań parametrów na potrzeby przygotowania ofert. |
| `allegro:api:sale:settings:read` | Kontrola cenników dostaw, zasad zwrotów, reklamacji i gwarancji oraz danych producentów i osób odpowiedzialnych. |

Program używa własnego klucza, aby oddzielić zakres uprawnień, odświeżanie tokenów i diagnostykę od dotychczasowej integracji firmy.

## Ochrona danych

Dostęp do aplikacji ma operator lokalnego konta Windows. Program zabezpiecza dane klienta OAuth i tokeny za pomocą Windows DPAPI w kontekście tego użytkownika. Nie zapisuje ich w repozytorium ani w dzienniku zadań. Komunikacja z Allegro odbywa się przez HTTPS. W razie niezgodności konta program zatrzymuje dalsze odczyty.

## Kontakt techniczny

[Adres e-mail do zatwierdzenia przed publikacją]
