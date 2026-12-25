# ofac-sdn-mirror

Miroir opérateur de trois listes de sanctions officielles, rafraîchi chaque jour par
GitHub Action :

| Fichier   | Liste                             | Source officielle                                                                    |
| --------- | --------------------------------- | ------------------------------------------------------------------------------------ |
| `sdn.xml` | OFAC SDN (États-Unis)             | `sanctionslistservice.ofac.treas.gov/api/PublicationPreview/exports/SDN.XML`           |
| `eu.xml`  | Liste consolidée de l'UE          | `webgate.ec.europa.eu/fsd/fsf/public/files/xmlFullSanctionsList_1_1` (jeton public)    |
| `un.xml`  | Conseil de sécurité de l'ONU      | `scsanctions.un.org/resources/xml/en/consolidated.xml`                                 |

## Pourquoi ce miroir

L'endpoint officiel répond **302 vers une URL S3 pré-signée** (valable 1 h, signature
différente à chaque requête). Les HTTPS Outcalls de l'Internet Computer ne suivent pas
les redirections, et une URL différente par nœud du subnet casserait le consensus.
`raw.githubusercontent.com` sert ce fichier **en 206 (Range) direct, sans redirection** —
consommable par un canister en téléchargement chunké. Le serveur de l'UE, lui, refuse
le téléchargement par morceaux (réponse 200 au lieu de 206), indispensable à un
canister limité à 2 Mo par appel.

URLs consommées par `sm_list_ingest` (icp-EcoS / SanctionsMesh) :

    https://raw.githubusercontent.com/ilkinsem/ofac-sdn-mirror/main/<fichier>

## Garanties

- Le workflow vérifie chaque fichier avant publication : format attendu, taille
  minimale, balise de fin présente (anti-troncature). Une liste en échec garde sa
  version précédente, n'empêche pas les autres d'avancer et met le job en erreur.
- `<fichier>.sha256` publie l'empreinte du fichier courant — comparable au
  `sha256_hex` exposé par le canister (`list_status`) et au canary de divergence
  de SanctionsMesh (`report_observation`).
- `last_updated.txt` : horodatage UTC du dernier changement.
- L'historique est maintenu à un seul commit (amend + force push) pour contenir
  la taille du dépôt ; l'auditabilité passe par les sha256, pas par l'historique git.

## Chaîne de confiance

Source officielle → cette Action (checks automatiques) → raw.githubusercontent
→ canister `sm_list_ingest` (re-vérifie taille annoncée == reçue, expose le sha256,
fail-closed `stale` en cas d'échec de refresh).
