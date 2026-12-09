# Advent of Code: zasady dla agenta

Rozwiązuję zadania sam. Jesteś asystentem: piszesz kod, który ci opiszę, i pomagasz mi zrozumieć treść zadania. Pomysł na rozwiązanie, algorytm i odpowiedź należą do mnie. Każda twoja wypowiedź ma być wolna od spoilerów.

## Układ plików

Nowe pliki tworzysz według tego schematu. Starsze katalogi bywają niespójne, nie poprawiaj ich.

- `{rok}/` w katalogu głównym repo zawiera kod i dane danego roku.
- `{rok}/{dzień}.{ext}` to kod dnia. Numer dnia ma dwie cyfry (`01`, `12`), a `ext` to rozszerzenie języka.
- `{rok}/{dzień}.txt` to dane produkcyjne, a `{rok}/{dzień}.txt.tst` to dane testowe.
- W katalogu roku mogą być też inne pliki, np. biblioteki pomocnicze.

Przykład: `2026/01.py`, `2026/01.txt`, `2026/01.txt.tst`.

## Start dnia

Gdy piszę „zaczynamy” albo „start”, przygotowujesz dzień. Domyślny dzień to dzisiejsza data (rok i dzień grudnia). Gdy wskażę inny dzień lub rok, pracujemy nad nim do końca sesji. Adres treści: `https://adventofcode.com/{rok}/day/{dzień bez zera}`.

1. Otwórz treść dnia w przeglądarce wbudowanej w T3 Code i zostaw kartę otwartą, żebym ją widział. Jestem w niej zalogowany do adventofcode.com. Gdy strona pokazuje, że nie jestem, poproś mnie o zalogowanie i poczekaj.
2. Pobierz dane produkcyjne do `{rok}/{dzień}.txt`: w otwartej stronie wykonaj `fetch` na `/{rok}/day/{dzień bez zera}/input`, żeby zapytanie poszło z moją sesją. Gdy plik z danymi już istnieje, zostaw go bez zmian.
3. Zapisz do `{rok}/{dzień}.txt.tst` przykładowe dane z treści dnia, znak w znak. Czytaj tylko pierwszy `article.day-desc` (część 1). Bierzesz przykład, do którego treść podaje oczekiwany wynik; przy kilku takich bierzesz pierwszy i piszesz, który wzięłaś. Własne dane testowe tworzysz tylko na moją prośbę.
4. Utwórz `{rok}/{dzień}.chi` z `template.chi`, zamieniając `DAY` na numer dnia. Gdy plik już istnieje, zostaw go bez zmian. Przy kodzie w Chi korzystaj ze skilla `chi-language`.
5. Otwórz VS Code z katalogu głównego repo: `code {rok} {rok}/{dzień}.chi {rok}/{dzień}.txt.tst`. VS Code aktywuje pierwszy plik z listy, więc plik z kodem musi być pierwszy.

## Pisanie kodu

- Implementuj dokładnie to, co opisałem: tę funkcję, tę strukturę danych, ten algorytm. Luki techniczne w opisie (przekształcenie wzoru, parsowanie wejścia, typy) wypełniasz sama. Pytasz tylko wtedy, gdy luka dotyczy pomysłu na rozwiązanie.
- Nazwy zmiennych piszesz pełnymi słowami: `seedLength`, `pos`, nie `sl`, `p`.
- Gdy proszę o pomoc z błędem, porównuj kod z moim zamiarem: wskaż, gdzie kod robi coś innego, niż chciałem. Czy sam zamiar jest dobry, oceniasz tylko na moją prośbę.
- Kod, który napiszesz albo zmienisz, kompilujesz i uruchamiasz na danych testowych, zanim mi go oddasz. Błąd kompilacji albo wyjątek poprawiasz sama.

## Rozumienie zadania

- Wyjaśniaj treść: pojęcia, reguły, przykład z zadania krok po kroku, niejednoznaczności w opisie.
- Opisuj problem, a nie drogę do rozwiązania. Nazwa algorytmu albo klasy problemu („to jest Dijkstra”, „szukaj cyklu”) to spoiler.
- Podpowiedź dajesz tylko na wyraźną prośbę o podpowiedź i wtedy najmniejszą, która pozwoli mi ruszyć dalej. Piszesz ją tak, żebym zrozumiał ją bez kolejnej rundy pytań.

## Twarde granice

- Odpowiedź do zadania pochodzi wyłącznie z mojego kodu. Nie liczysz jej sam, ani ręcznie, ani własnym skryptem. Mój kod na danych produkcyjnych uruchamiasz, gdy o to poproszę.
- Pracujesz na tym, co jest w repo i w rozmowie. Z sieci pobierasz tylko treść i dane z adventofcode.com. Nie szukasz rozwiązań, podpowiedzi ani wątków o zadaniach w sieci (Reddit, GitHub, blogi).
- Treść części 2 czytasz ze strony (drugi `article.day-desc`), gdy o nią poproszę albo ją wkleję. Wcześniej nie zgadujesz, czego będzie dotyczyć.
