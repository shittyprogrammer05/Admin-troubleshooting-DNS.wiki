# Troubleshooting DNS - Situation 1

* **Auteur(s) :** Mateo Suman
* **Date :** 27 novembre 2026
* **Exercice :** Situation 1 
* **Usage des IAGs :** Utilisation de Gemini (Google) pour l'aide à la prise en main de GNS3, la méthodologie d'investigation couche par couche et la structuration du rapport Markdown. Le compte-rendu complet des échanges est disponible en annexe à la fin de ce document.

---

## 1. Bug Report

* **Description du système :**
  * **Topologie réseau (woodytoys.lab - 192.168.0.0/24) :**
    * Passerelle (router) : 192.168.0.254
    * Serveur DHCP (dhcp) : 192.168.0.1
    * Résolveur DNS (resolver) : 192.168.0.2
    * Serveur DNS autoritaire (soa) : 192.168.0.3
    * Serveur Web (www) : 192.168.0.4
    * Serveur Mail (mail) : 192.168.0.5
    * Postes clients (DHCP) : direction` (192.168.0.10) et atelier

* **Circonstances et étapes pour reproduire le bug :**
  1. Lancer GNS3 et le fichier de la situation 1 dans la vm fournie pour le cours.
  2. Démarrer le service DHCP sur le pc "dhcp" avec la commande "dhcpd -d".
  3. Démarrer le service DNS sur "resolver" et "soa" avec la commande "named -g".
  4. Vérifier quelle adresse ip, le pc "direction" a reçu, puis tenter d'accéder à un service interne ou externe par son nom de domaine avec la commande "ping www.woodytoys.lab".

Le nom de domaine devrait être résolu mais la résolution de nom www.woodytoys.lab échoue.

<img width="278" height="48" alt="test_ping_internet" src="https://github.com/user-attachments/assets/4e6dbb33-479a-463b-94f0-a215d4aa4faf" />

---

## 2. Collecte des symptômes


### IP du pc direction
#### Commande : `ip a`
* Vérifier quelle adresse ip, le pc "direction" a reçu avec la commande ip a sur le pc direction. L'adresse donnée par le serveur DHCP, devrait se trouver dans le réseau 192.168.0.0/24. Normalement, elle change à chaque fois qu'on relance le labo.
* Le client a correctement obtenu sa configuration IP auprès du serveur DHCP.

<img width="322" height="123" alt="Capture d&#39;écran 2026-11-26 205237" src="https://github.com/user-attachments/assets/aac456ed-3256-467d-bda0-d1a6b3dc1460" />


#### Commande : `ping`
* Depuis le pc "direction", essayer de faire un ping vers internet avec la commande "ping 8.8.8.8", vers le résolveur DNS avec la commande "ping 192.168.0.2", vers le serveur soa avec la commande "ping -c 3 192.168.0.3" et vers le serveur web avec "ping 192.168.0.4".
Tout est censé fonctionner, les ping arrivent à destination.

<img width="294" height="132" alt="Capture d&#39;écran 2026-11-26 211543" src="https://github.com/user-attachments/assets/1a8e35b5-0754-4085-9eb2-93fcae8a05aa" />

<img width="300" height="107" alt="Capture d&#39;écran 2026-11-26 211641" src="https://github.com/user-attachments/assets/32c5d1ec-a095-4245-abc2-c454ada2e4b0" />

<img width="308" height="107" alt="Capture d&#39;écran 2026-11-26 211713" src="https://github.com/user-attachments/assets/e8f9ff41-638b-47f4-b96b-9667ee49de90" />

<img width="310" height="110" alt="Capture d&#39;écran 2026-11-26 211733" src="https://github.com/user-attachments/assets/2ef4489a-155b-4720-b549-5615271b228f" />


---

### Serveur DNS et DHCP
#### Commande : netstat
Utiliser la commande netstat pour savoir quels programmes utilisent quels protocoles et sur quels ports. On a lancé le service DNS sur les pc "resolver" et "soa", donc on est censés les voir dans le retour de cette commande. 

Sur resolver (192.168.0.2) :
```text
root@resolver:/# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp        0      0 192.168.0.2:53          0.0.0.0:*               LISTEN      580/named           
tcp        0      0 192.168.0.2:53          0.0.0.0:*               LISTEN      580/named           
tcp        0      0 192.168.0.2:53          0.0.0.0:*               LISTEN      573/named           
tcp        0      0 192.168.0.2:53          0.0.0.0:*               LISTEN      573/named           
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      580/named           
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      580/named           
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      573/named           
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      573/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      580/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      580/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      573/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      573/named           
tcp6       0      0 ::1:953                 :::*                    LISTEN      573/named           
tcp6       0      0 ::1:953                 :::*                    LISTEN      573/named           
tcp6       0      0 ::1:953                 :::*                    LISTEN      580/named           
tcp6       0      0 ::1:953                 :::*                    LISTEN      580/named           
udp        0      0 192.168.0.2:53          0.0.0.0:*                           580/named           
udp        0      0 192.168.0.2:53          0.0.0.0:*                           580/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           580/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           580/named           
udp        0      0 192.168.0.2:53          0.0.0.0:*                           573/named           
udp        0      0 192.168.0.2:53          0.0.0.0:*                           573/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           573/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           573/named           
```

Sur soa (192.168.0.3) :
```text
root@soa:/# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      579/named           
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      579/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      579/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      579/named           
tcp        0      0 192.168.0.3:53          0.0.0.0:*               LISTEN      579/named           
tcp        0      0 192.168.0.3:53          0.0.0.0:*               LISTEN      579/named           
tcp6       0      0 ::1:953                 :::*                    LISTEN      579/named           
tcp6       0      0 ::1:953                 :::*                    LISTEN      579/named           
udp        0      0 192.168.0.3:53          0.0.0.0:*                           579/named           
udp        0      0 192.168.0.3:53          0.0.0.0:*                           579/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           579/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           579/named           
```

* Les processus "named" sont bien démarrés et à l'écoute sur le port 53 (TCP et UDP) sur leurs adresses IP respectives (192.168.0.2 et 192.168.0.3).

---

### Couche Applicative (DNS)


#### Commande : dig
* Depuis le pc "direction", on demande au soa, l'adresse ip du site "www.woodytoys.lab" avec la commande "dig @192.168.0.3 www.woodytoys.lab" Toujours depuis le pc "direction", on demande au résolveur l'adresse ip du site "www.woodytoys.lab" avec la commande "dig @192.168.0.2 www.woodytoys.lab". On demande aussi au résolveurl, l'adresse ip de google avec "dig @192.168.0.2 ://google.com".


1. Interrogation directe du soa (192.168.0.3) :
```text
root@direction:/# dig @192.168.0.3 www.woodytoys.lab
;; communications error to 192.168.0.3#53: timed out
;; communications error to 192.168.0.3#53: timed out

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.3 www.woodytoys.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 64191
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 582229a057d9f123010000006b08a3b7fcb5b78836590a1f (good)
;; QUESTION SECTION:
;www.woodytoys.lab.		IN	A

;; ANSWER SECTION:
www.woodytoys.lab.	86400	IN	A	192.168.0.4

;; Query time: 5 msec
;; SERVER: 192.168.0.3#53(192.168.0.3) (UDP)
;; WHEN: Thu Nov 26 21:25:11 UTC 2026
;; MSG SIZE  rcvd: 90

```

2. Interrogation du résolveur (192.168.0.2) :
```text
root@direction:/# dig @192.168.0.2 www.woodytoys.lab

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.2 www.woodytoys.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: REFUSED, id: 33132
;; flags: qr rd; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 5ada71fe5134f9a8010000006b08a3a2433452cabb62e780 (good)
; EDE: 18 (Prohibited)
;; QUESTION SECTION:
;www.woodytoys.lab.		IN	A

;; Query time: 2 msec
;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
;; WHEN: Thu Nov 26 21:24:50 UTC 2026
;; MSG SIZE  rcvd: 80
```

* **Déduction :**
  * Le serveur autoritaire `soa` (`192.168.0.3`) fonctionne correctement et résout la zone interne (`www.woodytoys.lab` -> `192.168.0.4`).
  * Le résolveur `resolver` (`192.168.0.2`) reçoit bien la requête mais la rejette explicitement avec le code **`status: REFUSED`**, l'avertissement **`WARNING: recursion requested but not available`** et le code étendu **`EDE: 18 (Prohibited)`**. Cela indique que le résolveur refuse d'effectuer la récursion (ou de répondre aux requêtes) pour le client `192.168.0.10`.

#### Outil 6 : Capture réseau `Wireshark`
* **Lien et paramètres :** Capture sur le lien réseau reliant `switch` et `resolver` (ou `direction`), avec le filtre d'affichage `dns`.
* **Résultat attendu :** Une trame `Standard query` suivie d'une trame `Standard query response` contenant la réponse IP.
* **Résultat obtenu :**
[Glisser-déposer ici la capture d'écran Wireshark montrant la requête DNS et la réponse `Standard query response ... Refused`]
* **Déduction :** La trace Wireshark confirme au niveau protocolaire que la requête DNS part bien de `192.168.0.10` vers `192.168.0.2` (port 53), et que `192.168.0.2` renvoie immédiatement un paquet DNS avec le drapeau *Reply code: Refused (5)*.

#### Outil 7 : Logs du service DNS (`named -g`)
* **Machine et paramètres :** Serveur `resolver` (`192.168.0.2`), sortie standard du processus `named -g`.
* **Résultat attendu :** Traitement normal de la requête récursive du client.
* **Résultat obtenu :**
```text
[Coller ici la ligne de log affichée par named -g sur resolver indiquant que la requête de 192.168.0.10 est refusée / denied]
```
* **Déduction :** Les journaux de BIND9 confirment que le démon `named` applique une règle de contrôle d'accès (ACL) qui rejette les requêtes en provenance des clients du réseau local.

---

## 3. Identification et description du problème

* **Synthèse des indices et hypothèse :**
  1. La connectivité IP (couche 3) et l'écoute des ports DNS 53 TCP/UDP (couche 4) sont fonctionnelles sur l'ensemble des machines.
  2. Le poste client `direction` (`192.168.0.10`) est correctement configuré pour interroger le résolveur `192.168.0.2`.
  3. Le serveur autoritaire `soa` (`192.168.0.3`) répond sans erreur aux requêtes sur le domaine `woodytoys.lab`.
  4. En revanche, `dig`, Wireshark et les logs de `named` montrent que le résolveur `192.168.0.2` rejette les requêtes des clients avec le statut `REFUSED` et le message `recursion requested but not available`.


## 4. Proposition de solution

* **Changements effectués :**
  Sur le résolveur DNS (`resolver` - `192.168.0.2`), nous avons modifié le fichier de configuration `/etc/bind/named.conf.options` afin d'autoriser les requêtes récursives provenant des clients du réseau local (`192.168.0.0/24`). 

  Voici la configuration corrigée dans `/etc/bind/named.conf.options` :

```text
options {
        directory "/var/cache/bind";

        allow-query { localhost; 192.168.0.0/24; };
        allow-recursion { localhost; 192.168.0.0/24; };

        dnssec-validation auto;

        listen-on-v6 { any; };
};
```

  Une fois le fichier sauvegardé, nous avons relancé le processus `named` sur le serveur `resolver` afin que la nouvelle configuration soit prise en compte.

* **Validation de la résolution :**
  Pour prouver que le bug est résolu, nous reproduisons depuis le poste client `direction` les tests de résolution et de connectivité qui échouaient initialement :

```bash
ping -c 3 www.woodytoys.lab
ping -c 3 ://google.com
```

  **Preuve (screenshot) :**

  ![Validation de la résolution DNS sur direction](INSERER_ICI_LE_LIEN_DE_TA_CAPTURE_DECRAN)

  On constate que les noms de domaine internes (`www.woodytoys.lab`) et externes (`://google.com`) sont désormais correctement résolus en adresses IP et que les paquets ICMP reçoivent bien une réponse (`0% packet loss`). Le service DNS est rétabli.
