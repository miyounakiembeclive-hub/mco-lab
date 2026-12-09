# Procédure : arrivée et départ d'un utilisateur Linux

Serveur concerné : srv01 (Rocky Linux 10). Commandes à lancer avec un compte du groupe wheel.
Règle : vérifier le résultat de chaque étape avant de passer à la suivante. Une erreur = on s'arrête.

## Arrivée

1. Créer l'utilisateur dans son équipe : `sudo useradd -G <groupe> <login>`
   - administrateur : groupe `wheel`
2. Mot de passe provisoire (8 caractères minimum, pas de mot du dictionnaire) : `sudo passwd <login>`
3. Changement obligatoire à la première connexion : `sudo chage -d 0 <login>`
4. Vérifier : `id <login>` et `sudo chage -l <login>`

## Départ - phase 1 : le jour du départ

1. Verrouiller le mot de passe : `sudo usermod -L <login>`
2. Expirer le compte (bloque aussi les clés SSH) : `sudo chage -E 0 <login>`
3. Retirer de chaque équipe : `sudo gpasswd -d <login> <groupe>`
4. Vérifier : `sudo passwd -S <login>` (doit afficher L) et `id <login>`
5. Transférer ses fichiers d'équipe à un collègue :
   - `sudo find /srv -user <login>`
   - `sudo find /srv -user <login> -exec chown <collegue> {} \;`

## Départ - phase 2 : après la période de conservation

1. Archiver puis supprimer, la suppression ne s'exécute que si l'archive a réussi :
   `sudo tar -czf /root/archive-<login>-$(date +%F).tar.gz /home/<login> && sudo userdel -r <login>`
2. Vérifier : `id <login>` (utilisateur inexistant) et `ls /home`
3. Aucun fichier orphelin : `sudo find / -xdev -nouser 2>/dev/null` (résultat vide)

## Retour d'expérience

- INC-004 : suppression sans archive car tar était absent. Prérequis : `sudo dnf install -y tar`.
