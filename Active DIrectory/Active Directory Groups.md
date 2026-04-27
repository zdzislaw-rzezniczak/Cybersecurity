Active Directory Groups

Grupy to obok użytkowników kluczowe obiekty w Active Directory. Umożliwiają grupowanie podobnych użytkowników i masowe przypisywanie uprawnień i dostępu. Grupy są ważnym celem dla atakujących i pentesterów, ponieważ prawa, które nadają członkom, mogą nie być oczywiste, ale mogą przyznawać nadmierne (nawet niezamierzone) uprawnienia.

Różnica między grupami a jednostkami organizacyjnymi (OU):  
\- OU służą do grupowania użytkowników, grup i komputerów w celu ułatwienia zarządzania i wdrażania ustawień GPO.  
\- Grupy służą przede wszystkim do przypisywania uprawnień dostępu do zasobów.  
\- OU mogą być używane do delegowania zadań administracyjnych (np. resetowanie haseł) bez nadawania dodatkowych praw administracyjnych.

Typy grup

| Typ | Opis |  
|-----|------|  
| Security Groups | Ułatwiają przypisywanie uprawnień i praw do kolekcji użytkowników. Wszyscy użytkownicy w grupie dziedziczą uprawnienia przypisane do grupy. |  
| Distribution Groups | Używane przez aplikacje pocztowe (np. Microsoft Exchange) do dystrybucji wiadomości. Nie można ich używać do przypisywania uprawnień do zasobów. |

Zakresy grup (Group Scopes)

| Zakres | Opis |  
|--------|------|  
| Domain Local Group | Może zarządzać uprawnieniami tylko w domenie, w której została utworzona. Może zawierać użytkowników z INNYCH domen. Może być zagnieżdżana w innych lokalnych grupach, ale NIE w globalnych. |  
| Global Group | Może zawierać tylko konta z domeny, w której została utworzona. Może być dodawana do innych grup globalnych i lokalnych. |  
| Universal Group | Może zarządzać zasobami rozproszonymi w wielu domenach. Przechowywana w Global Catalog (GC). Dodawanie/usuwanie obiektów wyzwala replikację w całym lesie. Zalecane: przechowywanie w nich innych grup (np. globalnych), a nie pojedynczych użytkowników. |

Zasady zmiany zakresu grup:  
\- Global Group → Universal Group: tylko jeśli NIE jest częścią innej grupy globalnej.  
\- Domain Local Group → Universal Group: tylko jeśli NIE zawiera innych grup Domain Local jako członków.  
\- Universal Group → Domain Local Group: bez ograniczeń.  
\- Universal Group → Global Group: tylko jeśli NIE zawiera innych grup Universal jako członków.

Przykłady grup i ich zakresy (PowerShell):  
Get-ADGroup -Filter \* | select samaccountname, groupscope

Wybrane przykłady:  
\- Administrators – DomainLocal  
\- Domain Admins – Global  
\- Enterprise Admins – Universal  
\- Schema Admins – Universal  
\- Domain Users – Global  
\- Domain Computers – Global

Grupy wbudowane vs. niestandardowe

Grupy wbudowane (built-in) są tworzone z zakresem Domain Local Group podczas tworzenia domeny. Tylko konta użytkowników mogą być dodawane do tych grup (brak zagnieżdżania grup). Przykład: Domain Admins (Global) – jeśli organizacja chce dać uprawnienia administracyjne z domeny B na kontrolerze domeny w domenie A, konto musi zostać dodane do wbudowanej grupy Administrators (Domain Local).

Zagnieżdżone członkostwo w grupach (Nested Group Membership)

Domain Local Group może być członkiem innej Domain Local Group w tej samej domenie. Użytkownik może dziedziczyć uprawnienia nie bezpośrednio przypisane do jego konta lub grupy, której jest członkiem, ale poprzez grupę, której członkiem jest jego grupa. Może to prowadzić do niezamierzonych uprawnień.

Narzędzie BloodHound jest szczególnie przydatne do odkrywania takich zależności.

Ważne atrybuty grup

| Atrybut | Opis |  
|---------|------|  
| cn (Common-Name) | Nazwa grupy w AD DS. |  
| member | Które obiekty (użytkownicy, grupy, kontakty) są członkami grupy. |  
| groupType | Liczba całkowita określająca typ grupy i zakres. |  
| memberOf | Lista grup, które zawierają tę grupę jako członka (zagnieżdżone członkostwo). |  
| objectSid | SID grupy – unikalna wartość identyfikująca grupę jako security principal. |