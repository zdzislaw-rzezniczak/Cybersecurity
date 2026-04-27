## Cyber Kill Chain

![99d15aeca4abedafaa85a63850167c5c.png](../../_resources/99d15aeca4abedafaa85a63850167c5c.png)

### 1\. Reconnaissance (Rozpoznanie)

- **Cel**: Wybór celu i zebranie maksymalnej ilości danych.
    
- **Podział**:
    
    - **Pasywne** (unikanie wykrycia):
        
        - Źródła internetowe: LinkedIn, Instagram, Facebook.
            
        - Strony firmowe, ogłoszenia o pracę, partnerzy.
            
        - Ujawniane informacje: używane antiwirusy, systemy operacyjne, technologie sieciowe.
            
    - **Aktywne**:
        
        - Identyfikacja celu i zakresu.
            
        - Skanowanie otwartych portów i usług.
            
        - Mapowanie całej sieci.
            

### 2\. Weaponize (Uzbrojenie)

- **Cel**: Stworzenie lekkiego i niewykrywalnego malware.
    
- **Charakterystyka**:
    
    - Dostosowane do wykrytego w fazie rozpoznania antywirusa/EDR.
        
    - Zapewnia zdalny dostęp, trwałość (persistence) po restarcie i możliwość wgrywania dodatkowych narzędzi.
        

### 3\. Delivery (Dostarczenie)

- **Metody**:
    
    - **Phishing**: załącznik lub link w e-mailu.
        
    - **Fałszywe strony WWW**: hostowanie exploita lub payloadu (omijanie skanerów poczty), kradzież logów (mirror strony firmowej).
        
    - **Inżynieria społeczna przez telefon**: nakłonienie ofiary do uruchomienia payloadu z zaufanej (fałszywej) strony.
        
    - **Fizycznie**: pozostawione nośniki USB.
        

### 4\. Exploitation (Wykorzystanie)

- **Moment**: Uruchomienie exploita lub payloadu.
    
- **Działanie**: Próba wykonania kodu w celu uzyskania dostępu lub kontroli.
    

### 5\. Installation (Instalacja)

- **Cel**: Uruchomienie i utrzymanie malware w systemie.
    
- **Typowe techniki**:
    
    - **Dropper**: mały kod instalujący i uruchamiający malware.
        
    - **Backdoor**: utrzymanie stałego dostępu dla kolejnych ataków.
        
    - **Rootkit**: ukrywanie obecności przed oprogramowaniem bezpieczeństwa.
        

### 6\. Command & Control (C2)

- **Cel**: Ustanowienie zdalnego kanału kontroli.
    
- **Zaawansowane grupy**: Używają wielu wariantów malware – jeśli jeden zostanie wykryty, inne wciąż działają.
    

### 7\. Action on Objectives (Działanie)

- **Przykłady celów**:
    
    - Eksfiltracja poufnych danych.
        
    - Zdobycie najwyższego poziomu dostępu.
        
    - Wdrożenie ransomware (blokada danych – nie zaleca się płacenia okupu).
        

* * *

### ⚠️ Ważne uwagi

- **Ataki nie są liniowe** – etapy powtarzają się (np. po instalacji następuje ponowne rozpoznanie w poszukiwaniu dalszych celów).
    
- **Cel obrony**: Zatrzymać atakującego jak najwcześniej w łańcuchu.