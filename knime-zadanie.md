# KNIME - sprawdzian

Zadanie: skonstruować schemat wg poleceń:
- przeczytać dane aktywności związków na kinazę JAK1 z pliku [dostępnego tutaj](https://raw.githubusercontent.com/filipsPL/CADD-PW/master/KNIME/JAK/JAK1.txt).
- odfiltrować kolumny tak, żeby zostały jedynie:
 - `CMPD_CHEMBLID` (identyfikator związku)
 - `CANONICAL_SMILES` (struktura w smiles)
 - `STANDARD_VALUE` (% inhibicji w 1uM)

- zmienić nazwy kolumn (:bulb: tip: column rename)
 - `CMPD_CHEMBLID` -> `ID`
 - `CANONICAL_SMILES` -> `smiles`
 - `STANDARD_VALUE` -> `Inhibicja JAK1 @1uM`

- policzyć parametry fizykochemiczne: logP, TPSA, MW (AMW) (:bulb: należy najpierw przekształcić SMILES na struktury chemiczne za pomocą `molecule type cast` a potem `RDKit Descriptor Calculator`)

- policzyć pareto rank dla związków maksymalizując inhibicję JAK1 oraz minimalizując masę molową (AMW)


### Dla tych danych:
1) **zrobić wykres 3D** (`2D/3D scatter plot`)
 - na osiach TPSA / logP / AMW
 - punkty pokolorowane wg inhibicji JAK1
 - rozmiar punktów wg AMW
 - wykres zapisać jako png

2) wybrać 10 najlepszych związków w rankingu pareto (:bulb: sorter - sort by - pareto rank - ascending; potem partitioning - 10 sztuk, take from top) 
 - zapisać wynik do PDFa
   - :warning: w Report Author wpisać swoje imię i nazwisko!

### Workflow

1. Podpisać trzy pierwsze węzły (<kbd>F2</kbd>...)
2. Dodać adnotację do schematu (`new workflow annotation`) ze swoim imieniem i nazwiskiem
3. zapisać obrazek workflow'u jako svg (file -> export to SVG)


### Zaliczenie

Aaaaaaby zaliczyć sprawdzian, proszę wysłać mi trzy pliki, z imieniem i nazwiskiem jako nazwą pliku:

1. wykres 3D w pliku png
2. PDFa z tabelą
3. obrazek workflow'u jako plik svg

