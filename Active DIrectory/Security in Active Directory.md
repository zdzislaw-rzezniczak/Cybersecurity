Security in Active Directory

Active Directory domyślnie jest projektowany z naciskiem na dostępność i centralne zarządzanie, kosztem bezpieczeństwa. Domyślna instalacja AD brakuje wielu mechanizmów hardeningowych. Kluczowe jest znalezienie równowagi między poufnością (Confidentiality), integralnością (Integrity) i dostępnością (Availability) – triada CIA.

Ogólne środki hardeningowe AD

LAPS (Local Administrator Solution)  
\- Randomizuje i rotuje hasła lokalnego administratora na hostach Windows.  
\- Zapobiega lateral movement.  
\- Hasło rotowane w stałych odstępach (np. 12h, 24h).

Ustawienia polityki audytu (logowanie i monitorowanie)  
\- Wykrywanie nieoczekiwanych zmian lub aktywności (dodawanie użytkownika/komputera, modyfikacja obiektów, zmiana haseł).  
\- Wykrywanie ataków (password spraying, ataki Kerberos).

Ustawienia bezpieczeństwa GPO (Group Policy Objects)

| Kategoria | Opis |  
|-----------|------|  
| Account Policies | Polityka haseł, blokady kont, ustawienia Kerberos (czas życia biletów). |  
| Local Policies | Polityka audytu zdarzeń, przypisania praw użytkownika, ustawienia bezpieczeństwa (sterowniki, konta gość/administrator, nośniki wymienne, dostęp sieciowy). |  
| Software Restriction Policies | Kontrola oprogramowania uruchamianego na hoście. |  
| Application Control Policies (AppLocker) | Blokowanie dostępu do aplikacji/plików (CMD, PowerShell) dla użytkowników, którzy ich nie potrzebują. |  
| Advanced Audit Policy Configuration | Audyt dostępu do plików, logowania/wylogowania, zmian polityki, użycia uprawnień. |

Zarządzanie aktualizacjami (SCCM/WSUS)  
\- WSUS (Windows Server Update Service) – rola na Windows Server do łatania systemów.  
\- SCCM (System Center Configuration Manager) – płatne rozwiązanie z większą funkcjonalnością.  
\- Zapewnia terminowe wdrażanie łat i maksymalne pokrycie.

gMSA (Group Managed Service Accounts)  
\- Konto zarządzane przez domenę dla aplikacji nieinteraktywnych, usług, procesów, zadań automatycznych.  
\- Automatyczne zarządzanie hasłem (120 znaków, regularna zmiana).  
\- Poświadczenia mogą być używane na wielu hostach.

Grupy bezpieczeństwa (Security Groups)  
\- Ułatwiają przypisywanie dostępu do zasobów sieciowych.  
\- Przykłady wbudowanych grup: Account Operators, Administrators, Backup Operators, Domain Admins, Domain Users.  
\- Umożliwiają szczegółowe uprawnienia dla wielu użytkowników jednocześnie.

Separacja kont  
\- Administratorzy powinni mieć dwa oddzielne konta: do codziennej pracy i do zadań administracyjnych (np. sjones i sjones_adm).  
\- Różne hasła dla każdego konta.  
\- Ogranicza skutki kompromitacji hosta (np. phishing).

Polityki haseł + passphrases + 2FA  
\- Hasła 7-8 znaków są łatwe do złamania (Hashcat, password spraying).  
\- Przykład słabego hasła spełniającego złożoność: Welcome1.  
\- Zalecane: passphrases lub długie losowe hasła (menedżer haseł).  
\- Minimalna długość hasła: 12 znaków (dłuższe dla administratorów/kont usług).  
\- MFA dla dostępu RDP.

Ograniczenie używania kont Domain Admin  
\- Konta Domain Admin powinny logować się TYLKO do kontrolerów domeny, NIE do stacji roboczych, jump hostów, serwerów WWW.  
\- Zmniejsza wpływ ataku i potencjalne ścieżki ataku.

Okresowy audyt i usuwanie nieaktywnych użytkowników i obiektów  
\- Usuwanie lub wyłączanie nieużywanych kont (np. stare konta usług z słabymi hasłami).

Audyt uprawnień i dostępu  
\- Okresowa kontrola: prawa lokalnego administratora, liczba Domain Admins/Enterprise Admins, dostęp do udziałów plikowych, członkostwo w uprzywilejowanych grupach.

Polityki audytu i logowanie  
\- Wykrywanie anomalii (wiele nieudanych logowań – password spraying, próby Kerberoasting, enumeracja AD).  
\- Microsoft Audit Policy Recommendations.

Restricted Groups  
\- Konfiguracja członkostwa w grupach przez GPO.  
\- Przykład: kontrolowanie członkostwa w lokalnej grupie administratorów na wszystkich hostach (tylko Administrator i Domain Admins).

Ograniczenie ról serwerowych  
\- Nie instalować dodatkowych ról na wrażliwych hostach (np. IIS na kontrolerze domeny).  
\- Oddzielne serwery: WWW, baza danych, Exchange.

Ograniczenie praw lokalnego administratora i RDP  
\- Ścisła kontrola, którzy użytkownicy mają prawa lokalnego administratora.  
\- Unikać sytuacji, gdzie cała grupa Domain Users ma lokalne prawa admina.  
\- To samo dla praw RDP – zwiększa ryzyko ekspozycji danych i eskalacji uprawnień.