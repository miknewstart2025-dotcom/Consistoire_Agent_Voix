# Passation Claude — Agent vocal Moïse (Consistoire)

> **Fichier de reprise pour toute session Claude qui travaille sur ce dépôt.** À lire en entier avant de coder ; à mettre à jour en fin de session (cases à cocher, « Questions pour Mikael », « Journal des sessions »).
> Dernière mise à jour : 15/12/2026. Données Search Console arrêtées au 12/12/2026 (dernières données finales).
> Les règles communes à toutes les sessions sont plus bas (« Règles de travail entre sessions Claude ») : elles s'appliquent ici.

> ⚠️ **Ce dépôt est PUBLIC.** Ne jamais y écrire de secret, de numéro de téléphone, d'adresse e-mail, de donnée personnelle ni de détail d'infrastructure sensible (adresses IP, noms d'hôtes internes). Les secrets vont dans `.env.local` sur le serveur, jamais dans git.

## Le projet en bref

- **Agent vocal « Moïse »** (Python) : agent téléphonique / visio (LiveKit, Zoom, Teams) qui répond à partir d'une base de connaissances construite par des scripts de collecte (`crawl_*.py`, `kb_build.py`, `graph_build.py`), avec une admin Streamlit (`admin.py`).
- Docs : `DEPLOIEMENT.md` (note de reprise : comptes externes, lancement local, déploiement OVH, systemd, réglages, **étapes vers la production par priorité §5**), `moise-capacites.md`, `aprecu-moise.md`, `zoom-teams-bots.md`, `LP voice agent README.md`.
- Le dossier HotelOS a été déplacé dans son propre dépôt (`HotelOS`) le 20/11/2026.

## Suivi SEO

- Pas d'enjeu SEO (agent vocal, pas de site).

## À faire

- [ ] Suivre `DEPLOIEMENT.md` §5 (étapes vers la production, par priorité).
- [ ] Lancer `test_use_cases.py` avant et après chaque modification de la base de connaissances.
- [ ] Vérifier que `.gitignore` exclut bien `.env*`, les artefacts de base de connaissances et les journaux d'appels.

## Idées (proposées par la session du 15/12, à valider avec Mikael)

1. Passer le dépôt en **privé** si le code ou la base de connaissances contient des éléments propres au client (contacts, organigramme) : `crawl_organigramme.py` et `crawl_communautes.py` le laissent penser.
2. Journal des questions sans réponse (anonymisé) pour enrichir la base de connaissances chaque semaine.

## Règles de travail entre sessions Claude (communes à tous les projets)

Mikael travaille avec **une session Claude par projet** (Claude Code web, abonnement Max, ou application). Plusieurs sessions peuvent donc tourner en même temps sur des projets différents, et une session peut en reprendre une autre. Ce fichier est le point de passage entre elles.

### Avant de coder
1. **Lire ce fichier en entier**, puis `git fetch origin && git log --oneline -10 origin/main` et la liste des branches récentes (`git for-each-ref --sort=-committerdate refs/remotes --format='%(committerdate:short) %(refname:short)' | head`). Une branche poussée il y a moins de 24 h = une autre session y travaille peut-être : lire ses commits, ne pas coder sur les mêmes fichiers, demander à Mikael en cas de doute.
2. Lire aussi le `CLAUDE.md` et la documentation citée plus bas.

### Pendant
3. **Une seule session par dépôt à la fois.** Branche courte par sujet (`claude/<sujet>`), fusionnée dans `main` dès qu'elle est testée. Ne jamais reprendre ni réécrire la branche d'une autre session.
4. **`git push` sur `main` = déploiement en production** (Vercel, sauf mention contraire). Ne pousser sur `main` que du code qui compile, testé, et vérifié en ligne après déploiement.
5. Push refusé parce que `main` a avancé : `git fetch origin main && git merge origin/main`, régler les conflits, retester, repousser. **Jamais de `--force` sur `main`.**
6. **Jamais de `Co-Authored-By`** dans les messages de commit : Vercel bloque le déploiement quand un co-auteur n'est pas un compte GitHub (incident de juin 2026, plusieurs heures de blocage). Une ligne `Claude-Session: <lien>` est utile, elle, pour retrouver la session.
7. **Ne jamais modifier les réglages de protection Vercel** (`ssoProtection`, `gitForkProtection`…) ni ajouter de GitHub Actions de déploiement. Les prévisualisations Vercel sont protégées : tester en local ou en production.
8. Ne jamais mettre de secret, de donnée personnelle ou de donnée client dans un commit, un log ou un fichier de doc.

### À la fin de chaque session (obligatoire)
9. Mettre à jour ce fichier : cocher ce qui est fait, ajouter ce qui reste, et **ajouter une ligne au « Journal des sessions »** en bas (date, ce qui a été fait, ce qui est en cours, questions ouvertes). C'est ainsi que les sessions se parlent : la suivante lit le journal.
10. Si une question doit être tranchée par Mikael, l'écrire dans « Questions pour Mikael » plutôt que de deviner.

### Vérifications SEO (méthode commune)
- Search Console est accessible aux sessions qui ont le connecteur (propriétés listées par projet ci-dessous). Toujours comparer deux périodes de même durée, données finales (2-3 jours de retard).
- Vérifier une page en ligne **comme Googlebot** : HTML servi avant JavaScript (canonical, hreflang, `<html lang>`, title, description, un seul `<h1>`), puis après rendu. Attention : un navigateur réglé en anglais peut recevoir une autre langue que Googlebot.
- « Demander une indexation » n'existe pas en API : seul Mikael peut le faire dans Search Console. Par API : resoumettre le sitemap et inspecter les URL.

## Questions pour Mikael

- Ce dépôt doit-il rester public ?

## Journal des sessions

| Date | Session | Fait | En cours / à reprendre |
|---|---|---|---|
| 15/12/2026 | Claude Code web (session SEO multi-sites) | Fichier de passation (dépôt public : aucune donnée sensible) | Suite de `DEPLOIEMENT.md` §5 |
