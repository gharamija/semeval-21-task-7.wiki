BERT model se u našem slučaju može koristiti na dva načina: kao "feature extractor" ili kao temeljni model koji će se podešavati za ovu uporabu (eng. "fine-tuning").

U ovom slučaju koristimo BERT za ekstrakciju značajki iz ulaznih tekstova i na temelju toga treniramo klasifikator temeljen na metodi potpornih vektora (SVM). Dakle, BERT se korisiti umjesto Word2Vec pristupa koji smo ranije koristili za ekstrakciju značajki tekstova.

Inačica BERT-a koja se koristi u daljnim postupcima je ```bert-base-uncased```.

***

# Treniranje SVM klasifikatora bez randomizirane pretrage

Kandidate za hiperparametre SVM klasifikatora u ovom slučaju određujemo ručno i pri treningu isprobavamo sve kombinacije i pamtimo najbolju pronađenu. Mana ovakvog pristupa je što možemo isprobati samo diskretne kombinacije ručno određenih parametara.

Unatoč tome, model ostvaruje dobre rezultate.

![heatmap](https://github.com/gharamija/semeval-21-task-7/assets/17141603/b5582108-0912-4f31-b275-8aada22cf5af)
*Slika 1. Heatmap F1 ocjena generacija modela za vrijeme treninga.*

Najbolji model je kasnije evaluiran na setu podataka za testiranje.
```
               precision    recall  f1-score   support
 
            0       0.89      0.90      0.89       307
            1       0.93      0.93      0.93       493
 
     accuracy                           0.92       800
    macro avg       0.91      0.91      0.91       800
 weighted avg       0.92      0.92      0.92       800
```
*Tablica 1. Klasifikacijski izvještaj za najbolju generaciju modela.*

Iz čega je vidljivo da je preciznost predikcija visoka, iznosi 92%.

# Treniranje SVM klasifikatora pomoću randomizirane pretrage

Paket ```scikit-learn``` nudi klasu ```RandomizedSearchCV``` koja omogućuje da se hiperparametri SVM klasifikatora (C i gamma) određuju na slučajan način iz pretpostavljenih distribucija. U ovom slučaju definirali smo da su parametri C i gamma iz dvaju uniformnih distribucija:

* C ~ U(0, 5)
* gamma ~ U(0, 0.25)

Nakon provođenja randomizirane pretrage na temelju ovih parametara dolazimo do sljedećeg izvještaja
```
 precision    recall  f1-score   support

           0       0.94      0.89      0.91       307
           1       0.93      0.96      0.95       493

    accuracy                           0.94       800
   macro avg       0.94      0.93      0.93       800
weighted avg       0.94      0.94      0.93       800
```
*Tablica 2: Klasifikacijski izvješaj za najbolji model pronađen slučajnom pretragom.*

Pomoću ovog pristupa ostvarujemo bolji rezultat od 94% preciznosti.
