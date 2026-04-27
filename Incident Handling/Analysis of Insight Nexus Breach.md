Analysis of Insight Nexus Breach

Scenariusz incydentu

Insight Nexus to średniej wielkości firma badawcza i analityczna z siedzibą w Singapurze. Jej infrastruktura obejmuje aplikację ManageEngine do zarządzania IT oraz portal raportowania dla klientów oparty na PHP. Firma stała się celem dwóch odrębnych grup atakujących działających jednocześnie w jej środowisku.

Pierwszy wektor ataku: administratorzy systemów nie zmienili domyślnych poświadczeń admin/admin na aplikacji ManageEngine ADManager Plus dostępnej z Internetu. Atakujący zalogowali się, przeprowadzili rekonesans, utworzyli nowe uprzywilejowane konta w Active Directory, a następnie wykorzystali błędnie skonfigurowaną usługę RDP (DEV-021) do dalszego poruszania się w sieci. Ostatecznie użyli obiektów GPO do wdrożenia spyware w postaci pakietu MSI na wielu endpointach.

Incydent został odkryty, gdy analityk SOC zbadał alert dotyczący pliku checkme.txt w katalogu głównym serwera WWW. Plik zawierał sygnaturę "SilentJackal was here". Okazało się, że w środowisku działały dwie różne grupy.

Grupy atakujących

Crimson Fox (główny aktor): Grupa powiązana z atakami na łańcuch dostaw w branży IT, prawdopodobnie wspierana przez państwo. Specjalizuje się w kradzieży poświadczeń i długoterminowej trwałości w celu eksfiltracji danych.

Silent Jackal (aktor drugorzędny): Luźno zorganizowana grupa przestępcza skupiona na oportunistycznych defacementach stron WWW i dowodach koncepcji. Niskie umiejętności, niekoniecznie motywacja finansowa.

Środowisko i ważne zasoby

Publiczny Internet:  
\- manage.insightnexus.com – ManageEngine ADManager Plus (HTTPS, port 443)  
\- portal.insightnexus.com – portal raportowania klientów oparty na PHP (możliwość przesyłania plików)

Środowisko wewnętrzne:  
\- DC01.insight.local – kontroler domeny  
\- FS01.insight.local – serwer plików (udział: \\fs01\\projects)  
\- DB01.insight.local – serwer bazy danych  
\- DEV-001 do DEV-120 – stacje robocze deweloperów, w tym DEV-021 z błędnie skonfigurowanym dostępem RDP

Bezpieczeństwo:  
\- Zapora sieciowa z domyślnym logowaniem (brak integracji z Threat Intelligence)  
\- Podstawowy IDS z wysokim współczynnikiem fałszywych alarmów  
\- Agenci Wazuh na większości hostów Windows (częściowe pokrycie)  
\- Centralny SIEM (Wazuh) zbierający logi (ograniczona retencja)  
\- TheHive do zarządzania sprawami, Cortex do wzbogacania

Analiza incydentu

Wykrycie: Administrator systemu zauważył nietypowe połączenia wychodzące z serwera ManageEngine na adres IP w Europie Wschodniej. Analityk SOC zbadał alerty i znalazł alert o podejrzanym pliku checkme.txt.

Luka w detekcji: Zbyt wiele alertów o tworzeniu nowych plików na serwerach – alert nie został eskalowany z powodu zmęczenia alertami.

Oś czasu ataku Crimson Fox:  
\- 2025-10-01 03:12:02 – Uzyskanie dostępu przez ManageEngine przy użyciu domyślnych poświadczeń admin/admin.  
\- 2025-10-01 03:18:32 – Wykorzystanie luki Java RCE w ManageEngine, ustanowienie C2 na HTTPS do 103.112.60.117 (Sysmon Event ID 3: java.exe -> 103.112.60.117:443).  
\- 2025-10-02 04:02:11 – Wyliczanie użytkowników domeny i komputerów z poziomu konsoli ManageEngine. Utworzenie nowego konta Domain Administrator.  
\- 2025-10-04 02:03:12 – Logowanie RDP na DEV-021 z publicznego adresu IP 103.112.60.117 przy użyciu nowo utworzonego konta (Windows Event ID 4624, Logon Type 10). Źródło: insight\\svc_deployer.  
\- Rekonesans w domenie, dostęp do udziałów plikowych na FS01 (klienckie foldery projektów).  
\- Kompresja i eksfiltracja danych jako diagnostics_data.zip przez HTTPS.  
\- 2025-10-04 02:10:45 – Z poziomu DEV-021 wykonanie PowerShell z użyciem poświadczeń administratora domeny w celu utworzenia GPO wdrażającego pakiet MSI (java-update.msi) w całej domenie. Pakiet tworzył zaplanowane zadanie do szpiegowania i eksfiltracji danych.

Aktywność Silent Jackal:  
\- Wykorzystanie niezałatanej luki w uploadzie plików na portalu PHP.  
\- Umieszczenie pliku checkme.txt w katalogu głównym serwera WWW.  
\- Brak dalszych działań – prawdopodobnie intrusja niskich umiejętności.

Bezpośrednie działania odpowiedzi na incydent

Odkrycie: Analityk SOC skorelował zdarzenia:  
\- Udane logowania administracyjne do ManageEngine z obcych IP.  
\- Sysmon: utworzenie procesu msiexec instalującego MSI na wielu hostach.  
\- Logi wyliczania LDAP i zmiany GPO.  
\- Logi kompresji i uploadu z serwera plików.  
\- Ruch HTTPS wychodzący na nietypowy adres IP.

Eskalacja: Utworzenie sprawy w TheHive pod tytułem "Insight Nexus – ManageEngine Compromise". Priorytet: Krytyczny (potwierdzona eksfiltracja danych).

Powstrzymanie (Containment):  
\- Zablokowanie ruchu wychodzącego do 103.112.60.117 na zaporze sieciowej i hostach.  
\- Dodanie sygnatury IDS do alertowania o połączeniach z 103.112.60.117.  
\- Wyłączenie konta administracyjnego ManageEngine i rotacja wszystkich poświadczeń o wysokich uprawnieniach.  
\- Ograniczenie dostępu do konsoli ManageEngine tylko do sieci wewnętrznej.  
\- Izolacja manage.insightnexus.com, DEV-021 i maszyn z instalacją MSI z sieci produkcyjnej.  
\- Zawieszenie zaplanowanych zadań i wdrożeń GPO.

Gromadzenie dowodów:  
\- Z izolowanych hostów: pamięć ulotna, listy procesów, rejestry, obrazy dysków.  
\- Logi audytu ManageEngine i logi serwera WWW.  
\- Kopie java-update.msi, diagnostics_data.zip, ewentualnych web shelli.

Mapowanie na MITRE ATT&CK:  
\- Rekonesans: T1595 (Active Scanning)  
\- Dostęp początkowy: T1078.004 (Valid Accounts – default credentials), T1190 (Exploit Public-Facing Application – PHP upload)  
\- Instalacja/Trwałość: T1547, T1543, T1069 (Scheduled tasks, services, GPO)  
\- C2: T1071.001 (Web Protocols – HTTPS)  
\- Eksfiltracja: T1560 (Compress data), T1041 (Exfiltration over C2 channel)

Wnioski (Lessons Learned)

\- Domyślne poświadczenia w aplikacjach dostępnych z Internetu pozostają jednym z najprostszych, ale najbardziej szkodliwych przeoczeń.  
\- Wiele równoczesnych grup atakujących może działać w jednym środowisku z różnymi motywacjami (jeden oportunistyczny, jeden wysoce ukierunkowany). Komplikuje to odpowiedź, ponieważ obrońcy mogą nie docenić wagi incydentu, widząc tylko "głośnego" intruza.  
\- Brak korelacji alertów między zespołami opóźnia powstrzymanie i daje zaawansowanym aktorom więcej czasu na osiągnięcie celów.  
\- Monitorowanie po incydencie musi obejmować skanowanie w poszukiwaniu mechanizmów trwałości – usunięcie pliku znacznika atakującego nie neutralizuje pierwotnej przyczyny.