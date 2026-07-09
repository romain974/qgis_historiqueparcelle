# 🗺️ Historique Parcelle — Plugin QGIS

**Géolocaliser les parcelles disparues du cadastre français directement dans QGIS.**

[![Version](https://img.shields.io/badge/version-2.0-blue)](https://github.com/romain974/qgis_historiqueparcelle/releases)
[![QGIS](https://img.shields.io/badge/QGIS-≥3.0-green)](https://qgis.org)
[![Licence](https://img.shields.io/badge/licence-GPL--2.0-orange)](LICENSE)

🔗 **Site :** [historiqueparcelle.fr](https://www.historiqueparcelle.fr)

---

## ✨ Fonctionnalités

- Recherche de l'historique des mutations via l'**API V3** de historiqueparcelle.fr
- Géolocalisation automatique des parcelles descendantes sur le **cadastre actuel** (IGN)
- **Algorithme DFS descendant** : seules les filles / petites-filles sont cartographiées (pas les sœurs)
- Deux sorties :
  - **Parcelles géolocalisées** : couche polygonale (MultiPolygon, EPSG:4326)
  - **Parcelles non géolocalisées** : table attributaire (ID, raison, détail des mutations)
- Limite de **500 lignes** par recherche

## 📦 Installation

Copier le dossier dans le répertoire plugins de QGIS :

| OS | Chemin |
|---|---|
| **Windows** | `%APPDATA%\QGIS\QGIS3\profiles\default\python\plugins\` |
| **Linux** | `~/.local/share/QGIS/QGIS3/profiles/default/python/plugins/` |
| **macOS** | `~/Library/Application Support/QGIS/QGIS3/profiles/default/python/plugins/` |

Puis redémarrer QGIS et activer dans **Extension → Gestionnaire d'extensions**.

## 🔧 Utilisation

1. Ouvrir la boîte à outils de traitements (`Ctrl+Alt+T`)
2. Chercher « Historique Parcelle » dans `historiqueparcelle.fr`
3. Paramétrer :
   - **Couche** : vecteur avec identifiants parcelles (14 car.)
   - **Champ** : colonne contenant les identifiants
   - **Clé API** : votre clé [historiqueparcelle.fr](https://www.historiqueparcelle.fr/membre/acheter)

## 📋 Format des identifiants

Les identifiants parcelle font **14 caractères** : `CCCCCPPPPSSNNNN`

| Partie | Longueur | Description |
|---|---|---|
| `CCCCC` | 5 | Code INSEE de la commune |
| `PPP` | 3 | Préfixe de section (`000` si absent) |
| `SS` | 2 | Section cadastrale (ex: `AB`, `A1`) |
| `NNNN` | 4 | Numéro de parcelle |

## 📤 Sorties

### Parcelles géolocalisées
Couche MultiPolygon EPSG:4326 contenant les parcelles descendantes retrouvées sur le cadastre actuel, avec les attributs d'origine.

### Parcelles non géolocalisées
Table attributaire avec :

| Champ | Description |
|---|---|
| `parcelle_id` | Identifiant recherché |
| `raison` | Motif du non-retrouvement |
| `mutations` | Détail des mutations historiques |

## 📝 Changelog

### v2.0
- Migration API V3 (Cloud Run PBF)
- Algorithme DFS descendant (filles/petites-filles uniquement)
- Table QGIS pour les non-géolocalisées (remplace CSV)
- Limite 500 lignes par recherche
- Documentation mise à jour

### v0.1
- Version initiale

## 🤝 Support

- 📧 Contact : contact@historiqueparcelle.fr
- 🐛 Bugs : [Issues GitHub](https://github.com/romain974/qgis_historiqueparcelle/issues)
- 📖 Documentation : [historiqueparcelle.fr](https://www.historiqueparcelle.fr)
