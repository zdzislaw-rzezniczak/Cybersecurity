Kerberos, DNS, LDAP, MSRPC

Active Directory wymaga LDAP, Kerberos, DNS i MSRPC do komunikacji i uwierzytelniania.

Kerberos

Domyślny protokół uwierzytelniania dla kont domenowych od Windows 2000. Otwarty standard, umożliwia interoperacyjność. Uwierzytelnianie wzajemne (mutual authentication) – zarówno użytkownik, jak i serwer weryfikują swoją tożsamość. Protokół bezstanowy (stateless) oparty na biletach (tickets) – hasła użytkowników nie są przesyłane przez sieć.

Kontrolery domeny mają KDC (Key Distribution Center), który wydaje bilety.

Proces uwierzytelniania Kerberos:  
1\. Użytkownik loguje się – hasło jest używane do szyfrowania znacznika czasu wysyłanego do KDC. KDC weryfikuje, odszyfrowując go. KDC wydaje TGT (Ticket-Granting Ticket), szyfrując go sekretnym kluczem konta krbtgt.  
2\. KDC na DC sprawdza AS-REQ, weryfikuje użytkownika i tworzy TGT dostarczany użytkownikowi.  
3\. Użytkownik przedstawia TGT do DC, żądając TGS (Ticket Granting Service) dla konkretnej usługi (TGS-REQ). Jeśli TGT jest poprawny, jego dane są kopiowane do TGS.  
4\. TGS jest szyfrowany haszem NTLM konta usługi lub komputera i dostarczany użytkownikowi (TGS_REP).  
5\. Użytkownik przedstawia TGS do usługi. Jeśli poprawny, uzyskuje dostęp do zasobu (AP_REQ).

Port: 88 (TCP i UDP).

DNS

AD DS używa DNS, aby klienci mogli lokalizować kontrolery domeny, a kontrolery domeny mogły komunikować się między sobą. AD utrzymuje bazę usług w postaci rekordów SRV (service records). Dynamic DNS automatycznie aktualizuje wpisy przy zmianie adresu IP.

Proces: klient wysyła zapytanie do DNS, pobiera rekord SRV z nazwą hosta kontrolera domeny, a następnie uzyskuje adres IP kontrolera.

Port: 53 (UDP domyślnie, TCP gdy komunikacja zawodzi lub wiadomości >512 bajtów).

Przykładowe polecenia nslookup:  
\- nslookup NAZWA_DOMENY.LOCAL – pobranie adresów IP wszystkich kontrolerów domeny  
\- nslookup ADRES_IP – odwrotne wyszukiwanie nazwy DNS hosta  
\- nslookup NAZWA_HOSTA – znalezienie adresu IP hosta (z FQDN lub bez)

LDAP (Lightweight Directory Access Protocol)

Open-source'owy, cross-platformowy protokół do uwierzytelniania przeciwko usługom katalogowym (takim jak AD). Relacja AD do LDAP jest jak Apache do HTTP – AD jest serwerem katalogowym używającym protokołu LDAP.

Porty: 389 (LDAP), 636 (LDAPS – LDAP over SSL).

Uwierzytelnianie LDAP przez operację BIND:

\- Simple Authentication: anonimowe, nieuwierzytelnione lub nazwa użytkownika/hasło w żądaniu BIND.  
\- SASL Authentication (Simple Authentication and Security Layer): używa innych usług uwierzytelniania (np. Kerberos) do BIND do serwera LDAP.

Domyślnie wiadomości LDAP są przesyłane w czystym tekście – zalecane szyfrowanie TLS.

MSRPC (Microsoft Remote Procedure Call)

Implementacja RPC przez Microsoft. Systemy Windows używają MSRPC do dostępu do AD przez cztery kluczowe interfejsy RPC:

| Interfejs | Opis |  
|-----------|------|  
| lsarpc | Wywołania RPC do LSA (Local Security Authority). Zarządza lokalną polityką bezpieczeństwa, polityką audytu, uwierzytelnianiem interaktywnym. Używany do zarządzania politykami bezpieczeństwa domeny. |  
| netlogon | Proces Windows do uwierzytelniania użytkowników i innych usług w środowisku domeny. Ciągle działająca usługa w tle. |  
| samr | Remote SAM – zarządzanie bazą kont domeny (użytkownicy, grupy). Używany przez administratorów IT i przez atakujących/pentesterów do rekonesansu (np. BloodHound). Domyślnie wszyscy uwierzytelnieni użytkownicy domeny mogą wykonywać zdalne zapytania SAM. Zabezpieczenie: zmiana klucza rejestru Windows, aby tylko administratorzy mogli wykonywać zdalne zapytania SAM. |  
| drsuapi | Implementuje protokół DRS (Directory Replication Service) do replikacji między kontrolerami domeny. Atakujący mogą użyć drsuapi do utworzenia kopii bazy NTDS.dit i wyodrębnienia hashy haseł wszystkich kont w domenie (Pass-the-Hash lub łamanie offline przez Hashcat). |