more 
less
cat /etc/passwd  | more -> 'Q' for more
less /etc/passwd
head /etc/passwd -> tylko pierwsze linie
tail /etc/passwd -> tylko ostatnie linie
cat /etc/passwd | sort
cat /etc/passwd | grep "/bin/bash"
cat /etc/passwd | grep -v "false\|nologin" -> -v wyklucza te wyniki z wyświetlania
cat /etc/passwd | grep -v "false\|nologin" | cut -d":" -f1 Therefore we use the option "-d" and set the delimiter to the colon character (:) and define with the option -f the position in the line we want to output
cat /etc/passwd | grep -v "false\|nologin" | tr ":" " " | column -t -> zamiana dwukropka na spację, column -t tabulatory między wyrazami równe
cat /etc/passwd | grep -v "false\|nologin" | tr ":" " " | awk '{print $1, $NF}' -> awk wyświetla tylko pierwszą i ostatnią kolumnę

sed 's/bin/HTB/g' zamiana 'substitute' bin na HTB wszystkich 'global'

wc -l liczy wystąpienia 

ss -l -4 | grep -v "127\.0\.0" | grep "LISTEN" | wc -l ->   How many services are listening on the target system on all interfaces? (Not on localhost and IPv4 only)  
