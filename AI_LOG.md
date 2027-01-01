# Dziennik użycia AI

Zapisuj tu każde istotne pytanie do narzędzia AI (czat, generator kodu, asystent w edytorze). Deklaracja jest obowiązkowa, także wtedy, gdy z AI nie korzystasz: wpisz wtedy wiersz „nie korzystałem” przy danym ćwiczeniu.

Odpowiedź AI nie jest źródłem, dopóki jej nie sprawdzisz. Wpis z wynikiem **błąd** zostaw — nie kasuj go po poprawce. Takie wpisy przydają się na ćwiczeniu 6 i w muzeum błędów.

Data w postaci `RRRR-MM-DD`. W kolumnie „wynik” wpisz `OK` albo `błąd`.

| Data | Ćwiczenie | Narzędzie | Czego zapytałem (prompt) | Skrót odpowiedzi | Jak sprawdziłem | Wynik |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-13 | 1 | Gemini Neon | Stworzenie dwóch osobnych funkcji które zamieniają dowolną liczbę na zapis binarny oraz hex jako tekst | AI zaproponował wykorzystanie funkcji toString z parametrem 2 dla systemu binarnego oraz z parametrem 16 dla hex | Policzyłem ręcznie: 13 = 8 + 4 + 1, czyli 1101 oraz D | OK |
| 2027-01-01 | 2 | Kod AI z szablonu (poziom 2) | Wyszukiwanie binarne w funkcji szukajBinarnieOdAI | Funkcja zawierała błędne przypisanie lewy = srodek zamiast lewy = srodek + 1 | Kliknąłem „Porównaj wersję AI z pomiarem” — dla 47, 3 i 100 pętla wpadała w limit 32 kroków | błąd |
| 2027-01-01 | 2 | Gemini | Zlokalizowanie błędu w funkcji szukajBinarnieOdAI i weryfikacja opisu w README | Wskazanie poprawki lewy = srodek + 1, wyjaśnienie przyczyny nieskończonej pętli i uwagi do opisu | Wprowadziłem poprawkę w pliku i uruchomiłem porównanie z pomiarem — wszystkie testy pokazały OK | OK |

## Czego tu nie wpisuj

- haseł, kluczy API, tokenów, ciasteczek sesji,
- imienia i nazwiska, numeru albumu, adresu, numeru PESEL, prywatnych wiadomości,
- całych zrzutów czatu, jeśli zawierają cokolwiek z listy powyżej — wystarczy skrót.
