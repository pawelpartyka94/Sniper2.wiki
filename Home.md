**# Opis**
Sniper jest Aplikacją pozwalającą na wyszukiwanie użytkowników oraz ich repozytoriów i projektów znajdujących się na serwisie GitHub. Pozwala ona również znajdować pojedyncze projekty bez konieczności wyszukiwania ich właściciela. Aplikacja jest prosta w użyciu i nie wymaga znajomości GitHub-a w efekcie czego nie powinna sprawić problemów nawet niedoświadczonym użytkownikom.
**# Funkcjonalność**
Prostota naszej aplikacji jest bardzo duża w kontekście skomplikowanych aplikacji. Po uruchomieniu aplikacji wita nas ekran startowy w którym możemy już rozpocząć wyszukiwanie użytkowników serwisu GitHub bez konieczności jakiejkolwiek rejestracji. Po wpisaniu nazwy użytkownika zostajemy przeniesieni do okna nowej aktywności w której otrzymujemy efekt naszego wyszukiwania w postaci listy użytkowników o podanej przez nas nazwie oraz nazwach zawierających częściowo wpisaną przez nas frazę, ponadto zostaję zwrócony nam Avatar każdego użytkownika. Po kliknięciu w wybranego użytkownika zostajemy przeniesieni do kolejnej aktywności gdzie znajdziemy
kompletną listę jego repozytoriów. Ponadto nasza aplikacja pozwala wyszukiwać projekty niezależnie od wyszukiwania ich użytkowników. W tym celu należy w oknie startowym przełączyć na zakładkę „Projects”. Procedura wyszukiwania jest niemalże identyczna jak dla użytkowników z tą różnicą, że po kliknięciu w projekt nie zostaniemy już nigdzie przeniesieni.

Screeny Aplikacji
Rys1.Ekran powitalny Rys2. Wyniki wyszukania
Rys3,4. Lista projektów
Rys 5. O Autorach.
Opis użytych technologii i bibliotek
Retrofit: jest prostą biblioteką stworzoną aby pomóc programistom w komunikacji serwerami REST. Jest dostępna za darmo na stronie Retrofit.
Oto kilka powodów dla których należy używać Retrofit:
- Prosty i intuicyjny.
- Rodzaje zapytań są ustalane w adnotacjach.
- łatwe przechwytywanie odpowiedzi
- domyślnie używa gsona
- lekka i szybka biblioteka
- zawiera obsługę błędów
- użycie za pomocą interfejsu
Picasso i Glide: są to proste biblioteki umożliwiające wyświetlenie obrazów na podstawię np.url jak to miało miejsce w przypadku naszej aplikacji.Oto kilka powodów dla których należy używać tych bibliotek:
- Pozwalają na skomplikowane przekształcenia obrazów przy minimalnym użyciu pamięci.
- Automatyczne buforowanie pamięci
- Pozwalają zrealizować nasze oczekiwania przy użyciu jednej linijki przykład z dokumentacji biblioteki Picasso
Picasso.with(context).load("http://i.imgur.com/DvpvklR.png").into(imageView);
GitHub Rest Api V3: Proste i przystępne programiście Rest Api z bardzo dobrą i czytelną dokumentacją pozwalające na zaimplementowanie podstawowej funkcjonalności GitHub-a w naszej aplikacji.
Opis niezrealizowanych funkcjonalności
Pierwotnym założeniem naszego projektu było stworzenie aplikacji opartej na Rest Api Allegro. Aplikacja miałaby na celu pozwolić użytkownikowi ustawić „celownik”(Stąd też nazwa aplikacji „Sniper”) na wybrany przez niego produkt i poinformować go gdy na aukcji pojawi się nowy produkt spełniający ustawione przez niego kryterium wyszukiwania. Realizacja tej aplikacji nie powiodła nam się głównie z powodu nie przystępności dokumentacji jak i samego Rest Api udostępnionego prze Allegro. Mimo powodzenie w autoryzacji i uzyskaniu podstawowych zasobów z Rest Api dokumentacja nie pokazywała nic więcej niż te podstawy. W efekcie byliśmy zmueszeni do zmiany koncepcji projektu.
Podczas tworzenia drugiej wersji aplikacji „Sniper” opartej na Rest Api GitHub-a napotkaliśmy następujące problemy, które zajęły nam stosunkowo dużo czasu w porównaniu z problemami jakie są rzeczą naturalną w programowaniu oraz problemami wynikającymi z naszych błędów lub niedopatrzeń:
- Powtarzające się Avatary poszczególnych użytkowników podczas przewijania listy w RecyclerView. Problem został rozwiązany dzięki zmianie biblioteki Glide na Picasso.
- Problem podczas implementacji biblioteki Retrofit oraz tworzenia niezbędnych klas jak i interfejsu.
- Implementacji Paginacji, która nie została przez nas zrealizowana
- Implementacja możliwości odczytania pliku read_me każdego projektów.
Podsumowanie
Realizacja naszego projektu pozwoliła nam dostrzec fakt jak ciężką rzeczą jest napisanie prostej aplikacji tak, aby była w pełni funkcjonalna i odpowiadała wymaganiom użytkownika. Początkowe niepowodzenia pokazały nam, że założenia są tylko założeniami, a ich realizacja nie zawszę jest prosta, bądź jak to miało miejsce w naszym przypadku, możliwa. Ponadto
niezależnie od wcześniejszego doświadczenia w programowaniu aplikacji na platformę Android bądź inną każdy z nas poznał problemy towarzyszące pracy zespołowej oraz trudnością towarzyszącym tworzeniu oraz implementowaniu rozwiązań napisanych przez innych programistów. Projekt pozwolił nam po raz pierwszy wziąć udział w pracy zespołowej i pisaniu aplikacji z konkretnie wyznaczonymi celami oraz czasem na ich zrealizowanie. Poznaliśmy nowe narzędzia i rozwiązania oraz nauczyliśmy się podstawowej funkcjonalności systemu kontroli wersji GIT przy pomocy, którego wspólnie tworzyliśmy na nasze repozytorium. Praca grupowa pozwoliła nam dostrzec siłę drzemiącą w trzymaniu się pewnym reguł programistycznych pozwalających utrzymać kod jak i jego strukturę w porządku. Staraliśmy się stosować do reguł czystego kodu taki jak pozostawienie zawszę jednej linii po warunku „if” lub pętli „for”. Po ukończeniu projektu i wspólnym podsumowaniu doszliśmy do wniosku, że aplikacja, która początkowo wydaje się być bardzo prosta w swoim procesie tworzenie niekoniecznie musiała taka być.