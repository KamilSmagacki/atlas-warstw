# Ćwiczenie 2. Algorytmy

Czas: **90 minut** (dwie godziny lekcyjne).

## Cel

Zobaczyć różnicę między sprawdzaniem po kolei a wyszukiwaniem binarnym — najpierw na schemacie, potem na liczniku kroków. Krok to **jedno porównanie** szukanej wartości z elementem listy.

Przyrząd jest w pliku [`search.html`](search.html). Po włączeniu Pages:

`https://TWOJ-LOGIN.github.io/NAZWA-REPO/cw2-algorytmy/search.html`

Lista w przyrządzie jest posortowana i ma 16 liczb. Nie zmieniaj jej, dopóki robisz pomiary z poziomu 1 — wtedy wyniki da się porównać w grupie.

## Poziomy

| Poziom | Co robisz |
| --- | --- |
| 0 | Czytasz schemat poniżej, uzupełniasz pola „uzupełnij” i opisujesz oba sposoby szukania własnymi słowami. |
| 1 | Uruchamiasz przyrząd i wpisujesz liczbę kroków dla dwóch wartości. |
| 2 | Uruchamiasz wersję od AI, znajdujesz błąd, poprawiasz funkcję `szukajBinarnieOdAI` i opisujesz usterkę zdaniem. |

Poziom 0 wystarcza jako podstawa tego ćwiczenia. Pomiary z poziomu 1 rób przyciskami **Szukaj liniowo** i **Szukaj binarnie**, nie przyciskiem wersji AI.

## Schemat blokowy (szkielet)

Rysunek jest szkieletem wyszukiwania **liniowego**. GitHub pokazuje go jako diagram, gdy między nagłówkiem a blokiem jest pusta linia, a znacznik to dokładnie `mermaid`. Gdy zamiast rysunku widać kod, opisz te same kroki listą pod spodem — opis się liczy.

```mermaid
flowchart TD
    A[Start] --> B["Ustaw i = 0 oraz kroki = 0"]
    B --> C{Czy koniec listy}
    C -->|tak| D["zwróć null"]
    C -->|nie| E{"Czy element i równy szukanemu"}
    E -->|tak| F["Zwróć pozycję i"]
    E -->|nie| G["i++ i krok zwiększ o jeden"]
    G --> C
```

### Mój opis (poziom 0)

Zastąp ten akapit własnym tekstem.

- Wyszukiwanie liniowe idzie tak: pętla przechodzi przez wszystkie indeksy listy i sprawdza każdą pozycje po kolei aż znajdzie wynik. Jeżeli go nie znajdzie zwraca odpowiedź że szukanej liczby nie ma w podanej liście.
- Pola „uzupełnij” powinny znaczyć: jeżeli algorytm nie znajdzie szukanej liczby to w miejscu "uzupełnij" powinno być null lub informacja że szukanej liczby nie ma w danej liście. A "uzupełnij" po każdej iteracji pętli w której dana liczba nie jest szukaną powinna zwiększyć iterator oraz liczbę kroków o jeden.
- Wyszukiwanie binarne różni się tym, że: wymaga aby lista była posortowana oraz jest szybsza.
- Wyszukiwanie binarne działa na posortowanej liście, bo: w każdym kroku sprawdza czy szukana liczba jest większa czy mniejsza. Dzięki temu jeżeli lista będzie posortowana odrzuci wszystkie indeksy z niewłaściwej strony.

Wyszukiwanie binarne patrzy na środek pozostałego fragmentu listy. Gdy szukana liczba jest mniejsza od środkowego elementu, zostaje lewa część. Gdy jest większa — prawa. Za każdym razem odrzucasz około połowy tego, co jeszcze zostało. Na nieposortowanej liście ten wniosek o lewej i prawej części byłby fałszywy.

## Kroki w przeglądarce

1. Uzupełnij opis powyżej (poziom 0) i zapisz commit, na przykład: `Ćwiczenie 2: opisuję oba wyszukiwania`.
2. Otwórz `search.html` na GitHub Pages.
3. Wybierz wartość z listy i wartość, której na liście nie ma. Dla każdej naciśnij **Szukaj liniowo**, potem **Szukaj binarnie**.
4. Wpisz pomiary w tabeli niżej (poziom 1).
5. Jednym zdaniem napisz, które szukanie zrobiło mniej porównań i co w śladzie na to wskazuje.
6. Dopisz wiersz w [`../AI_LOG.md`](../AI_LOG.md), jeśli przy opisie albo przy kodzie korzystałeś z AI.

### Pomiary (poziom 1)

| Szukana wartość | Jest na liście? | Kroki liniowo | Kroki binarnie |
| --- | --- | --- | --- |
| 8 | TAK | 3 | 4 |
| 20 | TAK | 7 | 4 |
| -1 | NIE | 16 | 4 |

Zdanie o różnicy: Wyszukiwanie binarne jest w większości przypadków szybsze. Wyjątkiem jest gdy w dużej listy odpowiedź jest na samym jego początku.

W funkcji szukajBinarnieOdAI w gałęzi wartosc < cel ustawiano lewy = srodek zamiast lewy = srodek + 1, przez co sprawdzony element środkowy pozostawał w przedziale poszukiwań. W połączeniu z zaokrąglaniem Math.floor powodowało to nieskończoną pętlę (przerywaną po 32 krokach) dla liczb większych od elementu środkowego przy końcu przedziału, m.in. dla ostatniego elementu listy (47) oraz liczb spoza listy (3, 100).

### Poziom 2 — błąd w kodzie od AI

W `search.html` funkcja `szukajBinarnieOdAI` jest podpisana jako propozycja AI. Ma usterkę. Na części liczb wygląda dobrze, na części nie — dlatego sprawdź kilka wartości, w tym pierwszą i ostatnią liczbę listy.

1. Kliknij **Porównaj wersję AI z pomiarem**.
2. Znajdź w kodzie funkcję `szukajBinarnieOdAI` (komentarz `POZIOM 2`).
3. Popraw ją tak, żeby porównanie pokazało zgodę na przykładach przyrządu.
4. Pod tabelą pomiarów dopisz zdanie: co było nie tak. Sam komunikat „teraz działa” nie wystarcza.
5. W `AI_LOG.md` ustaw wynik `błąd`, jeśli ta funkcja była dla Ciebie przykładem złej odpowiedzi — nawet po poprawce wiersza nie usuwaj.

Możesz porównać ślad wersji AI ze śladem przycisku **Szukaj binarnie** na tej samej liczbie. To jest sprawdzenie, nie ściąga.

## Co commitować

- `cw2-algorytmy/README.md` — opis i, przy poziomie 1, tabela pomiarów,
- `cw2-algorytmy/search.html` — tylko jeśli robisz poziom 2,
- `AI_LOG.md` — wpis, gdy korzystałeś z AI; przy samym opisie bez AI wystarczy wiersz „nie korzystałem”.

## Lista zaliczenia

- [ ] Schemat ma uzupełnione luki albo pod spodem jest lista tych samych kroków
- [ ] Opis własnymi słowami mówi, czym różni się szukanie binarne i dlaczego lista ma być posortowana
- [ ] Poziom 1 (jeśli robiony): tabela ma dwie wartości i oba liczniki kroków ze strony
- [ ] Poziom 2 (jeśli robiony): jest zdanie o błędzie, a porównanie wersji AI pokazuje zgodę
- [ ] Wpis w `AI_LOG.md` jest uzupełniony (albo jest w nim „nie korzystałem”)
- [ ] W plikach nie ma kluczy, haseł ani danych osobowych
