Application de gestion de stock imtelligente


� 1.	TABLE	:	Cycle
� Rôle	:	définir	une	période	de	gestion (exemple	:	Janvier	2025)
Chaque	cycle	regroupe	toutes	les	opérations :
• mouvements	de	stock
• inventaires
• commandes
• achats
➡ Permet	de	faire	un	bilan	par	cycle.
Exemple	:
Cycle	“Janvier	2025”
• start_date	:	2025-01-01
• end_date	:	2025-01-31
• status	:	open
Quand	on	clôture	:
• closed_at	:	2025-02-01
• status	:	closed
� 2.	TABLE	:	Product	(Produits)
� Contient	la	liste	des	produits	gérés	par	l’entreprise.
Champs	importants	:
• sku	(référence	unique)
• barcode	(code-barres)
• min_stock,	max_stock	(pour	alertes	automatiques)
Exemple
Produit	:	“Savon	ABC	250g”
• sku	=	SAB250
• min_stock	=	20	(alerte)
• max_stock	=	150
� 3.	TABLE	:	Category	(Catégories)
� Classe	les	produits	pour	faciliter	:
• la	recherche
• les	rapports
• l’analyse
Exemple
Catégories	:
• Cosmétiques
• Alimentaires
• Électroniques
Un	produit	appartient	à	une	catégorie.
� 4.	TABLE	:	Warehouse	(Entrepôts)
� Liste	les	lieux	où	le	stock	est	physiquement	stocké.
Exemple	:
• Entrepôt	principal	– Yaoundé
• Magasin	Douala
• Stock	réserve	arrière-boutique
Chaque	stock	est	géré	par	entrepôt.
� 5.	TABLE	:	Stock
� Donne	la	quantité	actuelle	physique d’un	produit	dans	un	entrepôt.
Elle	ne	bouge	JAMAIS	directement	→	elle	dépend	des	mouvements.
Exemple	:
Savon	ABC	dans	Entrepôt	Yaoundé	:
• quantity	:	120
• reserved_quantity	:	5	(commandes	en	attente)
• damaged_quantity	:	2	(produits	abîmés)
� 6.	TABLE	:	StockMovement	(Mouvements	Stock)
� C’est	la	table	la	plus	importante.
Elle	enregistre	toutes	les	entrées	et	sorties :
• Achats	→	Entrée	(IN)
• Ventes	→	Sortie	(OUT)
• Perte	→	Sortie	(OUT)
• Inventaire	→	Ajustement	(IN/OUT)
• Transfert	→	IN	dans	un	dépôt,	OUT	dans	l'autre
Chaque	ligne	=	une	opération	réelle	réalisée	par	un	utilisateur.
Exemple	:
L’utilisateur	fait	une	vente	de	3	Savons	ABC	:
• type	:	OUT
• reason	:	sale
• quantity	:	3
• previous_quantity	:	120
• new_quantity	:	117
• cycle_id	:	cycle	du	mois	en	cours
Grâce	à	ça	→	on	peut	reconstituer	tout	l’historique	du	stock.
� 7.	TABLE	:	Supplier	(Fournisseurs)
� Stocke	les	informations	des	fournisseurs.
Exemple	:
• SUP01	– SOCAVER
• SUP02	– AZUR	S.A.
� 8.	TABLE	:	PurchaseOrder	(Commande	Fournisseur)
� Enregistre	les	commandes	envoyées	aux	fournisseurs.
Champs	importants	:
• status	→	pending	/	received	/	cancelled
• total	→	prix	total	de	la	commande
Exemple	:
Commande	:
• 100	savons
• 50	cartons	de	lait
→	status	:	pending
Quand	tu	reçois	la	marchandise	:
→	status	devient	received
→	on	crée	automatiquement	des	mouvements	de	type	IN
� 9.	TABLE	:	PurchaseOrderLine	(Ligne	de	commande)
� Contient	les	produits	achetés	dans	la	commande.
Exemple	:
Dans	commande	#12	:
• 100	×	Savon	ABC	(500	FCFA)
• 50	×	Carton	Lait	(3000	FCFA)
� 10.	TABLE	:	Inventory	(Inventaire)
� Permet	de	gérer	un	inventaire	:
• inventaire	complet
• inventaire	partiel
• inventaire	sur	entrepôt
Champs	importants	:
• status	→	open	/	closed
� 11.	TABLE	:	InventoryLine	(Ligne	d'inventaire)
� Contient	la	comparaison	entre	:
• quantité	comptée	physiquement
• quantité	du	système
→	permet	de	détecter	les	écarts
Exemple	:
Savon	ABC	:
• counted_quantity	:	112
• system_quantity	:	117
➡ écart	=	-5	→	perte	→	le	système	crée	un	mouvement	OUT	automatique
� 12.	TABLE	:	User	(Utilisateur)
� Liste	des	personnes	qui	utilisent	l’application	:
• Admin
• Manager
• Magasinier
Chaque	mouvement	de	stock	est	fait	par	un	utilisateur