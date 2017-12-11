```
awk 'NR == 5 , NR == 10 {print NR" : " $0 }' fichier
awk -F ":" ' NR==2 {print $1}' /etc/passwd

ssh-copy-id
```