# Dokumentacja projektu

## Cel

Projekt klasyfikuje anglojęzyczne zgłoszenia klientów banku do jednej z 35 wybranych intencji Banking77. Ma wspierać wstępną segregację wiadomości przez pracowników obsługi klienta.

## Dane

Źródłem danych jest publiczny zbiór [Banking77](https://huggingface.co/datasets/PolyAI/banking77), zawierający zgłoszenia klientów i etykiety intencji. Projekt obejmuje kategorie związane z kartami, płatnościami i wypłatami, przelewami oraz doładowaniami. Pełna lista wybranych intencji znajduje się w [zakresie intencji](zakres-intencji.md).

Oryginalny podział na train i test jest zachowany. Pełne pliki źródłowe znajdują się w `data/raw/`, a przefiltrowane zbiory z czytelnymi nazwami etykiet w `data/processed/`:

- treningowy: 5 160 przykładów,
- testowy: 1 400 przykładów, po 40 na każdą intencję.

## Przygotowanie danych

Skrypt `src/prepare_data.py` korzysta z istniejących plików źródłowych, a gdy ich brakuje, pobiera Banking77. Następnie osobno filtruje oryginalne zbiory treningowy i testowy według listy w `src/selected_intents.py`. W kolumnie `label` zapisuje nazwę intencji zamiast liczbowego identyfikatora. Dane nie są ponownie losowo dzielone.

Uruchomienie:

```bash
python src/prepare_data.py
```

## Model i ocena

Klasyfikator jest pipeline'em scikit-learn z `TfidfVectorizer` oraz `LogisticRegression(max_iter=1000)`. Trening odbywa się na `data/processed/banking77_train.csv`; jako niezależny zbiór testowy służy `data/processed/banking77_test.csv`.

Skrypt `src/train_model.py` wypisuje accuracy, macro F1 i raport klasyfikacji. Porównuje także model z prostym baseline'em regułowym, który dopasowuje frazy do intencji, a przy braku dopasowania wybiera najczęstszą etykietę ze zbioru treningowego.

Kryterium sukcesu z karty tematu to macro F1 co najmniej 0,80. W pomiarze na niezależnym zbiorze testowym model osiągnął macro F1 **0,8897**, więc przekroczył próg. Baseline słów kluczowych uzyskał macro F1 **0,1372**.

```bash
python src/train_model.py
```

Ten skrypt zapisuje oceniony pipeline do `models/banking77_model.joblib`. Aplikacja Streamlit używa zapisanego modelu.

## Aplikacja

Uruchom interfejs poleceniem:

```bash
streamlit run src/app.py
```

Użytkownik wpisuje treść zgłoszenia po angielsku. Aplikacja wyświetla przewidywaną kategorię po polsku. Jeśli zapisany model nie zwraca etykiet z aktualnego zestawu 35 intencji, aplikacja prosi o ponowny trening.

## Ewaluacja 

A1 
Tak. Nasz model TF-IDF + Logistic Regression uzyskał wynik macro F1 0,8897, natomiast baseline słów kluczowych osiągnął 0,1372. Obie metody oceniono na tym samym zbiorze testowym, liczącym 1400 wiadomości. Sprawdziliśmy również, że między zbiorem treningowym i testowym nie ma wspólnych tekstów. Działania wykonane w train_model.py

A2
Tak. Wszystkie kroki przeszły.

A3
Tak. 
Ziarno 0: Macro F1 = 0.8890, Accuracy = 0.8879
Ziarno 1: Macro F1 = 0.8890, Accuracy = 0.8879
Ziarno 2: Macro F1 = 0.8890, Accuracy = 0.8879
Ziarno 3: Macro F1 = 0.8890, Accuracy = 0.8879
Ziarno 4: Macro F1 = 0.8883, Accuracy = 0.8871

WYNIKI: [0.8890192605666256, 0.888961307461968, 0.8890192605666256, 0.888961307461968, 0.8883460623558077]
Najgorszy: 0.8883460623558077
Mediana: 0.888961307461968
Najlepszy: 0.8890192605666256

A4
Tak. W projekcie zastosowano prosty punkt odniesienia w postaci baseline'u słów kluczowych. Obie metody oceniono na dokładnie tych samych 1400 wiadomościach testowych. Model TF-IDF + Logistic Regression uzyskał macro F1 = 0,8897, natomiast baseline słów kluczowych = 0,1372. Działania wykonane w train_model.py

A5
Nie wiemy. Wiadomości dotyczące spraw spoza wybranych 35 intencji, niejednoznaczne, zbyt krótkie lub napisane w innym języku prowadzą do błędnej klasyfikacji.

## Wymagania niefunkcjonalne

B2 
1:Podane zostały cyfry 123456789. Aplikacja wyświetla przewidywaną kategorie losowo a powinna wyświetlać błąd czego nie zaimplementowaliśmy. 
2:Zostało wysłane puste pole odpowiedzi. Aplikacja informuje o błędzie wiadomością "Wpisz treść zgłoszenia."
3:Podane zostało zdanie "I lost my shoe". Aplikacja wyświetla przewidywaną kategorie losowo z wyniku braku zabezpieczeń przed niepowiązanymi z bankowością wiadomościami.

## Wyniki

| Metoda | Accuracy | Macro F1 |
|---|---:|---:|
| TF-IDF + Logistic Regression | 0,8886 | 0,8897 |
| Baseline słów kluczowych | 0,1129 | 0,1372 |

