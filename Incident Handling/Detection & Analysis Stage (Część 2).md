Detection & Analysis Stage (Część 2)

Cel dochodzenia: zrozumieć, co się stało i jak do tego doszło. Bez tego działania naprawcze nie zapewnią, że atakujący nie odzyska dostępu tą samą ścieżką.

Proces dochodzenia (cykl 3-etapowy, powtarzany):

1\. Tworzenie i używanie wskaźników kompromitacji (IOCs).  
2\. Identyfikacja nowych tropów i dotkniętych systemów.  
3\. Zbieranie i analiza danych z nowych tropów i systemów.

Szczegóły etapów:

1\. Tworzenie i używanie IOC  
\- IOC (Indicator of Compromise) – oznaka, że incydent wystąpił. Przykłady: adresy IP, hashe plików, nazwy plików.  
\- Standardy opisu IOC: OpenIOC, YARA, STIX (Structured Threat Information eXpression – format JSON do wymiany CTI).  
\- Narzędzia: Mandiant IOC Editor, darmowe narzędzia.  
\- Źródła IOC: np. CISA udostępnia IOCs w formacie STIX.  
\- Uwaga: podczas używania narzędzi do wyszukiwania IOC należy zapobiegać cache'owaniu poświadczeń na potencjalnie skompromitowanych systemach.  
    - WinRM – bezpieczniejsze (logon type 3 – Network Logon, nie cache'uje poświadczeń).  
    - PsExec – przy użyciu jawnych poświadczeń cache'uje je na zdalnej maszynie; bez jawnych poświadczeń (przez bieżącą sesję) – nie cache'uje.

2\. Identyfikacja nowych tropów i dotkniętych systemów  
\- Po wyszukaniu IOC mogą pojawić się trafienia w innych systemach.  
\- Należy eliminować fałszywie pozytywne wyniki (IOC może być zbyt ogólny).  
\- W przypadku dużej liczby trafień – priorytetyzacja systemów, które mogą dostarczyć nowych tropów po analizie.

3\. Zbieranie i analiza danych  
\- Live response (najczęstsze) – zbieranie zestawu danych z działającego systemu, bogatego w artefakty.  
\- Wyłączenie systemu – trudna decyzja, ponieważ dane w pamięci RAM zostaną utracone.  
\- Zasada: minimalna interakcja z systemem, aby nie zmienić dowodów.  
\- Typy analiz: analiza malware, analiza dyskowa, analiza pamięci (coraz ważniejsza przy zaawansowanych atakach).  
\- Łańcuch dowodowy (chain of custody) – niezbędny, jeśli dane mają być dopuszczalne w sądzie.

Zastosowanie AI w wykrywaniu zagrożeń  
\- AI automatyzuje analizę logów i alertów, redukując czas reakcji.  
\- Przykład: Elastic Security "Attack Discovery" – używa generatywnej AI do analizy tysięcy zdarzeń, grupowania alertów i tworzenia historii ataku.  
\- Wykorzystuje LLM (large language models) do identyfikacji zagrożeń, mapowania na MITRE ATT&CK, wskazywania zaangażowanych użytkowników i hostów.  
\- Zastosowania AI w IR:  
    - Automatyczna triaż i priorytetyzacja alertów.  
    - Korelacja incydentów i rekonstrukcja osi czasu.  
    - Automatyczne playbooki odpowiedzi.  
    - Wsparcie w analizie po incydencie i wnioskach.

Podsumowanie części 1 i 2 etapu wykrywania i analizy  
\- Kluczowe: zachowanie skupienia i organizacji.  
\- Prowadzenie osi czasu incydentu.  
\- Dokumentowanie każdego kroku.