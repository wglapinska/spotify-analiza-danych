# Muzyka popularna – analiza danych Spotify

Projekt końcowy z analizy danych na studiach (Sztuczna Inteligencja i Kognitywistyka, Uniwersytet Warszawski). Łączę w nim trzy zbiory danych i odpowiadam na 5 pytań o muzykę popularną.

Cała analiza jest w notatniku [`projekt.ipynb`](projekt.ipynb).

## Dane

Plików CSV nie ma w repozytorium, bo największy ma ok. 850 MB. Odpowiadają publicznym zbiorom z Kaggle:

| Plik | Zawartość | Rozmiar |
|---|---|---|
| `dataset.csv` | cechy dźwiękowe utworów na Spotify (taneczność, energia, tempo…) | 114 000 utworów |
| `charts.csv` | tygodniowe notowania na listach przebojów Spotify w różnych krajach | 5,4 mln wierszy |
| `MusicData.csv` | przychody branży muzycznej w USA według nośnika | 3 008 wierszy |

Źródła:
- `dataset.csv`: [Spotify Tracks Dataset](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset)
- `charts.csv`: [Spotify Tracks Chart Dataset](https://www.kaggle.com/datasets/jfreyberg/spotify-chart-data)
- `MusicData.csv`: [Music Sales by Format and Year](https://www.kaggle.com/datasets/thedevastator/music-sales-by-format-and-year), dane RIAA o rynku USA

Przed analizą usunęłam puste wiersze i duplikaty oraz ujednoliciłam format dat w notowaniach. Utwory przypisane do kilku gatunków liczę raz wszędzie tam, gdzie gatunek nie ma znaczenia.

## Pytania i wnioski

**1. Jak zmieniały się źródła przychodów branży muzycznej?**
Płyty CD osiągnęły szczyt w 2000 roku (ok. 13 mld dolarów), a do 2010 roku ich przychody spadły o ok. 3/4. Około 2012 roku szczyt miały pojedyncze pobrania z internetu, a od ok. 2015 roku szybko rosną płatne subskrypcje. Kwoty dotyczą rynku USA i nie uwzględniają inflacji.

![Przychody ze sprzedaży muzyki według nośnika](images/przychody_wg_nosnika.png)

**2. Które cechy dźwiękowe wiążą się z popularnością?**
Wszystkie zależności są bardzo słabe. Najsilniejsza jest instrumentalność (korelacja ok. -0,13): bardziej instrumentalne utwory są zwykle trochę mniej popularne.

**3. Którzy artyści najdłużej utrzymywali się na listach?**
Imagine Dragons: 510 z 515 tygodni i ok. 4,3 mld odtworzeń na listach krajowych. Ed Sheeran ma mniej tygodni (471), ale najwięcej odtworzeń w pierwszej dziesiątce (ok. 10,9 mld). Liczę tygodnie, w których artysta był na liście w co najmniej jednym kraju.

![Top 10 artystów według liczby tygodni na liście](images/top10_artystow.png)

**4. Czy rap jest szybszy niż pop i rock?**
Nie, jest najwolniejszy z tej trójki. Mediana tempa to ok. 107 BPM dla hip-hopu, 118 BPM dla popu i 124 BPM dla rocka. Różnice są istotne statystycznie (test Kruskala-Wallisa, p < 0,001), ale małe (ε² ≈ 0,02).

![Rozkład tempa według gatunku](images/tempo_wg_gatunku.png)

**5. Czy bardziej taneczne utwory zajmują wyższe miejsca?**
Tak, ale związek jest słaby. Korelacja Spearmana między tanecznością utworu a jego najlepszym miejscem na liście wynosi ok. -0,13 (4515 utworów). Średnia taneczność to ok. 0,69 na miejscach 1-10 i ok. 0,64 na miejscach 191-200.

![Średnia taneczność a pozycja na liście](images/tanecznosc_a_pozycja.png)

## Narzędzia

Python, Pandas, Matplotlib, Seaborn, SciPy, Jupyter Notebook.

## Ograniczenia

- Korelacje pokazują związek, a nie przyczynę.
- Wspólne utwory kilku artystów są liczone osobno, a nie na konto każdego z nich.
- Odtworzenia to suma z list krajowych, więc prawdziwa liczba jest wyższa.
- Pytanie 5 dotyczy tylko utworów, które trafiły na listy i są w obu zbiorach.

## Uruchomienie

Pliki CSV trzeba umieścić obok notatnika, a potem:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook projekt.ipynb
```
