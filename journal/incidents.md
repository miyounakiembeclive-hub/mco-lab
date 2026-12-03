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
