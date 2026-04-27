NTFS vs. Share Permissions

Windows posiada ponad 70% globalnego rynku systemów operacyjnych na komputerach stacjonarnych, co czyni go głównym celem dla autorów złośliwego oprogramowania.

Protokół SMB (Server Message Block) jest używany w Windows do udostępniania zasobów takich jak pliki i drukarki.

NTFS permissions a share permissions – to nie to samo, ale często dotyczą tego samego udostępnionego zasobu.

Uprawnienia udziału (Share Permissions)

| Uprawnienie | Opis |  
|-------------|------|  
| Full Control | Wszystkie akcje z Change i Read oraz zmiana uprawnień NTFS dla plików i podfolderów |  
| Change | Odczyt, edycja, usuwanie i dodawanie plików oraz podfolderów |  
| Read | Przeglądanie zawartości plików i podfolderów |

Podstawowe uprawnienia NTFS

| Uprawnienie | Opis |  
|-------------|------|  
| Full Control | Dodawanie, edycja, przenoszenie, usuwanie plików i folderów oraz zmiana uprawnień NTFS |  
| Modify | Przeglądanie i modyfikowanie plików i folderów, w tym dodawanie i usuwanie |  
| Read & Execute | Odczyt zawartości plików i wykonywanie programów |  
| List folder contents | Przeglądanie listy plików i podfolderów |  
| Read | Odczyt zawartości plików |  
| Write | Zapis zmian w pliku i dodawanie nowych plików do folderu |  
| Special Permissions | Zaawansowane opcje uprawnień |

Szczegółowe uprawnienia specjalne NTFS

| Uprawnienie | Opis |  
|-------------|------|  
| Traverse folder / execute file | Dostęp do podfolderu nawet przy braku dostępu do zawartości folderu nadrzędnego; wykonywanie programów |  
| List folder/read data | Przeglądanie plików i folderów w folderze nadrzędnym; otwieranie i przeglądanie plików |  
| Read attributes | Przeglądanie podstawowych atrybutów (system, archive, read-only, hidden) |  
| Read extended attributes | Przeglądanie rozszerzonych atrybutów |  
| Create files/write data | Tworzenie plików w folderze i wprowadzanie zmian w pliku |  
| Create folders/append data | Tworzenie podfolderów; dodawanie danych do plików bez nadpisywania |  
| Write attributes | Zmiana atrybutów plików (bez tworzenia plików/folderów) |  
| Write extended attributes | Zmiana rozszerzonych atrybutów |  
| Delete subfolders and files | Usuwanie podfolderów i plików (folder nadrzędny pozostaje) |  
| Delete | Usuwanie folderów nadrzędnych, podfolderów i plików |  
| Read permissions | Odczyt uprawnień folderu |  
| Change permissions | Zmiana uprawnień pliku lub folderu |  
| Take ownership | Przejęcie własności pliku lub folderu (właściciel ma pełne uprawnienia) |

Kluczowe różnice:  
\- Uprawnienia NTFS dotyczą systemu, w którym hostowane są foldery i pliki. Foldery w NTFS domyślnie dziedziczą uprawnienia z folderów nadrzędnych.  
\- Uprawnienia udziału (share permissions) obowiązują, gdy folder jest dostępny przez SMB z innego systemu przez sieć.  
\- Osoba zalogowana lokalnie lub przez RDP uzyskuje dostęp do udostępnionego folderu przez system plików i podlega tylko uprawnieniom NTFS.

Tworzenie udziału sieciowego

1\. Utwórz nowy folder (np. na pulpicie).  
2\. Użyj opcji Advanced Sharing.  
3\. Nazwa udziału domyślnie przyjmuje nazwę folderu.  
4\. Można ograniczyć liczbę jednoczesnych użytkowników.

Listowanie dostępnych udziałów (z Pwnbox):  
smbclient -L ADRES_SERWERA -U nazwa_użytkownika

Łączenie z udziałem:  
smbclient '\\\\ADRES_SERWERA\\Nazwa Udziału' -U nazwa_użytkownika

Zapora Windows Defender Firewall może blokować dostęp do udziału SMB, szczególnie z systemów nienależących do tej samej grupy roboczej (workgroup).

Profile zapory Windows Defender:  
\- Publiczny  
\- Prywatny  
\- Domena

Uwierz warnings: gdy system Windows jest w grupie roboczej, żądania netlogon są uwierz warningsniane przez lokalną bazę SAM. W domenie Windows – przez Active Directory.

Montowanie udziału (z Pwnbox):  
sudo mount -t cifs -o username=użytkownik,password=hasło //adres_ip/"Nazwa Udziału" /ścieżka/montowania

W razie problemów: sudo apt-get install cifs-utils

Narzędzia Windows do monitorowania udziałów:

\- net share – wyświetla wszystkie udostępnione foldery  
Przykład:  
C:\\> net share

\- Computer Management – monitorowanie udziałów, sesji i otwartych plików  
\- Event Viewer – logi dostępu (np. Event ID 5059 dla audytu bezpieczeństwa)