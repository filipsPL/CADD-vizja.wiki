# PyMol

## Instalacja na zajęciach

Instalacja niezbędnego oprogramowania:

1. Uruchamiamy terminal:  (Start - terminal) lub skrót klawiszowy <kbd>ctrl</kbd>+<kbd>alt</kbd>+<kbd>t</kbd>
 - `sudo apt-get update`
 - `sudo apt-get install subversion python-numpy build-essential python-dev python-pmw libglew-dev`
 - `sudo apt-get install freeglut3-dev libpng-dev libfreetype6-dev libxml2-dev`

:information_source: po wykonaniu `sudo` program poprosi o hasło - należy je podać (hasło takie jak do logowania)

1. nowy katalog: `mkdir pymol`
1. `cd pymol`
1. pobieramy źródła: `svn co svn://svn.code.sf.net/p/pymol/code/trunk/pymol`
1. kompilujemy:
 1. ściągamy [ten plik](https://raw.githubusercontent.com/filipsPL/CADD-PW/master/elementy/compile-pymol.sh) np tak: `wget https://raw.githubusercontent.com/filipsPL/CADD-PW/master/elementy/compile-pymol.sh`
 1. nadajemy mu prawo wykonalności: `chmod a+x compile-pymol.sh`
 1. uruchamiamy tenże plik: `./compile-pymol.sh`

1. Uruchomienie pymola: `/opt/pymol-svn/pymol`

More info: [tutaj](http://www.pymolwiki.org/index.php/Linux_Install#Get_latest_source_from_SVN)


## Uruchamianie
- uruchamiamy terminal (Start -> terminal) lub klawiszami <kbd>ctrl</kbd>+<kbd>alt</kbd>+<kbd>t</kbd>
- wpisujemy `/opt/pymol-svn/pymol`