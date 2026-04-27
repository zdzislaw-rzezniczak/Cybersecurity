Active Directory Terminology

Obiekt (Object)  
Dowolny zasób w środowisku AD, np. OU, drukarki, użytkownicy, kontrolery domeny.

Atrybuty (Attributes)  
Zbiór właściwości definiujących cechy danego obiektu. Każdy atrybut ma nazwę LDAP (np. displayName, givenName). Przykład: obiekt komputera zawiera atrybuty takie jak nazwa hosta i nazwa DNS.

Schemat (Schema)  
Blueprint środowiska AD. Definiuje jakie typy obiektów mogą istnieć w bazie AD i ich atrybuty. Określa definicje dla każdego obiektu. Przykład: użytkownicy należą do klasy "user", komputery do "computer". Tworzenie obiektu z klasy to instancjacja.

Domena (Domain)  
Logiczna grupa obiektów (komputery, użytkownicy, OU, grupy). Domeny mogą działać niezależnie lub być połączone relacjami zaufania.

Las (Forest)  
Kolekcja domen AD. Najwyższy kontener, zawiera wszystkie obiekty AD. Może zawierać jedną lub wiele domen. Każdy las działa niezależnie, ale może mieć relacje zaufania z innymi lasami.

Drzewo (Tree)  
Kolekcja domen AD zaczynająca się od jednej domeny głównej (root domain). Las to kolekcja drzew AD. Po dodaniu domeny pod inną domeną w drzewie powstaje relacja zaufania rodzic-dziecko (parent-child trust). Dwa drzewa w tym samym lesie nie mogą dzielić nazwy (namespace). Wszystkie domeny w drzewie współdzielą Global Catalog.

Kontener (Container)  
Obiekty kontenera przechowują inne obiekty i mają określone miejsce w hierarchii poddrzewa katalogu.

Liść (Leaf)  
Obiekty liścia nie zawierają innych obiektów i znajdują się na końcu hierarchii poddrzewa.

Globalny unikalny identyfikator (GUID)  
Unikalna 128-bitowa wartość przypisywana podczas tworzenia użytkownika lub grupy domeny. Unikalna w całym przedsiębiorstwie. Przechowywana w atrybucie ObjectGUID. Nigdy się nie zmienia. Najdokładniejszy sposób wyszukiwania obiektu w AD.

Principal zabezpieczeń (Security Principal)  
Wszystko, co system operacyjny może uwierzytelnić: użytkownicy, konta komputerowe, wątki/procesy działające w kontekście konta użytkownika lub komputera. W AD są to obiekty domeny, które mogą zarządzać dostępem do innych zasobów.

Identyfikator zabezpieczeń (SID)  
Unikalny identyfikator dla security principal lub grupy bezpieczeństwa. Wydawany przez kontroler domeny. Może być użyty tylko raz. Po usunięciu nie może być ponownie użyty do identyfikacji innego użytkownika lub grupy.

Nazwa wyróżniająca (DN - Distinguished Name)  
Pełna ścieżka do obiektu w AD, np. cn=bjones, ou=IT, ou=Employees, dc=inlanefreight, dc=local.

Względna nazwa wyróżniająca (RDN - Relative Distinguished Name)  
Pojedynczy składnik DN, który identyfikuje obiekt jako unikalny na bieżącym poziomie hierarchii. Przykład: bjones.

sAMAccountName  
Nazwa logowania użytkownika (np. bjones). Musi być unikalna i mieć 20 lub mniej znaków.

userPrincipalName  
Alternatywny sposób identyfikacji użytkowników w AD. Format: prefix@nazwa_domeny (np. bjones@inlanefreight.local). Nieobowiązkowy.

Role FSMO (Flexible Single Master Operation)  
Pięć ról rozdzielających odpowiedzialności kontrolera domeny:  
\- Schema Master (jeden na las)  
\- Domain Naming Master (jeden na las)  
\- RID Master (jeden na domenę)  
\- PDC Emulator (jeden na domenę)  
\- Infrastructure Master (jeden na domenę)

Global Catalog (GC)  
Kontroler domeny przechowujący kopie WSZYSTKICH obiektów w lesie AD. Pełna kopia obiektów w bieżącej domenie, częściowa kopia obiektów z innych domen w lesie. Funkcje: uwierzytelnianie i wyszukiwanie obiektów.

Read-Only Domain Controller (RODC)  
Kontroler domeny z tylko do odczytu bazą AD. Hasła kont AD nie są cachowane (poza kontem RODC i RODC KRBTGT). Brak możliwości wypychania zmian przez AD, SYSVOL, DNS.

Replikacja (Replication)  
Aktualizacja i transfer obiektów AD między kontrolerami domeny. Usługa KCC (Knowledge Consistency Checker) tworzy połączenia między DC.

Service Principal Name (SPN)  
Unikalnie identyfikuje instancję usługi. Używany przez Kerberos do powiązania instancji usługi z kontem logowania.

Group Policy Object (GPO)  
Wirtualna kolekcja ustawień polityki. Każdy GPO ma unikalny GUID. Może zawierać ustawienia lokalnego systemu plików lub ustawienia AD. Stosowane do użytkowników i komputerów (na poziomie domeny lub OU).

Access Control List (ACL)  
Uporządkowana kolekcja wpisów ACE (Access Control Entries) stosowanych do obiektu.

Access Control Entry (ACE)  
Wpis w ACL identyfikujący trustee (konto użytkownika, konto grupy, sesję logowania) i wymieniający prawa dostępu dozwolone, zabronione lub audytowane.

DACL (Discretionary Access Control List)  
Określa, którzy security principals mają przyznany lub odmówiony dostęp do obiektu. Zawiera listę ACE. Sprawdzana przez system podczas próby dostępu.

SACL (System Access Control List)  
Pozwala administratorom na logowanie prób dostępu do zabezpieczonych obiektów. ACE określają typy prób dostępu generujących wpisy w dzienniku bezpieczeństwa.

FQDN (Fully Qualified Domain Name)  
Pełna nazwa komputera lub hosta w formacie: nazwa_hosta.nazwa_domeny.tld. Przykład: DC01.INLANEFREIGHT.LOCAL.

Tombstone  
Obiekt kontenera w AD przechowujący usunięte obiekty AD przez określony czas (Tombstone Lifetime). Domyślnie 60 lub 180 dni. Po przekroczeniu okresu obiekt jest całkowicie usuwany.

AD Recycle Bin  
Wprowadzony w Windows Server 2008 R2. Ułatwia przywracanie usuniętych obiektów AD. Większość atrybutów usuniętego obiektu jest zachowywana. Domyślny okres przywracania: 60 dni.

SYSVOL  
Folder/udział przechowujący publiczne pliki w domenie: polityki systemowe, ustawienia GPO, skrypty logowania/wylogowania. Replikowany do wszystkich DC przez FRS (File Replication Services).

AdminSDHolder  
Obiekt używany do zarządzania ACL dla członków wbudowanych grup uprzywilejowanych. Proces SDProp (SD Propagator) uruchamia się co godzinę na PDC Emulator i sprawdza, czy odpowiednie ACL są zastosowane.

dsHeuristics  
Atrybut string na obiekcie Directory Service używany do definiowania ustawień konfiguracji całego lasu. Może wykluczać wbudowane grupy z listy grup chronionych (Protected Groups).

adminCount  
Atrybut określający, czy proces SDProp chroni użytkownika. Wartość 1 – użytkownik chroniony. Wartość 0 lub brak – brak ochrony.

ADUC (Active Directory Users and Computers)  
Konsola GUI do zarządzania użytkownikami, grupami, komputerami i kontaktami w AD.

ADSI Edit  
Narzędzie GUI do zarządzania obiektami AD. Zapewnia dostęp do znacznie większej liczby opcji niż ADUC. Może dodawać, usuwać, przenosić obiekty i ustawiać/usuwać dowolne atrybuty. Wymaga ostrożności.

sIDHistory  
Przechowuje SID, które obiekt posiadał wcześniej. Używane głównie podczas migracji. Może być wykorzystane do uzyskania podwyższonego dostępu, jeśli SID Filtering nie jest włączone.

NTDS.DIT  
Baza danych AD przechowywana na kontrolerze domeny w C:\\Windows\\NTDS\\. Zawiera dane AD oraz hashe haseł wszystkich użytkowników w domenie. Przy włączonym ustawieniu "Store password with reversible encryption" przechowuje także hasła w czystym tekście.

MSBROWSE  
Protokół sieciowy Microsoft używany we wczesnych wersjach Windows LAN do usług przeglądania. Obecnie przestarzały. Do wyszukiwania Master Browser używano nbtstat -A adres_ip lub nltest.