# Kluczowe idee z każdej pozycji bibliograficznej

---

## Źródła polskojęzyczne

### 1. Flakiewicz W. (2002), *Systemy informacyjne w zarządzaniu*

**Idea 1: System informacyjny to nie to samo co system informatyczny.**

System informacyjny istnieje w każdej organizacji — nawet bez komputerów (obieg dokumentów papierowych, rozmowy, spotkania). System informatyczny to tylko ta część, która wykorzystuje technikę komputerową. To rozróżnienie jest fundamentem przedmiotu. Programista buduje system informatyczny, ale musi rozumieć szerszy system informacyjny, w który się wpisuje.

**Idea 2: Piramida systemów informatycznych zarządzania.**

Klasyfikacja od biurotyki przez SPD, MIS, DSS, SE do systemów strategicznych. Każdy poziom ma inną funkcję i innego odbiorcę. Flakiewicz jest prawdopodobnie jednym z głównych polskich źródeł, z których wykładowca czerpie tę piramidę.

**Idea 3: Systemy informujące → doradcze → sterujące.**

Trzy poziomy autonomii systemu względem człowieka. Im wyższy poziom, tym mniejsza bezpośrednia rola człowieka w decyzji, ale większa odpowiedzialność za projekt systemu. Ta klasyfikacja jest kluczowa na egzaminie i stanowi oś prezentacji.

---

### 2. Kisielnicki J., Sroka H. (2005), *Systemy informacyjne biznesu*

**Idea 1: Kaskada strategiczna.**

Misja organizacji → cele → strategia → cele systemu zarządzania → cele systemu informacyjnego → zadania systemu informatycznego. System IT nie istnieje sam dla siebie — realizuje cele biznesowe. Programista nie pisze kodu w próżni — jego system musi służyć realizacji strategii firmy.

**Idea 2: Relacja biznes–IT.**

Najpierw definiujesz procesy biznesowe, potem modelujesz je na platformie niezależnej od technologii, a dopiero na końcu wybierasz platformę sprzętowo-programową. To argument za architekturą Clean Architecture i separacją logiki biznesowej od technologii.

**Idea 3: Organizacja jako otwarty, dynamiczny system społeczno-techniczny.**

Przedsiębiorstwo nie jest maszyną — jest żywym organizmem z ludźmi, kulturą, relacjami. System informatyczny musi to uwzględniać. Dlatego wdrożenia systemów IT spotykają się z oporem pracowników.

---

### 3. Klonowski Z.J. (2004), *Systemy informatyczne zarządzania przedsiębiorstwem*

**Idea 1: Systemy dziedzinowe w firmie produkcyjnej.**

Gospodarka zatrudnieniowo-płacowa, materiałowa, środkami trwałymi, planowanie produkcji, sprzedaż. Każdy obszar ma swój podsystem informatyczny, ale wszystkie są ze sobą powiązane przepływem danych. To dokładnie schemat z wykładu: pieniądze → zakup → materiały → produkcja → wyroby → sprzedaż.

**Idea 2: Systemy holistyczne (przekrojowe).**

System technicznego przygotowania produkcji i system finansowo-księgowy przenikają WSZYSTKIE obszary dziedzinowe. Pełnią rolę integrującą. Dlatego system F-K ma charakter integrujący i jest obowiązkowy (wymaga certyfikatu MF).

**Idea 3: Planowanie produkcji jako klasyczny DSS.**

Bilanse pracochłonności, materiałochłonności, maszynochłonności to w istocie analiza wariantowa (what-if): czy plan jest realny przy dostępnych zasobach? Bezpośrednio łączy teorię DSS z konkretnym przykładem z wykładu.

---

### 4. Niedźwiedziński M., *materiały wykładowe*

**Idea 1: Model sterowania Y = φ(u, v, z).**

Trzy rodzaje zmiennych:
- **u** — mierzalne i sterowalne
- **v** — mierzalne, niesterowalne
- **z** — niemierzalne, niesterowalne

Model procesu jest ZAWSZE przybliżony ze względu na zmienne z. To fundamentalna granica każdego systemu informatycznego — w tym AI. Klucz do prezentacji.

**Idea 2: DANE to nie to samo co INFORMACJE.**

Dane to surowe fakty; informacja to znaczenie nadane danym przez interpretację. Hierarchia DIKW: dane → informacja → wiedza → mądrość. Absolutna podstawa egzaminu — wyróżnione na czerwono w materiałach.

**Idea 3: Silny opór pracowników przeciwko wdrożeniom.**

Bieżąca i obiektywna informacja jest podstawą lepszych decyzji, ale ludzie boją się kontroli i utraty autonomii. Czynnik ludzki w IT — najlepszy system jest bezwartościowy, jeśli ludzie go nie używają.

---

### 5. Nowicki A. (red.) (2006), *Informatyka dla ekonomistów*

**Idea 1: Rachunkowość finansowa vs zarządcza.**

Dwa fundamentalnie różne podejścia do informacji w firmie:
- **Finansowa** — regulowana prawem, zorientowana na przeszłość (ex post), dla odbiorców zewnętrznych
- **Zarządcza** — elastyczna, zorientowana na przyszłość (ex ante), dla kierownictwa

Rachunkowość zarządcza to w istocie DSS — wariantowe symulacje kosztów i dochodów.

**Idea 2: System finansowo-księgowy ma charakter integrujący.**

Łączy wszystkie obszary dziedzinowe. Jest obowiązkowy, a systemy IT w tym obszarze muszą mieć certyfikat Ministerstwa Finansów. Nie wszystko w IT jest „wolne" — w niektórych dziedzinach regulacje prawne ściśle determinują, co system może i musi robić.

**Idea 3: Informacja jako zasób ekonomiczny.**

Informacja ma wartość, jej pozyskanie kosztuje, a jej brak generuje straty. Dlatego inwestycja w systemy informatyczne jest racjonalna ekonomicznie — nie są kosztem, lecz inwestycją w lepsze decyzje.

---

### 6. Oleński J. (2001), *Ekonomika informacji*

**Idea 1: Proces informacyjny — 8 funkcji.**

1. Generowanie
2. Gromadzenie
3. Przechowywanie
4. Przekazywanie
5. Przetwarzanie
6. Udostępnianie
7. Interpretacja
8. Wykorzystywanie

Każda aplikacja realizuje jakiś podzbiór tych funkcji. To dobry framework do opisu systemu.

**Idea 2: Informacja jako dobro ekonomiczne.**

Podlega prawom ekonomii (popyt, podaż, koszt, wartość), ale ma unikalne cechy: nie zużywa się przy użyciu, może być współdzielona bez utraty wartości, jej wartość zależy od kontekstu i czasu. Dlatego dane i informacja stały się najcenniejszym zasobem XXI wieku.

**Idea 3: Koszt informacji vs wartość decyzji.**

Pozyskanie informacji kosztuje (czas, pieniądze, systemy IT). Racjonalny decydent pozyskuje informację tylko wtedy, gdy jej wartość (lepsze decyzje) przewyższa koszt pozyskania. Nie wszystko trzeba automatyzować — tylko to, gdzie ROI jest pozytywne.

---

### 7. Stefanowicz B. (2004), *Informacja*

**Idea 1: Hierarchia DIKW w polskim kontekście akademickim.**

Dane → informacja → wiedza → mądrość. Stefanowicz szczegółowo analizuje każdy poziom, definiuje granice między nimi i pokazuje, jak przechodzi się z jednego na drugi. Akademickie potwierdzenie, że piramida DIKW z wykładu to nie „pomysł profesora", lecz uznana koncepcja z literaturą.

**Idea 2: Informacja jako przyrost wiedzy.**

Informacja nie istnieje w próżni, lecz zawsze w relacji do wiedzy odbiorcy. Ta sama wiadomość może być informacją dla jednej osoby (która czegoś nie wiedziała) i szumem dla innej (która to już wie). Subiektywność informacji — ten sam raport ma różną wartość dla różnych menedżerów.

**Idea 3: Wiedza jawna (explicit) vs ukryta (tacit).**

- **Wiedza jawna** — daje się zapisać, skodyfikować, wrzucić do systemu
- **Wiedza ukryta** — intuicja, doświadczenie, jest w głowach ludzi i nie daje się łatwo przetransferować

To jest właśnie to, co zmienne z (niemierzalne) reprezentują w modelu z wykładu. AI operuje na wiedzy jawnej, ale wiedza ukryta pozostaje poza jego zasięgiem.

---

### 8. Stefanowicz B. (2007), *Informacyjne systemy zarządzania*

**Idea 1: System informacyjny zarządzania jako podsystem.**

Nie jest autonomiczny, lecz służy celom zarządzania. Jakość systemu mierzy się jakością decyzji, które wspiera, nie liczbą funkcji. Dla programisty: nie chodzi o to, ile features ma apka, ale czy pomaga użytkownikowi podjąć lepszą decyzję.

**Idea 2: Rola informacji na różnych szczeblach zarządzania.**

- **Szczebel operacyjny** — potrzebuje informacji szczegółowej i bieżącej
- **Szczebel taktyczny** — zagregowanej i okresowej
- **Szczebel strategiczny** — syntetycznej i perspektywicznej

Dlatego piramida SIZ ma kształt trójkąta — różne szczeble mają różne potrzeby informacyjne.

**Idea 3: Jakość informacji.**

Mierzona przez: dokładność, kompletność, aktualność, dostępność, zrozumiałość. Informacja niskiej jakości prowadzi do złych decyzji (garbage in, garbage out). W erze AI to jest jeszcze ważniejsze — LLM trenowany na danych niskiej jakości generuje odpowiedzi niskiej jakości.

---

## Źródła anglojęzyczne

### 9. Ackoff R.L. (1989), *From Data to Wisdom*

**Idea 1: Hierarchia DIKW.**

Data → Information → Knowledge → Wisdom — oryginalne źródło tej koncepcji. Ackoff argumentuje, że systemy informatyczne dobrze radzą sobie z przetwarzaniem danych i informacji, ale słabo z generowaniem wiedzy i mądrości. To źródło cytowane na każdym wykładzie o systemach informacyjnych na świecie.

**Idea 2: Mądrość wymaga ludzkiego osądu.**

Nie da się jej zautomatyzować, bo wymaga oceny wartości, celów i etyki. Systemy mogą dostarczać dane, informacje i częściowo wiedzę, ale mądrość jest domeną człowieka. AI operuje na danych → informacji → częściowo wiedzy, ale mądrość wymaga intuicji.

**Idea 3: Nadmiar danych ≠ lepsza informacja.**

Ackoff ostrzega przed „zatapianiem" decydentów w danych — więcej danych nie oznacza lepszych decyzji. Kluczowe jest przetworzenie danych w UŻYTECZNĄ informację. W erze Big Data i AI to ostrzeżenie jest ważniejsze niż kiedykolwiek.

---

### 10. Agrawal A., Gans J., Goldfarb A. (2018), *Prediction Machines*

**Idea 1: AI to „maszyna predykcyjna".**

Sztuczna inteligencja fundamentalnie robi jedną rzecz: obniża koszt przewidywania. Tak jak rewolucja przemysłowa obniżyła koszt siły fizycznej, AI obniża koszt predykcji. W języku wykładu: AI zmniejsza niepewność (istotę informacji) szybciej i taniej niż kiedykolwiek.

**Idea 2: Tańsza predykcja zmienia ekonomikę decyzji.**

Gdy przewidywanie jest tanie, zmieniają się strategie biznesowe. Przykład: Amazon wysyła paczki zanim je zamówisz (anticipatory shipping), bo koszt predykcji jest niższy niż koszt opóźnionej dostawy. To poziom systemów strategicznych z piramidy SIZ — DSS zmienia naturę działalności.

**Idea 3: AI nie zastępuje ludzkiego osądu — uzupełnia go.**

Predykcja i osąd (judgment) to dwie różne rzeczy. AI robi predykcję; człowiek dostarcza osąd (wartości, priorytety, kontekst). Im lepsza predykcja AI, tym WAŻNIEJSZY staje się ludzki osąd. AI nie eliminuje potrzeby ludzkiego decydenta — zwiększa wartość jego osądu.

---

### 11. Brynjolfsson E., McAfee A. (2014), *The Second Machine Age*

**Idea 1: „Druga era maszyn".**

Pierwsza (rewolucja przemysłowa) zastąpiła siłę mięśni. Druga (rewolucja cyfrowa/AI) zastępuje siłę umysłu — ale selektywnie:
- **Automatyzowane** — rutynowe zadania kognitywne (analiza danych, raportowanie)
- **Nieautomatyzowane** — kreatywność, empatia, przywództwo

Mapuje się na piramidę SIZ: dolne piętra (rutynowe) są automatyzowane, górne (strategiczne) — nie.

**Idea 2: Wyścig z maszyną, nie przeciw maszynie.**

Największą wartość tworzą ludzie, którzy potrafią WSPÓŁPRACOWAĆ z AI, a nie ci, którzy próbują z nim konkurować. Klucz to komplementarność:

> człowiek + maszyna > człowiek lub maszyna osobno

Dla programisty: nie bój się AI, naucz się z nim współpracować.

**Idea 3: Nierówność i „winner-takes-all".**

Automatyzacja zwiększa produktywność, ale korzyści rozkładają się nierówno:
- **Zyskują** — pracownicy z umiejętnościami komplementarnymi do AI (analityczne myślenie, kreatywność, zarządzanie)
- **Tracą** — pracownicy z umiejętnościami substytucyjnymi (rutynowe przetwarzanie)

Uzasadnienie, dlaczego programista musi rozumieć kontekst biznesowy, nie tylko pisać kod.

---

### 12. Davenport T.H., Harris J.G. (2007), *Competing on Analytics*

**Idea 1: Analityka jako przewaga konkurencyjna.**

Firmy data-driven systematycznie wygrywają z firmami polegającymi na intuicji. Ale nie chodzi o same dane — chodzi o kulturę organizacyjną, która promuje analityczne podejmowanie decyzji. Łączy technologię (DSS/BI/AI) z czynnikiem ludzkim (kultura organizacyjna = zmienna z).

**Idea 2: 5 poziomów dojrzałości analitycznej.**

Od „analitycznie upośledzonych" (decyzje na wyczucie) do „analitycznych konkurentów" (analityka jako fundament strategii). Większość firm jest gdzieś pośrodku. Wdrożenie DSS to nie tylko kwestia technologii, ale dojrzałości organizacyjnej.

**Idea 3: DELTA framework.**

- **D** — Data (jakość danych)
- **E** — Enterprise (podejście firmowe)
- **L** — Leadership (wsparcie zarządu)
- **T** — Targets (jasne cele analityczne)
- **A** — Analysts (kompetentni ludzie)

Sama technologia bez tych pięciu elementów nie wystarczy. Potwierdza kaskadę z wykładu: technologia musi służyć celom biznesowym.

---

### 13. Laudon K.C., Laudon J.P. (2020), *Management Information Systems*

**Idea 1: Piramida systemów informatycznych.**

Od TPS (Transaction Processing Systems = SPD) przez MIS, DSS, ESS (Executive Support Systems) do systemów strategicznych. To jest kanoniczny podręcznik, z którego wywodzi się piramida SIZ z wykładu. Jeśli chcesz jedno źródło anglojęzyczne do tego przedmiotu — to jest to.

**Idea 2: IT zmienia organizację.**

Wdrożenie systemu IT wymusza zmianę procesów biznesowych, struktury organizacyjnej, kultury pracy. Dlatego projekty IT tak często kończą się porażką — nie z powodów technicznych, lecz organizacyjnych. Opór pracowników z wykładu to nie aberracja — to norma, którą trzeba zarządzać.

**Idea 3: Komplementarność zasobów.**

Sama technologia IT daje niewielką przewagę. Przewagę daje KOMBINACJA:

> technologia + odpowiednie procesy + kompetentni ludzie + kultura organizacyjna

Zmienne z (niemierzalne) są kluczowe dla sukcesu wdrożenia.

---

### 14. Rowley J. (2007), *The wisdom hierarchy*

**Idea 1: Krytyczna analiza hierarchii DIKW.**

Rowley przegląda literaturę i pokazuje, że mimo powszechnego używania piramidy DIKW, definicje poszczególnych poziomów są niespójne między autorami. Nie ma jednej uzgodnionej definicji „wiedzy" ani „mądrości". Piramida DIKW to użyteczny model, ale nie prawo natury.

**Idea 2: Przejście z informacji do wiedzy jest najtrudniejsze.**

Wymaga ludzkiego doświadczenia, kontekstu, interpretacji. Systemy informatyczne dobrze radzą sobie z przejściem dane → informacja (agregacja, filtrowanie), ale słabo z informacja → wiedza. To jest granica, na której operują systemy DSS i AI.

**Idea 3: Mądrość jako kategoria najtrudniej definiowalna.**

Łączy wiedzę z wartościami, etyką, intuicją. Niektórzy autorzy kwestionują, czy mądrość w ogóle należy do hierarchii informacyjnej, bo dotyczy działania, nie samej informacji. Mądrość jest poza zasięgiem algorytmów — to kategoria egzystencjalna, nie informacyjna.

---

### 15. Sprague R.H., Carlson E.D. (1982), *Building Effective DSS*

**Idea 1: Architektura DSS — trzy komponenty.**

1. **Baza danych** — dane z systemów transakcyjnych i źródeł zewnętrznych
2. **Baza modeli** — modele matematyczne, statystyczne, symulacyjne
3. **Interfejs użytkownika** — interaktywny dialog z systemem

Kanoniczny model, który do dziś jest punktem odniesienia — nawet dla najnowszych narzędzi analitycznych.

**Idea 2: DSS musi być interaktywny.**

Menedżer prowadzi dialog z systemem, zmienia parametry, testuje warianty. To nie jest pasywny raport — to aktywne narzędzie eksploracji. Zapowiada dzisiejsze self-service analytics i chatboty AI.

**Idea 3: DSS wspomaga, nie zastępuje decydenta.**

Sprague i Carlson wyraźnie definiują: DSS nie podejmuje decyzji. Dostarcza informacje i warianty, na podstawie których CZŁOWIEK decyduje. Fundament rozróżnienia system doradczy vs sterujący. AI zaciera tę granicę.

---

### 16. Turban E., Sharda R., Delen D. (2014), *Decision Support and BI Systems*

**Idea 1: Ewolucja DSS.**

- Lata 70. — proste modele arkuszowe
- Lata 90. — BI i hurtownie danych
- 2010+ — analityka predykcyjna i Big Data

Każda era rozszerzała poprzednią, nie zastępowała. Zasada kumulacji — kluczowa obserwacja prezentacji.

**Idea 2: Integracja DSS z AI.**

Turban już w 2014 roku opisywał trend łączenia klasycznych modeli DSS z technikami sztucznej inteligencji (ML, NLP). To nie jest nowość 2023 roku — to trend trwający od dekad. AI w DSS to ewolucja, nie rewolucja.

**Idea 3: Group DSS i organizacyjne systemy decyzyjne.**

Decyzje w organizacjach rzadko podejmuje jedna osoba. Systemy muszą wspierać grupowe podejmowanie decyzji, negocjacje, konsensus. Aspekt społeczny systemów IT — zmienne z (kultura, dynamika grupy) wchodzą do gry.

---

---

# Lista skrótów do nauczenia się

---

## Piramida SIZ i klasyfikacja systemów

**SIZ** — Systemy Informatyczne Zarządzania *(EN: Management Information Systems)*
Ogólna nazwa dla wszystkich systemów IT wspierających zarządzanie w organizacji.

**SPD** — System Przetwarzania Danych *(EN: TPS — Transaction Processing System)*
Rejestruje i przetwarza transakcje operacyjne (faktury, zamówienia, ewidencja). Fundament danych dla wyższych poziomów.

**SIK** — System Informowania Kierownictwa *(EN: MIS — Management Information System)*
Generuje raporty i zestawienia dla menedżerów. Odpowiada na pytanie: „co się dzieje w firmie?"

**SWD** — System Wspomagania Decyzji *(EN: DSS — Decision Support System)*
Modele, symulacje, analiza wariantowa (what-if). Odpowiada na pytanie: „co by było, gdyby...?"

**SE** — System Ekspertowy *(EN: ES — Expert System)*
Emuluje wiedzę ekspercką w wąskiej dziedzinie. Systemy regułowe, diagnostyczne.

**ERP** — Enterprise Resource Planning *(PL: Planowanie Zasobów Przedsiębiorstwa)*
Zintegrowany system łączący WSZYSTKIE obszary dziedzinowe (kadry, materiały, produkcja, sprzedaż, finanse). Przykłady: SAP, Oracle, Comarch.

---

## Business Intelligence i analityka

**BI** — Business Intelligence
Technologie analizy danych biznesowych — hurtownie danych, raporty, dashboardy, wizualizacje. Przykłady narzędzi: Tableau, Power BI, Looker.

**OLAP** — Online Analytical Processing
Wielowymiarowa analiza danych w czasie rzeczywistym. Pozwala analizować dane jednocześnie wg wielu wymiarów (region × produkt × czas × kanał sprzedaży).

**ETL** — Extract, Transform, Load
Proces pozyskiwania danych ze źródeł (Extract), ich transformacji/czyszczenia (Transform) i ładowania do hurtowni danych (Load). „Hydraulika" systemów BI.

**KPI** — Key Performance Indicator
Kluczowy wskaźnik efektywności — mierzalna wartość pokazująca, jak skutecznie organizacja realizuje cele. Przykłady: marża brutto, churn rate, NPS.

---

## AI i współczesne technologie

**AI** — Artificial Intelligence *(PL: Sztuczna Inteligencja)*
Ogólna nazwa dla systemów komputerowych wykonujących zadania wymagające „inteligencji" — rozpoznawanie wzorców, predykcja, generowanie treści.

**ML** — Machine Learning *(PL: Uczenie Maszynowe)*
Poddziedzina AI — algorytmy, które „uczą się" z danych historycznych i poprawiają swoją dokładność bez jawnego programowania reguł.

**LLM** — Large Language Model *(PL: Duży Model Językowy)*
Typ AI do przetwarzania języka naturalnego. Trenowany na ogromnych zbiorach tekstu. Przykłady: GPT (OpenAI), Claude (Anthropic), Gemini (Google).

**NLG** — Natural Language Generation
Technologia AI generująca tekst w języku naturalnym na podstawie danych. Przykład: automatyczne opisy wyników w raportach BI.

**NLQ** — Natural Language Query
Technologia pozwalająca zadawać zapytania do baz danych w języku naturalnym zamiast SQL. Przykład: „pokaż sprzedaż za Q2 w regionie północnym."

---

## Rachunkowość i finanse (z wykładu)

**F-K** — System Finansowo-Księgowy
System o charakterze integrującym — łączy wszystkie obszary dziedzinowe. Rola kontrolno-rewizyjna. Musi mieć certyfikat Ministerstwa Finansów.

**MF** — Ministerstwo Finansów
Organ wydający certyfikaty dla systemów IT w obszarze finansowo-księgowym.

---

## Teoria (z wykładu i literatury)

**DIKW** — Data → Information → Knowledge → Wisdom
Hierarchia pojęć: dane → informacja → wiedza → mądrość. Każdy poziom wymaga dodatkowego przetworzenia. Źródło: Ackoff (1989).

**SI** — System Informacyjny
Zbiór powiązanych elementów zapewniających sprawne przesyłanie, przetwarzanie, przechowywanie, udostępnianie i zabezpieczanie informacji. Istnieje nawet BEZ komputerów.

**IT** — System Informatyczny
Fragment systemu informacyjnego, w którym wykorzystuje się technikę komputerową. Podzbiór SI.

---

## 8 funkcji procesu informacyjnego (wg Oleńskiego)

1. **Generowanie** — produkcja nowej informacji
   *Przykład IT: czujnik IoT generuje odczyt temperatury*

2. **Gromadzenie** — zbieranie informacji
   *Przykład IT: INSERT do bazy danych*

3. **Przechowywanie** — pamiętanie, archiwowanie
   *Przykład IT: baza danych, backup, data lake*

4. **Przekazywanie** — transmisja informacji
   *Przykład IT: API, webhook, push notification*

5. **Przetwarzanie** — przekształcanie, transformacja
   *Przykład IT: ETL, agregacje, obliczenia*

6. **Udostępnianie** — upowszechnianie informacji
   *Przykład IT: dashboard, raport, endpoint API*

7. **Interpretacja** — translacja na język użytkownika
   *Przykład IT: NLG — opis wyników po polsku zamiast tabel*

8. **Wykorzystywanie** — użytkowanie informacji
   *Przykład IT: menedżer podejmuje decyzję na podstawie raportu*

---

---

# Priorytet nauki

## Absolutne minimum (padnie na egzaminie)

1. **DIKW** — hierarchia, definicje każdego poziomu, co prowadzi do czego
2. **SI vs IT** — system informacyjny to NIE TO SAMO co system informatyczny
3. **Piramida SIZ** — 6 poziomów, co robi każdy
4. **SPD, SIK/MIS, SWD/DSS, SE** — definicje i różnice
5. **Systemy informujące vs doradcze vs sterujące** — trzy poziomy autonomii
6. **Y = φ(u, v, z)** — trzy rodzaje zmiennych, dlaczego model jest przybliżony
7. **Kaskada strategiczna** — misja → cele → strategia → SI → IT
8. **Rachunkowość finansowa vs zarządcza** — kluczowe różnice
9. **Proces informacyjny** — 8 funkcji wg Oleńskiego
10. **DANE ≠ INFORMACJE** — rozróżnienie i definicje

## Drugie w kolejności (rozszerzenie)

11. **BI, OLAP, ETL** — czym są, jak się łączą
12. **ERP** — co to jest, przykłady
13. **LLM, NLG, NLQ** — współczesne technologie AI w kontekście DSS
14. **Augmented analytics** — nowa generacja DSS
