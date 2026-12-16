# Architecture

Tout ce que fait cette installation, et où chaque chose tourne.

> **Ce document décrit la maison visée. Le dépôt, lui, ne pilote aujourd'hui
> qu'une pièce : la chambre.** Une ampoule `light.chambre`, une enceinte
> `media_player.ma_chambre`, cinq ambiances. Les schémas et les tableaux qui
> suivent gardent le salon, la cuisine, la TV et les Sonos parce que c'est là
> qu'on va — mais les entités correspondantes ne sont plus référencées par le
> code. Voir « Une seule pièce, la chambre » dans [TESTING.md](TESTING.md), et
> l'historique git au commit `ccb9f08` pour la version multi-pièces.

## Le système entier

```mermaid
flowchart TB
    subgraph natel["Natel — React + Vite + Capacitor"]
        app["App.tsx + vues/<br/>Ambiances · Pièces · Écoute · Réglages"]
        maison["maison.tsx<br/>l'état, et agir() qui nomme les refus"]
        hats["ha.ts<br/>WebSocket + appels de service"]
        cfg["config.ts<br/>les entity_id"]
        app --> maison
        maison --> hats
        app --> cfg
    end

    subgraph pi["Raspberry Pi"]
        subgraph hass["Home Assistant"]
            sel["input_select.playlist<br/>la liste des playlists"]
            cur["input_select.mood<br/>l'ambiance courante"]
            pp["script.play_playlist<br/>seule table nom → URI"]
            moods["script.mood_*<br/>cinema · detente · focus<br/>chillos · calin · off"]
            scenes["scene.*<br/>l'état des lumières"]
            reveil["packages/reveil.yaml<br/>heure · actif · durée<br/>script.reveil → lever de soleil"]
            meteo["packages/meteo.yaml<br/>sensor.meteosuisse"]
            assist["Assist<br/>custom_sentences/fr + intent_script"]
        end
        mass["Music Assistant"]
        voix["whisper (Fluid Speech Pro, fr)<br/>piper · openwakeword (Wyoming)"]
    end
    sat["Satellite vocal<br/>Voice PE · ESP32"]
    msuisse["MétéoSuisse"]

    hue["Hue · chambre<br/>lampe + bandeau"]
    tv["TV LG · webOS"]
    beam["Sonos Beam · HDMI eARC"]
    era["4 × Sonos Era 100"]
    spotify["Spotify"]

    hats -- "WebSocket :8123" --> hass
    hass -- "état de toutes les entités" --> hats

    moods --> scenes
    moods --> pp
    sel -. "options lues par l'app" .-> hats
    pp -- "écrit le choix" --> sel
    moods -- "écrit l'écho, en dernier" --> cur
    cur -. "confirme le bouton" .-> hats

    scenes -- "Zigbee · ZHA" --> hue
    moods -- "réseau" --> tv
    moods -- "réseau" --> beam
    pp --> mass
    mass -- "réseau" --> era
    mass --> spotify

    hats -- "écrit heure · actif · durée" --> reveil
    reveil -- "light.chambre, marche par marche" --> hue
    reveil -- "script.play_playlist, volume qui monte" --> pp
    sat -- "audio" --> assist
    assist --> voix
    assist -- "ReglerReveil · ArreterReveil" --> reveil
    assist -- "MeteoDuJour" --> meteo
    assist -- "LancerAmbiance" --> moods
    meteo -- "REST, par NPA" --> msuisse
```

## Le trajet d'un appui

L'app n'attend jamais le Pi pour répondre. Elle répond, puis se fait confirmer.

```mermaid
sequenceDiagram
    participant D as Doigt
    participant A as App
    participant H as Home Assistant
    participant L as Ampoules

    D->>A: appui sur une ambiance
    Note over A: 0 ms — échelle 0,965 + haptique,<br/>état affiché comme acquis
    A->>H: callService(script, turn_on)
    H->>L: scene.turn_on → Zigbee
    L-->>H: nouvel état
    H-->>A: subscribeEntities
    Note over A: c'est cet écho qui confirme,<br/>pas la réponse au service
```

Si l'écho n'arrive pas, l'affichage revient à son état précédent **en nommant
l'entité** qui n'a pas répondu, jamais par un message anonyme.

Pour une lumière ou une playlist, l'écho est l'état de l'entité elle-même.
Pour une ambiance, rien ne le porte naturellement — un script s'exécute et
retombe à `off` — d'où `input_select.mood`, que chaque `script.mood_*` écrit
**en dernière étape** avec son propre `entity_id`. En dernière, donc absent si
une étape a échoué : une ambiance dont le son n'est pas parti ne se confirme
pas, et l'app le dit au bout de six secondes plutôt que de laisser le bouton
allumé. Un refus immédiat de Home Assistant fait la même chose sans attendre.

La perte du Pi se dit aussi : la librairie se reconnecte seule, et l'app écoute
`disconnected` / `ready` pour passer le point à l'ambre en nommant l'hôte, puis
le remettre au vert.

## Les playlists

La liste ne vit pas dans le build de l'app. Le jeton d'accès y étant embarqué,
y toucher voudrait dire reconstruire l'app et la réinstaller sur le natel à
chaque playlist ajoutée.

```mermaid
flowchart LR
    ins["input_selects.yaml<br/>les noms proposés"] --> sel["input_select.playlist"]
    sel -- "attribut options" --> app["Liste dans l'app"]
    app -- "script.play_playlist(name)" --> pp["play_playlist"]
    pp -- "table playlists" --> uri["spotify:playlist:…"]
    uri --> ma["music_assistant.play_media"]
    pp -- "select_option" --> sel
```

`script.play_playlist` est **la seule table nom → URI du dépôt**. Les ambiances
l'appellent au lieu de porter chacune leur adresse, il refuse un nom absent de
la table plutôt que d'envoyer un `media_id` vide, et il écrit le choix dans le
helper — c'est cette écriture, revenue par le WebSocket, qui allume le bouton
dans l'app.

Ajouter une playlist, c'est donc **deux lignes sur le Pi et aucun rebuild** :
son URI dans la table de `scripts.yaml`, son nom dans `input_selects.yaml`.
N'ajouter un nom que lorsque son URI est renseignée : une entrée sans adresse
serait un bouton qui ne joue rien.

`name` accepte aussi une adresse, jouée telle quelle : une URI Spotify, le
lien de partage de Spotify, ou `library://playlist/83` de Music Assistant.
Une valeur qui n'est ni un nom de la table ni une adresse fait échouer le
script, au lieu de ne rien jouer en silence.

**La musique de chaque ambiance se règle dans Home Assistant**, pas dans le
dépôt : `input_text.musique_detente`, `_focus`, `_chillos`, `_calin`
(`packages/ambiances.yaml`), à modifier dans Paramètres → Entrées. Vide,
l'ambiance joue son `defaut` de `scripts.yaml` ; `aucune`, elle laisse la
musique telle quelle. C'est le même partage que pour les scènes : ce qu'on
joue est du goût et se change sans commit, l'ordre des étapes et l'écho
restent de la logique, dans git.

**Ce que joue un nom de la table se change aussi sans commit** : appui long
sur Chillos dans Écoute, puis « Changer la playlist ». L'app écrit
`input_text.playlists_adresses` (`packages/playlists.yaml`), « Chillos=83 »,
et `script.play_playlist` préfère cette adresse à celle de la table. Tout ce
qui appelle le nom suit — ambiances, réveil, voix — sans qu'on touche à leurs
réglages. « Playlist d'origine » retire la ligne, et le nom rejoue l'adresse
de `scripts.yaml`.

**Une ambiance mélange toujours** : elle passe `aleatoire: true` à
`script.play_playlist`, qui règle l'aléatoire de l'enceinte *avant* la
lecture — Music Assistant mélange la file au chargement, premier morceau
compris. Le réveil et Écoute, qui ne le passent pas, gardent le réglage de
l'enceinte.

`radio_mode` est un paramètre du script, pas une décision du script. Détente
le passe à `true` pour sa playlist par défaut — elle sert de graine et la
lecture part ailleurs après quelques titres. Une playlist choisie dans le
réglage d'une ambiance se joue toujours telle quelle.

## Le réveil

Tout le réveil tient dans `homeassistant/packages/reveil.yaml` — un *package*
Home Assistant, fusionné avec le reste par la clé `packages:` des deux
`configuration.yaml`. Ses réglages sont trois helpers, parce que l'app les
écrit depuis le natel et que le Pi les garde au redémarrage ; le YAML ne porte
que des valeurs par défaut.

```mermaid
flowchart LR
    app["App · carte Réveil"] -- "set_datetime · turn_on · set_value" --> h["input_datetime.reveil_heure<br/>input_boolean.reveil_actif<br/>input_number.reveil_duree"]
    voix["« réveille-moi à sept heures »"] -- "intent ReglerReveil" --> h
    h -- "à l'heure, si actif" --> auto["automation.reveil_lever_de_soleil"]
    auto --> r["script.reveil"]
    r -- "toutes les 30 s, 2000 K → 4000 K" --> l["light.chambre"]
    r -. "script.turn_on, sans attendre" .-> m["script.reveil_musique"]
    m -- "à mi-chemin, 3 % → 20 %" --> pp["script.play_playlist"]
    stop["« je suis debout »<br/>ou le bouton de l'app"] --> s["script.reveil_stop"]
    s -- "turn_off" --> r
    s -- "turn_off + media_stop" --> m
    r -- "timer.start, durée du lever" --> t["timer.reveil_bonjour"]
    t -- "timer.finished" --> b["script.reveil_bonjour<br/>l'heure, se lever, la météo"]
    pro["« encore cinq minutes »<br/>ou +5 / +10 dans l'app"] --> p["script.reveil_prolonger"]
    p -- "repousse, ou relance" --> t
    s -- "cancel" --> t
```

**Le bonjour** vient à la fin du lever : l'heure, « c'est l'heure de te
lever », le bulletin de `sensor.meteo_bulletin` — le même que « quelle
météo » —, et bonne journée. Il est dit par le satellite Voice PE, ou par la
WiiM en annonce si le satellite ne répond pas. Son moment est un minuteur,
pas une attente dans `script.reveil`, parce qu'une attente ne se repousse
pas : « prolonger » de 5 ou 10 minutes recule le minuteur, et, le bonjour
déjà dit, le relance — c'est le rappel. La lumière et la musique, elles,
restent où le lever les a mises. « Je suis debout » annule le minuteur ; dans
l'heure qui suit, prolonger ne fait plus rien.

**Le coucher de soleil** est le lever à l'envers, dans le même fichier
(`packages/reveil.yaml`) : il reprend la courbe du lever par ancres YAML,
avec ses propres réglages `coucher_*` — durée, lumières, courbe, musique. Le
moment d'une lampe y est celui où elle **s'éteint** ; au bout, tout s'éteint.
La musique descend de son volume de départ à zéro, se met en pause, et
l'enceinte retrouve ce volume. « bonne nuit », « bonne nuit dans 20
minutes » ou le bouton de l'app le lancent.

**La chambre** (`packages/chambre.yaml`) : `script.annonce`, la seule voix
que la maison prend d'elle-même — le bonjour, l'alerte du coucher, la fin de
l'aération —, par le Voice PE, sinon la WiiM. `sensor.chambre_conseil` dit
la chambre trop chaude ou trop froide selon deux seuils réglables ; « j'aère »
lance un rappel pour refermer, plus tôt si la chambre perd deux degrés.

La musique n'est **pas** dans `script.reveil`. Il la confie à
`script.reveil_musique` par un `script.turn_on`, qui rend la main tout de suite
et dont les erreurs ne remontent pas. C'est l'inverse des ambiances, où le son
qui échoue empêche l'écho — et c'est voulu : une ambiance ratée se voit sur
le natel, un réveil raté fait rater le train. Sans enceinte, la lumière se
lève quand même.

L'écho côté app est l'état des helpers eux-mêmes, et `script.reveil` qui
reste `on` tant que le jour se lève : c'est lui qui transforme « Essai d'une
minute » en « Je suis debout ».

## La voix

Trois rôles, tous par le protocole Wyoming, que seul Home Assistant joint :
la reconnaissance (ce qu'on dit, en texte), la synthèse piper (la réponse,
en voix) et, hors Voice PE qui le fait dans l'appareil, le mot d'appel
openwakeword. Un satellite ne parle qu'à Home Assistant.

**Sur le Pi, depuis le 14 décembre 2026, la reconnaissance est le module
Whisper** de Home Assistant OS, réglé en français. Pour cette langue, il
charge un modèle Fluid Speech Pro (dérivé de parakeet v3, moteur sherpa)
qui transcrit n'importe quelle phrase en moins d'une seconde sur le Pi 5 —
mesuré à 0,8–1 s de bout en bout par WebSocket, modèle chaud. Le micro
n'impose donc plus aucune grammaire : il écrit ce qu'il entend, ponctuation
comprise, et c'est Home Assistant seul qui décide s'il comprend.

Avant lui, c'était Speech-to-Phrase, qui ne transcrit que les phrases qu'on
lui a apprises. Rapide sur un Pi 4, mais avec deux défauts devenus
insupportables à mesure que `custom_sentences/` grossissait : une tournure
non prévue est perdue sans un mot (`stt-no-text-recognized`), et la taille
de la grammaire le ralentit — 3,5 à 9 s par phrase et quatre ordres sur dix
perdus, constatés le 14 décembre 2026 avec 2,9 millions de tournures. Le
module est resté installé mais arrêté, et ne redémarre plus au démarrage du
Pi. Les commentaires du dépôt qui expliquent une phrase par « Speech-to-Phrase
ne connaît pas ce mot » datent de cette époque : ils restent vrais comme
histoire, plus comme contrainte.

Ce que Whisper change dans l'écriture des phrases : plus besoin de compter
les tournures ni d'économiser les articles, et les homophones comptent
(« mets » s'écrit parfois « mais » ; les ordres intégrés s'en accommodent,
une phrase maison doit prévoir les deux). Ce qu'il ne change pas : une
phrase reste comprise seulement si Home Assistant ou le dépôt la connaît ;
« baisse un peu la lumière du bureau » est transcrit parfaitement et ne
correspond à rien. C'est la place d'un agent LLM en repli, option
« Préférer le traitement local » de l'assistant, pas encore branché.

Les phrases du dépôt sont dans `homeassistant/custom_sentences/fr/`, un
fichier par sujet, et chacune nomme un intent que `intent_script` traite dans
le package du même sujet. Une phrase, c'est donc deux lignes : la tournure,
et ce qu'elle déclenche. Les listes `range` comprennent les nombres en toutes
lettres — « sept heures trente » donne `heure=7`, `minutes=30`.

`custom_sentences/` a une place imposée : directement sous `/config`. En dev,
le compose l'y monte à part, puisque le reste du dépôt vit sous `/config/casa`.

**La musique baisse pendant l'écoute** (`packages/voix.yaml`). Le Voice PE
n'atténue que ce qu'il joue lui-même ; la WiiM du salon, à côté, couvrait
l'ordre : la fin de phrase n'était jamais détectée (5 à 7 s d'écoute au lieu
d'une demi-seconde) et Whisper transcrivait la musique avec les mots. Dès que
le satellite passe en écoute, l'enceinte de sa pièce descend au quart, et
remonte quand il revient au repos — sauf si l'ordre lui-même a touché au
volume ou arrêté la lecture.

**Une pièce nommée est elle seule** (`packages/lumieres.yaml`). La cuisine
est ouverte sur le salon, et le Voice PE du salon la commande avec lui — mais
seulement quand la pièce n'est pas dite : « éteins les lampes » ou « tamise »
au salon emportent la cuisine, « allume salon » n'allume que le salon et
« éteins cuisine » que la cuisine (règle du 16 décembre 2026). Les scripts
appelés des deux façons reçoivent un champ `cuisine` qui tranche. Et la
recherche d'une pièce par son mot dans les entity_id écarte les groupes de
lampes : le groupe « Salon et Cuisine » du Pi contient « salon », et par lui
« allume salon » allumait la cuisine.

**Les ordres de pièce repassent une seconde fois** (`script.lumieres_retenter`,
`packages/lumieres.yaml`). ZHA envoie un ordre par ampoule, et dans la cuisine,
six Hue à la fois, un ou deux se perdaient sans erreur : « éteins cuisine »
en éteignait quatre. Une seconde après l'ordre, les lampes qui ne l'ont pas
suivi le reçoivent de nouveau, deux fois au plus, sans retenir la réponse du
satellite.

## La météo

`packages/meteo.yaml` : un capteur REST sur l'API que l'app MétéoSuisse
utilise elle-même, par NPA (`input_text.meteo_npa`), toutes les trente
minutes. `sensor.meteosuisse` porte la température actuelle et six jours de
prévisions en attributs ; l'intent `MeteoDuJour` choisit le jour d'aujourd'hui
par sa date et compose la phrase. API non documentée : si elle change, Assist
le dit (« je n'ai pas les prévisions ») plutôt que de se tromper.

## Les entity_id à renseigner

| Rôle | entity_id | État |
|---|---|---|
| Lumière salon | `light.salon` | liée |
| Lumière cuisine | `light.cuisine` | liée |
| Lumière chambre | `light.chambre` | liée |
| TV | `media_player.lg_tv` | liée |
| Barre (Sonos) | `media_player.sonos_beam` | liée |
| Salon (Music Assistant) | `media_player.ma_salon` | liée |
| Cuisine (Music Assistant) | `media_player.ma_cuisine` | liée |
| Chambre (Music Assistant) | `media_player.ma_chambre` | à vérifier |
| Ambiance courante | `input_select.mood` | définie (`input_selects.yaml`) |
| Réveil : heure, actif, durée | `input_datetime.reveil_heure`, `input_boolean.reveil_actif`, `input_number.reveil_duree` | définis (`packages/reveil.yaml`) |
| Lever de soleil | `script.reveil`, `script.reveil_musique`, `script.reveil_stop` | définis (`packages/reveil.yaml`) |
| NPA MétéoSuisse | `input_text.meteo_npa` | 1700 par défaut, **à changer** |
| Capteur de la pièce (Sonoff SNZB-02P, ZHA) | `sensor.temperature_interieure`, `sensor.humidite_interieure` | simulés en dev, **à renommer** sur le Pi |
| Voix : whisper (`stt.faster_whisper`), piper (`tts.piper`) | intégration Wyoming Protocol, par l'interface ; assistant « Assistant local ciblé » sur les deux Voice PE | liés sur le Pi (14 décembre 2026) |
| Clé Zigbee | vue seule sous Home Assistant OS ; `ZIGBEE_DEVICE` de `app/.env` sous Docker | branchée sur le Pi |
| Playlist Chillos | table de `script.play_playlist` | définie |

Les vrais noms sont dans Paramètres → Appareils et services → Entités.

## Tester sans Raspberry Pi

Home Assistant et Music Assistant tournent aussi bien dans deux conteneurs sur
un portable. `dev/configuration.yaml` inclut les fichiers du dépôt et ajoute
deux fausses ampoules, de sorte que `light.chambre` et `light.chambre_bandeau` existent sans qu'aucune
ampoule soit branchée, et `dev/music/` sert de bibliothèque locale pour
entendre quelque chose sans compte Spotify.

```bash
docker compose -f docker-compose.dev.yml up
```

La procédure complète, avec à chaque couche la commande qui prouve qu'elle
marche, est dans [TESTING.md](TESTING.md) — elle n'est pas répétée ici, pour
qu'il n'y ait qu'un endroit à tenir à jour.

Le dépôt n'est jamais écrit par Home Assistant : `homeassistant/` est monté en
lecture seule sur `/config/casa`, et la base, les journaux et les secrets vont
dans un volume Docker.

## Ce qui tourne où

| | Raspberry Pi | Natel | Poste de dev |
|---|---|---|---|
| Home Assistant | ✓ | | ✓ (conteneur) |
| Music Assistant | ✓ | | ✓ (conteneur) |
| L'app | | ✓ | ✓ (`npm run dev`) |
| Le jeton d'accès | | dans le build | dans `.env` |

Le jeton de longue durée est embarqué dans le build de l'app : l'`.apk` et
l'`.ipa` le contiennent en clair. L'app reste privée et ne se distribue pas.
