## Spis treści
  * [Troubleshooting](https://github.com/filipsPL/CADD-PW/wiki/Knime-podstawy#troubleshooting)
  * [Co jest czym w KNIME](https://github.com/filipsPL/CADD-PW/wiki/Knime-podstawy#co-jest-czym-w-knime)
  * [Węzły - Nodes](https://github.com/filipsPL/CADD-PW/wiki/Knime-podstawy#węzły---nodes)
  * [Wejścia - wyjścia nodów](https://github.com/filipsPL/CADD-PW/wiki/Knime-podstawy#wejścia---wyjścia-nodów)
  * [Opcje węzła](https://github.com/filipsPL/CADD-PW/wiki/Knime-podstawy#opcje-węzła)
  * [Skróty klawiszowe](https://github.com/filipsPL/CADD-PW/wiki/Knime-podstawy#skróty-klawiszowe)
  * [Opis niektórych węzłów](https://github.com/filipsPL/CADD-PW/wiki/Knime-podstawy#opis-niektórych-węzłów)

## Troubleshooting

czyli często spotykane problemy
#### Zmiana workspace

File -> switch workspace; wybrać swój katalog lub stworzyć nowy

#### Renderowanie struktur chemicznych

Gdy w tabeli nie pojawiają się struktury chemiczne: prawy przycisk myszy na nagłówek, zmienić `render` -> `marvin` lub `indigo`

#### Gdy nie działa prawy przycisk myszy

Należy zapisać workflow, zamknąć go i powtórnie otworzyć.

## Co jest czym w KNIME

![alt](https://raw.githubusercontent.com/filipsPL/CADD-PW/master/KNIME/knime_overview.jpg)

## Węzły - Nodes

![alt](https://raw.githubusercontent.com/filipsPL/CADD-PW/master/KNIME/knime-nodes.png)

## Wejścia - wyjścia nodów

![wewy](https://raw.githubusercontent.com/filipsPL/CADD-PW/master/KNIME/wejscia-wyjscia.png)

## Opcje węzła

Kliknięcie prawym przyciskiem myszy na węźle.

![config](https://raw.githubusercontent.com/filipsPL/CADD-PW/master/KNIME/knime-configure1.png)

## Skróty klawiszowe
<kbd>F6</kbd> - konfiguruj węzeł

<kbd>F7</kbd> - uruchom węzeł (i wszystkie poprzedzające)

<kbd>F2</kbd> - edytuj opis węzła

<kbd>Ctrl</kbd> + <kbd>S</kbd> - zapisz workflow

## Typy zmiennych / kolumn

Niektóre możliwe typy zmiennych / kolumn:

![typy kolumn](https://raw.githubusercontent.com/filipsPL/CADD-PW/master/KNIME/typy_kolumn.png)

## Opis niektórych węzłów

### Ogólnego przeznaczenia

|Węzeł|Opis|
---|---
|file reader |czyta dowolny plik tekstowy |
|row filter |filtrowanie wierszy (wg wartości, zakresu... |
|column filter |Wywalenie niektórych kolumn|
|csv writer |zapisuje tabelę jako plik tekstowy csv (do odczytania np w excelu)|
|xls writer |zapisuje tabelę jako arkusz excela |
|table to PDF |zapisuje tabelę do pdf'a|
|statistics|liczy różne parametry statystyczne dla wybranych danych |
|nominal value row filter |filtruje dane wg zadanych wartości (np `kolor = zielony i czerwony`) |
|row splitter |dzieli wejściową tabelę na dwie wg zadanych kryteriów |
|numeric binner |dzieli wartości liczbowe na kategorie |
|GroupBy |grupuje dane wejściowe wg zadanych kryteriów |
|Linear Correlation|Korelacja liniowa - kolorowa macierz |
|Row Sampling |Zmniejszenie liczby wierszy poprzez wybór: pierwszych z tabeli / przypadkowej reprezentacji _n_ wierszy|
|Interactive table |Tabela umożliwiająca wybór wierszy i ich zakreślenie (HiLite) |
|HiLite Row Splitter |Podział danych wejściowych na te zakreślone (HiLite) i pozostałe |
|Color Manager|Pokolorowanie rekordów wg wybranych wartości liczbowych (np MW, TPSA, aktywności...)|
|Numeric binner|Kategoryzacja wartości liczbowych wg zadanych progów (np na aktywne i nieaktywne itp)|
|Pareto ranking|Próba znalezienia kompromisu między kilkoma zmiennymi. Im wyższe miejsce w rankingu tym lepiej|
|GroupBy|_Grupowanie po jakiejś kategorii_|


### Struktury chemiczne

|Węzeł|Opis|
---|---
|Molecule type cast |Zamienia dane tekstowe (np ciąg SMILES) na dane strukturalne |
|Structure normalizer |Standardyzacja / normalizacja struktur chemicznych |
|Descriptor calculation |Liczenie parametrów cząsteczek (np MW, logP, TPSA...) |
|Murcko Scaffolds |Wyznacza scaffoldy (szkielety, rusztowania) związków |
|MCS |Wyznacza Maximum Common Substructure - maksymalną wspólną podstrukturę, wspólną dla wszystkich związków |
|Marvin Sketch |Rysowanie struktur chemicznych |
|RDKit Molecule Substructure Filter |Wyszukuje podstruktur w tabeli wejściowej|
|RDKit fingerprint|Liczy fingerprint ("_00010100010110001..._")dla struktur w tabeli wejściowej|
|Fingerprint Similarity|Podobieństwo fingerprintów = podobieństwo struktur chemicznych|
|RDKit Diversity Picker|Wybiera różnorodny (zdywersyfikowany) zbiór struktur|
|Similarity viewer|Wyświetla heatmap (mapę ciepła) obrazującą zróżnicowanie struktur w tabeli wejściowej. Musi być poprzedzony węzłami: liczenia fingerprintów i Distance Matrix Calculate|


