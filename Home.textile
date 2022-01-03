Projekt zrealizowany jest w formie REST Api przy użyciu .Net 5.0, EF Core.
Użyłem także paczek AutoMapper'a do mapowania pomiędzy obiektami oraz Swagger'a do prezentacji endpointów oraz komunikacji z Api.
W projekcie pominąłem zagadnienia autoryzacji osób komunikujących się z serwisem oraz obsługi wyjątków. Obsługa wyjątków wiązałaby się z implementacją middleware'a oraz klasy przechwytującej wyjątki, a następnie mapującej je na customowe komunikaty informujące o powodzie wyjątku w przyjazny dla użytkownika sposób(wraz z logowaniem oraz możliwością powiązania wpisu z komunikatem).
Projekt składa się z 3 warstw
-warstwa dostępu do danych(DAL)
-warstwa serwisów(główna logika aplikacji)
-warstwa kontrolerów
Warstwą dostępu do bazy jest klasa NorthwindDBContext. Zawiera ona mapowania EF Core, uwidacznia DBSet'y oraz generyczne operacje na nich wykonywane.
Są to operacje Get do zwracania:
-jednej encji dla klucza
-wielu encji dla wielu kluczy
-jednej encji dla zapytania zbudowanego dynamicznie przy pomocy obiektu GetSingleQueryOptions<T> zwracającego pierwszą encję po zastosowaniu sortowania, filtrowania oraz dołączania powiązanych encji lub <T, TResult>, które dodatkowo umożliwia projekcję po stronie bazy.
-wielu encji dla obiektu GetQueryOption<T> lub <T, TResult>, analogicznie jak wyżej 
-liczby encji zwracanych dla powyższych zapytań(wiele encji), na potrzeby kalkulacji liczby stron dla paginacji w interfejsie użytkownika.
Aby zapewnić poprawne działanie funkcji generycznych poza klasą kontekstu(poza którą nie chcemy uwidaczniać DBSet'ów), zastosowałem refleksję, która w momencie tworzenia kontekstu tworzy statyczny słownik asocjujący typ encji z jej DBSet'em, dzięki temu możemy operować na Set'cie nie uwidaczniając go w serwisach.
Aby udostępnić możliwość sortowania według wielu kolumn jednocześnie, musiałem zastosować refleksję do odnalezienia odpowiedniej metody rozszerzeń(limitacja języka oraz silnego typowania).
Operacje Create, Update oraz Delete w wariantach pojedynczych oraz dla wielu encji
Funkcję SaveChangesAsync, pozwalającą na zachowanie transakcyjności przy wywoływaniu wielu operacji na poziomie serwisów.
Wyżej wspomnianą funkcję GetDBSet zwracającą DbSet odpowiadający podanemu typowi.
Zaletą tego rozwiązania jest fakt, iż możemy wykonywać operacje na konkretnym set'cie w dowolnym serwisie, bez przymusus wstrzykiwania serwisów(pomaga uniknąć problemów związanych z cyklicznymi zależnościami, oraz pozwala na praktyczne wykorzystanie właściwości nawigacyjnych bez konieczności śmiecenia serwisów.
Warto wspomnieć, iż narzuca to pewną limitację(jeden DbSet na typ), co mimo wszystko jest bardzo łatwe do obejścia za pomocą dziedziczenia encji 1:1 np Order i ArchivizedOrder. Jest to nawet bardziej logiczne, gdyż te same pod względem struktury encje zazwyczaj mają inne znaczenie biznesowe, i nie powinny być rozpatrywane jako takie same.

Warstwa serwisów zawiera główną logikę aplikacji, tutaj także posłużyłem się generycznością i dziedziczeniem aby obsłużyć najbardziej standardowe operacje CRUD nie wymagające dodatkowej logiki. To tutaj większość zapytań jest budowanych dynamicznie za pomocą wyżej wspomnianych obiektów. Pomimo iż mogłem ich część jawnie. Są to przede wszystkim operacje niestandardowego mapowania encji, załączania encji powiązanych oraz modyfikacji powiązanych encji.


Kontrolery kierują się następującą konwencją.
{entities} - nazwa encji w liczbie mnogiej
{entities}/{id} - wskazanie konkretnej encji za pomocą modyfikatora
{entities1}/{id}/{entities2} - wskazanie na  encje(2) powiązane z encją(1)
{entities}/list - wskazanie na widok listy(mapowanie encji na (w większości przypadków) lżejsze ich wersje na potrzeby wyświetlenia w widoku (np. listy)
{entities}/filter - obsługa złożonych zapytań(filtrowanie, sortowanie, paginacja po stronie serwera)
{entities1}/{id1}/{entities2}/{id2} - powiązanie encji(1) z encją(2) (dla relacji wiele do wielu)
Rezultaty 
Powtarzelnymi rezultatami zapytań są
{Entity}ListView - projekcja encji na model (w większości przypadków zminimalizowany) przeznaczony do wyświetlania w widoku listy.
{Entity}View - projekcja encji stripująca właściwości nawigacyjne(relacji) modelu.
{Entity} - encja odpowiadająca rekordowi w bazie
Kontroler /entities
Zwraca wszystkie encje, w większości przypadków służy tylko do debugu, możliwy do wykorzystania dla niewielkich encji (mała ilość, mały rozmiar)
Endpointy /entities/dictionary
Zwracają słownik wartości dla danej encji (tj. asocjacje id i wartości odpowiadającej nazwie danej encji). Do wykorzystania na potrzeby list wyboru w aplikacji. Pozwala na zminimalizowanie pobieranych danych i zmniejszenie zapytania w wypadku, gdy nie potrzebujemy wszystkich informacji związanych z daną encją, a chcemy jedynie zdefiniować relację do innej encji.
Endpointy /entities/{entityId} definiują szereg operacji zwracających pełen widok encji(wszystkie detale), oraz modyfikujących(PUT, POST, DELETE).
Endpointy /entities/list - dla niektórych encji wyodrębniłem widok listy, jest to widok zawierający podstawowe dane dla encji, szerszy od słownika, przeznaczony do wyświetlenia w widoku grupowym np. listy. Na przykładzie zamówienia jest to widok zawierający ID, Status Zamówienia, wartość oraz nazwę klienta.
Endpointy entities/{entityId}/entities2 - podobnie jak powyższy zwraca widok listy dla encji powiązanych z daną encją
Endpointy entities1/{entity1Id}/entities2/{entity2Id} - Są to endpointy POST i DELETE pozwalające na tworzenie i usuwanie asocjacji pomiędzy encjami połączonymi relacją wiele do wielu, w przypadku aplikacji są to encje Terytoria-Pracownicy oraz Demografie-Klienci, nie obejmują za to relacji Zamównienia-Produkty, ponieważ ich encja asocjacyjna jest jawnie zaimplementowana w systemie, posiada własny kontroler.
Endpointy /entities/filter - zwraca wynik skomplikowanych zapytań, pozwala na sortowanie, filtrowanie oraz paginację po stronie serwera za pomocą parametrów przesłanych z klienta(dynamicznie budowane zapytania do SQL). 
Zrealizowanie jest za pomocą obiektu GetRequest, który zawiera grupy filtrujące pozwalające na budowanie złożonych filtrów oraz sortowania(znowu przy użyciu refleksji). Zaimplementowanie wymagało kilku obejść, które ponownie związane są z limitacjami języka statycznie typowanego.
W Api zapytania te zaimplementowane są za pomocą POST'a, co jest związane z limitacją Swaggera, która nie pozwala na przesłanie Body request'a w GET'cie. Docelowo jednak powinien być to GET. Do użytku w przypadku, w którym rozmiar i/lub ilość encji wpływają na znaczne spowolnienie działania aplikacji. W api zaimplementowane dla encji orders.

Od powyższej konwencji (nie licząc pojedyńczych utility endpointów), nie przestrzegają raporty, które same z siebie ciężko rozwiązać generycznie. Każdy raport jest unikalny(mniej lub bardziej), a co za tym idzie dynamiczne budowanie zapytań wiązałoby się z parsowaniem i przesyłaniem z klienta lambd, co jest średnio bezpieczne. Można jednak w bardzo prosty sposób dodawać nowe raporty korzystając z generycznego interfejsu bazy(wymaga to jednak znajomości intrykacji EF Core, który ma problem z przetłumaczeniem zapytań.
Podsumowanie - udostępnienie takiej gamy endpointów pozwala na łatwą i szybką customizację działania systemu. W bardzo prosty sposób możemy przepiąć się z jednego enpointa na drugi, co zapewnia lepszą skalowalność i łatwiejsze utrzymanie. Projekcje po stronie api oraz dynamiczne budowanie zapytań minimalizuje także problemy związane z utrzymaniem porządku w bazie(brak niepotrzebnych lub bardzo podobnych widoków, procedur itp.

Encje - założenia relacje i wątpliwości
Przy implementacji UI każda encja posiadałaby osobny widok zawierający zakładkę z detalami oraz zakładki zawierające listy encji powiązanych.
Przy tworzeniu encji powiązanych relacją jeden do wielu obsłużyłem możliwość natychmiastowego tworzenia powiązanych encji. Po wstępnym utworzeniu encje powiązane edytowane byłyby pojedyńczo, z poziomu widoku encji nadrzędnej. 
Regiony
Regiony pozwalają przy tworzeniu na natychmiastowe stworzenie powiązanych terytoriów. Następnie terytoria dodawane, usuwane i edytowane są już z poziomu widoku detali danego regionu.
Ordery
Ordery pozwalają na analogiczne tworzenie detali, powyższa logika jest jednak rozszerzona o modyfikację stanów magazynowych produktów. Dodatkowo detale są w pełni zależne od ordera, dlatego zastosowałem kaskadowe usuwanie.
Wątpliwości wywołały u mnie kwestie
-Aktualizacji zamówenia - nie byłem pewien scope'u w jakim dozwolona powinna być edycja zamówienia, są to zagadnienia związane silnie z logiką biznesową aplikacji, tak więc postanowiłem zachować je w jak najprostszej formie. Rozważałem jednak dodanie endpointów zmieniających status zamówienia(poinformowanie o wysłaniu i dostarczeniu zamówienia), np. na potrzeby integracji z serwisem doręczyciela(serwis informuje nasze api o dostarczeniu zamówienia). Wątpliwości budziła także we mnie kwestia edycji detali zamówienia(w realnych warunkach taka operacja wiąże się zazwyczaj z anulacją zamówienia i stworzeniem nowego). Postanowiłem zostawić jednak taką możliwość ze względu na fakt, że system nie posiada informacji o statusie zamówienia(anulacji), a nie chcemy tracić takiej informacji + możliwość ta jest bardzo łatwa do zablokowania(ukrycie endpointa).
Customerzy
Customerzy pozwalają przy tworzeniu na powiązania ich z istniejącymi oraz stworzenie nowych grup demograficznych w jednym zapytaniu.
Nie byłem także do końca pewien pól, które powinienem zamieścić w widokach zminimalizowany(tj. widokach listy) dla poszczególnych encji. Czasami ciężko jest określić które informacje są faktycznie potrzebne dla end usera, a które nie do końca. Problem ten jest jednak częściowo niwelowany przez powiązania nawigacyjne w aplikacji.

Ulepszenia, opcjonalne, refaktoryzacje
Terytoria są w pełni zależne od regionów - zastosowałem kaskadowanie przy usunięciu, co skutkuje nullowaniem relacji z pracownikiem, opcjonalną operacją byłoby udostępnienie możliwości przepięcia terytorium na inny region, lub pracowników terytorium na inne terytorium co pozwoliłoby na zachowanie istniejących relacji.
Rozszerzenie orderów o ich status(oprócz dat, z których teoretycznie możemy w taki czy inny sposób taki status wywnioskować).
Rozszerzenie kategorii o relację rekurencyjną(zagnieżdżane kategorie, wiele kategorii dla jednego produktu).
Rozszerzenie grup demograficznych o nazwę. Aktualna encja nie posiada skrótowej formy reprezentacji grupy na potrzeby asocjacji z klientami.
Encja pracowników powinna zawierać role, pozycję(wartość enumowa, nie varchar), na potrzeby filtrowania tylko pracowników dokonujących sprzedaży(raportowanie), w aktualnym schemacie nie jesteśmy w stanie rozgraniczyć pracowników najgorzej sprzedających od tych którzy nie sprzedają bo nie należy to do ich obowiązków.
