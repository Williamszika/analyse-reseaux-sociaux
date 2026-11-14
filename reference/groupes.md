# Groupes : trouver, rejoindre, partager (mode P)

Pour faire voir les vidéos d'un compte de l'utilisateur au-delà de ses abonnés, dans des groupes où ce partage est permis
(Facebook surtout ; aussi groupes LinkedIn, communautés Reddit, canaux Telegram ou WhatsApp publics).

## 1. Chercher
- Réunir d'abord le public visé : dernière analyse archivée (pays, âges, langue, thèmes qui marchent), `profil.json > regles`.
- Rechercher dans la plateforme (Facebook : barre de recherche → filtre « Groupes ») avec 6 à 10 mots-clés du thème et du public
  (ex. « motivation », « développement personnel », « diaspora ivoirienne », « Abidjan entrepreneurs », « parents africains »),
  et par recherche web (`site:facebook.com/groups <mot-clé>`).
- Pour chaque groupe trouvé, relever sans le rejoindre : nom, lien, public ou privé, membres, publications par jour, langue,
  pays, sujet, ce que disent ses **règles** sur les vidéos, liens et autopromotion (jours permis, fil dédié, interdit),
  questions d'adhésion si elles sont visibles.
- Écarter : groupes qui interdisent l'autopromotion, groupes morts (< 1 publication par jour), groupes de spam (que des liens),
  groupes politiques, religieux, de rencontres ou de vente sans lien avec le thème, et tout groupe contraire aux `regles`.
- Classer par pertinence : public proche, activité réelle (commentaires, pas seulement des liens), partage permis.
  Garder 5 à 10 groupes au plus par série.

## 2. Montrer et demander l'accord
Tableau numéroté : nom, lien, membres, activité, ce que les règles permettent, questions d'adhésion et **réponses préparées**,
règles à accepter (résumé fidèle, lien vers le texte entier). Les réponses aux questions sont vraies et viennent de l'utilisateur
ou de son profil public ; jamais de numéro de téléphone, d'adresse e-mail ni d'autre donnée personnelle sans qu'il la donne
lui-même pour ce groupe ; jamais de fausse réponse pour être accepté.

L'utilisateur valide groupe par groupe ou une liste numérotée explicite (« rejoins le 1, le 3 et le 4 ») :
une fiche `actions.py preparer --type groupe` par groupe, texte = nom, lien, réponses exactes, règles acceptées ;
puis `valider --accord "<ses mots>"`. Son accord couvre l'acceptation des règles du groupe : le dire dans la question.

## 3. Rejoindre
- Avec le compte prévu (page ou profil, comme le groupe l'autorise ; vérifier lequel est connecté).
- Un groupe à la fois, au moins une minute entre deux demandes, 5 demandes par jour au plus.
- Répondre exactement les réponses validées, cocher l'acceptation des règles, envoyer. Si une question ou une règle diffère
  de ce qui a été montré : ne pas envoyer, revenir vers l'utilisateur.
- `fait <id> --lien <url du groupe>` puis noter dans `groupes.json` (voir §5) : `en_attente`, `accepte` ou `refuse`.
- Captcha, vérification d'identité, demande de paiement : s'arrêter et prévenir.

## 4. Partager
- Seulement dans les groupes `accepte`, et seulement ce que leurs règles permettent (jour, fil dédié, format, lien ou non).
- Chaque partage est une action `--type partage` avec accord (texte exact, vidéo, groupe, heure) ; une liste numérotée validée
  vaut un accord par élément.
- Une vidéo par groupe et par semaine au plus ; jamais le même texte collé partout : une phrase d'accroche adaptée au groupe
  et une question pour lancer la discussion ; pas de rafale (au moins 10 minutes entre deux groupes).
- Répondre aux commentaires reçus dans le groupe (mode N). Si un admin retire le partage ou avertit : ne plus partager dans ce
  groupe, le noter.
- Mesurer au relevé suivant : vues venues du partage si la plateforme le montre, commentaires, abonnés gagnés ; garder les
  groupes qui rapportent, quitter (avec accord) ceux qui ne rapportent rien après 3 partages.

## 5. Mémoire : `groupes.json` dans l'espace de données
```json
{"groupes": [{"compte": "facebook_mrzika", "nom": "…", "lien": "…", "membres": 12000, "statut": "accepte",
  "regles": "autopromo le dimanche seulement", "rejoint_le": "2026-11-14", "partages": [{"date": "…", "video": "…", "lien": "…"}]}]}
```
Committer avec le reste des données. Ne jamais copier ce fichier dans un dépôt public.
