# Podstawy Biostatystyki — materiały kursowe

Witamy w repozytorium kursu z biostatystyki. Znajdziesz tu notatniki Jupyter z wykładami i zadaniami, skrypty pomocnicze oraz wskazówki dotyczące środowiska i organizacji pracy.

Jeśli dopiero zaczynasz, przejdź do sekcji „Szybki start”.

## Szybki start

1) Zainstaluj środowisko Python (zalecane: Anaconda/Miniconda) lub `venv`:

   - Conda (rekomendowane):
     - Pobierz Miniconda: https://docs.conda.io/en/latest/miniconda.html
     - Utwórz środowisko i zainstaluj pakiety:
       ```bash
       conda create -n biostat python=3.10 -y
       conda activate biostat
       conda install -y jupyterlab numpy pandas scipy matplotlib seaborn statsmodels
       # opcjonalnie: scikit-learn lifelines pingouin openpyxl
       ```

   - `venv` (alternatywa):
     ```bash
     python -m venv .venv
     # Windows
     .venv\\Scripts\\activate
     # macOS/Linux
     source .venv/bin/activate
     pip install --upgrade pip
     pip install jupyterlab numpy pandas scipy matplotlib seaborn statsmodels
     # opcjonalnie: scikit-learn lifelines pingouin openpyxl
     ```

2) Uruchom JupyterLab lub klasyczny Notebook:
   ```bash
   jupyter lab
   # lub
   jupyter notebook
   ```

3) Otwórz odpowiedni notatnik (np. `Zadanie_1_BioStatystyka.ipynb`) i wykonuj komórki po kolei.

## Rekomendowana struktura katalogów

Repozytorium może zawierać (propozycja):

- `notebooks/` — wszystkie notatniki Jupyter (wykłady, ćwiczenia, rozwiązania)
- `data/`
  - `raw/` — surowe dane (niewersjonowane, patrz .gitignore)
  - `processed/` — dane przetworzone (niewersjonowane, patrz .gitignore)
- `src/` — pomocnicze moduły Pythona wykorzystywane w notatnikach
- `reports/` — raporty, eksporty do HTML/PDF (opcjonalnie, niewersjonowane)
- `figures/` — wykresy i rysunki generowane przez notatniki (opcjonalnie)

Jeśli notatniki znajdują się w katalogu głównym, zalecamy stopniowo przenosić je do `notebooks/` dla porządku.

## Konwencje i dobre praktyki

- Nazewnictwo notatników: `Zadanie_<nr>_Opis.ipynb`, `Modul_<nr>_Temat.ipynb`.
- Komentarze i markdown po polsku; kod zgodny z PEP8.
- Kontroluj losowość: ustawiaj ziarno (seed) dla powtarzalności wyników.
- Dane zewnętrzne trzymaj w `data/raw/` i nie commituj ich do repo (wrażliwe dane anonimizuj i trzymaj lokalnie).
- W notatnikach używaj ścieżek względnych (np. `data/raw/plik.csv`).

## Pakiety (proponowane)

- rdzeń: `numpy`, `pandas`, `scipy`, `statsmodels`, `matplotlib`, `seaborn`, `jupyterlab`
- opcjonalnie: `scikit-learn` (uczenie maszynowe), `lifelines` (analiza przeżycia), `pingouin` (statystyka), `openpyxl` (Excel)

Jeśli w repo pojawi się plik `requirements.txt` lub `environment.yml`, użyj go zamiast ręcznej instalacji.

## Uruchamianie analiz

1) Upewnij się, że środowisko jest aktywne (`conda activate biostat` lub aktywne `venv`).
2) Uruchom Jupyter i przejdź do właściwego notatnika w przeglądarce.
3) Wykonuj komórki po kolei. Jeśli brakuje pakietu, zainstaluj go w aktywnym środowisku i uruchom ponownie kernel.

## Dane i prywatność

- Nie commituj danych wrażliwych lub objętych RODO/GDPR.
- Duże pliki danych umieszczaj lokalnie w `data/raw/` (wyłączone z VCS przez `.gitignore`).
- Do demonstracji możesz dodać mały, zanonimizowany próbny zbiór (np. w `data/sample/`).

## Wkład i rozwój materiałów

- Dodając nowe notatniki, trzymaj się konwencji nazewnictwa i struktury.
- Jeśli wprowadzasz większe zmiany, opisz je w krótkiej sekcji na początku notatnika (co, po co, wersja pakietów).
- Zgłaszaj pomysły na rozszerzenia: kolejne moduły (np. analiza przeżycia, ANOVA, regresja logistyczna, planowanie mocy/próby).

## Kontakt

Masz uwagi do materiałów lub chcesz dodać nowe zadanie? Otwórz zgłoszenie (issue) lub skontaktuj się z prowadzącym.

