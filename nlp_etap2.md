# Raport Projektowy (Etap II): Projekt Wstępny Systemu Hybrydowego

**Temat:** Implementacja i ewaluacja hybrydowego systemu wiedzy Vector RAG + GraphRAG
**Zespół:** 7 (NLP Projekt): Dominik Wiącek, Jakub Sałek, Mateusz Broczkowski
**Dziedzina:** Nauki Medyczne / Wspomaganie Decyzji Klinicznych
**Data:** 12.12.2024

---

## 1. Wstęp i Cel Projektu

Celem projektu jest opracowanie i ewaluacja systemu klasy **RAG (Retrieval-Augmented Generation)**, który łączy klasyczne mechanizmy wyszukiwania wektorowego (Vector Search) z grafową reprezentacją wiedzy (Knowledge Graph). System ma na celu wspomaganie analizy dokumentacji medycznej poprzez precyzyjne odpowiadanie na pytania dotyczące diagnostyki, interakcji lekowych oraz protokołów leczenia.

W domenie medycznej kluczowa jest precyzja (unikanie halucynacji) oraz zdolność łączenia faktów rozproszonych w wielu dokumentach. Tradycyjne metody wektorowe często gubią kontekst przyczynowo-skutkowy, dlatego w projekcie zastosowano podejście hybrydowe, kładąc szczególny nacisk na optymalizację procesu przetwarzania tekstu (chunking).

## 2. Podsumowanie Studiów Literaturowych

Na podstawie analizy literatury zidentyfikowano kluczowe wyzwania i rozwiązania dla systemów RAG w medycynie:

### 2.1. Ograniczenia Vector RAG (Baseline)
Standardowe podejście opiera się na podziale tekstu na fragmenty i wyszukiwaniu po podobieństwie semantycznym.
* **Wady:** Model wektorowy radzi sobie z pytaniami prostymi, ale zawodzi przy pytaniach złożonych ("Jakie są przeciwwskazania dla leku X u pacjenta z chorobą Y?"), gubiąc strukturę relacyjną.

### 2.2. GraphRAG i Grafy Wiedzy
Podejście grafowe modeluje wiedzę jako sieć węzłów i krawędzi.
* **Struktura:** Pozwala na jawne zdefiniowanie relacji, np. `(Lek A) -[WCHODZI W INTERAKCJĘ]-> (Lek B)`.
* **Multi-hop Reasoning:** Umożliwia śledzenie ścieżki powiązań w celu znalezienia odpowiedzi niewynikającej wprost z jednego fragmentu tekstu.

### 2.3. Community Detection (Global Context)
Literatura wskazuje na konieczność stosowania algorytmów detekcji społeczności (np. **Leiden**). Pozwalają one grupować powiązane pojęcia medyczne i generować dla nich syntetyczne podsumowania, co umożliwia systemowi odpowiadanie na pytania ogólne ("Jakie są standardy leczenia w tej grupie chorób?").

---

## 3. Szczegółowy Projekt Implementacji

### 3.1. Architektura Systemu
System realizowany jest w języku **Python** przy użyciu frameworka **LangChain** oraz bazy **Neo4j** (Graph DB + Vector Index).

#### A. Ingestia i Przetwarzanie (Indexing Pipeline)
Jako dane wejściowe wykorzystane zostaną publikacje medyczne (np. wytyczne kliniczne, artykuły PubMed). Kluczowym elementem badań jest analiza wpływu podziału tekstu na jakość systemu.

1.  **Chunking (Badanie 4 Strategii):**
    Zgodnie z wymaganiami projektowymi, zaimplementowane i porównane zostaną cztery odmienne strategie podziału tekstu:
    * **Fixed-size Chunking (Baseline):** Sztywny podział na okna (np. 512 tokenów) ze stałą nakładką (overlap). Metoda najszybsza, ale często przecinająca kontekst w połowie zdania.
    * **Recursive Chunking:** Podział hierarchiczny wykorzystujący separatory naturalne (akapity, nowe linie, kropki), starający się zachować spójne bloki tekstu.
    * **Semantic Chunking:** Zaawansowana metoda analizująca embeddingi kolejnych zdań. Nowy chunk tworzony jest tylko wtedy, gdy następuje drastyczna zmiana tematu (duży dystans cosinusowy) – idealne dla dokumentów wielowątkowych.
    * **Agentic/Propositional Chunking:** Wykorzystanie LLM do rozbicia tekstu na samodzielne, atomowe stwierdzenia (propozycje) przed wektoryzacją. Metoda ta ma na celu maksymalizację gęstości informacji w grafie.

2.  **Ekstrakcja Grafu (LLM Graph Extraction):**
    * Wykorzystanie modelu LLM (GPT-4o) oraz `LLMGraphTransformer`.
    * **Dostosowanie domeny:** Wymuszenie schematu węzłów: `Disease`, `Symptom`, `Drug`, `Treatment`, `SideEffect`.

3.  **Zapis Danych:**
    * Graf -> Neo4j.
    * Wektory -> Neo4j Vector Index.

#### B. Mechanizmy Zaawansowane (Etap II)

1.  **Community Detection (Detekcja Społeczności):**
    * Uruchomienie algorytmu **Leiden** na grafie wiedzy.
    * **Cel:** Wykrycie klastrów tematycznych i wygenerowanie przez LLM podsumowań dla każdej grupy (np. klastra dotyczącego "Chorób sercowo-naczyniowych").

2.  **Query Routing:**
    * Implementacja Routera klasyfikującego intencję:
        * **Local Search:** Fakty proste.
        * **Global/Graph Search:** Relacje i podsumowania.
        * **Hybrid:** Połączenie obu.

---

## 4. Plan Eksperymentów i Ewaluacji

Ewaluacja zweryfikuje, która strategia chunkowania oraz jaki tryb wyszukiwania (Vector vs Graph vs Hybrid) daje najlepsze rezultaty.

1.  **Zbiór testowy:** 20-30 par (Pytanie - Odpowiedź Wzorcowa) z dziedziny medycznej.
2.  **Metryki (RAGAS):**
    * **Faithfulness:** Brak halucynacji (krytyczne w medycynie).
    * **Answer Relevance:** Trafność.
    * **Context Precision:** Porównanie precyzji kontekstu dla 4 strategii chunkowania.

---

## 5. Status Prac (Stan obecny - MVP)

W ramach dotychczasowych prac (kod w repozytorium):

* [x] **Środowisko:** Skonfigurowano projekt (`langchain`, `neo4j`, `pypdf`).
* [x] **Baza Danych:** Ustanowiono połączenie z Neo4j.
* [x] **Pipeline Ingestii:** Zaimplementowano ładowanie PDF.
* [x] **Ekstrakcja Grafu:** Uruchomiono `LLMGraphTransformer` przekształcający tekst w węzły.

**Najbliższe kroki:**
1.  Implementacja 4 wariantów chunkera w kodzie.
2.  Dostosowanie promptu ekstrakcji do encji medycznych.
3.  Uruchomienie algorytmu Community Detection.