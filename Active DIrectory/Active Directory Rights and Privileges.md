Active Directory Rights and Privileges

Prawa (rights) i uprawnienia (privileges) to podstawowe elementy zarządzania AD. Różnica:  
\- Rights – dotyczą uprawnień dostępu do obiektu (np. pliku)  
\- Privileges – pozwalają użytkownikowi na wykonanie akcji (np. uruchomienie programu, wyłączenie systemu, resetowanie haseł)

Wbudowane grupy AD (Built-in Groups)

| Nazwa grupy | Opis |
| --- | --- |
| Account Operators | Tworzenie i modyfikacja większości kont (użytkownicy, grupy lokalne i globalne). Nie mogą zarządzać kontem Administrator ani członkami grup Administrators, Server Operators, Account Operators, Backup Operators, Print Operators. |
| Administrators | Pełny, nieograniczony dostęp do komputera lub całej domeny (jeśli na DC). |
| Backup Operators | Tworzenie kopii zapasowych i przywracanie wszystkich plików. Mogą logować się lokalnie do DC i wyłączać komputer. Mogą tworzyć shadow copies bazy SAM/NTDS. |
| DnsAdmins | Dostęp do informacji DNS. Grupa tworzona tylko jeśli rola DNS była kiedykolwiek zainstalowana na DC. |
| Domain Admins | Pełny dostęp do zarządzania domeną. Członkowie są w lokalnej grupie administratorów na wszystkich maszynach dołączonych do domeny. |
| Domain Computers | Wszystkie komputery utworzone w domenie (poza kontrolerami domeny). |
| Domain Controllers | Zawiera wszystkie DC w domenie. Nowe DC są automatycznie dodawane. |
| Domain Guests | Zawiera wbudowane konto Guest. |
| Domain Users | Zawiera wszystkie konta użytkowników w domenie. Nowe konto jest automatycznie dodawane. |
| Enterprise Admins | Pełny dostęp konfiguracyjny w domenie. Istnieje tylko w głównej domenie lasu. Umożliwia zmiany w całym lesie (dodawanie domeny dziecka, tworzenie trustów). |
| Event Log Readers | Odczyt dzienników zdarzeń na lokalnych komputerach. |
| Group Policy Creator Owners | Tworzenie, edycja, usuwanie GPO w domenie. |
| Hyper-V Administrators | Pełny dostęp do wszystkich funkcji Hyper-V. |
| IIS_IUSRS | Wbudowana grupa dla Internet Information Services (IIS 7.0+). |
| Pre-Windows 2000 Compatible Access | Zgodność wsteczna z Windows NT 4.0 i starszymi. Może pozwolić na odczyt AD bez ważnej nazwy użytkownika i hasła. |
| Print Operators | Zarządzanie drukarkami na DC i obiektami drukarek w AD. Mogą ładować złośliwe sterowniki drukarek. |
| Protected Users | Dodatkowa ochrona przed kradzieżą poświadczeń i atakami na Kerberos. |
| Read-only Domain Controllers | Zawiera wszystkie RODC w domenie. |
| Remote Desktop Users | Umożliwia łączenie przez RDP. |
| Remote Management Users | Zdalny dostęp przez WinRM. |
| Schema Admins | Modyfikacja schematu AD. Istnieje tylko w głównej domenie lasu. |
| Server Operators | Istnieje tylko na DC. Modyfikacja usług, dostęp do SMB, kopie zapasowe na DC. Domyślnie brak członków. |

Przykład sprawdzenia grupy Server Operators (PowerShell):

```
Get-ADGroup -Identity "Server Operators" -Properties *
```

Przykład sprawdzenia członków Domain Admins:

```
Get-ADGroup -Identity "Domain Admins" -Properties * | select DistinguishedName,GroupCategory,GroupScope,Name,Members
```

Przypisywanie praw użytkownika (User Rights Assignment)

Ważne uprawnienia (privileges) z perspektywy bezpieczeństwa:

| Uprawnienie | Opis |
| --- | --- |
| SeRemoteInteractiveLogonRight | Prawo do logowania przez RDP. |
| SeBackupPrivilege | Tworzenie kopii zapasowych systemu. Można uzyskać kopie SAM, SYSTEM, NTDS.dit. |
| SeDebugPrivilege | Debugowanie i dostosowywanie pamięci procesu. Możliwość odczytu LSASS (np. Mimikatz). |
| SeImpersonatePrivilege | Impersonacja tokena uprzywilejowanego konta (np. SYSTEM). Narzędzia: JuicyPotato, PrintSpoofer. |
| SeLoadDriverPrivilege | Ładowanie i rozładowywanie sterowników urządzeń. |
| SeTakeOwnershipPrivilege | Przejęcie własności obiektu (np. pliku lub udziału). |

Sprawdzanie uprawnień bieżącego użytkownika:  
whoami /priv

Uwagi:  
\- Standardowy użytkownik domeny ma zazwyczaj tylko SeChangeNotifyPrivilege i SeIncreaseWorkingSetPrivilege.  
\- Użytkownik uprzywilejowany w niepodniesionej konsoli (non-elevated) nie widzi wszystkich uprawnień – ograniczenie przez UAC (User Account Control).  
\- W podniesionej konsoli (elevated) widoczne są wszystkie uprawnienia (m.in. SeBackupPrivilege, SeDebugPrivilege, SeImpersonatePrivilege).  
\- Użytkownik z grupy Backup Operators ma m.in. SeShutdownPrivilege (może wyłączyć DC).

Wnioski dla bezpieczeństwa:  
\- Dostęp do wbudowanych grup powinien być ściśle kontrolowany.  
\- Większość grup powinna pozostać pusta.  
\- Konta dodane do tych grup powinny mieć silne hasła i być oddzielone od codziennych kont administratorów.  
\- Należy monitorować członkostwo w grupach uprzywilejowanych.