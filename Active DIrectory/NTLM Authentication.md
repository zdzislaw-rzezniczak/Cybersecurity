NTLM Authentication

Active Directory używa kilku metod uwierzytelniania: LM, NT, NTLMv1, NTLMv2. LM i NT to algorytmy haszowania do przechowywania haseł. NTLMv1 i NTLMv2 to protokoły uwierzytelniania zbudowane na tych hashach.

Porównanie protokołów:

| Hash/Protokół | Technika kryptograficzna | Wzajemne uwierzytelnianie | Typ wiadomości | Zaufana strona trzecia |  
|---------------|--------------------------|---------------------------|----------------|------------------------|  
| NTLM | Symetryczna | Nie | Liczba losowa | DC |  
| NTLMv1 | Symetryczna | Nie | MD4 hash, liczba losowa | DC |  
| NTLMv2 | Symetryczna | Nie | MD4 hash, liczba losowa | DC |  
| Kerberos | Symetryczna + asymetryczna | Tak | Zaszyfrowany bilet (DES, MD5) | DC/KDC |

LM (LAN Manager)

Najstarszy mechanizm przechowywania haseł (1987). Domyślnie wyłączony od Windows Vista/Server 2008. Ograniczenia: maksymalnie 14 znaków, brak rozróżniania wielkości liter (konwersja na wielkie), hasło dzielone na dwa 7-znakowe fragmenty, szyfrowanie DES z stringiem KGS!@#\$%. Łatwy do złamania (wystarczy brute force dwóch fragmentów po 7 znaków). Format: 299bd128c1101fd6.

NTHash (NTLM)

Używany w nowoczesnych systemach Windows. Protokół challenge-response z trzema wiadomościami: NEGOTIATE_MESSAGE, CHALLENGE_MESSAGE, AUTHENTICATE_MESSAGE. Przechowywany w SAM lub NTDS.DIT. NT hash = MD4(UTF-16-LE(password)). Obsługuje pełny zestaw znaków Unicode (65 536). Podatny na atak pass-the-hash. Format NT hasha: b4b9b02e6f09a9bd760f388b67351e2b. Pełny NTLM hash:

username:RID:LMhash:NThash:::

Przykład: Rachel:500:aad3c435b514a4eeaad3b935b51304fe:e46b9e548fa0d122de7f59fb6d48eaa2:::

Uwaga: ani LANMAN ani NTLM nie używają soli.

NTLMv1 (Net-NTLMv1)

Używa zarówno NT, jak i LM hash. Serwer wysyła 8-bajtowe wyzwanie (challenge), klient zwraca 24-bajtową odpowiedź. Nie może być użyty do pass-the-hash. Algorytm: DES(K1,C) | DES(K2,C) | DES(K3,C). Przykład hasha: u4-netntlm::kNS:338d08f8e26de93300000000000000000000000000000000:9526fb8c23a90751cdd619b6cea564742e1e4bf33006ba41:cb8086049ec4736c

NTLMv2 (Net-NTLMv2)

Wprowadzony w Windows NT 4.0 SP4, domyślny od Server 2000. Wysyła dwie odpowiedzi na 8-bajtowe wyzwanie: zawiera HMAC-MD5 wyzwania, losowe wyzwanie od klienta i HMAC-MD5 hasła użytkownika. Trudniejszy do złamania niż v1. Przykład hasha: admin::N46iSNekpT:08ca45b7d7ea58ee:88dcbe4446168966a153a0064958dac6:5c7830315c7830310000000000000b45c67103d07d7b95acd12ffa11230e0000000052920b85f78d013c31cdb3b92f5d765c783030

Domain Cached Credentials (MSCache2)

Rozwiązanie problemu braku komunikacji z DC. Host przechowuje ostatnie 10 hashy dla użytkowników domeny, którzy pomyślnie zalogowali się do maszyny. Lokalizacja: HKEY_LOCAL_MACHINE\\SECURITY\\Cache. Nie mogą być użyte w atakach pass-the-hash. Bardzo wolne do złamania (nawet na mocnym sprzęcie). Format: \$DCC2\$10240#bjones#e4e938d12fe5974dc42a90120bd9c90f.

Podsumowanie dla pentesterów: kluczowe jest zrozumienie typów hashy, ich mocnych i słabych stron oraz możliwości ataku (łamanie do czystego tekstu, pass-the-hash, relay).