```
Système d’exploitation
Ubuntu 16.04
Debian 8.x
RedHat 7.2
CentOS 7.x
```
Conf
CPU cores	4
RAM (GB)	16
Cassandra volume size (TB)	500
Cassandra volume write (MB/s)	1
Cassandra volume read (MB/s)	1
Data volume size (TB)	500
Data volume write (MB/s)	1
Data volume read (MB/s)	1
Logs volume size (GB)	100
```
Notes : 
	Un accès à internet est nécessaire pour l’installation du serveur
	Il est possible d’utiliser un serveur en mode SAAS
```
2.	Installation du backend instanna
-Executer la commande suivante en root curl -o setup_product.sh https://setup.instana.io/product && chmod 700 ./setup_product.sh && ./setup_product.sh -a -WWveZTdSd6rsIwDZFkstw
-Éditer le fichier de config /etc/instana/settings.yaml comme suit
```
keys: # Required
    agent: "-WWveZTdSd6rsIwDZFkstw" # (string) Your assigned agent key. This key will be the identifier under which the acceptor package will accept traffic from sending instana agents.
    sales: "0191ca7b-dfe7-4cf6-b878-c42249cec00f" # (string) Your assigned sales key. This key identifies you and your Trial-/Customer-Deals so you can run multiple Backends independently.
  tenant: # Required
    name: "mnt" # (string) Your assigned tenancy identifier
    unit: "mnt" # (string) Your assigned backend identifier. As described above, multiple backends per tenant are possible.
  hostname: "Nom du serveur" # Required # (string) The hostname of the machine the backend is being installed on. Note: In order to have all the features we provide, please make sure the backend machine can resolve this hostname itself.
```
```
3- Exécuter instana-init



3.	Installation des agents
Pour chaque serveur de l’env de dev exécuter en root la commande suivante
```
curl -o setup_agent.sh https://setup.instana.io/agent && chmod 700 ./setup_agent.sh && ./setup_agent.sh -a -WWveZTdSd6rsIwDZFkstw -e {DNS_Serveur_A_Installer_ci-dessus}:1444
```
-	Démarrer l’agent comme suit systemctl start instana-agent.service

4.	Documentation
La documentation concernant Instana est accessible sur le site : http://docs.instana.io
Les points intéressants pour l'installation  sont les suivants :
Installation on-prem : https://docs.instana.io/quick_start/on_prem/package_based_installation/
Prérequis réseau : https://docs.instana.io/quick_start/on_prem/outbound_network_access_requirements/
Installation d’agent https://instana.atlassian.net/wiki/spaces/DOCS/pages/15630383/The+One+Liner+Method+systems+service
```
