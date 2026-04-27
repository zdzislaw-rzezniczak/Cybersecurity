## Active Directory Research Over the Years

Active Directory jest głównym obszarem badań bezpieczeństwa od około 2014 roku. Poniżej najważniejsze odkrycia i narzędzia:

2021  
\- PrintNightmare – luka RCE w Windows Print Spooler, umożliwiająca przejęcie hostów w środowisku AD.  
\- Shadow Credentials – atak pozwalający użytkownikom z niskimi uprawnieniami na podszywanie się pod innych użytkowników i konta komputerowe.  
\- noPac – atak dający pełną kontrolę nad domeną ze standardowego konta użytkownika.

2020  
\- ZeroLogon – krytyczna luka umożliwiająca podszycie się pod niezałatany kontroler domeny.

2019  
\- Kerberoasting Revisited – nowe podejścia do Kerberoasting (harmj0y, DerbyCon).  
\- RBCD (Resource-Based Constrained Delegation) – techniki wykorzystania (Elad Shamir).  
\- Empire 3.0 (BC Security) – przepisana wersja Python3.

2018  
\- Printer Bug / SpoolSample – wymuszanie uwierzytelniania hostów Windows przez RPC (Lee Christensen).  
\- Rubeus – toolkit do atakowania Kerberos (harmj0y).  
\- Not A Security Boundary: Breaking Forest Trusts – ataki na relacje zaufania między lasami.  
\- DCShadow – technika ataku (Vincent LE TOUX, Benjamin Delpy, Bluehat IL 2018).  
\- Ping Castle – audyt bezpieczeństwa AD (Vincent LE TOUX).

2017  
\- ASREPRoast – atak na konta użytkowników niewymagające preautoryzacji Kerberos.  
\- ACE Up the Sleeve – ataki na listy ACL w AD (\_wald0, harmj0y, Black Hat / DEF CON).  
\- A Guide to Attacking Domain Trusts – enumeracja i ataki na relacje zaufania (harmj0y).

2016  
\- BloodHound – narzędzie do wizualizacji ścieżek ataku w AD (DEF CON 24).

2015  
\- PowerShell Empire – framework.  
\- PowerView 2.0 – narzędzie do rekonesansu AD.  
\- DCSync – atak w ramach mimikatz (Benjamin Delpy, Vincent Le Toux).  
\- CrackMapExec (v1.0.0) – stabilna wersja.  
\- Kerberos Unconstrained Delegation – zagrożenia (Sean Metcalf, Black Hat USA).  
\- Impacket – kolekcja narzędzi Python do ataków AD.

2014  
\- Veil-PowerView (później PowerView.ps1 w PowerSploit).  
\- Kerberoasting – pierwsza prezentacja (Tim Medin, SANS Hackfest 2014).

2013  
\- Responder – zatruwanie LLMNR, NBT-NS, MDNS; przechwytywanie hash-y haseł i ataki SMB Relay (Laurent Gaffie).