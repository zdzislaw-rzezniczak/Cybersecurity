Introduction to Windows

Znajomość systemów Windows i Linux jest kluczowa w testach penetracyjnych, zarówno w środowiskach lokalnych, jak i w chmurze.

System operacyjny Windows

Pierwsza wersja: 20 listopada 1985 (graficzna powłoka dla MS-DOS). Windows 95 – pierwsza pełna integracja Windows i DOS, wbudowana obsługa Internetu, przeglądarka Internet Explorer. Kolejne wersje: XP, Vista, 8, 11.

Windows Server:  
\- 1993: Windows NT 3.1 Advanced Server  
\- Windows 2000: Active Directory, MMC, dynamiczne dyski  
\- Server 2003: role serwerowe, wbudowana zapora, VSS  
\- Server 2008: failover clustering, Hyper-V, Server Core, Event Viewer  
\- Server 2016, 2019: Kubernetes, kontenery Linux, zaawansowane funkcje bezpieczeństwa

Wsparcie: Windows Server 2008 i 2012 osiągnęły koniec wsparcia 14 stycznia 2020. Obecnie wspierane są Server 2012 R2 i nowsze. Microsoft wydawał łatki out-of-band dla starszych wersji z powodu krytycznych podatności (EternalBlue).

Wersje Windows i numery wersji:

| Nazwa systemu | Numer wersji |
| --- | --- |
| Windows NT 4 | 4.0 |
| Windows 2000 | 5.0 |
| Windows XP | 5.1 |
| Server 2003, 2003 R2 | 5.2 |
| Vista, Server 2008 | 6.0 |
| Windows 7, Server 2008 R2 | 6.1 |
| Windows 8, Server 2012 | 6.2 |
| Windows 8.1, Server 2012 R2 | 6.3 |
| Windows 10, Server 2016, Server 2019 | 10.0 |

Polecenia PowerShell do pobierania informacji o systemie:

```
Get-WmiObject -Class win32_OperatingSystem | select Version,BuildNumber
```

Przydatne klasy WMI:  
\- Win32_Process – lista procesów  
\- Win32_Service – lista usług  
\- Win32_Bios – informacje o BIOS

Dostęp do Windows

Dostęp lokalny: bezpośrednia praca na komputerze (klawiatura, mysz, ekran).

Dostęp zdalny: dostęp do komputera przez sieć. Popularne technologie:  
\- VPN (Virtual Private Networks)  
\- SSH (Secure Shell)  
\- FTP (File Transfer Protocol)  
\- VNC (Virtual Network Computing)  
\- WinRM (Windows Remote Management / PowerShell Remoting)  
\- RDP (Remote Desktop Protocol)

Remote Desktop Protocol (RDP)

Architektura klient-serwer. Domyślny port logiczny: 3389.

Klient RDP w Windows: Remote Desktop Connection (mstsc.exe). Możliwość zapisywania profili połączeń (.rdp) – pentesterzy mogą szukać tych plików podczas engagementu.

Z Linuxa: xfreerdp (popularne narzędzie w modułach HTB). Inne klienty: Remmina, rdesktop.

&nbsp;

```
xfreerdp /v:10.129.59.104 /u:htb-student /p:Academy_WinFun!
```

```
(Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion") | Select-Object -Property ProductName,DisplayVersion
```