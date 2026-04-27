Etap Przygotowania (Część 2)

Ochrona przed incydentami nie jest bezpośrednim obowiązkiem zespołu reagowania, ale zespół powinien znać działania ochronne, aby lepiej rozumieć incydenty i wiedzieć, gdzie szukać śladów.

Zalecane środki ochronne:

DMARC (Domain-based Message Authentication, Reporting & Conformance)  
\- Mechanizm ochrony poczty przed phishingiem, oparty na SPF i DKIM.  
\- Odrzuca e-mały podszywające się pod naszą organizację.  
\- Łatwy i tani we wdrożeniu, ale wymaga dokładnych testów (ryzyko blokowania legalnych e-maili).

Endpoint Hardening i EDR (Endpoint Detection and Response)  
Standardy: CIS, Microsoft baselines. Kluczowe działania:  
\- Wyłącz LLMNR/NetBIOS.  
\- Wdróż LAPS (Local Administrator Password Solution), usuń uprawnienia administracyjne zwykłych użytkowników.  
\- Skonfiguruj PowerShell w trybie ConstrainedLanguage.  
\- Włącz reguły ASR (Attack Surface Reduction) w Microsoft Defender.  
\- Wdróż whitelisting – przynajmniej blokuj wykonywanie z folderów zapisywalnych przez użytkownika (Downloads, Desktop, AppData).  
\- Blokuj typy skryptów: .hta, .vbs, .cmd, .bat, .js.  
\- Używaj zapory sieciowej na hoście – blokuj komunikację workstation-workstation i ruch wychodzący do LOLBinów (Living Off the Land Binaries).  
\- Wdróż EDR – wybieraj produkty integrujące się z AMSI (Antimalware Scan Interface).

Ochrona sieciowa  
\- Segmentacja sieci – izoluj systemy krytyczne, wymagaj połączeń tylko zgodnie z potrzebami biznesowymi.  
\- IDS/IPS (Intrusion Detection System / Intrusion Prevention System) – skuteczne przy przechwytywaniu SSL/TLS.  
\- 802.1x – tylko zatwierdzone urządzenia mogą uzyskać dostęp do sieci.  
\- W chmurze (Azure AD / Microsoft Entra ID): Conditional Access – dostęp tylko z urządzeń zarządzanych przez firmę.

Zarządzanie tożsamością / MFA / hasła  
\- Kradzież poświadczeń uprzywilejowanych to najczęstsza ścieżka eskalacji w Active Directory.  
\- Unikaj słabych, choć złożonych haseł (np. Password1!). Stosuj hasła-frazy (passphrases): np. "i LIK3 my coffeE warm".  
\- MFA (Multi-Factor Authentication) – obowiązkowe dla dostępu administracyjnego do aplikacji i urządzeń.

Skanowanie podatności  
\- Ciągłe skanowanie środowiska.  
\- Remediacja podatności High i Critical.  
\- Jeśli łatki nie mogą być zastosowane – segmentacja podatnych systemów.

Szkolenia z świadomości dla użytkowników  
\- Szkolenie użytkowników, aby rozpoznawali i zgłaszali podejrzane zachowania.  
\- Okresowe testy niespodziewane: fałszywe e-maile phishingowe, podrzucone pendrive'y.

Ocena bezpieczeństwa Active Directory (AD)  
\- Przeprowadzaj oceny z perspektywy atakującego (własny zespół lub third-party).  
\- Eliminuj łatwe ścieżki eskalacji uprawnień.  
\- Administratorzy systemów często nie znają wszystkich odkrytych błędów AD.