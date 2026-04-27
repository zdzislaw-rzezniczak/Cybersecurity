Detection & Analysis Stage (Część 1)

Etap wykrywania i analizy obejmuje wszystkie aspekty detekcji incydentu: wykorzystanie sensorów, logów, przeszkolonego personelu, udostępnianie informacji i wiedzy, threat intelligence, segmentację architektury oraz widoczność w sieci.

Źródła detekcji:  
\- Pracownik zgłaszający nietypowe zachowanie.  
\- Alert z narzędzia (EDR, IDS, firewall, SIEM).  
\- Aktywności threat hunting.  
\- Powiadomienie z zewnątrz o kompromitacji organizacji.

Poziomy detekcji (kategoryzacja sieci):  
\- Perimeter sieciowy (firewalle, IDS/IPS, DMZ).  
\- Wewnętrzna sieć (lokalne firewalle, HIDS/HIPS).  
\- Endpoint (antywirus, EDR).  
\- Aplikacje (logi aplikacji, logi usług).

Wstępne dochodzenie

Przed zwołaniem zespołu zbieramy informacje:  
\- Data/czas zgłoszenia. Kto wykrył i/lub zgłosił?  
\- Sposób wykrycia.  
\- Rodzaj incydentu (phishing, niedostępność systemu itp.).  
\- Lista dotkniętych systemów.  
\- Kto uzyskał dostęp do systemów i jakie podjęto działania. Czy incydent trwa, czy został zatrzymany?  
\- Lokalizacja fizyczna, system operacyjny, adresy IP, nazwy hostów, właściciel systemu, przeznaczenie systemu, bieżący stan.  
\- Jeśli dotyczy malware: adresy IP, czas i data detekcji, typ malware, dotknięte systemy, eksport złośliwych plików z danymi śledczymi (hash, kopie).

Oś czasu incydentu (timeline)

Sortowanie zdarzeń według czasu wystąpienia (nie według czasu odkrycia). Pomaga w uzyskaniu kontekstu i określeniu, czy nowe dowody są częścią bieżącego incydentu.

Kolumny timeline:  
| Data | Czas zdarzenia | Nazwa hosta | Opis zdarzenia | Źródło danych |

Przykład:  
| Data | Czas zdarzenia | Nazwa hosta | Opis zdarzenia | Źródło danych |  
|------|----------------|-------------|----------------|----------------|  
| 09/09/2021 | 13:31 CET | SQLServer01 | Narzędzie hakera 'Mimikatz' wykryte | Oprogramowanie antywirusowe |

Uwaga: timeline skupia się na zachowaniu atakującego (kiedy nastąpił atak, połączenie sieciowe, pobranie plików itp.).

Narzędzie: TheHive Case Management Platform (przykład z alertami i tworzeniem sprawy).

Ważność i zasięg incydentu - pytania pomocnicze:  
\- Jaki jest wpływ exploitacji?  
\- Jakie są wymagania do exploitacji?  
\- Czy incydentu mogą dotyczyć systemy krytyczne biznesowo?  
\- Czy istnieją sugerowane kroki zaradcze?  
\- Ile systemów zostało dotkniętych?  
\- Czy exploit jest używany w środowisku produkcyjnym (in the wild)?  
\- Czy exploit ma zdolności robaka (worm-like)?

Incydenty o wysokim wpływie lub dużej liczbie systemów wymagają eskalacji.

Poufność i komunikacja  
\- Incydenty są poufne – informacje na zasadzie need-to-know.  
\- Przeciwnikiem może być pracownik firmy.  
\- Komunikacja wewnętrzna i zewnętrzna przez wyznaczoną osobę zgodnie z działem prawnym.  
\- Przy rozpoczęciu dochodzenia: ustalenie oczekiwań, celów, dostępnych źródeł dowodów, szacowanego czasu, możliwości identyfikacji przeciwnika.  
\- Informowanie zarządu o postępach i zmianach.