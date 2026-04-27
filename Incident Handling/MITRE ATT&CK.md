### MITRE ATT&CK

MITRE ATT&CK Framework

&nbsp;

![1aa15208e73ee701e7da431cf9438fc2.png](../../_resources/1aa15208e73ee701e7da431cf9438fc2.png)

\### Czym jest MITRE ATT&CK?  
\- \*\*Rodzaj\*\*: Bazowa wiedza o taktykach i technikach adversary (bardziej szczegółowa niż Cyber Kill Chain).  
\- \*\*Format\*\*: Macierz (matrix) – kolumny = taktyki (cele), wiersze/kratki = techniki.  
\- \*\*Zastosowanie\*\*: Modelowanie, wykrywanie i reagowanie na ataki w środowiskach IT (Windows, Linux, macOS, chmura, sieć, urządzenia mobilne).

\---

\### Struktura macierzy

\#### 1. Taktyka (Tactic)  
\- \*\*Definicja\*\*: Wysokopoziomowy cel adversary podczas intruzji.  
\- \*\*Przykłady\*\*:  
    - Initial Access (początkowy dostęp)  
    - Persistence (trwałość)  
    - Privilege Escalation (eskalacja uprawnień)

\#### 2. Technika (Technique)  
\- \*\*Definicja\*\*: Konkretna metoda osiągnięcia taktyki.  
\- \*\*ID\*\*: Np. \`T1105\`, \`T1021\`  
\- \*\*Przykłady\*\*:  
    - \`T1105\` – Ingress Tool Transfer (np. wget, curl)  
    - \`T1021\` – Remote Services (SSH, RDP, SMB)

\#### 3. Sub-technika (Sub-technique)  
\- \*\*Definicja\*\*: Uszczegółowienie techniki (konkretna implementacja lub cel).  
\- \*\*ID\*\*: Rozszerzenie nadrzędnego ID – \`T1003.001\`, \`T1021.002\`  
\- \*\*Przykłady\*\*:  
    - \`T1003.001\` – OS Credentials: LSASS Memory (dumping haseł z pamięci LSASS)  
    - \`T1021.002\` – Remote Services: SMB/Windows Admin Shares

\> Dzięki sub-technikom można precyzyjnie raportować: "Wykryliśmy T1003.001" zamiast ogólnego T1003.

\---

### 📊 Piramida bólu (Pyramid of Pain)

![b53e819780d51fb19befd482c00d7a05.png](../../_resources/b53e819780d51fb19befd482c00d7a05.png)

| Poziom | Typ wskaźnika | Łatwość zmiany przez atakującego | Ból dla atakującego |
| --- | --- | --- | --- |
| 🔻 Podstawa | Hash wartości | Trywialna | Niski |
|     | Adresy IP | Łatwa |     |
|     | Nazwy domen | Prosta |     |
|     | Artifakty sieciowe/hosta | Denerwująca |     |
|     | Narzędzia (Tools) | Trudna |     |
| 🔺 Szczyt | \*\*TTPs (Taktyki, Techniki, Procedury)\*\* | Bardzo trudna | \*\*Maksymalny\*\* |

\#### Przykład:  
\- Blokada IP w C2 (\`T1071\`) → atakujący zmienia serwer → niski ból.  
\- Wykrycie \`T1547.001\` (klucze rejestru startowe) → wyższy koszt zmiany.  
\- Wykrycie TTPs (np. nadużycie PowerShell \`T1059\`, wstrzykiwanie procesów \`T1055\`) → \*\*fundamentalna zmiana operacji\*\* → największy ból.

\---

\### 🛠️ Zastosowania operacyjne  
\- Mapowanie zdarzeń na taktyki/techniki → zrozumienie intencji i kolejnych kroków atakującego.  
\- Priorytetyzacja alertów (techniki atakujące wysokowartościowe aktywa).  
\- Odszukiwanie działań łagodzących (mitigation) i usuwających (containment/eradication).

\---

\### Integracja MITRE ATT&CK z TheHive

\*\*TheHive\*\* – platforma do zarządzania incydentami (case management).

\#### Funkcje:  
\- Tworzenie przypadków (cases) z wielu alertów.  
\- Centralne zarządzanie alertami z różnych urządzeń.  
\- \*\*Import całej macierzy MITRE ATT&CK\*\* (TTPs) do systemu alertów.

\#### Dostęp do TheHive (laboratorium):  
\- \*\*URL\*\*: \`http://TARGET_IP:9000\`  
\- \*\*Logowanie\*\*:  
    - Login: \`htb-analyst\`  
    - Hasło: \`P3n#31337@LOG\`

\#### Przykład z TheHive:  
\- Alert: \*"Possible suspicious access to Windows admin shares"\*  
\- Źródło: Wazuh  
\- Agent: SCDC01 (IP: 172.16.200.50)

\---

\### Przykład mapowania MITRE ATT&CK (incydent)

| Taktyka | Technika | ID  | Opis |
| --- | --- | --- | --- |
| Initial Access | Exploit Public-Facing Application | \`T1190\` | Exploit Confluence CVE |
| Execution | Command and Scripting Interpreter: PowerShell | \`T1059.001\` | PowerShell do pobrania payloadu |
| Persistence | Windows Service | \`T1543.003\` | Usługa Windows dla trwałości |
| Credential Access | LSASS Memory Dumping | \`T1003.001\` | Wyciągnięcie poświadczeń |
| Lateral Movement | Remote Desktop Protocol | \`T1021.001\` | Lateral movement przez RDP |
| Impact | Data Encrypted for Impact | \`T1486\` | Ransomware LockBit |

\---

\### ✅ Podsumowanie

| Aspekt | Wnioski |
| --- | --- |
| Wykrywanie hash/IP | Łatwe do obejścia |
| Wykrywanie TTP (MITRE) | Trudne do obejścia, wysoki koszt atakującego |
| Dojrzałość obrony | Mierzona umiejętnością blokowania TTP, nie wskaźników niskiego poziomu |

MITRE ATT&CK pozwala mówić tym samym językiem co atakujący – i przewidywać ich ruchy.

&nbsp;