## Cel

Agent AI tworzy i prowadzi spersonalizowany kurs na podstawie prostych danych wejściowych (np. „matematyka, poziom liceum”). System planuje treści wg grafu pojęć, generuje materiały i prowadzi użytkownika krok po kroku przez lekcje, adaptując tempo i powtórki.

[[Graf.png]]

## Role agenta

- **Planista** – buduje strukturę kursu (moduły, tematy, kolejność).
    
- **Autor treści** – tworzy wyjaśnienia, przykłady, ćwiczenia, testy i fiszki.
    
- **Tutor** – prowadzi interaktywnie przez lekcję i dostosowuje trudność.
    

---

# 1) Proces „Tworzenie kursu”

**Wejścia:** temat, poziom/stopień (opcjonalnie: czas/tempo, cele).  
**Wyjścia:** kurs → moduły → lekcje + pakiet treści (wyjaśnienia, przykłady, ćwiczenia, testy, fiszki).

1. **Definicja potrzeby** – użytkownik wskazuje temat i poziom.
    
2. **Generowanie tematów** – system tworzy listę tematów z zachowaniem kolejności i zależności (relacja _temat → następny temat_).
    
3. **Dekompzycja na definicje** – dla każdego tematu powstaje lista kluczowych **Definicji** (pojęć).
    
4. **Artefakty dla definicji**
    
    - **Wyjaśnienie** (krótka notatka + intuicja),
        
    - **Przykłady** (co najmniej jeden),
        
    - **Ćwiczenia** (zadania do samodzielnego rozwiązania),
        
    - **Test definicji** (pytania kontrolne),
        
    - **Fiszki**: _front_side → Definicja_, _back_side → Wyjaśnienie_.
        
5. **Układ lekcji** – definicje i artefakty są grupowane w **Lekcje** i porządkowane (relacja _lekcja → następna lekcja_).
    
6. **Pakiet modułu** – moduł zbiera lekcje danego tematu i „dodaje użytkownikowi” zestaw fiszek do SRS (powtórek rozłożonych w czasie).
    

**Kryteria gotowości kursu:** każda lekcja zawiera wyjaśnienia, przykłady, ćwiczenia, krótki test oraz fiszki z danej lekcji.

---

# 2) Proces „Podjęcie lekcji”

1. **Start** – użytkownik wybiera lekcję; system generuje jej przebieg z uwzględnieniem poziomu i celów.
    
2. **Przejście interaktywne** – lekcja to sekwencja:
    
    - _Opis materii → Przykłady → Ćwiczenia → Krótki test_.
        
    - W trakcie: podpowiedzi, weryfikacje krok po kroku, możliwość cofania/wyjaśnień.
        
3. **Powtórki i adaptacja**
    
    - Po teście system tworzy/aktualizuje fiszki SRS.
        
    - **Reguły adaptacyjne (przykład):**
        
        - wynik < próg (np. 80%) → dodatkowe ćwiczenia remediacyjne + wcześniejsze terminy powtórek;
            
        - wynik ≥ próg → odblokowanie kolejnej lekcji/tematu.
            
    - Historia postępów wpływa na dobór zadań i kolejność powtórek.
        

---

# 5a) Model pojęciowy (graf)

**Encje:** _Moduł, Lekcja, Temat, Definicja, Wyjaśnienie, Ćwiczenie, Test, Fiszka, Przykład._

**Relacje kluczowe:**

- **Moduł —na temat→ Temat**; **Moduł —składa się z→ Lekcji**; **Lekcja —następna→ Lekcja**.
    
- **Temat —następny→ Temat** (kolejność w kursie).
    
- **Temat —zawiera→ Definicje** (1..*).
    
- **Wyjaśnienie —tłumaczy→ Definicję** (≥1 na definicję).
    
- **Definicja —dotyczy→ Ćwiczeń** i **—dotyczy→ Testu** (pytania odnoszą się do definicji).
    
- **Fiszka —front_side→ Definicja**, **—back_side→ Wyjaśnienie** (≥1 fiszka/definicję).
    
- **Przykład —jest przykładem dla→ Wyjaśnienia**.
    
- **Moduł —pokazuje→ Przykład**, **Moduł —wyjaśnia→ Wyjaśnienie**, **Moduł —dodaje użytkownikowi→ Fiszki**.
    

**Krotności (skrót):**

- Temat: **1..*** Definicji;
    
- Definicja: **1..*** Ćwiczeń i **1..*** Fiszek;
    
- Moduł: **1..*** Lekcji.
    

---

## Przykład użycia

„**Matematyka, liceum**” → system buduje moduły (np. _Równania_, _Funkcje_), każdy temat rozbija na definicje (np. _funkcja liniowa_), tworzy wyjaśnienia, przykłady, ćwiczenia, testy i fiszki; lekcje są ustawione w kolejności od podstaw do zaawansowania. Użytkownik przechodzi lekcje interaktywnie, a system na podstawie wyników steruje kolejnymi krokami i powtórkami.

---

## Co jeszcze warto wiedzieć (krótko)

- **Personalizacja:** tempo, trudność, typy zadań i harmonogram SRS wynikają z wyników i preferencji użytkownika.
    
- **Metryki:** wynik testów, liczba podejść do ćwiczeń, retencja z fiszek, czas spędzony na sekcjach.
    
- **Artefakty wielokrotnego użytku:** definicje i fiszki są współdzielone między lekcjami danego tematu, co ułatwia powtórki.