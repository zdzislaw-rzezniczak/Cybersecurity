## Why Active Directory?

Active Directory (AD) to usługa katalogowa dla środowisk sieciowych Windows. Jest to rozproszona, hierarchiczna struktura umożliwiająca centralne zarządzanie zasobami organizacji, takimi jak użytkownicy, komputery, grupy, urządzenia sieciowe, udziały plików, zasady grupowe, urządzenia i relacje zaufania (trusts). AD zapewnia funkcje uwierzytelniania i autoryzacji w środowisku domeny Windows.

Kluczowe fakty:  
\- AD jest zasadniczo dużą, czytelną bazą danych dostępną dla wszystkich użytkowników w domenie, niezależnie od ich poziomu uprawnień.  
\- Podstawowe konto użytkownika AD bez dodatkowych uprawnień może wyliczać większość obiektów w AD.  
\- Około 95% firm z listy Fortune 500 używa Active Directory.  
\- AD jest projektowany z myślą o zgodności wstecznej, wiele funkcji nie jest "bezpiecznych domyślnie" i może być łatwo źle skonfigurowanych.

Zagrożenia:  
\- Operatorzy ransomware coraz częściej celują w AD (np. Conti Ransomware wykorzystał PrintNightmare i Zerologon).  
\- Badacze ciągle znajdują nowe, bardzo ryzykowne ataki na AD, które często wymagają jedynie standardowego użytkownika domeny do uzyskania pełnej kontroli administracyjnej nad całą domeną.

Historia AD:  
\- LDAP, podstawa AD, pojawił się w RFC już w 1971.  
\- AD po raz pierwszy wprowadzono w połowie lat 90., ale stał się częścią Windows Server 2000.  
\- Windows Server 2003 dodał funkcję Forest (las).  
\- Windows Server 2008 wprowadził ADFS (Active Directory Federation Services) dla Single Sign-On (SSO).  
\- Windows Server 2016 dodał migrację do chmury, gMSA (Group Managed Service Accounts) – bezpieczniejszy sposób uruchamiania zadań, aplikacji i usług, rekomendowane zabezpieczenie przed Kerberoasting.  
\- Azure AD Connect (2016) – SSO dla migracji do Microsoft Office 365.

Wnioski dla pentesterów:  
\- AD spotkasz na prawie każdym testu penetracyjnym.  
\- Nawet środowiska hybrydowe i chmurowe nie oznaczają całkowitego zniknięcia lokalnego AD.  
\- Narzędzia są tak skuteczne, jak świadomy jest ich operator – kluczowe jest zrozumienie struktury i funkcji AD.