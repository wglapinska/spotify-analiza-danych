# Muzyka popularna – analiza danych Spotify

Projekt końcowy z analizy danych na studiach (Sztuczna Inteligencja i Kognitywistyka, Uniwersytet Warszawski). Łączę w nim trzy zbiory danych i odpowiadam na 5 pytań o muzykę popularną.

Cała analiza jest w notatniku [`projekt.ipynb`](projekt.ipynb).

## Dane

Pliki CSV dostałam na zajęciach, więc nie ma ich w repozytorium (największy ma ok. 850 MB):

| Plik | Zawartość | Rozmiar |
|---|---|---|
| `dataset.csv` | cechy dźwiękowe utworów na Spotify (taneczność, energia, tempo…) | 114 000 utworów |
| `charts.csv` | tygodniowe notowania na listach przebojów Spotify | 5,4 mln wierszy |
| `MusicData.csv` | przychody branży muzycznej według nośnika | 3 008 wierszy |

Przed analizą usunęłam puste wiersze i duplikaty oraz ujednoliciłam format dat w notowaniach.

## Pytania i wnioski

**1. Jak zmieniały się źródła przychodów branży muzycznej?**
Płyty CD zarabiały najwięcej na początku lat 2000. Około 2010 roku krótko rosły pojedyncze pobrania, a od ok. 2015 roku szybko rosną płatne subskrypcje.

![Przychody ze sprzedaży muzyki według nośnika](images/przychody_wg_nosnika.png)

**2. Które cechy dźwiękowe wiążą się z popularnością?**
Wszystkie zależności są bardzo słabe. Najsilniejsza jest instrumentalność (korelacja ok. -0,10): bardziej instrumentalne utwory są zwykle mniej popularne.

**3. Którzy artyści najdłużej utrzymywali się na listach?**
Imagine Dragons: 510 tygodni i ok. 10,2 mld odtworzeń. Ed Sheeran ma mniej tygodni, ale najwięcej odtworzeń w pierwszej dziesiątce.

![Top 10 artystów według liczby tygodni na liście](images/top10_artystow.png)

**4. Czy rap jest szybszy niż pop i rock?**
Nie. Mediana tempa to ok. 107 BPM dla hip-hopu i ok. 124 BPM dla rocka. Test Kruskala-Wallisa pokazał, że różnice między gatunkami są istotne statystycznie.

![Rozkład tempa według gatunku](images/tempo_wg_gatunku.png)

**5. Czy bardziej taneczne utwory zajmują wyższe miejsca?**
Tak, umiarkowanie. Korelacja między pozycją a średnią tanecznością wynosi ok. -0,65, czyli wyżej na liście są zwykle bardziej taneczne utwory.

## Narzędzia

Python, Pandas, Matplotlib, Seaborn, SciPy, Jupyter Notebook.

## Uruchomienie

Pliki CSV trzeba umieścić obok notatnika, a potem:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook projekt.ipynb
```
