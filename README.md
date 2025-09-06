# System QA z wykorzystaniem RAG (Retrieval-Augmented Generation)

## Opis projektu

System pytanie-odpowiedź oparty na technice Retrieval-Augmented Generation (RAG), który:
1. Odbiera pytanie od użytkownika
2. Przeszukuje bazę dokumentów tekstowych
3. Znajduje najbardziej pasujące fragmenty
4. Generuje odpowiedź na podstawie znalezionych informacji

## Wymagania wstępne
- Python 3.10+
- pip install -r requirements.txt

## Wykorzystany model
#### TinyLlama/TinyLlama-1.1B-Chat-v1.0
- Lekki model ~2.2 GB
- Działa lokalnie

## Zadane pytania
1. Jakie modele LLaMa są dostępne?
2. Kto stworzył PLLuM?
3. Jaki model najlepiej działa na GPU z 24 GB VRAM?
4. Jakie są zalety modeli Mistral?
5. Który model jest najlepszy do zadań związanych z kodowaniem?


## Obserwacje

### Jakość odpowiedzi
- Wybrany model TinyLlama w przypadku prostych pytań czasem znajduje odpowiedni fragment dokumentu
- Odpowiedzi są często niekompletne i zawierają fragmenty znaczników

### Ograniczenia
- Wybrany model jest niedostatecznie wytrenowany do złożonych zadań RAG
- Ograniczona długość sekwencji (2048 tokenów)

