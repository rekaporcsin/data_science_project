# Spotify Top 50 – Data Science Project

## Overview
This project analyzes songs from the Spotify Global Top 50 chart to explore musical features and predict song success based on audio characteristics. The goal was to apply exploratory data analysis and machine learning techniques to understand which features correlate with popularity and top rankings.

## Methods & Tools
- Python (pandas, NumPy)
- Data visualization: Matplotlib, Seaborn
- Exploratory Data Analysis (EDA)
- Machine Learning models:
  - Logistic Regression
  - Random Forest Classifier
- Model evaluation using classification metrics

## Key Highlights
- Performed data cleaning and preprocessing on a real-world dataset
- Explored correlations between musical features and popularity
- Designed custom ranking logic per country to avoid popularity bias
- Built and evaluated predictive models to identify top-ranked tracks

## Demo Video
A short 4-minute video walkthrough (`20250414_204301.mp4`) is included in this repository, where I explain:
- how the project was built
- why specific modeling decisions were made
- what insights were gained

---

A projekt célja a Spotify Top 50 listáján szereplő zenék statisztikai elemzése és sikerességük előrejelzése különböző zenei jellemzők alapján.
Alkalmazott módszerek:
1. Adattisztítás és előfeldolgozás:
  • Az adathalmazt .csv formátumban olvastuk be a pandas könyvtár segítségével.
  • Ellenőriztük az adatok típusát, a hiányzó értékeket és duplikált sorokat.
  • Hiányzó adatokat az elemzés során figyelembe vettük, de nem töröltük statisztikai jelentőségük miatt és mivel nem befojásolták az elemzéseink eredményeit.
  • df = df.sort_values(by=['Country', 'Unnamed: 0']) sor rendezi az adatokat országonként és eredeti sorrend alapján. Ezután a df['Rank'] = df.groupby('Country').cumcount() + 1 sor minden országra külön 1-től 50-ig sorszámot (rangot) rendel.
3. Feltáró adatelemzés (EDA):
  • A matplotlib és seaborn könyvtárakkal vizualizációkat készítettünk, például hisztogramokat, scatterplotokat, pairplot-okat és violinplot-okat.
  • Korrelációs mátrix (heatmap) segítségével feltártuk a zenei jellemzők közötti kapcsolatokat.
4. Zenei jellemzők kategorizálása:
  • A Tempo jellemző alapján kategóriákat hoztunk létre: Lassú, Mérsékelt, Gyors, Nagyon gyors.
  • Ez segítette a táncolhatóság (Danceability) és országok szerinti különbségek elemzését violinplot segítségével.
5. Prediktív modellépítés:
  • Különböző gépi tanulási modelleket alkalmaztunk (RandomForestClassifier, LogisticRegression).
  • Kezdetben a Popularity értéket használtuk célváltozóként (pl. 80 feletti népszerűség esetén "HighPopularity" címkét adva), de később áttértünk egy pontosabb 	megközelítésre.
  • A Rank értékeket nem a Popularity alapján képeztük, hanem minden ország Top 50-es listájának sorrendje szerint, az adathalmaz eredeti sorrendjét figyelembe véve. Ehhez a következőt tettük:
     A Rank változót úgy állítottuk elő, hogy minden országon belül (az Unnamed: 0 azonosító alapján) 1-től 50-ig osztályoztuk a dalokat, az eredeti sorrend alapján.Ez biztosította, hogy a sorrend ne a Popularity értékektől függjön, hanem a Top 50-ben elfoglalt tényleges pozíciót tükrözze. Ez alapján hoztuk létre a TopRank bináris célváltozót is: Azokat a zenéket, amelyek az első 10 helyen szerepeltek (Rank <= 10), True értékkel, míg a többit False értékkel jelöltük.
  • Az adathalmazt betanító és tesztelő adatokra osztottuk a train_test_split függvénnyel.
  • A modellek kiértékelését classification_report metrikákkal (precision, recall, f1-score) és mean_squared_error (MSE) alapján végeztük, ha regressziós 	megközelítést használtunk.
  • A RandomForestClassifier modell szerint a népszerűség a legmeghatározóbb tényező, emellett a hangosság, a beszédesség és a dal hossza is befolyásolják, hogy 	egy zeneszám bekerül-e a Top 10-be.
