# FLC Assistant

**Foundry VTT avec un assistant Claude pour les joueurs.**

FLC Assistant est une copie **non officielle** de [FLC](https://github.com/phenomen/flc)
(Foundry Lightweight Client, de phenomen). On s'en sert exactement comme de FLC pour rejoindre une
partie Foundry VTT. La différence : un bouton **✦ Assistant** ouvre une discussion avec Claude, qui
connaît ta fiche de personnage, les règles du jeu et les notes de la campagne.

> L'auteur de FLC n'y est pour rien : en cas de souci, ne lui demande pas d'aide, ouvre plutôt un
> ticket ici (onglet *Issues*).

## ⬇️ Télécharger

**[Dernière version : page des téléchargements](../../releases/latest)**, fichier
`FLC_Assistant_<version>_Windows.msi`.

Les numéros de version se lisent ainsi : `8.0.0.5-a` = FLC 8.0.0, version n° 5 de l'assistant,
« -a » pour assistant.

## Ce qu'il sait faire

| | |
| --- | --- |
| **Relire ta fiche** | Erreurs, incohérences, oublis (bonus, CA, sorts préparés…). |
| **T'aider à choisir** | Répartition des points, montée de niveau, dons, sorts. |
| **Te conseiller avec ce que tu as** | « Je cherche un sort offensif », « comment ralentir cet adversaire » : il part de tes sorts préparés, emplacements, objets et aptitudes. |
| **Expliquer les règles** | Du système choisi en haut du panneau (par défaut, celui de la partie). |
| **Répondre sur l'histoire** | À partir des journaux que tu coches dans **Notes**, du tchat si tu coches **Tchat**. |
| **Consulter les compendiums** | Il cherche, parcourt et lit les compendiums que ton compte voit ; il peut te proposer un bouton 📖 pour ouvrir une entrée. |
| **Voir la table et le combat** | Tel que ton compte le voit : les autres joueurs, l'ordre du combat et le tour actuel, les adversaires visibles et leur distance, tes cibles. Rien de caché. |
| **Lancer un sort, attaquer, utiliser une aptitude** | « Je lance une boule de feu sur l'ogre » : il vérifie (sort préparé, emplacement, ton tour, distance), te demande des précisions si besoin, puis propose un bouton 🪄 qui fait comme un clic sur ta fiche. |
| **Lancer des dés, changer tes réglages** | Boutons 🎲 et ⚙, avec la visibilité du jet (public, MJ, aveugle…). **Rien ne se fait sans ton clic**, sauf les dés si tu coches « Dés sans clic ». |
| **Liens vers la partie** | Les personnages, objets, sorts, journaux et entrées de compendium cités deviennent des liens 📄 qui ouvrent la vraie fiche dans Foundry (si ton compte a le droit de la voir) ; les images, des liens 🖼. |
| **Suivre la partie** (au choix) | 🔔 alertes (ton tour, PV, concentration…), 🎯 conseil à ton tour, 📜 journal de séance et compte rendu. |

**D'où viennent les règles :** d'abord les règles maison écrites dans les journaux cochés (elles
l'emportent), puis les compendiums de la partie (textes exacts), puis la mémoire de Claude (règles
officielles), qui peut se tromper. Chaque réponse sur une règle se termine par une ligne
« Source : … » ; méfie-toi surtout de « de mémoire, à vérifier ».

### Systèmes de jeu pris en charge

| Système | Fiche lue en détail | Tests depuis le panneau |
| --- | --- | --- |
| **D&D 5e** | caractéristiques, compétences, sorts, objets, aptitudes | jets, sorts, attaques et aptitudes (🪄) |
| **Pathfinder 2e / Starfinder 2e** | attributs, rangs de maîtrise, sauvegardes, frappes, sorts, états | compétences, sauvegardes, Perception, frappes (malus d'attaques multiples), dégâts, sorts au rang choisi |
| **L'Appel de Cthulhu 7e** | seuils ½ et ⅕, Santé mentale, Chance, progression | tests avec difficulté et dés bonus/malus, phase d'amélioration |
| **Warhammer Fantasy 4e** | caractéristiques, compétences, Blessures, Fortune, Destin, Corruption | compétences, caractéristiques, armes, sorts, prières |
| **Savage Worlds** | dés de traits, Parade, Résistance, Blessures, jetons, Secoué | attributs, compétences, armes, pouvoirs, dégâts |
| **Shadowrun 6e** | attributs, réserves de dés, moniteurs, Atout | jets de réserve en d6 (succès sur 5 et 6) |

Les tests ouvrent la fenêtre de test du système lui-même (sauf Shadowrun). Pour un autre système,
Claude reçoit les données brutes du personnage : ça marche, mais moins bien.

## Ce qu'il te faut

- **Windows 10 ou 11** (64 bits).
- **Un accès à Claude**, au choix :
  - **un abonnement qui inclut Claude Code** (Pro ou Max), avec Claude Code sur ce PC sous l'une
    de ces formes : l'**application de bureau Claude** (onglet Code), l'**extension Claude Code de
    VS Code**, ou la **commande `claude`** ([claude.com/claude-code](https://claude.com/claude-code)).
    FLC Assistant les trouve tout seul. Si ça ne marche pas avec l'application de bureau, installe
    aussi la commande (gratuit, même compte) : ouvre un terminal, tape `claude`, connecte-toi ;
  - **ou un compte API**, payé à l'usage, sans abonnement (voir plus bas).

  Un simple compte gratuit ne suffit pas : l'offre gratuite de Claude ne comprend pas Claude Code.
  Dans tous les cas, c'est **ton** compte qui sert : l'application ne contient aucun compte ni
  aucune clé.
- Une partie Foundry VTT à rejoindre. Rien n'est à installer côté MJ.

## Installer

1. Télécharge le fichier `.msi` de la [dernière version](../../releases/latest) et double-clique
   dessus.
2. Windows affiche sans doute **« Windows a protégé votre ordinateur »** : c'est normal, le fichier
   n'est pas signé par un éditeur reconnu (une signature est payante). Clique sur **Informations
   complémentaires**, puis **Exécuter quand même**.
3. Accepte la demande d'autorisation de Windows. L'installation se fait seule.
4. Lance **FLC Assistant** depuis le menu Démarrer.

FLC Assistant s'installe **à côté** du FLC officiel, si tu l'as : chacun garde ses réglages. Ajoute
ton serveur dans FLC Assistant, ou utilise l'export de la liste dans FLC puis l'import dans FLC
Assistant.

## Premier lancement

1. Rejoins la partie comme d'habitude.
2. Clique sur **✦ Assistant** (en bas à gauche ; il se déplace à la souris).
3. Clique sur **Voir ce qui sera envoyé** : ta fiche doit y être. Si une valeur manque ou est
   fausse, signale-le.
4. Pose une question, par exemple « Relis ma fiche ».

## Abonnement ou clé d'API

Le menu en haut du panneau choisit le mode.

- **Abonnement** (par défaut) : utilise Claude Code et ton quota d'abonnement. Une relecture
  complète de fiche prend environ 40 secondes, mais le texte s'affiche au fur et à mesure.
- **Clé d'API** : plus rapide (environ 10 secondes), payé à l'usage, de l'ordre de quelques
  centimes par question.

### Sans abonnement : compte API

1. Crée un compte sur la **Claude Console** : [platform.claude.com](https://platform.claude.com).
2. Dans *Billing*, achète quelques dollars de crédits (le minimum est indiqué au moment de
   l'achat). Tu peux y fixer une **limite de dépense** mensuelle.
3. Dans *API keys*, crée une clé et **copie-la** (elle commence par `sk-ant-`). Elle ne s'affiche
   qu'une fois : garde-la pour toi, c'est l'équivalent d'un mot de passe lié à ta carte.
4. Enregistre-la dans Windows : touche Windows, tape **variables d'environnement**, ouvre
   « Modifier les variables d'environnement pour votre compte », **Nouvelle…**, nom
   `ANTHROPIC_API_KEY`, valeur : ta clé.
5. Relance FLC Assistant, puis choisis **Clé d'API** dans le panneau (choix retenu).

Si tu as aussi Claude Code connecté à un abonnement, cette variable le fait passer, lui aussi, sur
ta clé d'API (donc payant à l'usage). Dans ce cas, préfère l'outil `ant` (`ant auth login`), que
FLC Assistant sait utiliser à la place.

## Confidentialité et correction

- Claude ne voit que ce que ton compte Foundry voit : ni les journaux ou compendiums cachés, ni les
  messages privés entre d'autres personnes, ni les secrets du MJ.
- Pour répondre, tes questions et les données du jeu partent chez Anthropic (Claude), avec ton
  compte. Le journal de séance, si tu l'actives, reste sur ton PC.
- **Préviens ton MJ** que tu utilises un assistant, surtout qu'il peut lancer des dés et des sorts
  à ta demande.

## En cas de souci

| Message ou problème | Que faire |
| --- | --- |
| « Impossible de lancer Claude Code » | Tu es en mode Abonnement mais Claude Code n'est pas installé ou pas trouvé : vérifie que `claude` marche dans un terminal, puis relance FLC Assistant. Sans abonnement, choisis **Clé d'API**. |
| « Claude Code n'est pas connecté » ou « introuvable » | Clique sur **🔑 Se connecter à Claude Code**, sous le message : après une confirmation de Windows, il ouvre la connexion, ou lance l'installateur officiel si Claude Code n'est pas installé. Sinon, à la main : Claude Code a été trouvé (souvent celui de l'application de bureau) mais n'est pas connecté hors de l'application : installe la commande `claude` ([claude.com/claude-code](https://claude.com/claude-code)), tape `claude` dans un terminal, connecte-toi, relance FLC Assistant. |
| Claude Code renvoie une erreur | Souvent une connexion expirée ou un quota atteint : lance `claude` dans un terminal pour voir le message. |
| « Pas d'accès à l'API » | Mode Clé d'API sans clé trouvée : suis « Sans abonnement : compte API », puis relance. |
| « L'API a refusé… crédit » | Crédits épuisés ou limite atteinte : recharge-les dans la Claude Console. |
| Pas de bouton ✦ Assistant | Il n'apparaît qu'une fois connecté à la partie. Recharge la page avec F5. |
| Réponses très lentes | Décoche des journaux dans **Notes**, ou choisis Haiku pour les questions simples. |

## Mises à jour et désinstallation

- FLC Assistant ne se met **pas** à jour tout seul. Pour une nouvelle version, ferme-le et installe
  le nouveau fichier par-dessus : tes serveurs et réglages sont gardés.
- Pour le désinstaller : Paramètres de Windows → Applications → FLC Assistant → Désinstaller.

## Licence et crédits

FLC Assistant est basé sur [FLC](https://github.com/phenomen/flc) de **phenomen**, sous licence MIT
(voir [LICENSE](LICENSE)). Ce dépôt ne contient que les fichiers à télécharger et cette page.
FLC Assistant n'est lié ni à l'auteur de FLC, ni à Foundry Gaming LLC, ni à Anthropic.
