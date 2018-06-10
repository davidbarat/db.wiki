 ```
cert="sfp-assurance.staging.echonet_2016.crt"
cp /applis/cert/$cert .
KDB=`ls *kdb`
gsk7cmd -cert -add -file /applis/cert/Root.cer -db $KDB -pw xxx -label "certifroot"
gsk7cmd -cert -add -file /applis/cert/Applications.cer -db $KDB -pw xxx -label "certifapplications"
gsk7cmd -cert -receive -file $cert -db $KDB -pw xxx
gsk7cmd -cert -list -db $KDB -pw xxx
```

```
openssl req -new -newkey rsa:2048 -nodes -out Poste_MOE_PROD.csr -keyout Poste_MOE_PROD.key -subj "/C=FR/ST=PARIS/L=PARIS/O=SBNP PARIBAS, Inc /OU=IS /CN="MOE_CARD_PROD""
openssl pkcs12 -export -in “Nom_du_certificat” -inkey “Nom_du KEY” -out “Nom_du_PFX”
openssl pkcs12 -export -out certif.p12 -inkey myprivatekey.pem -in Certificate-received.pem


cat  goal_Poste_MOE.key MOE_CARD_PROD.cer > MOE_CARD_PROD.pem 
openssl pkcs12 -export  -inkey Poste_MOE_PROD.key -in "MOE_CARD_PROD.cer" -certfile MOE_CARD_PROD.pem -out MOE_CARD_PROD.pfx


certutil -dump MOE_CARD_PROD.pfx
```

```
openssl req -noout -text -in goal_Poste_MOE.csr
openssl x509 -text -in MOE_CARD_PROD.pem
```
```
openssl req -new -newkey rsa:2048 -nodes -out Poste_MOE_PROD.csr -keyout Poste_MOE_PROD.key -subj "/C=FR/ST=Ile de France/L=Paris/O=BNP PARIBAS SA/OU=IS /CN="MOE_CARD_PROD""
openssl req -new -newkey rsa:2048 -nodes -out dst_PROD.csr -keyout dst_PROD.key -subj "/C=FR/ST=Ile de France/L=Paris/O=BNP PARIBAS SA/OU=IS /CN="DST_PROD""
```

```
cd /apps/WebSphere85/AppServer/java_1.7.1_64/jre/lib/security
keytool -import -v -trustcacerts -alias Group_label -file Group.cer -keystore cacerts
keytool -import -v -trustcacerts -alias Application_label -file Application.cer -keystore cacerts
keytool -import -v -trustcacerts -alias Root_label -file Root.cer -keystore cacerts
keytool -import -v -trustcacerts -alias Applications-SHA256_label -file Applications.cer -keystore cacerts
keytool -list  -keystore cacerts | grep label 
```

```
/apps/WebSphere/profiles61/dmgr/config/cells/parva2410555Network
gsk7cmd  -cert -add -file Root.cer -db trust.p12 -pw WebAS -label Root_label
gsk7cmd  -cert -add -file Applications.cer -db trust.p12 -pw WebAS -label Applications_label 
```

```
openssl pkcs12 -in certname.pfx -nocerts -out key.pem -nodes
openssl pkcs12 -in domain.name.pfx -nocerts -nodes -out domain.name.key
```