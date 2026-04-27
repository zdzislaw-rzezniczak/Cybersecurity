User and Machine Accounts

Konta użytkowników tworzone są zarówno w systemach lokalnych (spoza AD), jak i w Active Directory, aby umożliwić osobie lub programowi (np. usłudze systemowej) logowanie się do komputera i dostęp do zasobów na podstawie przypisanych im uprawnień. Po zalogowaniu system weryfikuje hasło i tworzy token dostępu, który opisuje kontekst bezpieczeństwa procesu lub wątku i zawiera tożsamość bezpieczeństwa użytkownika oraz członkostwo w grupach.

Konta użytkowników umożliwiają:  
\- logowanie się pracownikom/kontrahentom do komputera i dostęp do zasobów  
\- uruchamianie programów lub usług w określonym kontekście bezpieczeństwa  
\- zarządzanie dostępem do obiektów i ich właściwości (udziały sieciowe, pliki, aplikacje)

Konta lokalne (Local Accounts)

Przechowywane lokalnie na danym serwerze lub stacji roboczej. Uprawnienia przyznane na tym hoście działają tylko na nim, nie w całej domenie. Są principalami zabezpieczeń, ale zarządzają dostępem tylko na samodzielnym hoście.

Domyślne konta lokalne w systemie Windows:

| Konto | Opis |
| --- | --- |
| Administrator | SID: S-1-5-domain-500. Pierwsze konto tworzone przy instalacji Windows. Pełna kontrola nad systemem. Nie można go usunąć ani zablokować, można wyłączyć lub zmienić nazwę. W Windows 10 i Server 2016 domyślnie wyłączone. |
| Guest | Domyślnie wyłączone. Umożliwia tymczasowe logowanie użytkownikom bez konta na komputerze. Puste hasło domyślnie – zalecane pozostawienie wyłączonego. |
| SYSTEM (NT AUTHORITY\\SYSTEM) | Konto używane przez system operacyjny do funkcji wewnętrznych. Nie ma profilu, nie pojawia się w Menedżerze użytkowników. Najwyższy poziom uprawnień na hoście Windows. Pełna kontrola wszystkich plików. |
| Network Service | Predefiniowane konto lokalne używane przez SCM (Service Control Manager) do uruchamiania usług Windows. Prezentuje poświadczenia zdalnym usługom. |
| Local Service | Predefiniowane konto lokalne dla SCM. Skonfigurowane z minimalnymi uprawnieniami, prezentuje anonimowe poświadczenia w sieci. |

Konta domenowe (Domain Users)

Różnią się od lokalnych tym, że uprawnienia są przyznawane z poziomu domeny do zasobów takich jak serwery plików, drukarki, hosty intranetowe. Konta domenowe mogą logować się do dowolnego hosta w domenie.

KRBTGT – specjalne konto lokalne wbudowane w infrastrukturę AD. Działa jako konto usługi dla KDC (Key Distribution Service). Częsty cel atakujących – uzyskanie kontroli nad tym kontem umożliwia nieograniczony dostęp do domeny (np. atak Golden Ticket).

Atrybuty nazewnicze użytkownika (User Naming Attributes)

| Atrybut | Opis |
| --- | --- |
| UserPrincipalName (UPN) | Podstawowa nazwa logowania użytkownika. Konwencjonalnie używa adresu e-mail. |
| ObjectGUID | Unikalny identyfikator użytkownika. Nigdy się nie zmienia, pozostaje unikalny nawet po usunięciu użytkownika. |
| SAMAccountName | Nazwa logowania obsługująca starsze wersje Windows. |
| objectSID | SID użytkownika. Identyfikuje użytkownika i jego członkostwo w grupach. |
| sIDHistory | Zawiera poprzednie SID dla obiektu użytkownika po migracji z innej domeny. |

Przykład pobrania atrybutów użytkownika (PowerShell):

```
Get-ADUser -Identity nazwa_użytkownika
```

Wynik zawiera: DistinguishedName, Enabled, GivenName, Name, ObjectClass, ObjectGUID, SamAccountName, SID, Surname, UserPrincipalName.

Komputer dołączony do domeny vs. niedołączony

| Cecha | Dołączony do domeny | Niedołączony (workgroup) |
| --- | --- | --- |
| Zarządzanie | Centralny punkt zarządzania (DC) | Brak zarządzania przez polityki domeny |
| Polityki | Przez Group Policy | Indywidualne zmiany przez użytkownika |
| Logowanie | Użytkownik domeny może logować się z dowolnego hosta | Konta istnieją tylko na danym hoście |
| Udostępnianie zasobów | Łatwe w przedsiębiorstwie | Skomplikowane poza siecią lokalną |
| Typowe środowisko | Enterprise | Domowe / małe biura na jednym LAN |

Ważne: Konto maszyny (NT AUTHORITY\\SYSTEM) w środowisku AD ma większość takich samych uprawnień jak standardowe konto użytkownika domeny. Uzyskanie dostępu na poziomie SYSTEM (np. przez RCE lub eskalację uprawnień) umożliwia odczyt większości danych w domenie i jest dobrym punktem startowym do enumeracji przed atakami na AD.