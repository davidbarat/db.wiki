cert="sfp-assurance.staging.echonet_2016.crt"
cp /applis/cert/$cert .
KDB=`ls *kdb`
gsk7cmd -cert -add -file /applis/cert/Root.cer -db $KDB -pw assurance -label "certifroot"
gsk7cmd -cert -add -file /applis/cert/Applications.cer -db $KDB -pw assurance -label "certifapplications"
gsk7cmd -cert -receive -file $cert -db $KDB -pw assurance
gsk7cmd -cert -list -db $KDB -pw assurance




openssl pkcs12 -export  -inkey Poste_MOE_PROD.key -in "MOE_CARD_PROD.cer" -certfile MOE_CARD_PROD.pem -out MOE_CARD_PROD.pfx 



cat  goal_Poste_MOE.key MOE_CARD_PROD.cer > MOE_CARD_PROD.pem 



certutil -dump MOE_CARD_PROD.pfx 

cat  goal_Poste_MOE.key "2014-2044 BNPP Root.cer" MOE_CARD_PROD.cer > MOE_CARD_PROD.pem



openssl req -noout -text -in goal_Poste_MOE.csr
openssl x509 -text -in MOE_CARD_PROD.pem


openssl req -new -newkey rsa:2048 -nodes -out Poste_MOE_PROD.csr -keyout Poste_MOE_PROD.key -subj "/C=FR/ST=Ile de France/L=Paris/O=BNP PARIBAS SA/OU=IS /CN="MOE_CARD_PROD""
openssl req -new -newkey rsa:2048 -nodes -out dst_PROD.csr -keyout dst_PROD.key -subj "/C=FR/ST=Ile de France/L=Paris/O=BNP PARIBAS SA/OU=IS /CN="DST_PROD""