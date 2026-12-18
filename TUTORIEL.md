# Tutoriel — configurer PCSX2 sans fichiers propriétaires

**Portée :** ce parcours configure PCSX2 pour la PlayStation 2. Il ne couvre pas la PS1, la PSP, la PS Vita, la PS3, la PS4 ou la PS5.

**Vérification des liens et licence :** 18 décembre 2026. PCSX2 est publié sous GPL-3.0. Ce dépôt est un guide distinct; il ne contient ni l’émulateur ni des jeux, BIOS, clés, fichiers système ou contenus protégés.

## 1. Télécharger depuis la source officielle

1. Ouvrir la page officielle des [versions PCSX2](https://github.com/PCSX2/pcsx2/releases).
2. Choisir la version stable la plus récente et l’archive correspondant à son système; ne pas suivre de miroir, publicité ou lien de téléchargement tiers.
3. Vérifier la somme de contrôle si l’équipe publie une empreinte pour l’asset choisi. Ne pas contourner une alerte de sécurité si l’éditeur ou la signature ne peut pas être vérifié.
4. Installer ou extraire l’application selon les instructions de la version et du système. La page [Documentation PCSX2](https://pcsx2.net/docs/) décrit les options et le dépannage.

Les fichiers de version changent avec les publications; ce guide ne copie ni ne redistribue les binaires. L’émulateur est gratuit. Le matériel, l’assistance ou l’accès réseau nécessaires à une configuration particulière peuvent avoir leurs propres coûts.

## 2. Préparer les fichiers séparément

1. Utiliser uniquement un BIOS extrait de sa propre console PS2 par un moyen légal dans sa juridiction. Le BIOS n’est pas fourni par PCSX2 ni par ce dépôt.
2. Utiliser seulement des images de jeux que l’on est autorisé à créer et utiliser. Ne pas télécharger ou partager de ROM, ISO, BIOS, clé ou sauvegarde protégée depuis un site tiers.
3. Créer sur son ordinateur un dossier local privé pour ces fichiers. Ne pas les placer dans ce dépôt, un dépôt Git public, une issue ou un partage public.
4. Consulter la documentation officielle avant toute extraction; ce tutoriel ne fournit pas de procédure de contournement de protections.

## 3. Premier démarrage

1. Lancer PCSX2 depuis l’installation officielle.
2. Dans l’assistant de première configuration, sélectionner une langue et les paramètres par défaut recommandés pour son système.
3. Lorsque PCSX2 demande le BIOS, sélectionner le dossier local préparé à l’étape 2. Si aucun BIOS légalement obtenu n’est disponible, arrêter ici : ne pas installer un fichier téléchargé ailleurs.
4. Choisir une région cohérente avec son BIOS et sa collection. Les régions et réglages par jeu sont expliqués dans la documentation PCSX2.
5. Garder les réglages graphiques et audio par défaut pour le premier essai. Modifier un seul paramètre à la fois si un problème apparaît.

## 4. Configurer les commandes et la bibliothèque

1. Ouvrir les paramètres de contrôleur et associer les boutons à une manette connectée.
2. Utiliser une configuration simple; tester d’abord les directions, boutons, démarrage et pause.
3. Ajouter uniquement le dossier local qui contient ses propres copies autorisées. Vérifier que les fichiers attendus sont détectés et que les autres dossiers personnels ne sont pas inclus.
4. Lancer un contenu de test que l’on a le droit d’utiliser. Ce dépôt ne fournit pas de jeu de test.
5. Si un titre ne démarre pas, vérifier d’abord la compatibilité dans les informations officielles PCSX2, puis consulter le journal et changer un réglage à la fois. Ne pas télécharger un correctif ou un BIOS depuis un forum non officiel.

## 5. Sauvegardes, confidentialité et dépannage

- Faire des copies de sauvegarde des cartes mémoire et configurations dans un emplacement privé. Tester la restauration sur une copie.
- Les noms de fichiers, chemins, journaux et captures peuvent révéler des informations personnelles; les retirer avant de publier un rapport.
- Ne pas exécuter PCSX2 en administrateur/root sauf nécessité documentée par l’éditeur.
- Pour un plantage, noter la version PCSX2, le système, le matériel et le réglage modifié; éviter de joindre des images de jeu, BIOS ou données de sauvegarde.
- Revenir aux réglages par défaut pour isoler un problème. N’ajouter aucune exception antivirus globale.

## Sources

- [Dépôt officiel PCSX2](https://github.com/PCSX2/pcsx2)
- [Versions officielles et téléchargements](https://github.com/PCSX2/pcsx2/releases)
- [Documentation officielle](https://pcsx2.net/docs/)
- [Licence du code PCSX2 — GPL-3.0](https://github.com/PCSX2/pcsx2/blob/master/COPYING.GPLv3)

Les liens ont été contrôlés le 18 décembre 2026. Vérifier à nouveau les versions, consignes et règles locales avant usage.
