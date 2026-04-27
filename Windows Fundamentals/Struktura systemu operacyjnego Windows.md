Struktura systemu operacyjnego Windows

Katalog główny (root directory): &lt;litera_dysku&gt;:\\ (domyślnie C:). Jest to partycja rozruchowa (boot partition), na której zainstalowany jest system operacyjny.

Struktura katalogów partycji rozruchowej:

| Katalog | Funkcja |
| --- | --- |
| Perflogs | Może przechowywać logi wydajności Windows, domyślnie pusty. |
| Program Files | Na systemach 32-bit: programy 16 i 32-bitowe. Na systemach 64-bit: tylko programy 64-bitowe. |
| Program Files (x86) | Na 64-bitowych edycjach Windows – programy 32 i 16-bitowe. |
| ProgramData | Ukryty folder z danymi niezbędnymi do działania programów (dostepnymi niezależnie od użytkownika). |
| Users | Profile wszystkich użytkowników logujących się do systemu. Zawiera foldery Public i Default. |
| Users\\Default | Szablon domyślnego profilu dla nowych użytkowników. |
| Users\\Public | Udostępnianie plików między użytkownikami. Domyślnie udostępniony w sieci (wymagane konto sieciowe). |
| Users&lt;użytkownik&gt;\\AppData | Ukryty folder z danymi i ustawieniami aplikacji dla danego użytkownika. Zawiera trzy podfoldery: Roaming (dane niezależne od maszyny, synchronizowane), Local (dane specyficzne dla komputera, niesynchronizowane), LocalLow (podobny do Local, ale niższy poziom integralności danych). |
| Windows | Większość plików wymaganych przez system operacyjny. |
| Windows\\System, System32, SysWOW64 | Biblioteki DLL dla podstawowych funkcji Windows i API. System szuka tutaj, gdy program żąda DLL bez ścieżki absolutnej. |
| Windows\\WinSxS | Windows Component Store – kopia wszystkich komponentów Windows, aktualizacji i service packów. |

Polecenia wiersza poleceń do eksploracji:

dir c:\\ /a  
Wyświetla zawartość katalogu C: wraz z plikami i folderami (w tym ukrytymi).

tree "ścieżka"  
Graficznie wyświetla strukturę katalogów.

tree c:\\ /f | more  
Wyświetla wszystkie pliki na dysku C: (rekurencyjnie), strona po stronie.