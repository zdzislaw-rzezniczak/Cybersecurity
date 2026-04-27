Group Policy

\### Czym jest Group Policy?  
\- \*\*Funkcja systemu Windows\*\* – zaawansowane ustawienia dla użytkowników i komputerów.  
\- \*\*W domenie\*\*: zarządzanie użytkownikami i komputerami w Active Directory (AD).  
\- \*\*Zastosowanie bezpieczeństwa\*\* – kluczowy element strategii \*defense-in-depth\*.  
\- \*\*Ryzyko\*\*: przejęcie praw do GPO → lateral movement, privilege escalation, pełna kompromitacja domeny, persistence.

\---

\## 🧩 Group Policy Objects (GPO)

\### Definicja  
\- Wirtualna kolekcja ustawień polityk dla użytkownika lub komputera.  
\- Każdy GPO ma \*\*unikalną nazwę\*\* i \*\*GUID\*\*.  
\- Można go przypisać (link) do konkretnego \*\*OU\*\*, \*\*domeny\*\* lub \*\*site'u\*\*.  
\- Może być przypisany do wielu kontenerów; kontener może mieć wiele GPO.

\### Przykłady ustawień GPO  
\- Różne polityki haseł (konta serwisowe, admini, zwykli użytkownicy)  
\- Blokowanie nośników USB  
\- Wymuszanie wygaszacza ekranu z hasłem  
\- Ograniczenie dostępu do \`cmd.exe\`, PowerShell  
\- Wymuszanie audytu i logowania  
\- Blokowanie niezatwierdzonego oprogramowania  
\- Wdrażanie oprogramowania w domenie  
\- Banan logowania (logon banner)  
\- Wyłączenie użycia hash-y LM  
\- Skrypty startu/zamknięcia komputera, logowania/wylogowania użytkownika

\### Przykład – domyślne wymagania hasła (Windows Server 2008):  
\- Min. 7 znaków  
\- 3 z 4 kategorii: duże litery, małe litery, cyfry, znaki specjalne

\---

\## 📐 Kolejność przetwarzania GPO (Order of Precedence)

| Poziom | Opis |  
|--------|------|  
| 1. Local Group Policy | Ustawienia lokalne hosta – nadpisywane przez wyższe poziomy |  
| 2. Site Policy | Polityki specyficzne dla lokalizacji fizycznej (kampus, kraj) |  
| 3. Domain-wide Policy | Ustawienia dla całej domeny (np. polityka haseł, banner) |  
| 4. OU Policy | Dla konkretnego OU (role: HR, IT) |  
| 5. Nested OU Policy | Dla zagnieżdżonych OU (np. specyficzne AppLocker dla analityków bezpieczeństwa) |

\> 🔁 \*\*Zasada\*\*: GPO przypisany bezpośrednio do OU jest przetwarzany \*\*jako ostatni\*\* → ma najwyższy priorytet (nadpisuje wyższe poziomy).

\### Dodatkowe zasady:  
\- \*\*Ustawienia komputera\*\* mają wyższy priorytet niż ustawienia użytkownika (przy tym samym ustawieniu).  
\- \*\*Link Order\*\* – im niższa liczba, tym wyższy priorytet (1 > 2 > 3...).

\---

\## 🛠️ Zarządzanie GPO  
\- \*\*Narzędzia\*\*:  
    - Group Policy Management Console (GPMC) – na DC  
    - PowerShell z modułem \`GroupPolicy\`  
\- \*\*Domyślne GPO\*\*:  
    - \`Default Domain Policy\` – najwyższy priorytet, stosowane do wszystkich.  
    - \`Default Domain Controllers Policy\` – dla kontrolerów domeny.

\---

\## ⚙️ Zaawansowane opcje priorytetu

\### Enforced (dawniej No Override)  
\- Ustawienie na GPO na wyższym poziomie = \*\*nie może być nadpisane\*\* przez niższe OU.  
\- Jeśli \`Default Domain Policy\` ma \`Enforced\` → nadpisuje \*\*wszystkie\*\* GPO.

\### Block Inheritance  
\- Ustawione na OU = blokuje dziedziczenie polityk z wyższych poziomów.  
\- \*\*Konflikt\*\*: jeśli obie opcje ustawione → \`Enforced\` wygrywa z \`Block Inheritance\`.

\---

\## ⏱️ Odświeżanie GPO (Refresh Frequency)

| Typ | Domyślny interwał |  
|-----|------------------|  
| Komputery i użytkownicy | Co 90 minut + losowe +/- 30 min (maks. 120 min) |  
| Kontrolery domeny | Co 5 minut |

\- \*\*Ręczne wymuszenie\*\*: \`gpupdate /force\`  
\- \*\*Modyfikacja interwału\*\*: \*Computer Configuration → Policies → Administrative Templates → System → Group Policy → Set Group Policy refresh interval for computers\*  
\- ⚠️ Zbyt częste odświeżanie → przeciążenie sieci.

\---

\## 🔒 Bezpieczeństwo – ataki przez GPO  
Przy prawach do modyfikacji GPO można:  
\- Dodać uprawnienia do kontrolowanego konta.  
\- Dodać lokalnego administratora na hoście.  
\- Utworzyć zaplanowane zadanie złośliwego polecenia (np. reverse shell, dodanie konta, ransomware).

\### Przykład z BloodHound:  
\- \`Domain Users\` → członek \`Authenticated Users\` → uprawnienia \`GenericWrite\`, \`WriteOwner\`, \`WriteDacl\` na GPO \`Disconnect Idle RDP\`.  
\- Skutek: możliwość przejęcia kontroli nad GPO → eskalacja do admina lub Domain Admin.

\---

\## 🧠 Podsumowanie praktyczne

| Koncepcja | Znaczenie dla obrony / ataku |  
|-----------|------------------------------|  
| Priorytet GPO | Niższy link order = wyższy priorytet |  
| \`Enforced\` | Blokada nadpisania – ważne dla krytycznych polityk |  
| \`Block Inheritance\` | Izolacja OU od polityk nadrzędnych |  
| \`gpupdate /force\` | Natychmiastowe wymuszenie polityki |  
| GPO jako wektor ataku | Jeśli masz prawa zapisu do GPO, możesz przejąć domenę |

\> 🔑 \*\*Kluczowa zasada\*\*: Group Policy to nie tylko narzędzie administracji – to potencjalna broń w rękach atakującego. Monitoruj, kto ma prawa do modyfikacji GPO, i regularnie audytuj polityki.