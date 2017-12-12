https://www.ansible.com

http://docs.ansible.com/ansible/latest/modules_by_category.html

## FILES :
 ```    
 /etc/ansible/hosts 		Default inventory file
 /usr/share/ansible/		Default module Library
 /etc/ansible/ansible.cfg 	Config file, used if present
 ~/.ansible.cfg		User config file, overrides the default config if present
```
# A lire :
http://www.linux-france.org/prj/edu/archinet/systeme/ch13s03.html

## ssh - Génération des clés privées et publiques
Ces clés seront utilisées de manière transparente pour l'utilisateur à chaque commande utilisant le protocole ssh. Lors de la génération de ces clés, vous pouvez également rentrer un mot de passe (passphrase) pour protéger votre clé privée, cette passphrase vous sera alors demandée à chaque connexion. 
Les clés sont générées par la commande suivante. Trois questions vous sont posées. Nous vous conseillons de taper RETURN à la première. A la seconde et à la troisième, vous pouvez entrer votre passphrase qui protégera vos clés. 
```
ssh-keygen -t rsa
```
Deux fichiers : id_rsa et id_rsa.pub sont créés dans le repertoire .ssh de la machine locale. 
La clé publique doit ensuite être ajoutée dans le fichier authorized_keys du répertoire ~/.ssh de la machine distante.
Transfert du fichier contenant la clé publique sur la machine distante
```
cat ~/.ssh/id_rsa.pub | ssh root@<HOSTNAME> "cat - >> ~/.ssh/authorized_keys"
cat ~/.ssh/id_rsa.pub | ssh root@s00vl9966380 "cat - >> ~/.ssh/authorized_keys" 
cat ~/.ssh/id_rsa.pub | ssh root@s00vl9966393 "cat - >> ~/.ssh/authorized_keys" 
```
ATTENTION : pour que la clé soit prise en compte, seul votre login doit avoir les accès en écriture sur les répertoires $HOME et $HOME/.ssh ainsi que sur le fichier $HOME/.ssh/authorized_keys
```
ls -ltrd $HOME $HOME/.ssh $HOME/.ssh/authorized_keys
chmod 600 $HOME $HOME/.ssh $HOME/.ssh/authorized_keys
ls -ltrd $HOME $HOME/.ssh $HOME/.ssh/authorized_keys
```
Commandes de tests :
```
vi /etc/ansible/hosts`
ansible localhost -a "ls -ltr"
ansible s00vl9966380 -a "ls -ltr"
ansible all -a "ls -ltr"
ansible webservers -a "ls -ltr"
ansible all -a "date"
ansible all --become-user=was -a "wasadmin listApp"
ansible all --become-user=was -a "find /apps -name wasadmin"
ansible all -a "su - was -c \"id ; echo toto\" "
ansible all -a "su - was -c \"wasadmin list\" "
ansible webservers -a "su - was -c \"wasadmin list\" "
```

Statut NODEAGENT
`ansible webservers -a "su - was -c \"ps -ef | grep -i nodeagent | grep -v grep\" "`
Arrêt NODEAGENT
`ansible webservers -a "su - was -c \"wasadmin stopNode\" "`
Démarrage NODEAGENT
`ansible webservers -a "su - was -c \"wasadmin startNode\" "`
Statut DMGR
`ansible webservers -a "su - was -c \"ps -ef | grep -i dmgr | grep -v grep\" "`
Arrêt DMGR
`ansible webservers -a "su - was -c \"dmgradmin stop\" "`
Démarrage DMGR
`ansible webservers -a "su - was -c \"dmgradmin start\" "`

- Actions en parallèle
ansible webservers -a "su - was -c \"dmgradmin start\" " -f 20

http://docs.ansible.com/ansible/latest/intro_adhoc.html
- Manipulation de fichiers
copy
`ansible webservers -m copy -a "src=/etc/hosts dest=/tmp/hosts"  `
chmod / chown
```
ansible webservers -a "ls -ltr /tmp/hosts"
ansible webservers -m file -a "dest=/tmp/hosts mode=600 owner=was group=web"
ansible webservers -a "ls -ltr /tmp/hosts"
```
- mkdir
```
ansible webservers -m file -a "dest=/tmp/test/ansible mode=755 owner=was group=web state=directory"
ansible webservers -a "ls -ltrd /tmp/test/ansible"
```
- rm recursif
```
ansible webservers -m file -a "dest=/tmp/test/ansible state=absent"
ansible webservers -a "ls -ltrd /tmp/test/ansible"
```
- Manipulation de package
- Ensure a package is installed, but don’t update it:
`ansible webservers -m yum -a "name=acme state=present" `
- Ensure a package is installed to a specific version:
` ansible webservers -m yum -a "name=acme-1.5 state=present" `
- Ensure a package is at the latest version:
ansible webservers -m yum -a "name=acme state=latest"
- Ensure a package is not installed:
ansible webservers -m yum -a "name=acme state=absent"

- Manipulation de user / group
ansible all -m user -a "name=foo password=<crypted password here>"
ansible all -m user -a "name=foo state=absent"

- Manipulation de source GIT
- Deploy your webapp straight from git:
ansible webservers -m git -a "repo=git://foo.example.org/repo.git dest=/srv/myapp version=HEAD"

- Manipulation de services
- Ensure a service is started on all webservers:
`ansible webservers -m service -a "name=httpd state=started"`
- Alternatively, restart a service on all webservers:
`ansible webservers -m service -a "name=httpd state=restarted"`
- Ensure a service is stopped:
`ansible webservers -m service -a "name=httpd state=stopped"`

- Lancer des commandes en background
- Long running operations can be run in the background, and it is possible to check their status later. For example, to execute long_running_operation asynchronously in the background, with a timeout of 3600 seconds (-B), and without polling (-P):
`ansible all -B 3600 -P 0 -a "/usr/bin/long_running_operation --do-stuff"`
- If you do decide you want to check on the job status later, you can use the async_status module, passing it the job id that was returned when you ran the original job in the background:
ansible web1.example.com -m async_status -a "jid=488359678239.2844"
- Polling is built-in and looks like this:
ansible all -B 1800 -P 60 -a "/usr/bin/long_running_operation --do-stuff"
- The above example says “run for 30 minutes max (-B 30*60=1800), poll for status (-P) every 60 seconds”.

- Check l'état d'un system
ansible all -m setup


Exécution d'un script à distance et récupération du résultat - Exemple sur le Master = script /tmp/test.ksh

1° On le fait à la main, avec chaque commande Ansible :
On copie
`ansible webservers -m copy -a "src=/tmp/test.ksh dest=/apps/test.ksh"`
On met les droits
`ansible webservers -m file -a "dest=/apps/test.ksh mode=700 owner=was group=web"`
On exécute
`ansible webservers -a "su - was -c \"/apps/test.ksh\""`
`ansible webservers --become --become-method=su --become-user=was -a "ksh /apps/test.ksh"`
On récupère la log
`ansible webservers -m fetch -a "src=/tmp/test.log dest=/tmp/ansible/{{ inventory_hostname }}_test.log flat=yes"
On supprime
`ansible webservers -m file -a "dest=/apps/test.ksh state=absent"`
`ansible webservers -m file -a "dest=/tmp/test.log state=absent"`

# 2° On le fait dans un script Ansible, cela donne :
vi /tmp/test_ansible.yml
#==========================================================================
---
- hosts: webservers
  remote_user: root
  tasks:
  - name: Copie du script vers les noeuds
    copy: src=/tmp/test.ksh dest=/apps/test.ksh
  - name: Ajout des droits sur le script
    file: dest=/apps/test.ksh mode=700 owner=was group=web
  - name: Execution sur chaque noeud
    shell: "ksh /apps/test.ksh"
	    become_user: was
	    become_method: su
  - name: Recuperation des logs d execution
    fetch: src=/tmp/test.log dest=/tmp/ansible/{{ inventory_hostname }}_test.log flat=yes
  - name: Suppression du script distant
    file: dest=/apps/test.ksh state=absent
  - name: Suppression des logs distantes
    file: dest=/tmp/test.log state=absent
...

#==========================================================================
ansible-playbook /tmp/test_ansible.yml

# Il faut créér une arborescence pour gérer les fichiers de conf, et d'exploitation Ansible :
http://docs.ansible.com/ansible/latest/playbooks_best_practices.html
# A voir ou et comment on la crée.
# Coupler cette arborescence dans GIT.





# Dependencies

- `MySQL >= 5.6.4/MariaDB >= 5.3`
- `ansible` in `$PATH`
- `git` >= 2.x in `$PATH`

## Dependency installation with Docker

```
docker run -d --name=mysql -p 127.0.0.1:3306:3306 -e MYSQL_ROOT_PASSWORD=my-secret-pw mysql
```

# Install instructions

1. Copy download link for your OS from [Releases](https://github.com/ansible-semaphore/semaphore/releases) page
2. (linux) `curl -L <link> > /usr/bin/semaphore`
3. Run `semaphore -setup`
4. Continue setup (see below for more detail)

Saving semaphore to `/usr/bin` will make it easier to upgrade. Semaphore looks inside `$PATH` for itself (`semaphore`). If it cannot find itself it won't be able to upgrade and you'll need to do it manually.

## Setup

- Mysql credentials, format for host is: `ip:port` (defaults to `127.0.0.1:3306`)
- Playbook path - semaphore will store playbooks there

All parameters are required, setup will ask you if they are correct and if so, write them to `playbook-path/semaphore.json` which you can edit at any time. Playbook path defaults to `/tmp/semaphore` which will be auto-created. The setup script will also test all mysql connections to see whether they work. It will also create the database if it doesn't exist, perform migrations and set up the initial user for you.

# Running

The `PORT` environment variable can be used to change the port on which semaphore listens. Defaults to 3000.

# HTTPs and security

Semaphore uses `http` and you have a few options to secure your installation:

- use semaphore in a VPN or in your office
- set up a reverse proxy like nginx or Caddy with HTTPs. See [nginx example config](https://github.com/ansible-semaphore/semaphore/blob/master/scripts/proxy/nginx.conf)
- use http with cloudflare
- use plain http. (NOT ADVISED, unless you do not care about the contents being exposed)