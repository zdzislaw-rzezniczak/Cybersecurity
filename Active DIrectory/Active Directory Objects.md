Active Directory Objects

Obiekt (Object) to dowolny zasób obecny w środowisku Active Directory, np. jednostki organizacyjne (OU), drukarki, użytkownicy, kontrolery domeny.

Użytkownicy (Users)

Użytkownicy w środowisku AD. Są to obiekty liścia (leaf objects) – nie mogą zawierać innych obiektów. Są principalem zabezpieczeń (security principal) – posiadają SID i GUID. Mogą mieć ponad 800 możliwych atrybutów ([m.in](https://m.in/). nazwa wyświetlana, czas ostatniego logowania, data ostatniej zmiany hasła, adres e-mail, opis, menedżer, adres). Kluczowy cel atakujących – dostęp nawet do konta z niskimi uprawnieniami umożliwia enumerację całej domeny/lasu.

Kontakty (Contacts)

Reprezentują użytkownika zewnętrznego. Zawierają atrybuty informacyjne (imię, nazwisko, adres e-mail, numer telefonu). Obiekty liścia. NIE są principalem zabezpieczeń – nie mają SID, tylko GUID.

Drukarki (Printers)

Wskazują na drukarkę dostępną w sieci AD. Obiekt liścia, nie jest principalem zabezpieczeń (tylko GUID). Atrybuty: nazwa drukarki, informacje o sterowniku, numer portu.

Komputery (Computers)

Dowolny komputer przyłączony do sieci AD (stacja robocza lub serwer). Obiekty liścia (nie zawierają innych obiektów). Są principalem zabezpieczeń – posiadają SID i GUID. Pełny dostęp administracyjny do komputera (konto NT AUTHORITY\\SYSTEM) daje podobne uprawnienia jak standardowe konto domenowe.

Udostępnione foldery (Shared Folders)

Wskazują na udostępniony folder na określonym komputerze. Mogą mieć restrykcyjną kontrolę dostępu. NIE są principalem zabezpieczeń (tylko GUID). Atrybuty: nazwa, lokalizacja w systemie, prawa dostępu.

Grupy (Groups)

Obiekt kontenera – może zawierać inne obiekty (użytkowników, komputery, inne grupy). Jest principalem zabezpieczeń – posiada SID i GUID. Służą do zarządzania uprawnieniami. Często występują grupy zagnieżdżone (nested groups) – grupa dodana jako członek innej grupy. Narzędzie BloodHound pomaga odkrywać ścieżki ataku związane z członkostwem w grupach.

Jednostki organizacyjne (OU - Organizational Units)

Kontener używany do przechowywania podobnych obiektów dla ułatwienia administracji. Używane do delegowania zadań bez nadawania pełnych praw administracyjnych. Przykład: OU Employees z podrzędnymi OU dla działów (Marketing, HR, Finance). Zadania delegowane na poziomie OU: tworzenie/usuwanie użytkowników, modyfikacja członkostwa w grupach, zarządzanie GPO, resetowanie haseł. Przydatne do zarządzania ustawieniami Group Policy dla podzbioru użytkowników/grup.

Domena (Domain)

Struktura sieci AD. Zawiera obiekty (użytkownicy, komputery) zorganizowane w obiekty kontenerów (grupy i OU). Każda domena ma własną oddzielną bazę danych i zestaw polityk. Niektóre polityki są domyślne (np. polityka haseł), inne tworzone według potrzeb.

Kontrolery domeny (Domain Controllers)

"Możgi" sieci AD. Obsługują żądania uwierzytelniania, weryfikują użytkowników w sieci, kontrolują dostęp do zasobów. Wymuszają polityki bezpieczeństwa i przechowują informacje o każdym innym obiekcie w domenie.

Witryny (Sites)

Zbiór komputerów w jednej lub wielu podsieciach połączonych łączami o wysokiej przepustowości. Używane do wydajnej replikacji między kontrolerami domeny.

Built-in

Kontener przechowujący domyślne grupy w domenie AD. Predefiniowane podczas tworzenia domeny AD.

Zagraniczne podmioty zabezpieczeń (Foreign Security Principals - FSP)

Obiekt tworzony w AD w celu reprezentowania security principal należącego do zewnętrznego lasu (trusted external forest). Tworzony automatycznie po dodaniu security principal z zewnętrznego lasu do grupy w bieżącej domenie. Jest obiektem zastępczym przechowującym SID obiektu z innego lasu. Przechowywany w kontenerze ForeignSecurityPrincipals.