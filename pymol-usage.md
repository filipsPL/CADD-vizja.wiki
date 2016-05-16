# PyMOL

## Uruchamianie
- uruchamiamy terminal (Start -> terminal) lub klawiszami <kbd>ctrl</kbd>+<kbd>alt</kbd>+<kbd>t</kbd>
- wpisujemy `/opt/pymol-svn/pymol`

## GUI Window

![pymol gui](https://raw.githubusercontent.com/filipsPL/CADD-PW/master/pymol/window-gui.jpg)

- **File** - otwieranie, zapisywanie plików i sesji.
- **Wizard** - czarodzieje, np *pomiar odległości i kątów*

## Viewer window

### Menu górne

![pymol viewer](https://raw.githubusercontent.com/filipsPL/CADD-PW/master/pymol/menu.png)

- **A** - Actions
- **S** - Show
- **H** - Hide
- **L** - Labels - etykiety
- **C** - Colors

#### Actions

![pymol viewer](https://raw.githubusercontent.com/filipsPL/CADD-PW/master/pymol/menu-actions.png)

- **zoom, orient, center** - przybliża, centruje widok na wybranym obiekcie
- **preset** - predefiniowane widoki, np _pretty, publication, ligand sites_
- **align** - alignowanie = wyrównywanie dwóch obiektów, np dwóch białek.
- **rename object** - zmiana nazwy obiektu
- **duplicate object** - zduplikowanie obiektu
- **delete object** - usunięcie obiektu
- **hydrogens** - manipulacja wodorami - dodanie, usunięcie itp
- **remove waters** - usunięcie wód (H<sub>2</sub>O)

### Menu dolne

![pymol viewer](https://raw.githubusercontent.com/filipsPL/CADD-PW/master/pymol/menu-dol.png)

- **Selecting** - co będzie zaznaczane podczas kliknięcia: reszty (residues), atoms (atomy), chains (łańcuchy)...
- **S** - pokaż sekwencję (interaktywne!)
- **F** Full screen

# Przydatne komendy

| co napisać | co to robi |
|-----|------|
|`fetch 5CF8` | Pobiera z bazy PDB strukturę o podanym kodzie|
|`set_name old_name, new_name` | Zmiana nazwy obiektu |


## Look and feel

| co napisać | co to robi |
|-----|------|
|`bg_color white`|kolor tła - biały|
|`set transparency, 0.5`| przezroczystość|
|`ray`|raytracing|

## Inne

| co napisać | co to robi |
|-----|------|
|`png`|Zapisuje to co widać jako plik graficzny png|
|`h_add`|Dodaje wodory do struktur|
|`distance wodorowe, receptor, ligand, mode=2`| Pokazuje wiązania wodorowe między receptorem a ligandem|


## Zaawansowane
| co napisać | co to robi |
|-----|------|
|`cartoon loop`|Pocienia cartoon ([więcej przykładów](http://pymol.sourceforge.net/newman/user/S0260cartoons.html))|
|`label n. CA, "%s%s" % (resn, resi)` | dodanie etykiet do aminokwasów|
|`set stereo_mode, 10`<br />`stereo`|obraz 3D do oglądania w okularach niebiesko-różnowych ([inne przykłady](http://www.pymolwiki.org/index.php/Stereo_Mode))<br />Aby wyjść ze stereo mode, wpisz: `stereo off`|

## Selekcja

`select nowa nazwa, SELEKTOR`

| SELEKTOR | co znaczy |
|-----|------|
|`symbol`|atomy o symbolu, np `select polar, symbol n+o`|
|`resn`|nazwy reszt aminokwasowych, np: `select aminokwasy, resn GLY+ALA`<br/>lub innych nazw, np woda: `select woda, resn HOH`|
|`resi`|Identyfikator (numer) aminokwasu, np: `select reszty, resi 210+222+311`<br /> albo zakres: `select reszty, resi 210-311`|
|`chain`|Łańcuch, np `select lancuchB, chain B`|

#### Przykłady

- Zaznaczenie aminokwasów hydrofobowych: `select hydrophobes, resn ALA+GLY+VAL+ILE+LEU+PHE+MET+TYR+TRP`
- Zaznaczenie atomów w okolicy ligandu oprócz innych ligandów (heteroatomów): `select okolice, (ligand around 8) and not het`

## Szybkie pokazanie miejsca wiązania

```
extract lig, organic
extract prot, polymer

show surface, prot within 8 of lig
set two_sided_lighting
set transparency, 0.5
show sticks, lig
orient lig

set surface_color, white
```

## Movies

- `mplay`
- `mstop`
- `mpng`
- bash: `mencoder "mf://*.png" -mf type=png:fps=15 -ovc lavc -o output.avi`
