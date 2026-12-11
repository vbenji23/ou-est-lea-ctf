# 🔎 Où est Léa ?

Salle d'enquête CTF de type TryHackMe, jouable entièrement dans le navigateur.

> Léa Marchand, 22 ans, étudiante en photographie, n'est pas rentrée vendredi soir. Elle a laissé des traces numériques partout. Recoupez-les et localisez-la avant la prochaine marée. Le but premier, c'est de la retrouver.

## 🎮 Jouer

- En ligne : activez GitHub Pages (Settings → Pages → branche `main`, dossier `/root`). https://vbenji23.github.io/ou-est-lea-ctf/
- En local : ouvrez simplement `index.html`. Aucune installation, aucun serveur.

## 🧭 Contenu

| Tâche | Thème | Compétences |
|------|-------|-------------|
| 1 | Briefing | Lecture attentive d'un signalement |
| 2 | Empreinte sociale | OSINT, réutilisation de pseudos |
| 3 | La dernière photo | Métadonnées EXIF, conversion de coordonnées GPS |
| 4 | Sauvegarde du téléphone | Forensic mobile, encodage, élimination d'une fausse piste |
| 5 | Réquisition opérateur | Bornage, secteurs et azimuts d'antennes |
| 6 | Transports | Recoupement de journaux de validation |
| 7 | Course contre la marée | Chronologie, contraintes de temps |
| 8 | Intervention | Synthèse finale : localiser Léa |

- 25 questions, 360 points, durée estimée 60 minutes, niveau facile → moyen
- Un poste d'enquête intégré avec 10 applications : Dossier, Pixgram, ForumRuines, LumiCloud, Boîte à outils, Réquisition NordTel, Valibus, Marées, Carte et Plan du fort
- Indices disponibles (−5 points), chronomètre et progression sauvegardés dans le navigateur

## 🛡️ Notes

- Les réponses sont stockées sous forme d'empreintes SHA-256 salées, et le drapeau final est chiffré. Le CTF tourne côté client : jouez le jeu et n'allez pas fouiller le code source.
- **Tout est fictif** : personnes, lieux, entreprises, opérateurs, services de secours et coordonnées. Aucun lien avec des personnes ou des faits réels.
- Projet pédagogique. Les techniques présentées (OSINT, EXIF, bornage) servent à la recherche de personnes disparues et à la sensibilisation à l'empreinte numérique. Elles ne doivent jamais servir à pister quelqu'un sans cadre légal.

## 📜 Licence

MIT. Créé par [vbenji23](https://github.com/vbenji23).
