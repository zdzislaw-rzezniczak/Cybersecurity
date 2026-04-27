Containment, Eradication, and Recovery Stage

Po zakończeniu dochodzenia (znany typ incydentu i wpływ na biznes) następuje etap powstrzymania, aby zapobiec dalszym szkodom.

Kroki etapu: Zakończenie dochodzenia -> Strategia powstrzymania -> Gromadzenie dowodów (zachowanie dowodów) -> Identyfikacja atakującego hosta -> Eradykacja i odzyskiwanie -> Przywrócenie systemów do normalnego działania.

Uwagi boczne dotyczące powstrzymania: obrazy forensics, zmiana haseł, stosowanie reguł firewall, stosowanie łat systemowych.

Containment (Powstrzymanie)

Działania zapobiegające rozprzestrzenianiu się incydentu. Dzielimy na:

Powstrzymanie krótkoterminowe (short-term containment):  
\- Minimalny wpływ na systemy.  
\- Przykłady: umieszczenie systemu w izolowanej VLAN, wyciągnięcie kabla sieciowego, zmiana nazwy DNS C2 atakującego na system pod naszą kontrolą lub nieistniejący.  
\- Celem jest zyskanie czasu na opracowanie strategii naprawczej.  
\- Umożliwia wykonanie obrazów forensycznych i zachowanie dowodów (podetap tworzenia kopii zapasowej).  
\- Uwaga: wyłączenie systemu wymaga komunikacji z biznesem i odpowiednich zgód.

Powstrzymanie długoterminowe (long-term containment):  
\- Działania trwałe: zmiana haseł użytkowników, stosowanie reguł firewall, wdrożenie HIDS, stosowanie łat systemowych, wyłączanie systemów.  
\- Należy informować biznes i interesariuszy.  
\- Uwaga: łatowanie systemu nie kończy incydentu – wciąż pozostały eradykacja, odzyskiwanie i działania po incydencie.

Eradication (Eradykacja)

\- Konieczna po powstrzymaniu incydentu.  
\- Celem: wyeliminowanie pierwotnej przyczyny i pozostałości po incydencie, aby upewnić się, że przeciwnik opuścił systemy i sieć.  
\- Działania: usunięcie wykrytego malware, odbudowa niektórych systemów, przywrócenie innych z kopii zapasowej.  
\- Możliwość rozszerzenia działań powstrzymujących o dodatkowe łaty (niektóre nie wymagane natychmiastowo).  
\- Często wykonywane dodatkowe działania hardeningowe (nie tylko na dotkniętym systemie, ale czasem w całej sieci).

Recovery (Odzyskiwanie)

\- Przywrócenie systemów do normalnego działania.  
\- Biznes weryfikuje, czy system działa zgodnie z oczekiwaniami i zawiera wszystkie niezbędne dane.  
\- Po weryfikacji systemy wracają do środowiska produkcyjnego.  
\- Po incydencie wszystkie przywrócone systemy podlegają wzmożonemu logowaniu i monitorowaniu (skompromitowane systemy często są ponownie celem).

Typowe podejrzane zdarzenia do monitorowania:  
\- Nietypowe logowania (np. konta użytkowników lub usług, które nigdy wcześniej się tam nie logowały).  
\- Nietypowe procesy.  
\- Zmiany w rejestrze w lokalizacjach często modyfikowanych przez malware.

Czas trwania: w dużych incydentach odzyskiwanie może trwać miesiące, realizowane fazami.  
\- Wczesne fazy: szybkie zwycięstwa (quick wins), eliminacja łatwych celów (low-hanging fruit), zwiększenie ogólnego bezpieczeństwa.  
\- Późniejsze fazy: trwałe, długoterminowe zmiany w celu maksymalnego zabezpieczenia organizacji.