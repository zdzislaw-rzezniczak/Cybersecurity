Active Directory Functionality

Role FSMO (Flexible Single Master Operation)

| Rola | Opis |  
|------|------|  
| Schema Master | Zarządza kopią odczytu/zapisu schematu AD, który definiuje wszystkie atrybuty dla obiektów w AD. |  
| Domain Naming Master | Zarządza nazwami domen i zapewnia, że dwie domeny o tej samej nazwie nie zostaną utworzone w tym samym lesie. |  
| RID Master | Przydziela bloki RID innym kontrolerom domeny w domenie do użycia dla nowych obiektów. Pomaga zapewnić, że wiele obiektów nie otrzyma tego samego SID. SID obiektu domeny to SID domeny połączony z numerem RID. |  
| PDC Emulator | Autorytatywny kontroler domeny w domenie. Odpowiada na żądania uwierzytelniania, zmiany haseł, zarządza GPO i utrzymuje czas w domenie. |  
| Infrastructure Master | Tłumaczy GUID, SID i DN między domenami. Używany w organizacjach z wieloma domenami w jednym lesie. Jeśli nie działa prawidłowo, ACL będą wyświetlać SID zamiast w pełni rozpoznanych nazw. |

Problemy z rolami FSMO prowadzą do trudności z uwierzytelnianiem i autoryzacją w domenie.

Poziomy funkcjonalne domeny i lasu (Functional Levels)

Określają dostępne funkcje AD DS oraz systemy operacyjne Windows Server, które mogą uruchamiać kontroler domeny.

Wybrane poziomy funkcjonalne domeny:

| Poziom | Główne funkcje | Obsługiwane systemy DC |  
|--------|----------------|------------------------|  
| Windows 2000 native | Grupy uniwersalne, zagnieżdżanie grup, konwersja grup, SID history | Server 2008 R2, 2008, 2003, 2000 |  
| Server 2003 | Netdom, atrybut lastLogonTimestamp, ograniczone delegowanie, uwierzytelnianie selektywne | Server 2012 R2, 2012, 2008 R2, 2008, 2003 |  
| Server 2008 | DFS Replication, AES 128/256 dla Kerberos, szczegółowe polityki haseł | Server 2012 R2, 2012, 2008 R2, 2008 |  
| Server 2012 | KDC support dla claims, compound authentication, Kerberos armoring | Server 2012 R2, 2012 |  
| Server 2016 | Smart card required for interactive logon, nowe funkcje Kerberos i ochrony poświadczeń | Server 2019, 2016 |

Poziomy funkcjonalne lasu:

| Wersja | Główne funkcje |  
|--------|----------------|  
| Server 2003 | Forest trust, zmiana nazwy domeny, RODC |  
| Server 2008 R2 | Active Directory Recycle Bin (przywracanie usuniętych obiektów) |  
| Server 2016 | Privileged Access Management (PAM) z Microsoft Identity Manager (MIM) |

Relacje zaufania (Trusts)

Trust ustanawia uwierzytelnianie między lasami lub domenami, umożliwiając użytkownikom dostęp do zasobów w innej domenie.

Typy trustów:

| Typ trustu | Opis |  
|------------|------|  
| Parent-child | Domeny w tym samym lesie. Domeny dziecka mają dwukierunkowy trust przechodni z domeną nadrzędną. |  
| Cross-link | Trust między domenami dziecka w celu przyspieszenia uwierzytelniania. |  
| External | Trust nieprzechodni między dwiema oddzielnymi domenami w oddzielnych lasach. Używa SID filtering. |  
| Tree-root | Dwukierunkowy trust przechodni między główną domeną lasu a nową główną domeną drzewa. |  
| Forest | Trust przechodni między dwiema głównymi domenami lasów. |

Właściwości trustów:  
\- Przechodni (transitive) – trust jest rozszerzany na obiekty, które ufa domena dziecka.  
\- Nieprzechodni (non-transitive) – tylko sama domena dziecka jest zaufana.  
\- Jednokierunkowy (one-way) – tylko użytkownicy w domenie zaufanej mogą uzyskać dostęp do zasobów w domenie ufającej.  
\- Dwukierunkowy (bidirectional) – użytkownicy z obu domen mogą uzyskać dostęp do zasobów.

Uwagi: Trusty często są źle skonfigurowane i mogą tworzyć niezamierzone ścieżki ataku. Fuzje i przejęcia mogą wprowadzać dwukierunkowe trusty z przejętymi firmami, nieświadomie zwiększając ryzyko. Możliwe jest wykonanie ataku (np. Kerberoasting) przeciwko domenie spoza głównej domeny i uzyskanie użytkownika z dostępem administracyjnym w głównej domenie.