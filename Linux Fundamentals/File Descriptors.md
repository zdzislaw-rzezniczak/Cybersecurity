• Data Stream for Input
	• STDIN – 0
 
• Data Stream for Output
	• STDOUT – 1
 
• Data Stream for Output that relates to an error occurring.
	• STDERR – 2
 

find /etc/ -name shadow 2>/dev/null redirecting the file descriptor for the errors to the /dev/null

find /etc/ -name shadow 2>/dev/null > results.txt

find /etc/ -name shadow 2> stderr.txt  1> stdout.txt

find /etc/ -name passwd >> stdout.txt 2>/dev/null

find /etc/ -name *.conf  2>/dev/null | grep systemd > stdout.txt && cat stdout.txt

dpkg -l | grep -c '^ii'
