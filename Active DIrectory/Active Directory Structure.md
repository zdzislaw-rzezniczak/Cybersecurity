Active Directory Structure

Active Directory (AD) to usługa katalogowa dla środowisk sieciowych Windows. Jest to rozproszona, hierarchiczna struktura umożliwiająca centralne zarządzanie zasobami organizacji: użytkownikami, komputerami, grupami, urządzeniami sieciowymi, udziałami plików, zasadami grupowymi (GPO), serwerami, stacjami roboczymi i relacjami zaufania (trusts). AD zapewnia uwierzytelnianie i autoryzację w środowisku domeny Windows.

AD to zasadniczo duża baza danych dostępna dla wszystkich użytkowników w domenie, niezależnie od poziomu uprawnień. Podstawowe konto użytkownika AD bez dodatkowych uprawnień może wyliczać większość obiektów w AD, w tym:

\- Komputery w domenie  
\- Użytkowników w domenie  
\- Informacje o grupach  
\- Jednostki organizacyjne (OU - Organizational Units)  
\- Domyślną politykę domeny  
\- Poziomy funkcjonalne domeny  
\- Politykę haseł  
\- Obiekty GPO (Group Policy Objects)  
\- Relacje zaufania między domenami  
\- Listy ACL (Access Control Lists)

Hierarchia AD

AD jest zorganizowany w strukturę drzewiastą:  
\- Forest (las) – na szczycie, zawiera jedną lub więcej domen. Forest jest granicą bezpieczeństwa – wszystkie obiekty są pod kontrolą administracyjną.  
\- Domain (domena) – może zawierać zagnieżdżone poddomeny (child domains lub subdomains).  
\- Organizational Units (OU) – jednostki organizacyjne, mogą zawierać obiekty i podrzędne OU, umożliwiają przypisywanie różnych zasad grupy.

Przykładowa struktura:

INLANEFREIGHT.LOCAL/  
├── ADMIN.INLANEFREIGHT.LOCAL  
│ ├── GPOs  
│ └── OU  
│ └── EMPLOYEES  
│ ├── COMPUTERS  
│ │ └── FILE01  
│ ├── GROUPS  
│ │ └── HQ Staff  
│ └── USERS  
│ └── barbara.jones  
├── CORP.INLANEFREIGHT.LOCAL  
└── DEV.INLANEFREIGHT.LOCAL

Relacje zaufania (Trusts)

\- Domena główna (root domain) może zawierać poddomeny (child domains lub tree root domains).  
\- Dwie domeny lub dwa lasy mogą być połączone relacjami zaufania (częste w organizacjach przeprowadzających wiele przejęć).  
\- Trust dwukierunkowy (bidirectional trust) – użytkownicy w lesie A mogą uzyskiwać dostęp do zasobów w lesie B i odwrotnie.  
\- Domyślnie: poddomeny w lesie A nie mają ustanowionych relacji zaufania z poddomenami w lesie B, nawet jeśli istnieje trust między głównymi domenami. Aby umożliwić bezpośrednią komunikację, należy ustanowić dodatkowy trust.