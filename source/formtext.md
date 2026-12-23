# Typ danych "Formatted Text"

## Opcjonalny hash źródłowej Strony na początku

`0123456789abcdef Text z ~3formatowaniem~4` wygląda właśnie tak.
Pierwsze szesnaście znaków jest opcjonalne i oznaczają hash orginalnej strony w
źródłowym dokumencie, jeśli obecny dokument jest tłumaczeniem.
W ten sposób łatwo możemy sprawdzić, czy orginalny dokument uległ zmianie
i od razu przeskoczyć do tej zmiany w tłumaczeniu, bez potrzeby przeglądania
całości i szukania właściwego miejsca.

## Odnośniki formatowania

Oznaczenia `~0` do `~ff` (lub do `~FF`) to są odnośniki formatowania.
Możemy stosować formatowaie różnego rodzaju, w zależności jaki zestaw definicji
formatowania/typografii zastosujemy.
W ten sposób mamy tylko jeden plik źródłowy, typu "Formatted Text", który możemy
przetworzyć na dowolny plik docelowy jak na przykład MarkDown, Typst, LaTeX, czy
czysty plik tekstowy.
Nie przejmujemy się formatowaniem, tylko skupiamy się na treści dokumentu.
Każdy może sobie wybrać w jakiej formie będzie chciał przeczytać ten dokument,
czy jako stronę HTML, czy może jako PDF albo plik djvu.

## Definicja typografii/formatowania

To w jaki sposób należy traktować dany odnośnik możemy zdefiniować w osobnej
Zawartości. Również Edytor może udostępniać zestawy gotowych wzorców.
Przy generowaniu pliku/formatu wyjściowego program zagląda do definicji
formatowania i zastępuje `~3` jakimś innym ciągiem znaków, np. \#\# do
stworzenia nagłówka w formacie MarkDown.

Można również zdefiniować jakąś prostą logikę, że na przykład
jeśli po połączeniu dwóch kolejnych Stron znaczniki `~4~3` występują kolejno po sobie,
to zastępujemy je pustym stringiem ``.

## Przykładowe zastosowanie

Jedna Strona w Zawartości (w dapp-lib Content) może odpowiadać jednemu zdaniu książki.
Jeżeli przyjmiemy, że na jednej stronie w normalnej papierowej książce jest 50 zdań,
to jedna Zawartość jest w stanie pomieścić książkę, która ma nawet około 1300 stron.

## Klonowanie Zawartości w `dapp-lib`

Żeby łatwo można było stworzyć własne tłumaczenie jakiejś Zawartości tekstowej,
potrzebujemy w bibliotece dapp-lib dodać możliwość klonowania Zawartości
z jednego Roju do drugiego, w którym mamy odpowiednie Zdolności. Żeby to szybko
poszło można po prostu dodać pustą Zawartość z Root Hashem, a następnie
podobnie jak w przypadku plików na dysku zrobić Chopcast z Hashami Stron,
a na końcu z właściwymi Stronami.

Po takiej operacji mamy wierną kopię oryginału.

## Zmiany w Edytorze

Aby prawidłowo rozpocząć tłumaczenie,
w Edytorze trzeba dodać opcję "Zacznij tłumaczenie".
Wtedy po otwarciu pliku tekstowego, który jest typu "Formatted Text" i rozpoczęciu
edycji za pomocą tej opcji, edytor tworzy szablon, który będzie
stanowił punkt wyjściowy pod tłumaczenie danej Strony na inny język/styl.
Będzie to po prostu nowa pierwsza linia z szesnastoma znakami stanowiącymi hash
oryginalnej Strony.
Pod tą linią będzie orginalna treść Strony, aby wygodnie można było zrobić tłumaczenie.
Po zakończenu translacji Tłumacz może, ale nie musi, usunąć orginalną treść ze Strony.
Jeśli postanowi ją zostawić to można zdefiniować jakieś specjalne oznaczenie
formatowania, np `~OG` od Oryginał.

Wtedy można będzie część tekstu od tego znacznika bezpiecznie zignorować
przy generowaniu formatu wyjściowego.

## Dodać logikę do porównywania tłumaczenia z orginałem

Pierwsza Strona tłumaczenia powinna wskazywać na orginalny dokument.
Jeżeli spod menu kontekstowego tłumaczenia Gracz wybierze "Porównaj z ...",
a następnie "Orginałem" to wtedy należy połączyć się z docelowym Rojem i pobrać
wszystkie hashe Stron orginalnej Zawartości, a następnie porównać je do hashy w treści
tłumaczenia.
Jeżeli te dwie wartoci się różnią, należy zapisać "na boku" numer Strony.
Po przejściu przez wszystkie strony mamy listę Stron z różnymi hashami.
Możemy ją zaprezentować Graczowi, a ten może każdą z nich otworzyć w Edytorze
i zaktualizować.
Jeżeli pierwsza Strona nie zawiera odnośnika do Orginału, Gracz może sam wybrać
Zawartość do której chce porównać tłumaczenie.
Pozwoli to nie tylko na porównywanie do orginału, ale także porównywanie
różnych tłumaczeń między sobą.

Po otwarciu w edytorze Strony, której odpowiednik w orginalnej Zawartości uległ
zmianie edytor powinien umożliwić zbudowanie szablonu do nowego tłumaczenia,
w formie jak poniżej:

    NOWYHASHORYGINAL _ <- tu jest kursor
    STARYHASHTLUMCZIE stare tłumaczenie
    ~OGNowa treść z oryginału

[../README.md](../README.md)
