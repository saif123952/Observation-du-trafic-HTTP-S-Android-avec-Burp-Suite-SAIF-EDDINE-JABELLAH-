# Observation-du-trafic-HTTP-S-Android-avec-Burp-Suite-SAIF-EDDINE-JABELLAH-


Création du Proxy Listener (Binding initial)

Cette capture montre la fenêtre Edit proxy listener dans Burp Suite. Le port configuré est 8080 avec l’option Loopback only (127.0.0.1). Cela signifie que le proxy accepte uniquement les connexions locales. Cette configuration fonctionne si le navigateur est sur la même machine, mais elle doit être modifiée pour permettre à l’Android Emulator d’accéder au proxy via l’adresse IP locale.
![](https://github.com/user-attachments/assets/7a41c27b-1c92-42d9-8685-c20224790592)


Listener actif sur toutes les interfaces

Dans cette image, le proxy listener apparaît actif sur *:8080, ce qui signifie qu’il écoute sur toutes les interfaces réseau. Cette configuration permet aux appareils du réseau local, notamment l’émulateur Android, d’envoyer leur trafic vers Burp Suite via l’adresse IP de la machine hôte. Cette étape est essentielle pour l’interception externe.
![](https://github.com/user-attachments/assets/9a03a1db-a1c0-4f22-9834-40cf1488737c)


Identification de l’adresse IP (ipconfig)

Cette capture montre la commande ipconfig exécutée dans l’invite de commande Windows. L’adresse IPv4 identifiée est 192.168.100.44. Cette adresse correspond à la machine hôte connectée au réseau Wi-Fi et sera utilisée dans la configuration proxy de l’émulateur Android. Cette étape permet d’établir la communication entre l’émulateur et Burp.
![](https://github.com/user-attachments/assets/0e1e138d-a0c6-476a-b546-441bd850e8b1)


Configuration du proxy sur Android Emulator

Dans cette étape, le proxy est configuré manuellement dans les paramètres Wi-Fi de l’Android Emulator. L’adresse saisie est 192.168.100.44 avec le port 8080. Cela signifie que tout le trafic HTTP généré par l’émulateur sera redirigé vers Burp Suite pour analyse. Cette étape valide la connexion entre les deux environnements.
![](https://github.com/user-attachments/assets/ee771549-7635-45ae-8278-3a104db4af61)


Test HTTP avec NeverSSL

Cette capture montre l’accès au site http://neverssl.com
 depuis l’émulateur. Ce site utilise uniquement le protocole HTTP (sans HTTPS), ce qui permet de vérifier facilement si l’interception fonctionne. L’affichage correct de la page confirme que la communication passe bien par le proxy.
![](https://github.com/user-attachments/assets/41a03dc2-5f0a-4d74-8729-ab3c7a329e2e)


Analyse d’une requête capturée (Request / Response)

Cette image montre une requête HTTP capturée dans Burp Suite (onglet Repeater). On observe la méthode GET, les headers HTTP, ainsi que la réponse 200 OK avec le code HTML du site. Cette étape correspond à la lecture analytique d’une requête sans modification, afin de comprendre sa structure (méthode, en-têtes, corps, réponse serveur).
![](https://github.com/user-attachments/assets/69003aa8-2895-4e46-97a9-6456085132da)


Installation d’un certificat (Menu Android)

Cette capture montre le menu “Install a certificate” dans Android avec les options CA certificate, VPN & app user certificate et Wi-Fi certificate. Cette étape prépare l’installation du certificat d’autorité (CA) généré par Burp afin de pouvoir intercepter le trafic HTTPS.
![](https://github.com/user-attachments/assets/e1bfd956-ff57-48a2-b441-c978881d3c34)


Avertissement de sécurité du certificat CA

Dans cette image, Android affiche un message d’avertissement indiquant que l’installation d’un certificat CA peut permettre l’inspection du trafic chiffré. Ce message explique que le propriétaire du certificat pourrait voir les données échangées. Dans le contexte du laboratoire, cette opération est réalisée dans un environnement contrôlé à des fins pédagogiques.
![](https://github.com/user-attachments/assets/fcde9d41-60cf-41ea-a038-dd8c25fab5f2)


Création du projet Burp (Temporary Project)

Cette capture montre l’écran de démarrage de Burp Suite avec l’option Temporary project in memory. Cette configuration permet de travailler sans enregistrer les données sur disque, ce qui est adapté à un environnement de test académique.
![](https://github.com/user-attachments/assets/85f100fd-8691-487b-b2c2-301b770f35f5)


Chargement de la configuration par défaut

Ici, l’option Use Burp defaults est sélectionnée pour charger les paramètres standards. Cela garantit un environnement stable et évite les erreurs de configuration avancée au début du laboratoire.
![](https://github.com/user-attachments/assets/086625f8-22bc-49a3-9682-29046a2fec35)


Dashboard principal (Aucun trafic)

Cette image montre l’interface principale de Burp Suite sans trafic intercepté. Cela confirme que le proxy est opérationnel mais qu’aucune requête n’a encore été envoyée via l’émulateur.
![](https://github.com/user-attachments/assets/b5fa42a4-065a-442f-a6fb-f8ddda16a957)


Onglet Proxy (Intercept désactivé)

Cette capture montre que l’option Intercept is off est activée. Cela signifie que Burp fonctionne en mode passif, capturant le trafic sans le bloquer. Ce mode est recommandé pour une observation pédagogique sans modification des requêtes.
![](https://github.com/user-attachments/assets/801393fe-ae61-4eb8-b5f5-c42e396f5d68)
![](https://github.com/user-attachments/assets/fbe61618-b348-47de-9d26-9b80c8a2a732)



Conclusion du Lab

Ce laboratoire a permis de mettre en place un environnement d’interception réseau en utilisant Burp Suite et un Android Emulator. Les différentes étapes ont couvert la configuration du proxy listener, l’identification de l’adresse IP de la machine hôte, la configuration du proxy sur l’émulateur et la validation par capture de trafic HTTP. L’installation du certificat CA a permis de comprendre le principe d’interception du trafic HTTPS dans un environnement contrôlé. Ce lab renforce la compréhension du fonctionnement des communications web, de la structure des requêtes HTTP et du rôle des certificats dans la sécurisation des échanges réseau.
