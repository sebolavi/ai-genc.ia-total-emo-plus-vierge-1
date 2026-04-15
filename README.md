# Hidden Keys App

Application de gestion de villas et hôtel à Bali.  
Stack : **HTML + CSS + JS pur** — zéro dépendance, zéro build, tout inline.

---

## Architecture

### 4 entrées distinctes

| Qui | Fichier | Accès | Voit |
|---|---|---|---|
| Owner / Agence | `client_jean_loup.html` | Lien direct | Tout — chiffres, revenus, taxes |
| Manager | `manager.html` | Lien direct | Alertes Sofia, staff, villas — pas les chiffres |
| Staff | `staff.html?who=xxx` | Lien direct | Leur job uniquement |
| Guest | `guest_v4.html` | Lien Hostaway | Leur séjour uniquement |

### Navigation complète

```
index → choose-mode → client_jean_loup ──→ villa_light → orbit staff cliquable
                           ↓                    ↓              ↓
                        manager ←──────── logo HK        staff pages individuelles
                           ↓
                      staff.html (login par rôle)
                           ↓
              settings-villa ⚙ / settings-client ⚙
                           ↓
                       taxes.html / compta-villa.html
```

---

## Fichiers

```
index.html                  Landing page
choose-mode.html            Portail démo (agence vs owner self-agence)

client_jean_loup.html       Dashboard owner Jean-Loup — démo complète avec données
client.html                 Dashboard owner — version vierge (à connecter Hostaway)

villa_light.html            Page villa détaillée — timeline, revenus, staff orbit
hotel.html                  Page hôtel Sumba Horizon

manager.html                Dashboard manager — alertes Sofia, villas orbit, staff actif
staff.html                  Login universel 8 rôles + manager

guest_v4.html               App guest autonome — séjour, check-in, Sofia chat

settings-villa.html         Paramètres villa — pricing, lm_price, taxes, localisation
settings-client.html        Paramètres client — profil fiscal, taux par défaut

compta-villa.html           Comptabilité villa — charges, revenus, timeline annuelle
taxes.html                  Vue fiscale complète — PBJT, PPh, PPN, Levy Bali

driver.html                 Page staff Driver (Ketut Putra)
cleaner.html                Page staff Cleaner (Putu Sari)
poolman.html                Page staff Pool Man (Made Yasa)
gardener.html               Page staff Gardener (Wayan Arta)
tukang.html                 Page staff Tukang / Maintenance (Nyoman Budi)
massage.html                Page staff Massage (Ayu Dewi)
```

---

## Règles absolues du code

Ces règles ne se discutent pas. Toute modification doit les respecter.

### 1. Source unique de calcul revenus
```js
calcRevFromDays()  // = SEULE source — ne jamais recalculer ailleurs
```
- `V._net_calc`      = nuits `done` × ADR
- `V._booking_calc`  = nuits `booked` × ADR  
- `V._lastmin_calc`  = nuits `lastmin` × `lm_price`
- `V._forecast_calc` = tout ci-dessus + nuits `available` × ADR

### 2. Format monétaire unique
```js
fmtE()  // = alias de fmt() = format $ partout — ne jamais redéfinir
```

### 3. Last-minute
- Fenêtre fixe : **J+1 et J+2 uniquement**
- Affichage : violet clignotant (`.blink-lm`)
- **Pas comptées** dans `_booked_days` ni dans col2 revenus
- Apparaissent seulement dans l'objectif col3 (violet) à `lm_price`

### 4. lm_price — source de vérité
```
1. localStorage  hk_lm_{villaId}   ← settings-villa.html (saveSection)
2. VILLAS[]      V.lm_price         ← hardcodé dans HK_VILLAS
3. fallback      70% × ADR
```

### 5. Modifications chirurgicales
- `str_replace` ciblés — **jamais réécrire** ce qui marche
- Valider `new Function(js)` **avant toute livraison**
- Lire TOUS les fichiers fournis **avant de coder**

---

## Données de la démo

Toutes les données sont inline dans `client_jean_loup.html` et `villa_light.html`.

```js
HK_OWNER         // Jean-Loup Martineau, USD, idr_rate 16000, fee 20%
HK_VILLAS[]      // surya($180), karma($220), serenity($150), indah($140), bulan($90), hotel($90)
HK_BOOKINGS_DB   // Bookings 2025-07 → 2026-05
HK_MONTHLY_COSTS // Charges mensuelles par villa en USD
HK_inject()      // Merge HK_* dans les vars locales VILLAS[] / BOOKINGS_DB
```

**Photos base64 disponibles** dans `villa_light.html` (lignes ~818) :
`VILLA_IMG_SURYA/KARMA/SERENITY/INDAH/BULAN`, `JEAN_LUC`, `MANAGER_KADEJ`, `HOTEL_IMG`, `BUNGALOW_IMG`, `GP_LOANA/JIMMY/RENARDO/ISABELLA/LULU`

**Staff icons base64** : `STAFF_IMGS{driver, cleaner, poolman, gardener, tukang, massage, cooker, internet}`

---

## Sofia — Intelligence centrale

Sofia = pipeline de communication automatique.

```
Guest / Agence
    ↓  Sofia répond automatiquement dans la langue du guest
Alerte orange → Manager en premier (il décide, délègue au staff)
    ↓  Si non résolu
Alerte rouge → Owner ou Agence
```

**Structure `SOFIA_ACTIVITIES[]`** dans `client_jean_loup.html` :
```js
{
  level: "red" | "orange" | "green",
  villaId: "surya",
  villa: "Villa Surya",
  msg: "Clim ch.2 en panne",
  date: "Auj.",
  agent: "loana"   // clé dans GMAP{}
}
```

**Agents** : `GMAP = {loana, jimmy, jack, renardo, isabella, lulu}`

---

## localStorage — clés utilisées

| Clé | Écrit par | Lu par | Contenu |
|---|---|---|---|
| `hk_lm_{villaId}` | settings-villa | villa_light `calcRevFromDays()` | lm_price (nombre) |
| `hk_villa_{villaId}` | settings-villa | settings-villa (rechargement) | objet complet settings |
| `hk_villa_latest` | settings-villa | — | dernier villaId sauvegardé |
| `hk_role` | staff.html | staff.html | rôle sélectionné |

**sessionStorage** :
| Clé | Écrit par | Lu par | Contenu |
|---|---|---|---|
| `compta_rev_{villaId}` | villa_light `openFinances()` | compta-villa.html | revenus calculés |

---

## Taxes indonésiennes intégrées

| Taxe | Taux | Base | Fréquence |
|---|---|---|---|
| PBJT (ex Pajak Hotel) | 10% | Loyer brut | Mensuelle ou trimestrielle |
| PPh final Art. 4(2) | 10% | Revenus bruts propriétaire | Annuelle |
| PPN | 11% | — | Si PKP enregistré (désactivé par défaut) |
| PBB-P2 | Variable | Valeur foncière | Dans taxes.html |
| Levy Bali | 150k IDR/touriste étranger | Par arrivée | Dans taxes.html |

---

## Pipeline financière (à compléter)

```
Staff dépense (tukang pièces, cleaner électricité)
    → photo reçu + montant IDR
    → Sofia (validation)
    → Manager (approbation)
    → compta-villa.html (charges villa)
    → taxes.html (calcul fiscal)
    → owner dashboard
```

---

## Démarrer une nouvelle session Claude

Coller en début de conversation :
1. Ce README
2. Le fichier recap du dossier project (`RECAP_SESSION_*.md`)
3. Les fichiers HTML concernés par le sprint

**Règle d'or** : Claude lit TOUT avant de coder quoi que ce soit.
