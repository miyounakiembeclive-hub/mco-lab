# Journal d'incidents

## INC-001 - Clé SSH ed25519 refusée (2026-12-03)

- **Serveur** : srv01 (Rocky Linux 10.3)
- **Symptôme** : `ssh-keygen -t ed25519` renvoie "ED25519 keys are not allowed in FIPS mode"
- **Diagnostic** : le serveur est en mode FIPS (`/proc/sys/crypto/fips_enabled` = 1)
- **Cause** : FIPS n'autorise que des algorithmes certifiés, ed25519 n'est pas accepté ici
- **Solution** : clé ECDSA 521 bits (`ssh-keygen -t ecdsa -b 521`), conforme FIPS
- **Prévention** : vérifier la politique crypto (`update-crypto-policies --show`) avant de choisir un algorithme

## INC-002 - Commandes exécutées par erreur dans un echo (2026-12-03)

- **Serveur** : srv01
- **Symptôme** : en écrivant le journal avec `echo "..."`, des commandes se sont exécutées (erreurs FIPS et "Permission non accordée")
- **Cause** : entre guillemets doubles, Bash exécute le texte placé entre accents graves (substitution de commande)
- **Solution** : écrire le fichier avec un heredoc protégé (`cat > fichier << 'EOF'`), qui n'interprète rien
- **Prévention** : pour du texte brut, utiliser des guillemets simples ou un heredoc entre apostrophes

## INC-003 - Horloge du serveur en retard de 5 jours (2026-12-08)

- **Serveur** : srv01
- **Symptôme** : fichiers créés le 8 décembre datés du 3 décembre
- **Diagnostic** : `timedatectl` indique "System clock synchronized: no" ; heure système (3 déc.) différente de l'horloge matérielle RTC (8 déc.)
- **Cause** : VM mise en pause dans VMware ; au réveil, l'horloge système est repartie de l'heure de la pause, et chrony ne corrige qu'à petits pas après le démarrage
- **Solution** : `sudo chronyc makestep` pour forcer la remise à l'heure
- **Prévention** : éteindre la VM proprement (`sudo poweroff`) au lieu de la suspendre ; un écart d'horloge de plus de 5 min bloque Kerberos (freeIPA, Active Directory)

## INC-004 - Compte supprimé sans archive (2026-12-10)

- **Serveur** : srv01
- **Symptôme** : `sudo tar -czf ...` renvoie "tar : commande introuvable", puis `userdel -r paul` supprime /home/paul sans sauvegarde
- **Cause** : tar absent de l'installation minimale ; la procédure a continué malgré l'échec d'une étape
- **Impact** : faible, /home/paul ne contenait que des fichiers par défaut ; les fichiers d'équipe avaient été transférés à mkcy011 avant la suppression
- **Solution** : `sudo dnf install -y tar`
- **Prévention** : vérifier le résultat de chaque étape ; enchaîner archive et suppression avec `&&` pour que la suppression ne s'exécute que si l'archive a réussi
