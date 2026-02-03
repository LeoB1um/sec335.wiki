Git Commands:


git add -A


git commit -m 'message'


git push



Directory and File Operations:


ls


mkdir directory_name


mv source destination


cd directory_name


cat file_name


vi file_name


bash script.sh


history | grep {pattern}



DNS/Networking Commands:


dig axfr <host>


nslookup <host>


nmap -Pn -p <port_number> --open --grepable <IP_range> -oG output_file


nmap -h


nmap -sL <IP_range>


nmap -sL -q <IP_range> -r --dns-servers <IP_address>


nmap -sL -r --dns-servers <IP_address> | grep (pattern)


dig @8.8.8.8 +short <domain_name>


dig @<dns_server> +short <domain_name>


cat zt.txt | awk {print pattern}



Script Execution:


sudo bash script.sh



Pattern Searching with grep:


grep pattern


grep -E pattern


grep -oE pattern


grep -v pattern


grep -e pattern1 -e pattern2