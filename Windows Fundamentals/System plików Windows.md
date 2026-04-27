System plików Windows

Typy systemów plików Windows: FAT12, FAT16, FAT32, NTFS, exFAT. FAT12 i FAT16 nie są już używane w nowoczesnych systemach Windows.

FAT32 (File Allocation Table)

Powszechnie używany w pamięciach USB, kartach SD, dyskach twardych. Nazwa "32" oznacza użycie 32 bitów danych do identyfikacji klastrów.

Zalety FAT32:

- Zgodność z wieloma urządzeniami (komputery, kamery, konsole, smartfony, tablety).
    
- Zgodność między systemami operacyjnymi (Windows od 95, macOS, Linux).
    

Wady FAT32:

- Ograniczenie do plików mniejszych niż 4GB.
    
- Brak wbudowanej ochrony danych i kompresji.
    
- Do szyfrowania plików potrzebne narzędzia firm trzecich.
    

NTFS (New Technology File System)

Domyślny system plików Windows od Windows NT 3.1. Lepsze wsparcie dla metadanych i wydajności.

Zalety NTFS:

- Niezawodność – możliwość przywrócenia spójności systemu plików po awarii.
    
- Bezpieczeństwo – szczegółowe uprawnienia dla plików i folderów.
    
- Obsługa bardzo dużych partycji.
    
- Wbudowany dziennik (journaling) – logowanie modyfikacji plików.
    

Wady NTFS:

- Większość urządzeń mobilnych nie obsługuje natywnie NTFS.
    
- Starsze urządzenia multimedialne (TV, kamery) nie obsługują NTFS.
    

Uprawnienia NTFS

Podstawowe typy uprawnień:

| Typ uprawnienia | Opis |
| --- | --- |
| Full Control | Odczyt, zapis, zmiana, usuwanie plików/folderów. |
| Modify | Odczyt, zapis i usuwanie plików/folderów. |
| List Folder Contents | Przeglądanie i listowanie folderów oraz podfolderów, wykonywanie plików. Tylko foldery. |
| Read and Execute | Przeglądanie i listowanie plików oraz podfolderów, wykonywanie plików. |
| Write | Dodawanie plików do folderów i podfolderów, zapis do pliku. |
| Read | Przeglądanie i listowanie folderów oraz podfolderów, przeglądanie zawartości pliku. |
| Traverse Folder | Pozwala lub blokuje możliwość przechodzenia przez foldery w celu dotarcia do innych plików/folderów. |

Dziedziczenie: Pliki i foldery domyślnie dziedziczą uprawnienia z folderu nadrzędnego. Administrator może wyłączyć dziedziczenie i ustawić uprawnienia bezpośrednio.

Icacls (Integrity Control Access Control List)

Narzędzie wiersza poleceń do zarządzania uprawnieniami NTFS.

Wyświetlanie uprawnień:  
icacls C:\\Windows

Ustawienia dziedziczenia:

- (CI) – container inherit (dziedziczenie kontenera)
    
- (OI) – object inherit (dziedziczenie obiektu)
    
- (IO) – inherit only (tylko dziedziczenie)
    
- (NP) – do not propagate inherit (nie propaguj dziedziczenia)
    
- (I) – permission inherited from parent container (uprawnienie odziedziczone)
    

Podstawowe uprawnienia:

- F – full access (pełny dostęp)
    
- D – delete access (dostęp do usuwania)
    
- N – no access (brak dostępu)
    
- M – modify access (modyfikacja)
    
- RX – read and execute access (odczyt i wykonanie)
    
- R – read-only access (tylko odczyt)
    
- W – write-only access (tylko zapis)
    

Przykłady użycia:

```
icacls c:\Users
```

- Nadanie uprawnień: 
    
    ```
    icacls C:\Users /grant joe:f
    ```
    
- Usunięcie uprawnień: 
    
    ```
    icacls C:\Users /remove joe
    ```
    

Uwaga: bez (OI) i (CI) uprawnienia dotyczą tylko wskazanego folderu, a nie podfolderów i plików.