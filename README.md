# 🏠 SmartImmo France — Plateforme Immobilière Intelligente

Plateforme SaaS de mise en relation propriétaires-locataires avec matching intelligent, chatbot IA expert, visite virtuelle 360°, questionnaire propriétaire 20 questions, et estimation de loyer.

## Fonctionnalités principales

- **Matching intelligent** — Score de compatibilité basé sur 6 critères pondérables (salaire, contrat, ancienneté, garant, budget, score min)
- **Chatbot IA expert** — Conseils immobiliers, réglementation, DPE (Mistral/Groq)
- **Chatbot questionnaire** — Détection auto des questions locataire → réponse directe depuis le questionnaire → fallback IA → option "Demander au proprio"
- **Visite virtuelle 360°** — Viewer panoramique, 5 pièces, minimap, plein écran, marqueurs, auto-rotation, support tactile
- **Questionnaire propriétaire** — 20 questions par catégorie (bail/financier/logement/quartier/pratique/règles)
- **Notifications bidirectionnelles** — Questions locataire → réponse proprio en 2 étapes (enrichissement questionnaire + notification)
- **Candidatures** — Candidater, gérer les statuts (pending/contacté/accepté/rejeté), filtres, statistiques
- **Estimation de loyer** — 40+ villes françaises, fallback département/national, prix/m², indice confiance
- **WhatsApp** — Bouton flottant avec message pré-rempli
- **Profil locataire** — Sauvegarde PostgreSQL, validation stricte, complétude en %

---

## Architecture (81 fichiers)

```
smartimmo-france/
├── README.md
├── GUIDE_INSTALLATION.md
├── .gitignore
├── docker-compose.yml                   # Dev : PostgreSQL + Redis + Backend + Frontend
├── docker-compose.prod.yml              # Prod : + Nginx + SSL
├── nginx.conf                           # Reverse proxy
├── Makefile                             # Raccourcis (make dev, make seed, etc.)
│
├── backend/                             # API FastAPI (Python 3.11+)
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── alembic.ini
│   ├── .env.example
│   ├── uploads/.gitkeep
│   ├── alembic/
│   │   ├── env.py
│   │   ├── script.py.mako
│   │   └── versions/.gitkeep
│   └── app/
│       ├── __init__.py
│       ├── main.py                      # Point d'entrée, 7 routers
│       ├── config.py                    # Variables d'environnement
│       ├── database.py                  # PostgreSQL async (SQLAlchemy)
│       ├── seed.py                      # Données de test (2 comptes, 5 annonces)
│       ├── models/                      # 7 modèles SQLAlchemy
│       │   ├── __init__.py
│       │   ├── user.py                  # Utilisateurs (proprio/locataire)
│       │   ├── property.py              # Annonces + questionnaire + photos_360 + matching_criteria
│       │   ├── tenant_profile.py        # Profil locataire complet
│       │   ├── application.py           # Candidatures + score + statut
│       │   ├── notification.py          # Notifications bidirectionnelles
│       │   ├── message.py               # Messagerie
│       │   └── chat_history.py          # Historique chatbot
│       ├── schemas/                     # Validation Pydantic
│       │   ├── __init__.py
│       │   ├── auth.py                  # Login, Register, Token
│       │   ├── user.py                  # Profils
│       │   ├── property.py              # Annonces (create/update/out + matching_criteria + photos_360)
│       │   └── chat.py                  # Messages chatbot
│       ├── routers/                     # 7 routers API (~30+ endpoints)
│       │   ├── __init__.py
│       │   ├── auth.py                  # POST /register, /login, GET /me
│       │   ├── properties.py            # CRUD annonces, /estimate, /matching/{id}, /my/list
│       │   ├── chat.py                  # /expert, /property/{id}, /questionnaire/*, /import-annonce
│       │   ├── notifications.py         # /question, /{id}/respond, /unread-count, /read-all
│       │   ├── applications.py          # POST /, GET /my, GET /property/{id}, PUT /{id}/status
│       │   └── tenant_profile.py        # GET /, PUT /, POST /validate
│       ├── services/                    # Logique métier
│       │   ├── __init__.py
│       │   ├── ai_service.py            # Mistral/Groq avec fallback
│       │   ├── estimation_service.py    # 40+ villes + géocodage BAN
│       │   ├── matching_service.py      # Score pondéré 6 critères
│       │   └── questionnaire.py         # 20 champs + 25+ regex détection
│       └── data/
│           ├── reglementation_france.json
│           └── marche_locatif_france.json
│
└── frontend/                            # Next.js 14 (React + TypeScript + Tailwind)
    ├── Dockerfile
    ├── package.json
    ├── tsconfig.json
    ├── tailwind.config.ts
    ├── next.config.js
    ├── postcss.config.js
    ├── .env.local.example
    └── src/
        ├── styles/
        │   └── globals.css              # Tailwind + DPE colors + fonts
        ├── lib/
        │   ├── api.ts                   # Client API complet (fetchWithRetry, 7 modules, health check)
        │   ├── store.ts                 # Auth store Zustand (JWT + localStorage)
        │   └── utils.ts                 # formatPrice, formatDate, getDPEColor, getRoomsLabel
        ├── components/
        │   ├── layout/
        │   │   └── Navbar.tsx           # Navigation + avatar + badge notifs + responsive
        │   ├── chat/
        │   │   ├── ChatWidget.tsx       # Chatbot expert flottant
        │   │   └── WhatsAppButton.tsx   # Bouton WhatsApp flottant + tooltip
        │   ├── notifications/
        │   │   ├── NotificationsPanel.tsx   # Panel notifs + quick reply + lien vers QuickAnswerModal
        │   │   └── QuickAnswerModal.tsx     # Modale réponse 2 étapes (choisir champ → écrire → save questionnaire + notif)
        │   └── property/
        │       ├── PropertyCard.tsx          # Carte annonce (photo, DPE, 360 badge, quick view)
        │       ├── PropertyQuickView.tsx     # Modal aperçu rapide sans navigation
        │       ├── QuestionnaireModal.tsx    # Modal 20 questions par catégorie + progress bar
        │       ├── MatchingCriteriaSliders.tsx  # 6 sliders pondération (0-100%)
        │       ├── CandidatesPanel.tsx       # Gestion candidatures (filtres/stats/actions)
        │       ├── EditPropertyInline.tsx    # Édition inline (titre/loyer/desc/DPE/statut/critères)
        │       ├── PendingQuestions.tsx      # Questions en attente + lien QuickAnswerModal
        │       ├── PhotoUpload.tsx           # Upload photos classiques (multi, compression, preview)
        │       └── Viewer360.tsx             # Viewer 360° + Fullscreen360Viewer + Instructions360Modal + marqueurs
        └── app/
            ├── layout.tsx               # Layout (Navbar + ChatWidget + WhatsAppButton)
            ├── page.tsx                 # Accueil (hero + recherche + features)
            ├── annonces/
            │   ├── page.tsx             # Liste annonces + filtres dynamiques + villes dropdown + pagination
            │   └── [id]/
            │       └── page.tsx         # Détail annonce + chat smart + 360° + fullscreen + candidater
            ├── estimation/
            │   └── page.tsx             # Estimation loyer (formulaire + résultats détaillés)
            ├── auth/
            │   ├── login/page.tsx       # Connexion
            │   └── register/page.tsx    # Inscription (proprio/locataire)
            ├── proprietaire/
            │   └── dashboard/page.tsx   # Dashboard proprio (publish + edit inline + questionnaire + 360 + candidatures + pending questions + notifs)
            └── locataire/
                └── dashboard/page.tsx   # Dashboard locataire (matching + candidatures + profil avec save + validation)
```

---

## 📡 Endpoints API complets (30+)

### Auth
| Méthode | Route | Description |
|---------|-------|-------------|
| `POST` | `/api/auth/register` | Inscription (proprio/locataire) |
| `POST` | `/api/auth/login` | Connexion → JWT |
| `GET` | `/api/auth/me` | Profil utilisateur courant |

### Annonces
| Méthode | Route | Description |
|---------|-------|-------------|
| `GET` | `/api/properties/` | Liste (filtres, pagination) |
| `GET` | `/api/properties/{id}` | Détail annonce |
| `POST` | `/api/properties/` | Publier (titre, photos, photos_360, matching_criteria) |
| `PUT` | `/api/properties/{id}` | Modifier |
| `DELETE` | `/api/properties/{id}` | Supprimer |
| `GET` | `/api/properties/my/list` | Mes annonces (proprio) |
| `POST` | `/api/properties/estimate` | Estimation de loyer |
| `GET` | `/api/properties/matching/{tenant_id}` | Matching locataire |

### Chatbot IA
| Méthode | Route | Description |
|---------|-------|-------------|
| `POST` | `/api/chat/expert` | Chatbot expert immobilier |
| `POST` | `/api/chat/property/{id}` | Chatbot questionnaire (détection auto + source badges) |
| `POST` | `/api/chat/import-annonce` | Import depuis URL |
| `GET` | `/api/chat/questionnaire/fields` | Liste 20 champs |
| `GET` | `/api/chat/questionnaire/stats/{id}` | Stats remplissage |
| `PUT` | `/api/chat/questionnaire/{id}` | Sauvegarder questionnaire |

### Candidatures
| Méthode | Route | Description |
|---------|-------|-------------|
| `POST` | `/api/applications/` | Candidater (score auto-calculé) |
| `GET` | `/api/applications/my` | Mes candidatures (locataire) |
| `GET` | `/api/applications/property/{id}` | Candidatures par annonce (proprio) |
| `PUT` | `/api/applications/{id}/status` | Changer statut (pending→contacté→accepté/rejeté) |

### Notifications
| Méthode | Route | Description |
|---------|-------|-------------|
| `GET` | `/api/notifications/` | Liste notifications |
| `GET` | `/api/notifications/unread-count` | Compteur non-lues |
| `POST` | `/api/notifications/question` | Envoyer question (locataire → proprio) |
| `POST` | `/api/notifications/{id}/respond` | Répondre (proprio → locataire) |
| `PUT` | `/api/notifications/{id}/read` | Marquer comme lue |
| `PUT` | `/api/notifications/read-all` | Tout marquer lu |

### Profil Locataire
| Méthode | Route | Description |
|---------|-------|-------------|
| `GET` | `/api/tenant-profile/` | Mon profil |
| `PUT` | `/api/tenant-profile/` | Sauvegarder profil |
| `POST` | `/api/tenant-profile/validate` | Valider (champs obligatoires) |

Documentation Swagger → http://localhost:8000/docs

---

## ⚡ Démarrage rapide

```bash
# 1. Décompresser
unzip smartimmo-france.zip && cd smartimmo-france

# 2. Configurer
cp backend/.env.example backend/.env
# Éditer backend/.env : ajouter MISTRAL_API_KEY ou GROQ_API_KEY + SECRET_KEY

# 3. Lancer
docker compose up --build

# 4. Initialiser la DB (nouveau terminal)
docker compose exec backend python -m app.seed

# 5. Ouvrir http://localhost:3000
# Comptes test : proprio@test.fr / locataire@test.fr (password123)
```

Voir **GUIDE_INSTALLATION.md** pour les instructions détaillées.

---

## 🔑 Configuration minimale (backend/.env)

```env
# Au moins une clé IA
MISTRAL_API_KEY=votre_cle_mistral
# OU
GROQ_API_KEY=votre_cle_groq

# Clé secrète JWT (générer : openssl rand -hex 32)
SECRET_KEY=votre_cle_secrete
```

Tout le reste (DB, Redis) est configuré automatiquement par Docker.

---

## 🇫🇷 Données françaises

- 40+ villes avec prix/m² détaillés par typologie
- Fallback par département (100 départements)
- Géocodage via BAN (adresse.data.gouv.fr)
- Réglementation : Loi ALUR, Loi 89-462, DPE, zones tendues, encadrement des loyers

---

## 📄 Licence

Projet privé — Tous droits réservés.
