# Przetwarzanie-jezyka-naturalnego-projekt-ko-cowy-s30302
Team members: Przemysław Rządkowski

> **Etap:** kamień milowy 01 - wybór tematu i określenie zakresu.
> Dobór metod, metryk i podziału danych nastąpi w etapie 02.

## 1. Temat i problem

**Tytuł roboczy:** Wyszukiwanie instrukcji naprawczych OWASP dla anglojęzycznych opisów podatności (CVE) -
porównanie wariantów wyszukiwania w systemie RAG.

**Problem NLP.** RAG (*retrieval-augmented generation*, generowanie wspomagane wyszukiwaniem) to układ, w którym
model językowy odpowiada na podstawie fragmentów tekstu znalezionych wcześniej w bazie wiedzy. Projekt dotyczy
części wyszukującej tego układu: dla tekstu opisującego podatność bezpieczeństwa należy znaleźć w bazie
dokumentów te fragmenty, które mówią, jak tę podatność naprawić lub ograniczyć.

Trudność ma charakter językowy. Opis podatności mówi o objawach i o konkretnym produkcie (na przykład
„zmiana wartości `topic_id` w zapytaniu pozwala odczytać cudze tematy”), natomiast instrukcja naprawcza używa
innego słownictwa (na przykład „sprawdzaj uprawnienia przy każdym żądaniu”). Ta rozbieżność słownictwa sprawia,
że proste dopasowanie słów może nie wystarczyć, i właśnie ją mają zmierzyć porównywane warianty wyszukiwania.

### Zastosowanie

- **Odbiorca:** programista lub administrator w małej albo średniej firmie, która nie zatrudnia specjalisty
  do spraw bezpieczeństwa.
- **Sytuacja użycia:** odbiorca dowiaduje się o podatności (wpis CVE dla używanego oprogramowania, biuletyn
  producenta, wynik skanera) i musi zrozumieć, co zrobić, żeby ją usunąć.
- **Czynność, którą rozwiązanie ułatwia:** znalezienie właściwego fragmentu zaufanej dokumentacji (OWASP Cheat
  Sheet Series, około 140 dokumentów) zamiast ręcznego przeszukiwania całego zbioru. Na podstawie znalezionych
  fragmentów model językowy może następnie zredagować krótką instrukcję z odnośnikami do źródeł.

### Wejście

Opis podatności w języku angielskim: tekst swobodny o długości od jednego do kilku zdań, w postaci opisu wpisu
CVE (*Common Vulnerabilities and Exposures*, publiczny katalog znanych podatności) z bazy NVD. System
wyszukujący **nie otrzymuje** typu podatności - musi go wywnioskować z treści opisu.

### Wyjście

Uporządkowana lista *k* fragmentów dokumentów OWASP Cheat Sheet Series, od najbardziej trafnego. Każdy fragment
zawiera tytuł dokumentu, nazwę sekcji, odnośnik do strony źródłowej i treść sekcji. Opcjonalnie: krótka instrukcja
naprawcza wygenerowana przez model językowy wyłącznie na podstawie tych fragmentów.

### Przykład

**Wejście** (rzeczywisty rekord z NVD, skrócony; etykiety CWE nadane w NVD: CWE-639, CWE-284):

> CVE-2025-58055: „[…] the Discourse AI suggestion endpoints for topic Title, Category, and Tags allowed
> authenticated users to extract information about topics that they weren't authorized to access. By modifying
> the topic_id value in API requests to the AI suggestion endpoints, users could target specific restricted
> topics. […]”

**Oczekiwany wynik** (*ilustracyjny*: dokumenty wynikają z etykiety CWE-639, wybór i kolejność sekcji są
przykładowe; *k* = 4 dla czytelności):

| Pozycja | Dokument OWASP Cheat Sheet | Sekcja |
|---|---|---|
| 1 | Insecure Direct Object Reference Prevention | Verifying access controls |
| 2 | Authorization | Recommendations › Validate the Permissions on Every Request |
| 3 | Insecure Direct Object Reference Prevention | Mitigation |
| 4 | Authorization | Recommendations › Ensure Lookup IDs are Not Accessible Even When Guessed or Cannot Be Tampered With |

Opis wejściowy nie zawiera nazwy typu podatności („Insecure Direct Object Reference”), więc system musi
powiązać objaw (podmiana identyfikatora w zapytaniu) z właściwą instrukcją naprawczą.

## 2. Granice projektu

### W zakresie

- **Dziesięć typów podatności aplikacji internetowych** (klasyfikacja CWE, *Common Weakness Enumeration*),
  dla których OWASP ma osobny dokument z instrukcją naprawczą - lista w tabeli w punkcie 3.
- **Baza wiedzy:** wyłącznie OWASP Cheat Sheet Series w języku angielskim, w wersji zamrożonej na konkretnym
  commicie repozytorium, podzielona na fragmenty według sekcji dokumentów.
- **Zapytania:** anglojęzyczne opisy CVE z bazy NVD dla wybranych typów podatności, w dwóch wersjach:
  oryginalnej oraz z usuniętą nazwą typu podatności (uzasadnienie w punkcie 3).
- **Porównanie kilku wariantów części wyszukującej RAG** na tym samym zbiorze zapytań. Konkretne warianty,
  metryki i podział danych zostaną ustalone w etapie 02.
- **Generowanie instrukcji przez model językowy** - tylko jako demonstracja na małej próbce, bez osobnej oceny.

### Poza zakresem

- wykrywanie podatności - na wejściu jest gotowy opis, a nie kod ani aplikacja;
- języki inne niż angielski, w tym polski;
- podatności spoza dziesięciu wybranych typów, w szczególności błędy zarządzania pamięcią (na przykład
  przepełnienie bufora), dla których OWASP Cheat Sheet Series nie zawiera instrukcji;
- generowanie poprawek kodu i automatyczne łatanie systemów;
- ekspercka ocena poprawności instrukcji wygenerowanych przez model językowy;
- trenowanie lub dostrajanie własnych modeli - używane będą wyłącznie gotowe modele;
- interfejs użytkownika i wdrożenie produkcyjne.

## 3. Wstępne sprawdzenie danych

Sprawdzenie wykonano 18.12.2026 na 15 rekordach CVE z czterech typów podatności (CWE-89, CWE-352, CWE-639,
CWE-918) oraz na wybranych dokumentach OWASP.

### Źródła i dostęp

| Rola w projekcie | Źródło | Dostęp | Licencja i warunki |
|---|---|---|---|
| Zapytania (opisy podatności) | NVD - National Vulnerability Database, [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities) (filtr `cweId`) | bez rejestracji; publiczny limit liczby zapytań (bez klucza kilka zapytań na 30 sekund; darmowy klucz zwiększa limit) | opisy CVE: licencja MITRE ([CVE Terms of Use](https://www.cve.org/Legal/TermsOfUse)) - bezpłatna, z prawem do modyfikacji i rozpowszechniania, kopia musi zawierać oznaczenie praw MITRE; NVD ([Terms of Use](https://nvd.nist.gov/developers/terms-of-use)) wymaga informacji podanej na końcu tego pliku, a treści zmienionej nie wolno przypisywać NVD |
| Baza wiedzy | [OWASP Cheat Sheet Series](https://github.com/OWASP/CheatSheetSeries) (repozytorium GitHub, katalog `cheatsheets/`) | publiczne repozytorium, pobranie przez `git clone` | CC BY-SA 4.0 |
| Etykiety trafności | etykieta CWE wpisu w NVD + ręczne przypisanie CWE → dokumenty OWASP, oparte na oficjalnym indeksie [OWASP Top Ten 2021: Related Cheat Sheets](https://cheatsheetseries.owasp.org/IndexTopTen.html) | jak wyżej | jak wyżej |

### Przydatność

- **Język:** angielski - zarówno opisy CVE, jak i dokumenty OWASP.
- **Format:** opisy CVE w JSON (API NVD), dokumenty OWASP w Markdown (144 pliki w katalogu `cheatsheets/`).
- **Rozmiar bazy wiedzy:** 144 dokumenty; po podziale według sekcji szacunkowo około 2,7 tysiąca fragmentów.
- **Źródło etykiet:** fragment uznaje się za trafny, jeśli pochodzi z dokumentu przypisanego do typu CWE
  wpisu. Etykieta CWE pochodzi z samego wpisu (nadają ją analitycy NVD lub zgłaszający podatność), więc zbiór
  zapytań można ocenić automatycznie, bez ręcznego oznaczania każdego zapytania.
- **Rozmiar zbioru zapytań:** dostępnych rekordów jest znacznie więcej, niż potrzeba (tabela poniżej);
  planowany zbiór to kilkaset opisów wylosowanych z NVD, a jego dokładny rozmiar i podział zostaną ustalone
  w etapie 02.

| CWE | Typ podatności | Dokumenty OWASP uznane za trafne (wstępnie) | Wpisy w NVD* |
|---|---|---|---|
| CWE-79 | Cross-site scripting (XSS) | Cross Site Scripting Prevention; DOM based XSS Prevention | 24 481 |
| CWE-89 | SQL injection | SQL Injection Prevention; Query Parameterization; Injection Prevention | 11 552 |
| CWE-352 | Cross-site request forgery (CSRF) | Cross-Site Request Forgery Prevention | 4 617 |
| CWE-78 | OS command injection | OS Command Injection Defense; Injection Prevention | 3 386 |
| CWE-434 | Unrestricted file upload | File Upload | 2 121 |
| CWE-502 | Deserialization of untrusted data | Deserialization | 1 153 |
| CWE-918 | Server-side request forgery (SSRF) | Server Side Request Forgery Prevention | 1 033 |
| CWE-611 | XML external entities (XXE) | XML External Entity Prevention | 940 |
| CWE-601 | Open redirect | Unvalidated Redirects and Forwards | 819 |
| CWE-639 | Authorization bypass through user-controlled key (IDOR) | Insecure Direct Object Reference Prevention; Authorization | 548 |

\* liczba wpisów w NVD z daną etykietą CWE według stanu z 18.12.2026; jeden wpis może mieć kilka etykiet.

### Ryzyka zauważone w rekordach i sposób postępowania

1. **Nazwa podatności wprost w opisie.** Wiele opisów zawiera nazwę typu podatności (na przykład „SQL injection
   vulnerability in index.php … via the sn parameter” albo „The manipulation leads to cross-site request
   forgery”). Dla wyszukiwania po słowach zadanie stałoby się wtedy zbyt łatwe. Dlatego obok opisów
   oryginalnych powstanie ich wersja z usuniętą nazwą typu podatności i jej skrótem; ta wersja sprawdza, czy
   system rozpoznaje podatność po objawach.
2. **Opisy bez treści.** Część wpisów nic nie mówi o podatności (na przykład wpis z etykietą CWE-352 o treści
   „Busybox 1.31.1 - Multiple Known Vulnerabilities”). Takie rekordy zostaną odfiltrowane: próg minimalnej
   długości oraz ręczny przegląd próbki zapytań.
3. **Kilka etykiet CWE na jednym wpisie** (na przykład CVE-2025-10759: CWE-285, CWE-352, CWE-639). Za trafne
   uznaje się dokumenty przypisane do każdej etykiety z zakresu projektu.
4. **Opisy szablonowe.** Część zgłaszających publikuje opisy według jednego wzoru („A vulnerability was detected
   in … The manipulation leads to …”). Losowanie obejmie różne lata i ograniczy liczbę wpisów od jednego
   zgłaszającego, żeby zbiór nie był zdominowany przez jeden styl.
5. **Etykieta na poziomie dokumentu to przybliżenie** - nie każda sekcja trafnego dokumentu zawiera instrukcję
   naprawczą. Ograniczenie zostanie opisane w wynikach; w razie potrzeby niewielką próbkę wyników można ocenić
   ręcznie na poziomie fragmentów.

### Plan awaryjny

- **Brak dostępu do API NVD lub zbyt niski limit zapytań:** te same opisy CVE są dostępne w oficjalnym
  repozytorium [CVEProject/cvelistV5](https://github.com/CVEProject/cvelistV5) (pliki JSON, część wpisów ma
  etykietę CWE od zgłaszającego) oraz w katalogu [CWE](https://cwe.mitre.org/) organizacji MITRE, który dla
  każdego typu podatności podaje przykładowe CVE z krótkimi opisami (sekcja „Observed Examples”).
- **Zbyt zaszumione etykiety:** zawężenie zakresu do pięciu typów podatności z największą liczbą rekordów
  i ręcznie przejrzany zbiór zapytań (na przykład po 20 opisów na typ).

## Źródła danych i licencje

- Opisy CVE: © The MITRE Corporation, wykorzystywane na warunkach [CVE Terms of Use](https://www.cve.org/Legal/TermsOfUse).
- This product uses the NVD API but is not endorsed or certified by the NVD.
- OWASP Cheat Sheet Series: © OWASP Foundation, licencja [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
