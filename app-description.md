# FlikPik — Description complète de l'application

## Concept

FlikPik est une app mobile de découverte de films inspirée de TikTok. L'utilisateur scroll verticalement à travers des bandes-annonces en plein écran, note les films d'un tap, et reçoit des recommandations de plus en plus personnalisées. L'app inclut un volet social (films en commun entre amis) et un modèle freemium avec abonnement.

## Plateforme & Tech

- **React Native** (bare, pas Expo) + TypeScript strict
- **Android** (package `com.flikpik`) — iOS prêt mais non publié
- **Firebase Auth** (authentification anonyme uniquement, zéro friction)
- **Supabase** (PostgreSQL) pour toutes les données : users, ratings, friendships, analytics
- **TMDB API** pour les métadonnées films, bandes-annonces, plateformes de streaming
- **RevenueCat** pour les abonnements in-app
- **Google AdMob** pour les pubs interstitielles
- **i18n** : français et anglais, détection automatique de la langue du device

## Écrans & Navigation

4 onglets principaux :

| Onglet | Écran | Description |
|--------|-------|-------------|
| **Découvrir** | DiscoverScreen | Feed vertical infini de bandes-annonces, style TikTok |
| **Ma Liste** | MyListsScreen | Grille 2 colonnes des films notés, filtrable par statut |
| **Amis** | FriendsScreen | Gestion d'amis + films en commun |
| **Profil** | ProfileScreen | Paramètres, plateformes, abonnement, langue |

Écrans secondaires : MovieDetail, Paywall, CommonFilms, Diagnostics (dev)

## Onboarding (4 étapes)

1. **Pseudo** — Génération d'un handle unique (8 caractères)
2. **Genres** — Sélection multi-genres parmi 18 genres TMDB
3. **Cold Start** — Tap sur 5-10 affiches de films pour calibrer l'algo
4. **Préférences** — Plateformes de streaming, durée préférée, époque, langue, pays

## Fonctionnalités principales

### Feed Découverte
- Scroll vertical infini avec snap (un film à la fois, comme TikTok)
- Bande-annonce YouTube inline en autoplay quand la carte est active
- Affiche du film en dessous de la vidéo, tappable → fiche détaillée
- Titre avec marquee scroll pour les longs noms (déclenché 1s après arrivée sur la carte)
- Infos : année, durée, note TMDB, badges de plateformes de streaming
- Synopsis expandable style TikTok (2 lignes → "Voir plus")
- Pull-to-refresh + tap sur onglet Home = scroll top + refresh
- Mode paysage → vidéo fullscreen automatique

### Système de notation (3 boutons)
- 👁 **À voir** (WANT_TO_SEE) — poids algo : +1
- 🤍 **Aimé** (SEEN_LIKED) — poids algo : +2
- 👎 **Pas aimé** (SEEN_DISLIKED) — poids algo : -2
- **Toggle** : re-cliquer déselectionne (supprime le rating, équivalent -1 dans l'algo)
- Les boutons NOT_INTERESTED sont cachés de l'UI mais existent dans le modèle

### Algorithme de recommandation
**5 buckets de contenu :**

| Bucket | % (nouvel user) | % (user établi) | Source |
|--------|-----------------|-----------------|--------|
| Personnel | 35% | 40% | Top 3 genres de l'utilisateur |
| Populaire | 20% | 25% | Films tendance TMDB |
| Nouveautés | 15% | 15% | Sorties des 3 derniers mois |
| Surprise | 20% | 15% | Films ≥8.0, pages aléatoires |
| Amis aiment | 10% | 5% | Films "À voir" des amis |

**Personnalisation :**
- Profil de genres construit à partir des notes (SEEN_LIKED = +2, WANT_TO_SEE = +1, etc.)
- Nouveaux users (<30 notes) : onboarding genres + cold start + notes
- Users établis (≥30 notes) : notes uniquement
- Skip tracking : les films scrollés sans action sont exclus définitivement
- Flags optionnels : décroissance temporelle (demi-vie 15 jours), signaux implicites (visionnage trailer, vue détail)

### Filtres avancés (bottom sheet partagé)
5 critères : **Genre, Plateforme, Durée, Note minimum, Époque**
- Chips de filtres actifs avec ✕ pour supprimer individuellement
- Utilisable sur Discover, Ma Liste, et Films en Commun
- **Gratuit** : filtres limités (durée/époque uniquement)
- **Premium** : tous les filtres débloqués

### Fonctionnalités sociales
- Ajouter un ami par handle unique
- Accepter/refuser les demandes
- **Films en commun** : intersection des listes "À voir" entre 2 amis
- **"Choisis pour moi"** : random picker parmi les films en commun
- Partageable : "On regarde quoi ce soir ?"

### Listes personnelles
- 3 onglets : À voir, Aimé, Pas aimé
- Grille 2 colonnes avec badges de plateformes
- Filtres par genre (premium)
- Random picker depuis la liste filtrée

### Fiche film (MovieDetail)
- Affiche plein écran + synopsis + casting
- Boutons de statut (même 3 boutons que le feed)
- Bande-annonce à la demande
- Plateformes de streaming disponibles
- Attribution TMDB

## Monétisation

### Modèle Freemium

| Fonctionnalité | Gratuit | Premium |
|---------------|---------|---------|
| Feed infini | ✅ | ✅ |
| Bandes-annonces | Avec pubs interstitielles | Sans pub |
| Filtres avancés | Durée/époque uniquement | Tous (genre, plateforme, note, année) |
| Films en commun | 2 films visibles puis flou | Illimité |
| Pubs | Toutes les 10 bandes-annonces | Aucune |

### Pubs (AdMob)
- Interstitielles plein écran toutes les 10 bandes-annonces
- Preload anticipé (2 trailers avant l'affichage)
- Auto-rechargement après fermeture pour le cycle suivant
- Users premium totalement exclus

### Abonnement (RevenueCat)
- Essai gratuit 3 jours
- Abonnement mensuel
- Restauration d'achat sur nouveau device

### Demande d'avis
- **In-app review native** (Google/Apple) déclenché après 5 films mis en "À voir"
- One-shot (ne s'affiche qu'une fois, persisté)
- Bouton ⭐ "Noter FlikPik" permanent dans le profil → lien store

## Analytics & Funnel

**Événements trackés :**
- Funnel : first_open → onboarding_completed → first_5_scrolls → filter_sheet_viewed → trial_cta_tapped → paywall_viewed → paywall_cta_tapped
- Engagement : trailer_watch, status_change, screen_view, feature_use
- Monétisation : ad_impression, ad_skip, subscription_started/restored/expired
- Gates premium : discover/myLists/commonFilms + action (viewed/tapped)

**Dashboard web** existant avec Chart.js : funnel overview, drop-off, daily trends, paywall sources

## Qualité & Monitoring

- SLA trailer : 300ms cible de chargement
- Seuil erreurs API : 10% → activation automatique du mode dégradé
- Mode dégradé : désactive les appels non-critiques (watch providers, films en commun, signaux implicites)
- Écran diagnostics (dev only) : infos compte, debug amis, métriques performance

## Base de données Supabase

| Table | Description |
|-------|-------------|
| `users` | Profil (handle, plateformes, préférences, abonnement, compteurs) |
| `ratings` | Notes films (PK: user_id + movie_id, status, genres JSONB) |
| `friendships` | Relations amis (PK canonique user_id < friend_id) |
| `shared_picks` | Films tirés au sort entre amis |
| `implicit_signals` | Signaux comportementaux (trailer_watch, detail_view) |
| `analytics_events` | Tous les événements analytics (anonymous_id, JSONB) |

RLS activé partout : chaque user ne voit que ses données + données amis acceptés.

## Plateformes de streaming supportées
Netflix, Prime Video, Disney+, HBO Max, Apple TV, Hulu, Paramount+

## Pays supportés (pour les disponibilités streaming)
France, Belgique, Canada, Suisse, Luxembourg, USA, UK, Australie, Irlande

## Identité visuelle
- **Nom** : FlikPik
- **Couleur accent** : #7C5CFF (violet)
- **Background** : #0F1115 (dark)
- **Texte** : blanc
- **Style** : sombre, immersif, inspiré TikTok/Letterboxd
