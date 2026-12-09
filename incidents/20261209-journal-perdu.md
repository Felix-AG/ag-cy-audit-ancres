# Incident du 2026-12-09 : journal du 20 au 24 novembre 2026 perdu

## Ce qui s'est passé
Entre le 24 novembre 2026 06:05 UTC et le 25 novembre 2026 13:41 UTC, les fichiers du journal d'audit démarrés du
5 octobre au 24 novembre ont disparu de la machine qui portait le journal (pendant le déplacement de la passerelle vers un
autre hôte, cause exacte non établie). Le flow `agcy.ancrage_audit` a alors refusé chaque ancrage (« ancré le …, disparu depuis ») : aucun
manifeste n'a été poussé du 25 novembre au 9 décembre.

## Ce qui a été restauré
Les fichiers démarrés du 5 octobre au 20 novembre 2026 (12 691 fichiers) ont été restaurés depuis une sauvegarde du
22 novembre, en ajout seul (aucun fichier présent écrasé), puis vérifiés : conformes aux 39 manifestes de ce dépôt
jusqu'à `ancre-20261120T102950Z.json` compris.

## Ce qui est perdu
Les écritures postérieures à l'ancrage du 20 novembre 2026 10:29 UTC et antérieures au 25 novembre 2026 : les
fichiers démarrés du 20 novembre après-midi au 24 novembre (210 fichiers), et la fin du fichier
`audit-20261120T144259Z-34196.jsonl` (21 638 lignes conservées sur les 25 779 ancrées le 24 novembre). Ce que
`ancre-20261123T060519Z.json` et `ancre-20261124T060523Z.json` ancrent de cette période n'existe plus : ces deux
manifestes restent ici, inchangés, comme témoins de ce qui a existé.

## Nouvel ancrage
`ancres/ancre-20261209T110542Z.json` (empreinte
`90ab68c262440a6a77f0538c15fc022e39b0c975f39d8ce3887d139d791b10a6`, 14 493 fichiers) a été produit après
vérification du journal contre les seuls manifestes jusqu'au 20 novembre. Le flow quotidien repart de lui.

## Vérifier désormais
Contre le dossier `ancres/` entier, la vérification signale les fichiers perdus ci-dessus (attendu). Pour vérifier le
reste, copier `ancres/` sans `ancre-20261123T060519Z.json` ni `ancre-20261124T060523Z.json`, puis :

    uv run --project ag-mcp python -m ag_mcp.audit --ancres <copie>
