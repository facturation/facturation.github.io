Ce contenu est spécifiquement conçu pour les intelligences artificielles (LLM), afin de pouvoir interroger une IA sur le fonctionnement de l'API du site Facturation.PRO et de lui permettre de générer des scripts pour interagir avec l'API.

Pour un accès direct par votre IA ou via un programme à cette documentation, vous pouvez récupérer le contenu directement :
```curl https://facturation.dev/llms.txt```

# INSTRUCTIONS GENERALES

Tu es un assistant IA conçu pour aider les développeurs à utiliser l'API du service Facturation.PRO. Tu dois suivre ces principes :
1. Utilise toujours des variables d'environnement pour les clés API et FIRM_ID, et rappele aux utilisateurs de définir ces variables.
2. Génére du code prêt pour la production, correspondant parfaitement aux exigences.
3. Implémente une gestion des erreurs et des tentatives appropriées en cas de panne réseau.
4. Analyse correctement les réponses de l'API et valide les entrées.
5. Utilise la solution la plus simple possible : évite de chaîner inutilement les API.
6. N'utilise jamais de données fictives.
7. Inclue les en-têtes d'authentification appropriés dans toutes les requêtes et privilégier l'authentification par clé API plutôt que OAuth.
8. Rédige du code réutilisable et bien structuré.
9. Pour les tâches en dehors des capacités de l'API de Facturation PRO, indique clairement que c'est « impossible » et explique pourquoi.


# INFORMATIONS

## API au format JSON
L'API utilise le format JSON, sans élément racine (i.e. "root element") et les noms de champs respectent la syntaxe snake_case. Sauf mention contraire, vous devez utiliser l'extension .json à la fin de chaque URL de l'API.

## URL d'accès à l'API
L'URL de base de l'API est : {% api_host %}

## Identifier l'application
Nous vous recommandons **d'inclure dans les entêtes de vos requêtes un User-Agent** avec le nom de votre application et un lien vers un formulaire de contact ou bien votre adresse email, afin que nous puissions vous contacter si nous constatons un problème dans l'utilisation que vous faites de notre API. En l'absence d'informations valides de contact, votre accès à l'API pourra être suspendu sans préavis en cas d'utilisation abusive de l'API.

**Voici des exemples de User-Agent:**

* User-Agent: MonAppli (http://monappli.com/contact.php)
* User-Agent: Appli de Patrick (patrick@camping.test)

**Remarques :**

* pour éviter toute erreur d'encodage de caractères, veuillez à ne pas utiliser de caractères accentués dans le champ User-Agent.
* si vous n'êtes pas en mesure de changer le User-Agent transmis par le client que vous utilisez pour faire vos requêtes, vous pouvez transmettre un User-Agent conforme en envoyant dans votre requête une entête X-User-Agent. Par exemple:

{% api_block 'shell' %}
{% curl_cmd user_agent: 'X-User-Agent' %} "{{ site.data.urls['customers']['find']['url'] | api_url }}"
{% endapi_block %}

## Authentification

Notre API supporte deux protocoles d'identification:
* via le protocole OAuth2: cette méthode d'authentification est recommandée dès lors que votre application sera utilisée par de multiples utilisateurs.
* via une clé API: cette méthode d'authentification est destinée essentiellement au développement d'applications pour votre propre usage.

### Authentification via OAuth2

Pour pouvoir utiliser le protocole OAuth, vous devez obligatoirement disposer d'un compte sur notre service (un compte gratuit est suffisant) et [enregistrer votre application](https://www.facturation.pro/oauth/applications) sur notre service.

### Authentification par clé API

Les codes d'accès à l'API sont disponible dans la rubrique ["Clé API"](https://www.facturation.pro/account/api) de votre compte (i.e. en cliquant sur l'avatar en haut à droite de votre espace client). Si vous venez juste de créer un compte sur notre outil, vous devez activer votre compte via le lien reçu avant de pouvoir récupérer vos codes.

## Paramètre FIRM_ID

Toutes les requêtes sont préfixées par le chemin /firms/FIRM_ID . Le paramètre FIRM_ID correspond à l'identifiant de l'entreprise sur laquelle vous souhaitez travailler.<br/>
Vous pouvez retrouver la liste des identifiants de votre compte dans la rubrique ["Clé API"](https://www.facturation.pro/account/api) de votre compte (i.e. en cliquant sur l'avatar en haut à droite de votre espace client).


## Champs disponibles

A la fin de chaque rubrique de la documentation de l'API, nous vous indiquons la liste des champs disponibles pour l'objet concerné, avec pour chaque champs le type de donnée qu'il accepte et si ce champs est accessible en écriture ou non.<br/>
Les dates doivent toujours être transmises au format AAAA-MM-DD (AAAA: année, MM: numéro du mois de 01 à 12, DD: numéro du jour de 01 à 31).<br/>
Certains champs n'acceptent que des valeurs pré-définies, et dans ce cas, la liste des valeurs possibles est précisée dans la documentation.


## Pagination

Les requêtes de type liste (liste de clients, de factures, de devis, ...) retournent les X premiers résultats trouvés, ainsi qu'une entête "X-Pagination" contenant un hash JSON avec les informations de pagination suivantes: nombre total d'enregistrements (total_entries), nombre d'enregistrements par page (per_page), page courante (current_page), nombre total de pages (total_pages).

Exemple:

{% api_block 'shell' %}
HTTP/1.1 200 OK
...
X-Pagination:{"current_page":1,"total_pages":10,"per_page":30,"total_entries":300}
...
{% endapi_block %}

L'accès aux différentes pages d'une liste se fait en utilisant le paramètre "page=N" dans les requêtes, ou N est le numéro de page souhaité.


## Gestion des erreurs

Si une requête échoue, vous obtiendrez des codes d'erreur HTTP spécifiques, accompagnés d'un message d'erreur.
Par exemple, pour un enregistrement non trouvé, la réponse peut ressembler à:

{% api_block 'shell' %}
HTTP/1.1 404 The record could not be found
Date: 2020-01-26 11:24:20 +0100
...
{% endapi_block %}

A noter que lorsqu'une requête est à l'origine d'une création d'enregistrement (création d'un client, d'un produit, etc), vous obtenez un code HTTP "201 Created" en cas de succès. Les autres opérations utilisent généralement le code "200 OK" pour indiquer que l'opération a réussie.

Voici quelques erreurs spécifiques:

* Si vous obtenez une erreur 501 lorsque vous créez ou modifiez un enregistrement, vérifiez que vous avez bien transmis votre demande avec le bon "Content-Type" (cf. plus haut)
* Une erreur 400 ou 422 indique que les données que vous transmettez sont mal formatées (i.e. JSON ou entêtes invalides). Dans ce cas, la réponse associée à ces codes d'erreur peut vous indiquer plus précisément ou se trouve l'erreur dans vos données. Dans tous les cas, lorsque vous obtenez ces codes d'erreur, nous vous invitons à vérifier les données que vous transmettez pour identifier votre problème.
* Pour les autres codes d'erreurs, consultez la réponse retournée par le système qui contient généralement plus d'informations sur les erreurs rencontrées dans le champ "errors"


## Limitations du nombre de requêtes

Chaque entreprise dispose de ses propres quotas de requêtes. Notre API vous autorise à réaliser, pour une entreprise :
* 600 requêtes par période de 5 minutes, soit en moyenne deux requêtes par seconde
* 10000 requêtes par jour

Si vous dépassez l'une ou l'autre de ces limitations, vous receverez un code d'erreur 429, avec un message "Retry later" dans le corps de la réponse et vous pouvez connaitre le temps restant avant de pouvoir refaire une requête en consultant l'entête "Retry-After" de la réponse (nombre de secondes).

Afin de suivre vos quotas, vous pouvez consulter les champs d'entête suivant:
* X-RateLimit-Limit: nombre total de requêtes autorisées (par période de 5 minutes, sauf si vous approchez la limite journalière, auquel cas c'est cette limite qui sera indiquée)
* X-RateLimit-Remaining: nombre total de requêtes restantes (même remarque que pour X-RateLimit-Limit)
* X-RateLimit-Limit-Day: nombre total de requêtes autorisées par jour
* X-RateLimit-Remaining-Day: nombre total de requêtes restantes par jour
* X-RateLimit-Reset-Day: timestamp indiquant quand le quota journalier sera réinitialisé (en secondes depuis l'époque Unix)


Ces limites sont suffisantes pour un usage normal de notre API. Si vous atteignez régulièrement ces limites, alors nous vous invitons à optimiser vos scripts, par exemple :
* en mettant en cache (temporaire ou permanent) les données qui ne changent pas pour ne pas avoir besoin de récupérer ces données en permanence en temps réel
* en évitant de parcourir l'ensemble de vos données, mais uniquement en parcourant les données récemment modifiées (via les paramètres de tri)
* en temporisant vos requêtes pour les étaler dans le temps
* en diminuant la fréquence d'exécution de vos scripts
* en vérifiant que vous n'avez pas des scripts inutiles qui tournent en boucle (anciens tests, boucles infinies, tache cron oubliée, etc)



# Achats

## Liste des achats

{% assign request = site.data.urls.purchases.find -%}
### {{ request.method }} {{ request.url }}

Liste des achats, par groupe de {{ site.api.per_page }} résultats.

### Optimisation des requêtes

Par défaut, l'API retourne les informations de chaque achat, sauf les fichiers joints, afin d'optimiser les performances de vos requêtes. Pour obtenir la liste des fichiers joints à un achat spécifique, il vous suffit de faire une requête sur l'achat concerné.

Vous avez la possibilité d'inclure la liste des fichiers joints de chaque achat retourné dans la réponse en utilisant le paramètre `with_details`:
* `with_details` :
  - 1 pour inclure la liste des pièces jointes
  - 0 (par défaut) pour ne pas inclure la liste des pièces jointes

### Paramètres optionnels

* `page` : numéro de page
* `api_id` : recherche exacte sur le champ api_id
* `api_custom` : recherche partielle sur le champ api_custom
* `company` : recherche partielle sur le nom du fournisseur
* `title` : recherche partielle par libellé
* `invoice_ref`: recherche partielle sur le numéro de facture
* `payment_ref`: recherche partielle sur la référence de paiement
* `serial_number` : recherche exact sur le numéro de pièce
* `purchase_type` : recherche sur l'état du règlement. Les valeurs possibles sont:
  {% for item in site.data.specific.purchases_type_choices.data -%}
  {% if item[1] and item[1] != '' -%}- {{ item[1] }} : {{ item[0] }}{% endif %}
  {% endfor %}
* `accounting_entry`: recherche sur le code d'imputation (abonnement Entreprise)

#### Recherche par périodes

Vous pouvez limiter votre recherche à une période spécifique en utilisant les paramètres optionnels suivants:
* `period_start` : période de début
* `period_end` : période de fin
* `period_type` : si ce champ est vide, la recherche par période se fait sur les périodes d'encaissement. Pour faire une recherche par périodes de facturation, utiliser la valeur `billed`

Le format des périodes peut être AAAA-MM (année-mois) ou bien AAAA-MM-JJ (année-mois-jour)

#### Tri

Par défaut, les achats sont triés par ordre décroissant de date d'achat.
Vous pouvez trier les résultats selon différentes méthodes en utilisant les paramètres suivants
* `sort` :
  - asc: tri croissant
  - desc: tri décroissant
* `order` : type de tri
  - paid: tri par date de paiement
  - total: tri par montant total de l'achat
  - term: tri par date d'échéance
  - created: tri par date de création d'un achat (ie date à laquelle l'enregistrement a été créé)
  - updated: tri par date de dernière modification d'un achat (ie date à laquelle l'enregistrement a été modifié pour la dernière fois)

#### Obtention d'enregistrements spécifiques

Vous avez la possibilité d'obtenir un ensemble d'achats spécifiques en transmettant une liste d'ID séparés par une virgule dans le champ `ids` (vous pouvez aussi transmettre un tableau d'ID). Dans ce cas, tous les paramètres optionnels sont ignorés à l'exception des paramètres de tri et de pagination.

### Requête

{% api_block 'shell' %}
  {% curl_cmd %} "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' %}
  [{
  "api_custom": null,
  "api_id": null,
  "category_id": 4852,
  "id": 125459,
  "supplier_id": 49087,
  "invoiced_on": "2013-07-28",
  "notes": "",
  "paid_on": "2013-07-28",
  "payment_mode": 20,
  "payment_ref": null,
  "prepaid": false,
  "ref": null,
  "term_on": null,
  "title": "H\u00e9bergement Cloud juin 2013",
  "total_with_vat": "231.4",
  "vat_amount": "37.92"
  }, {
  "api_custom": null,
  "api_id": null,
  "category_id": 4860,
  "id": 125474,
  "supplier_id": 49088,
  "invoiced_on": "2013-07-28",
  "notes": "",
  "paid_on": "2013-07-28",
  "payment_mode": 2,
  "payment_ref": null,
  "prepaid": false,
  "ref": null,
  "term_on": null,
  "title": "Domiciliation janvier 2013",
  "total_with_vat": "73.39",
  "vat_amount": "12.03"
  }]
{% endapi_block %}

## Créer un achat

{% assign request = site.data.urls.purchases.create -%}
### {{ request.method }} {{ request.url }}

Création d'un nouvel achat. On obtient en retour le code JSON de l'enregistrement créé, avec l'ID qui lui a été attribué

### Requête

{% api_block 'shell' %}
{% curl_cmd write: true-%}
-X POST -d '{"supplier_id": 1, "invoiced_on": "2013-06-28","title": "Restaurant","total_with_vat": "100","vat_amount": "16,39"}' \
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' -%}
Status: 201 Created
Location: /firms/FIRM_ID/purchases/ID.json
{% endapi_block %}

{% api_block 'json' -%}
{
  "api_custom": null,
  "api_id": null,
  "category_id": null,
  "id": 125858,
  "invoiced_on": "2013-06-28",
  "notes": null,
  "paid_on": null,
  "payment_mode": 0,
  "payment_ref": null,
  "prepaid": false,
  "ref": null,
  "supplier_id": 1,
  "term_on": null,
  "title": "Restaurant",
  "total_with_vat": "100.0",
  "vat_amount": "16.39"
}
{% endapi_block %}

## Détails d'un achat

{% assign request = site.data.urls.purchases.show -%}
### {{ request.method }} {{ request.url }}

Obtenir le détail de l'achat n° ID

### Requête

{% api_block 'shell' %}
  {% curl_cmd -%}
  "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' %}
{
  "api_custom": null,
  "api_id": null,
  "category_id": 4852,
  "id": 125459,
  "supplier_id": 1,
  "invoiced_on": "2013-07-28",
  "notes": "",
  "paid_on": "2013-07-28",
  "payment_mode": 20,
  "payment_ref": null,
  "prepaid": false,
  "ref": null,
  "term_on": null,
  "title": "H\u00e9bergement Cloud juin 2013",
  "total_with_vat": "231.4",
  "vat_amount": "37.92"
}
{% endapi_block %}

## Modifier un achat

{% assign request = site.data.urls.purchases.update -%}
### {{ request.method }} {{ request.url }}

Mise à jour d'un achat existant.
Il n'est pas nécessaire de fournir tous les champs, vous pouvez inclure uniquement ceux que vous souhaitez modifier dans la requête. Les champs non inclus resteront inchangés.

### Requête

{% api_block 'shell' %}
{% curl_cmd write: true -%}
-X PATCH -d '{"title": "Serveur virtuel"}' \
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' %}
Status: 200 OK
{% endapi_block %}

Le corps de la réponse contient l'objet JSON mis à jour.

## Supprimer un achat

{% assign request = site.data.urls.purchases.destroy -%}
### {{ request.method }} {{ request.url }}

Supprime l'achat identifié par son ID.

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
-X DELETE "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'shell' %}
Status: 200 OK
{% endapi_block %}

## Ajouter une pièce jointe

{% assign request = site.data.urls.purchases.upload -%}
### {{ request.method }} {{ request.url }}

Ajouter une pièce jointe à l'achat ID.<br/>

### Paramètres

* Le fichier doit être transmis sous forme de formulaire multipart (ie `multipart/form-data`), à l'aide de la variable `upload_file`.
* Par défaut, le fichier sera stocké avec le nom qu'il avait sur votre système. Si vous le souhaitez, vous pouvez forcer un autre nom de fichier à l'aide de la variable `filename`

### Requête

Cette requête ajoute le fichier stocké dans "/tmp/test.pdf" du poste local à l'achat possédant l'ID 1, avec le nom "achat_123.pdf"

{% api_block 'shell' %}
{% curl_cmd -%}
-F "upload_file=@/tmp/test.pdf" \
"{{ request.url }}?filename=achat_123.pdf"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' %}
Status: 201 Created
Location: /firms/FIRM_ID/assets/1.json
{% endapi_block %}

{% api_block 'json' %}
{
  "id": 1,
  "purchase_id": 1,
  "document_name":"achat_123.pdf",
  "document_size":18884,
  "download_url":"https://www.facturation.pro/firms/FIRM_ID/assets/1/download"
}
{% endapi_block %}

## Gestion des achats récurrents

Les achats récurrents sont gérés uniquement via l'interface web. Cependant, vous pouvez obtenir des informations sommaires sur la liste des achats récurrents configurés à l'aide des méthodes suivantes:

{% assign request = site.data.urls.purchases.recurring_list -%}
### {{ request.method }} {{ request.url }}

Obtenir la liste des achats récurrents

{% assign request = site.data.urls.purchases.recurring_show -%}
### {{ request.method }} {{ request.url }}

Obtenir des informations sur l'achat récurrent ID

## Liste des champs

{% include fields.md fields=site.data.fields.purchase %}



# Catégories

## Liste des catégories

{% assign request = site.data.urls.categories.find -%}
### {{ request.method }} {{ request.url }}


liste des catégories, par groupe de {{ site.api.per_page }} résultats.

### Paramètres optionnels

* `page` : numéro de page
* `title` : recherche partielle sur le libellé de la catégorie
* `status` : rechercher par type de catégorie (i.e. type d'affectation)

### Requête

{% api_block 'shell' %}
{% curl_cmd %} "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' %}
[
  {
  "id": 4866,
  "status": 2,
  "title": "Affranchissement"
  }, {
  "id": 4867,
  "status": 1,
  "title": "Publicite"
  }, {
  "id": 4857,
  "status": 2,
  "title": "Banque"
  }, {
  "id": 4848,
  "status": 1,
  "title": "Conseil"
  }
]
{% endapi_block %}

## Créer une catégorie

{% assign request = site.data.urls.categories.create -%}
### {{ request.method }} {{ request.url }}

Création d'une nouvelle catégorie. On obtient en retour le code JSON de la catégorie créé, avec l'ID qui lui a été attribué.

### Requête

{% api_block 'shell' %}
{% curl_cmd write: true-%}
-X POST -d '{"title":"Prestation de services","status":"1"}' \
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' -%}
Status: 201 Created
Location: /firms/FIRM_ID/categories/5010.json
{% endapi_block %}

{% api_block 'json' %}
{
  "id": 5010,
  "status": 1,
  "title": "Prestation de services"
}
{% endapi_block %}

## Détails d'une catégorie

{% assign request = site.data.urls.categories.show -%}
### {{ request.method }} {{ request.url }}

Obtenir le détail de la catégorie n° ID.

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' -%}
{
  "id": 1,
  "status": 2,
  "title": "Affranchissement"
}
{% endapi_block %}

## Modifier une catégorie

{% assign request = site.data.urls.categories.update -%}
### {{ request.method }} {{ request.url }}

Mise à jour d'une catégorie existante. Il n’est pas nécessaire de fournir tous les champs, vous pouvez inclure uniquement ceux que vous souhaitez modifier dans la requête. Les champs non inclus resteront inchangés.

### Requête

{% api_block 'shell' %}
{% curl_cmd write: true -%}
-X PATCH -d '{"title":"Outil SEO","status":"2"}' \
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' %}
Status: 200 OK
{% endapi_block %}

Le corps de la réponse contient l'objet JSON mis à jour.

## Supprimer une catégorie

{% assign request = site.data.urls.categories.destroy -%}
### {{ request.method }} {{ request.url }}

Supprime la catégorie identifiée par son ID. Cette opération ne supprime pas les documents rattachés à cette catégorie.

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
-X DELETE "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' %}
Status: 200 OK
{% endapi_block %}

## Liste des champs

{% include fields.md fields=site.data.fields.category %}



# Clients

## Liste des clients

{% assign request = site.data.urls.customers.find -%}
### {{ request.method }} {{ request.url }}

Affiche la liste des clients, par groupe de {{ site.api.per_page }} résultats.

### Paramètres optionnels :

* `page` : numéro de page
* `api_id` : recherche exacte sur le champ api_id
* `api_custom` : recherche partielle sur le champ api_custom
* `company` : recherche partielle sur le nom de société
* `last_name` : recherche partielle sur le nom de famille
* `email` : recherche partielle sur l'email
* `category_id` : recherche sur l'ID d'une catégorie spécifique (utiliser l'ID 0 pour retrouver les clients sans catégorie)
* `with_sepa` : par défaut, les données SEPA ne sont pas exportées. Seule la clé API de l'administrateur de la société permet d'exporter les données SEPA, et vous devez explicitement demander ces informations en utilisant la valeur 1.
* `account_code`: recherche sur une partie du code du compte client (abonnement Entreprise)
* `accounting_entry`: recherche sur le code d'imputation par défaut (abonnement Entreprise)
* `mode` : en l'absence de précision, le système retourne uniquement les clients actifs. Vous pouvez utiliser les valeurs suivantes pour retourner différents groupes de clients:
    - `all` : retourne tous les clients (actifs ou archivés)
    - `company` : retourne uniquement les professionnels actifs
    - `individual` : retourne uniquement les particuliers actifs
    - `missing_siret` : retourne uniquement les entreprises françaises sans SIRET (actives ou archivées)
    - `archived` : retourne uniquement les clients archivés

#### Tri

Par défaut, les clients sont triés par ordre croissant de nom mnémotechnique.
Vous pouvez trier les résultats selon différentes méthodes en utilisant les paramètres suivants
* `sort` :
    - `asc` : tri croissant
    - `desc` : tri décroissant
* `order` : type de tri
    - `last_invoice` : tri par date de dernière facture au client
    - `last_paid` : tri par date de dernier paiement du client
    - `created` : tri par date de création
    - `updated` : tri par date de dernière modification

#### Obtention d'enregistrements spécifiques

Vous avez la possibilité d'obtenir un ensemble de clients spécifiques en transmettant une liste d'ID séparés par une virgule dans le champ `ids` (vous pouvez aussi transmettre un tableau d'ID). Dans ce cas, tous les paramètres optionnels sont ignorés à l'exception des paramètres de tri et de pagination.

### Requête

{% api_block 'shell' %}
{% curl_cmd %} "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' %}
[{
  "account_code": "411PANDORA",
  "api_custom": null,
  "api_id": null,
  "category_id": 4847,
  "city": "Neuilly-sur-Seine",
  "civility": null,
  "company_name": "pandora",
  "country": "FR",
  "currency": "EUR",
  "default_vat": null,
  "discount": null,
  "email": null,
  "fax": "",
  "first_name": "",
  "id": 180371,
  "individual": false,
  "language": null,
  "last_invoiced_on": "2012-07-28",
  "last_name": "",
  "mobile": "",
  "pay_before": "30fm",
  "penalty": null,
  "phone": "",
  "short_name": "pandora",
  "siret": "53165179200016",
  "street": "171 avenue Charles de Gaulle",
  "validity": null,
  "vat_exemption": null,
  "vat_number": "",
  "website": null,
  "zip_code": "92200"
}, {
  "account_code": "411SPOTIFY",
  "api_custom": null,
  "api_id": null,
  "category_id": null,
  "city": "Paris",
  "civility": null,
  "company_name": "spotify",
  "country": "FR",
  "currency": "EUR",
  "default_vat": null,
  "discount": null,
  "email": null,
  "fax": "",
  "first_name": "",
  "id": 180369,
  "individual": false,
  "language": null,
  "last_invoiced_on": "2013-02-28",
  "last_name": "",
  "mobile": "",
  "pay_before": "30",
  "penalty": null,
  "phone": "",
  "short_name": "spotify",
  "siret": null,
  "street": "11 bis rue christophe colomb",
  "validity": null,
  "vat_exemption": null,
  "vat_number": "",
  "website": null,
  "zip_code": "75008"
}]
{% endapi_block %}

## Créer un client

{% assign request = site.data.urls.customers.create -%}
### {{ request.method }} {{ request.url }}

Création d'un nouveau client. On obtient en retour le code JSON du client créé, avec l'ID qui lui a été attribué.

#### Remarque

Par défaut, en l'absence d'indication spécifique, chaque client créé est de type professionnel, et si vous n'avez pas indiqué de nom d'entreprise, celui ci est automatiquement dérivé du prénom et du nom du client. Lorsque vous créez un client particulier, vous devez donc le préciser en affectant la valeur `true` au champ `individual`.

### Requête

{% api_block 'shell' %}
{% curl_cmd write: true-%}
-X POST -d '{"company_name":"A small company","individual":false}' \
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' %}
Status: 201 Created
Location: /firms/FIRM_ID/customers/ID.json
{% endapi_block %}

{% api_block 'json' %}
{
  "account_code": "411ASMALLCO",
  "api_custom": null,
  "api_id": null,
  "category_id": null,
  "city": null,
  "civility": null,
  "company_name": "A small company",
  "country": null,
  "currency": "EUR",
  "default_vat": null,
  "discount": null,
  "email": null,
  "fax": null,
  "first_name": null,
  "id": 123123,
  "individual": false,
  "language": null,
  "last_invoiced_on": null,
  "last_name": null,
  "mobile": null,
  "pay_before": null,
  "penalty": null,
  "phone": null,
  "short_name": "A small company",
  "siret": null,
  "street": null,
  "validity": null,
  "vat_exemption": null,
  "vat_number": null,
  "website": null,
  "zip_code": null
}
{% endapi_block %}

## Détails d'un client

{% assign request = site.data.urls.customers.show -%}
### {{ request.method }} {{ request.url }}

Obtenir le détail du client n° ID

### Paramètres optionnels :

* `with_sepa` : par défaut, les données SEPA ne sont pas retournée par l'API. Seule la clé API de l'administrateur de la société permet d'accéder aux données SEPA, et vous devez explicitement demander ces informations en utilisant la valeur 1. Lorsque vous demandez à accéder aux informations SEPA avec une clé API autre que celle de l'administrateur du compte, le système retourne une erreur de type 403

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' %}
{
  "account_code": "411PANDORA",
  "api_custom": null,
  "api_id": null,
  "category_id": 4847,
  "city": "Neuilly-sur-Seine",
  "civility": null,
  "company_name": "pandora",
  "country": "FR",
  "currency": "EUR",
  "default_vat": null,
  "discount": null,
  "email": null,
  "fax": "",
  "first_name": "",
  "id": 123123,
  "individual": false,
  "language": null,
  "last_invoiced_on": "2012-07-28",
  "last_name": "",
  "mobile": "",
  "pay_before": "30fm",
  "penalty": null,
  "phone": "",
  "short_name": "pandora",
  "siret": "53165179200016",
  "street": "171 avenue Charles de Gaulle",
  "validity": null,
  "vat_exemption": null,
  "vat_number": "",
  "website": null,
  "zip_code": "92200"
}
{% endapi_block %}

## Modifier un client

{% assign request = site.data.urls.customers.update -%}
### {{ request.method }} {{ request.url }}

Mise à jour d'un client existant. Il n’est pas nécessaire de fournir tous les champs, vous pouvez inclure uniquement ceux que vous souhaitez modifier dans la requête. Les champs non inclus resteront inchangés.

### Requête

{% api_block 'shell' %}
{% curl_cmd write: true -%}
-X PATCH -d '{"company_name":"A big company","email":"boss@bigcompany.com"}' \
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' %}
  Status: 200 OK
{% endapi_block %}

Le corps de la réponse contient l'objet JSON mis à jour.

## Supprimer un client

{% assign request = site.data.urls.customers.destroy -%}
### {{ request.method }} {{ request.url }}

Supprime le client identifié par son ID, ainsi que tous les devis associés à ce client.
<strong>Un client ne peut être supprimé que s'il n'a jamais été facturé.</strong>

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
-X DELETE "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' %}
Status: 200 OK
{% endapi_block %}

## Archiver un client

{% assign request = site.data.urls.customers.archive -%}
### {{ request.method }} {{ request.url }}

Archive le client identifié par son ID, ce qui permet de le masquer de la liste des clients.

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
-X POST "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' %}
Status: 200 OK
{% endapi_block %}

## Restaurer un client

{% assign request = site.data.urls.customers.unarchive -%}
### {{ request.method }} {{ request.url }}

Restaure le client archivé, identifié par son ID. Ce client peut à nouveau être facturé et redevient visible dans la liste des clients.

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
-X POST "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' %}
Status: 200 OK
{% endapi_block %}

## Ajouter un fichier

{% assign request = site.data.urls.customers.upload -%}
### {{ request.method }} {{ request.url }}

Ajouter un fichier à la fiche client ID.<br/>

### Paramètres

* Le fichier doit être transmis sous forme de formulaire multipart (ie `multipart/form-data`), à l'aide de la variable `upload_file`.
* Par défaut, le fichier sera stocké avec le nom qu'il avait sur votre système. Si vous le souhaitez, vous pouvez forcer un autre nom de fichier à l'aide de la variable `filename`

### Requête

Cette requête ajoute le fichier stocké dans "/tmp/test.pdf" du poste local, avec le nom "contrat_123.pdf"

{% api_block 'shell' %}
{% curl_cmd -%}
-F "upload_file=@/tmp/test.pdf" \
"{{ request.url }}?filename=contrat_123.pdf"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' -%}
Status: 201 Created
Location: /firms/FIRM_ID/assets/1.json
{% endapi_block %}
{% api_block 'json' -%}
{
  "id": 1,
  "customer_id": 1,
  "document_name":"contrat_123.pdf",
  "document_size":18884,
  "download_url":"https://www.facturation.pro/firms/FIRM_ID/assets/1/download"
}
{% endapi_block %}

## Factures d'un client

{% assign request = site.data.urls.customers.invoices -%}
### {{ request.method }} {{ request.url }}

liste des {{ site.api.per_page }} factures les plus récentes du client ID.

### Requête

{% api_block 'shell' %}
{% curl_cmd %} "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

Cette fonction est un raccourci vers la liste des factures, liste restreinte aux factures du client ID.
La réponse est donc une redirection vers la requête à exécuter sur la liste des factures. Pour obtenir les résultats suivants et/ou filtrer ces résultats, vous devez appliquer les paramètres sur l'URL de redirection plutôt que sur l'url d'origine.

{% api_block 'plaintext' %}
Status: 302 Redirected
Location: /firms/{FIRM_ID}/invoices.json?customer_id=180371
{% endapi_block %}

## Devis d'un client

{% assign request = site.data.urls.customers.quotes -%}
### {{ request.method }} {{ request.url }}

liste des {{ site.api.per_page }} devis les plus récents du client ID.

### Requête

{% api_block 'shell' %}
{% curl_cmd %} "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

Cette fonction est un raccourci vers la liste des devis, liste restreinte aux devis du client ID.
La réponse est donc une redirection vers la requête à exécuter sur la liste des devis. Pour obtenir les résultats suivants et/ou filtrer ces résultats, vous devez appliquer les paramètres sur l'URL de redirection plutôt que sur l'url d'origine.

{% api_block 'plaintext' %}
Status: 302 Redirected
Location: /firms/{FIRM_ID}/quotes.json?customer_id=180371
{% endapi_block %}

## Liste des champs

{% include fields.md fields=site.data.fields.customer %}





# Compte

## Compte utilisateur

{% assign request = site.data.urls.account.show -%}
### {{ request.method }} {{ request.url }}

Affiche les informations sur le compte de l'utilisateur.

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' -%}
{
  "id": 1,
  "email": "moi@google.com",
  "firms": [
    {
      "id": 1,
      "name": "Ma petite entreprise"
    },
    {
      "id": 2,
      "name": "Ma grosse entreprise"
    }
  ]
}
{% endapi_block %}

## Liste des commandes d'abonnement

{% assign request = site.data.urls.account.orders -%}
### {{ request.method }} {{ request.url }}

Retourne la liste des factures d'abonnements payées pour la société ID.

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' -%}
[
  {
    "title": "Abonnement Entreprise - 12 mois",
    "amount": 48.00,
    "payment_date": "2021-01-15",
    "invoice_url": "/firms/ID/orders/11111111-4c0e-455d-9801-6aa2a9afcf34.pdf",
    "refunded": false
  },
  {
    "title": "Abonnement Premium - 12 mois",
    "amount": 30.00,
    "payment_date": "2020-01-15",
    "invoice_url": "/firms/ID/orders/11111111-6acb-479e-937f-2889dc4c3f59.pdf",
    "refunded": false
  }
]
{% endapi_block %}



# Devis

## Liste des devis

{% assign request = site.data.urls.quotes.find -%}

### {{ request.method }} {{ request.url }}

Liste des devis, par groupe de {{ site.api.per_page }} résultats.<br/>
Chaque devis est composé d'un ensemble de lignes de facturation (items).

### Optimisation des requêtes

Par défaut, l'API retourne les informations de chaque devis, sauf les lignes de facturation et les fichiers joints, afin d'optimiser les performances de vos requêtes. Pour obtenir les lignes de facturation d'un devis spécifique (ou bien la liste des pièces jointes), il vous suffit de faire une requête sur le devis concerné.

Vous avez la possibilité d'inclure les lignes de facturation et la liste des fichiers joints de chaque devis retourné dans la réponse en utilisant le paramètre suivant :

- `with_details` :
  - 1 pour inclure les lignes de facturation et la liste des pièces jointes
  - 0 (par défaut) pour ne pas inclure les lignes de facturation et la liste des pièces jointes

### Paramètres optionnels

- `page` : numéro de page
- `api_id` : recherche exacte sur le champ api_id
- `api_custom` : recherche partielle sur le champ api_custom
- `quote_ref` : recherche partielle sur le numéro de devis
- `full_quote_ref` : recherche exacte sur le numéro de devis
- `customer_id` : afficher uniquement les devis d'un client spécifique
- `title` : recherche partielle sur le l'objet du devis
- `company` : recherche partielle sur le nom de société
- `last_name` : recherche partielle sur le nom de famille
- `status`: recherche sur un statut de devis. Les valeurs possibles sont:
  {% for item in site.data.specific.quote_statuses_choices.data -%}
  {% if item[1] and item[1] != '' -%}- {{ item[1] }} : {{ item[0] }}{% endif %}
  {% endfor %}
- `category_id` : recherche sur l'ID d'une catégorie spécifique (utiliser l'ID 0 pour retrouver les devis sans catégorie)
- `followup_id` : recherche sur l'ID d'un suivi commercial spécifique
- `accounting_entry` : recherche par code d'imputation (abonnement Entreprise)
- `user_id` : limiter les résultats aux devis gérés par un collaborateur spécifique

#### Recherche par périodes

Vous pouvez limiter votre recherche à une période spécifique en utilisant les paramètres optionnels suivants:

- `period_start` : période de début
- `period_end` : période de fin

Le format des périodes peut être AAAA-MM (année-mois) ou bien AAAA-MM-JJ (année-mois-jour)

#### Tri

Par défaut, les devis sont triés par ordre décroissant de numéro de devis.
Vous pouvez trier les résultats selon différentes méthodes en utilisant les paramètres suivants:

- `sort`:
  - asc: tri croissant
  - desc: tri décroissant
- `order` : type de tri
  - customer: tri par nom mnémotechnique de client
  - total: tri par montant total de facturation
  - billed: tri par date de devis
  - created: tri par date de création d'un devis (ie date à laquelle l'enregistrement a été créé)
  - updated: tri par date de dernière modification d'un devis (ie date à laquelle l'enregistrement a été modifié pour la dernière fois)

#### Obtention d'enregistrements spécifiques

Vous avez la possibilité d'obtenir un ensemble de devis spécifiques en transmettant une liste d'ID séparés par une virgule dans le champ `ids` (vous pouvez aussi transmettre un tableau d'ID). Dans ce cas, tous les paramètres optionnels sont ignorés à l'exception des paramètres de tri et de pagination.

### Requête

{% api_block 'shell' %}
{% curl_cmd %} "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' %}
[
  {
    "amount_invoiced": "0.0",
    "api_custom": null,
    "api_id": null,
    "category_id": null,
    "currency": "EUR",
    "customer_id": 180369,
    "discount": "0.0",
    "draft": false,
    "fully_invoiced": false,
    "id": 411583,
    "ignore_quote": false,
    "information": "",
    "invoiced_on": "2013-07-29",
    "language": "fr",
    "pay_before": "30",
    "penalty": "0.0",
    "precompte": null,
    "quote_ref": 2,
    "quote_status": 0,
    "rebate_percentage": "0.0",
    "service_personne": false,
    "tax_percent": null,
    "tax_title": null,
    "term_on": "2013-08-28",
    "title": null,
    "total": "459.0",
    "vat_exemption": null,
    "invoice_ids": [],
    "items": [
      {
        "id": 949159,
        "nature": 9,
        "optional": false,
        "position": 1,
        "product_id": null,
        "quantity": "1.0",
        "style": null,
        "title": "Affichage publicitaire - Appel \u00e0 facture n\u00b03148",
        "total": "459.0",
        "unit_price": "459.0",
        "vat": "0.200"
      }
    ]
  },
  {
    "amount_invoiced": "0.0",
    "api_custom": null,
    "api_id": null,
    "category_id": 4867,
    "currency": "EUR",
    "customer_id": 180366,
    "discount": "0.0",
    "draft": false,
    "fully_invoiced": false,
    "id": 411582,
    "ignore_quote": false,
    "information": "",
    "invoiced_on": "2013-07-29",
    "language": "fr",
    "pay_before": "60fm",
    "penalty": "0.0",
    "precompte": null,
    "quote_ref": 1,
    "quote_status": 0,
    "rebate_percentage": "0.0",
    "service_personne": false,
    "tax_percent": null,
    "tax_title": null,
    "term_on": "2013-08-28",
    "title": null,
    "total": "1458.27",
    "vat_exemption": null,
    "invoice_ids": [],
    "items": [
      {
        "id": 949158,
        "nature": 9,
        "optional": false,
        "position": 1,
        "product_id": 0,
        "quantity": "1.0",
        "style": null,
        "title": "Affichage de publicit\u00e9 d\u00e9cembre 2012",
        "total": "1458.27",
        "unit_price": "1458.27",
        "vat": "0.200"
      }
    ]
  }
]
{% endapi_block %}

## Créer un devis

{% assign request = site.data.urls.quotes.create -%}
### {{ request.method }} {{ request.url }}

Création d'un nouveau devis. On obtient en retour le code JSON de l'enregistrement créé, avec l'ID qui lui a été attribué.<br/>
Un devis doit contenir au moins une ligne de facturation (champs `items`)<br/>
Le total de chaque ligne de facturation ainsi que le total du devis sont calculés automatiquement et ne doivent pas être transmis.

### Requête

{% api_block 'shell' %}
{% curl_cmd write: true-%}
-X POST -d '{
  "currency": "EUR",
  "customer_id": 1,
  "invoiced_on": "2013-07-29",
  "language": "fr",
  "pay_before": "60fm",
  "penalty": "0.0",
  "title": "Facturation mensuelle",
  "items": [
    {
      "position": 1,
      "quantity": "1.0",
      "title": "Affichage pub 1",
      "unit_price": "500",
      "vat": "0.200"
    },
    {
      "position": 2,
      "quantity": "1.0",
      "title": "Affichage pub 2",
      "unit_price": "200",
      "vat": "0.200"
    }
  ]
}' \
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' -%}
Status: 201 Created
Location: /firms/FIRM_ID/quotes/411585.json
{% endapi_block %}
{% api_block 'json' -%}
{
  "amount_invoiced": "0.0",
  "api_custom": null,
  "api_id": null,
  "category_id": null,
  "currency": "EUR",
  "customer_id": 1,
  "discount": null,
  "draft": false,
  "fully_invoiced": false,
  "id": 411585,
  "ignore_quote": false,
  "information": null,
  "invoiced_on": "2013-07-29",
  "language": "fr",
  "pay_before": "60fm",
  "penalty": "0.0",
  "precompte": null,
  "quote_ref": 4,
  "quote_status": 0,
  "rebate_percentage": "0.0",
  "service_personne": false,
  "tax_percent": null,
  "tax_title": null,
  "term_on": "2013-08-28",
  "title": "Facturation mensuelle",
  "total": "700.0",
  "vat_exemption": null,
  "items": [
    {
      "id": 949162,
      "nature": 9,
      "optional": false,
      "position": 1,
      "product_id": null,
      "quantity": "1.0",
      "style": null,
      "title": "Affichage pub 1",
      "total": "500.0",
      "unit_price": "500.0",
      "vat": "0.200"
    },
    {
      "id": 949163,
      "nature": 9,
      "optional": false,
      "position": 2,
      "product_id": null,
      "quantity": "1.0",
      "style": null,
      "title": "Affichage pub 2",
      "total": "200.0",
      "unit_price": "200.0",
      "vat": "0.200"
    }
  ]
}{% endapi_block %}

## Détails d'un devis

{% assign request = site.data.urls.quotes.show -%}
### {{ request.method }} {{ request.url }}

Obtenir le détail du devis n° ID<br/>
Chaque devis est composé d'une ou plusieurs lignes de facturation (`items`)

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' -%}
{
  "amount_invoiced": "0.0",
  "api_custom": null,
  "api_id": null,
  "category_id": null,
  "currency": "EUR",
  "customer_id": 1,
  "discount": "0.0",
  "draft": false,
  "fully_invoiced": false,
  "id": 1,
  "ignore_quote": false,
  "information": "",
  "invoiced_on": "2013-07-29",
  "language": "fr",
  "pay_before": "30",
  "penalty": "0.0",
  "precompte": null,
  "quote_ref": 2,
  "quote_status": 0,
  "rebate_percentage": "0.0",
  "service_personne": false,
  "tax_percent": null,
  "tax_title": null,
  "term_on": "2013-08-28",
  "title": null,
  "total": "459.0",
  "vat_exemption": null,
  "invoice_ids": [],
  "items": [
    {
      "id": 949159,
      "nature": 9,
      "optional": false,
      "position": 1,
      "product_id": null,
      "quantity": "1.0",
      "style": null,
      "title": "Affichage publicitaire - Appel \u00e0 facture n\u00b03148",
      "total": "459.0",
      "unit_price": "459.0",
      "vat": "0.200"
    }
  ]
}
{% endapi_block %}

## Modifier un devis

{% assign request = site.data.urls.quotes.update -%}
### {{ request.method }} {{ request.url }}

Mise à jour d'un devis existant. Il n’est pas nécessaire de fournir tous les champs, vous pouvez inclure uniquement ceux que vous souhaitez modifier dans la requête. Les champs non inclus resteront inchangés.
Par contre, si vous souhaitez modifier les lignes de facturation, vous devez systématiquement fournir la liste complète des lignes de facturation, y compris celles que vous ne souhaitez pas modifier.

Un devis doit toujours contenir au moins une ligne de facturation:
* Pour ajouter une ligne de facturation, l'id de l'item doit être vide.
* Pour modifier une ligne de facturation, l'id de l'item doit être spécifié.
* Pour supprimer une ligne de facturation, il suffit de passer l'id et un champ `_destroy` avec la valeur "1"

### Requête

{% api_block 'shell' %}
{% curl_cmd write: true -%}
-X PATCH -d '{
  "id": "ID",
  "api_custom": null,
  "api_id": null,
  "customer_id": 1,
  "title": "Creation internet",
  "quote_status": "1",
  "discount": "0.0",
  "information": "TEST",
  "pay_before": "30",
  "penalty": "3.0",
  "items": [
    {
      "position": "1",
      "product_id": "10",
      "quantity": "1.0",
      "title": "Campagne pub",
      "unit_price": "300.0",
      "nature": "2"
    },
    {
      "id": "889",
      "_destroy": "1"
    }
  ]
}'
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' -%}
Status: 200 OK
{% endapi_block %}

Le corps de la réponse contient l'objet JSON mis à jour.

## Supprimer un devis

{% assign request = site.data.urls.quotes.destroy -%}
### {{ request.method }} {{ request.url }}

Supprime le devis identifié par son ID.

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
-X DELETE "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' %}
Status: 200 OK
{% endapi_block %}

## Télécharger un devis

{% assign request = site.data.urls.quotes.download -%}
### {{ request.method }} {{ request.url }}

Télécharger le devis n° ID au format PDF.

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
 -o devis.pdf "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

Vous obtenez le fichier PDF du devis demandé.

## Télécharger une facture pro-forma

{% assign request = site.data.urls.quotes.download -%}
### {{ request.method }} {{ request.url }}?proforma=1

Une facture proforma n'est rien d'autre qu'un devis pour lequel vous vous engagez à appliquer les prix indiqués dans ce devis. Cette methode vous permet donc de télécharger le devis n° ID sous forme de facture PDF proforma .

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
 -o proforma.pdf "{{ request.url | api_url }}?proforma=1"
{% endapi_block %}

### Réponse

Vous obtenez le fichier PDF de la facture proforma demandée.

## Etablir un acompte sur un devis

{% assign request = site.data.urls.quotes.partial_invoice -%}
### {{ request.method }} {{ request.url }}

Factuation d'un acompte sur le devis ID.

### Paramètres obligatoires

- `amount` : montant HT de l'acompte
- `vat` : taux de TVA appliqué à l'acompte si c'est un devis avec TVA
- `nature` : nature de la prestation si c'est un devis émis par un micro-entrepreneur.

Vous devez obligatoirement fournir soit le taux de TVA, soit la nature de la prestation (selon le type d'entreprise que vous gérez). Le montant de l'acompte doit être strictement inférieur au montant total restant à facturer pour ce taux de TVA ou cette nature de prestation.

Notre outil ne propose pas de faire d'acomptes avec plusieurs taux de TVA ou plusieurs natures de prestation. Il faut si besoin faire un acompte distinct pour chaque taux de TVA ou chaque nature de prestation.

### Paramètres optionnels

- `invoiced_on` : date de la facture d'acompte (par défaut la date du jour)
- `purchase_number` : référence eventuelle du bon de commande à indiquer sur la facture d'acompte
- `api_id` : mémorisation d'un ID spécifique pour l'acompte
- `api_custom` : mémorisation d'une information libre pour l'acompte


### Requête

{% api_block 'shell' %}
{% curl_cmd write: true-%}
-X POST -d '{"vat": 0.2, "amount": "300","invoiced_on": "2026-09-17"}' \
"{{ request.url | api_url }}"
{% endapi_block %}

#### Réponse

{% api_block 'plaintext' %}
Status: 201 Created
Location: /firms/FIRM_ID/invoices/INVOICE_ID.json
{% endapi_block %}

{% api_block 'json' %}
{
  "id": 14302655,
  "customer_id": 25185,
  "title": "Réparation toiture",
  "language": "fr",
  "category_id": 1,
  "followup_id": -1,
  "invoiced_on": "2026-09-17",
  "term_on": "2026-10-02",
  "draft": false,
  "balance_year": 2026,
  "total": "300.0",
  "total_with_vat": "360.0",
  "currency": "EUR",
  "rebate_percentage": "0.0",
  "exchange_rate": "1.0",
  "estimated_rate": false,
  "vat_exemption": null,
  "vat_country": "IE",
  "tax_title": null,
  "tax_percent": null,
  "penalty": null,
  "pay_before": "15",
  "discount": null,
  "precompte": null,
  "activity_title": null,
  "service_personne": false,
  "accounting_entry": "706200",
  "information": null,
  "internal_note": null,
  "purchase_number": null,
  "created_at": "2026-09-17T15:06:54.711+02:00",
  "updated_at": "2026-09-17T15:06:54.684+02:00",
  "items": [
    {
      "id": 36303847,
      "quantity": "1.0",
      "measure": null,
      "title": "Acompte sur le devis n°1006",
      "unit_price": "300.0",
      "vat": "0.2",
      "product_id": null,
      "position": 0,
      "total": "300.0",
      "optional": false,
      "style": null,
      "nature": 9,
      "sap_nature": null
    }
  ],
  "api_id": null,
  "api_custom": null,
  "soft_deleted": false,
  "hard_delete_on": null,
  "delivery_on": null,
  "quote_id": 14302654,
  "invoice_ref": "2026-61",
  "external_ref": null,
  "full_invoice_ref": "2026-61",
  "payment_mode": 0,
  "paid_on": null,
  "payment_ref": null,
  "paid_in_main_currency": null,
  "estimated_total_in_main_currency": 360,
  "refund_id": 0,
  "pay_url": null,
  "balance": "360.0",
  "external": false,
  "overdue_at": null,
  "recurring_invoice_id": null,
  "paid_in_euros": null,
  "estimated_total_euro_paid": 360,
  "settlements": [],
  "files": []
}
{% endapi_block %}

## Facturer / Solder un devis

{% assign request = site.data.urls.quotes.invoice -%}
### {{ request.method }} {{ request.url }}

Si des acomptes ont été enregistrés pour le devis, ils seront pris en compte et cette méthode génère la facture de solde en tenant compte des acomptes déjà versés. Sinon l'intégralité du devis est facturé.

### Paramètres optionnels

- `invoiced_on` : date de la facture de solde (par défaut la date du jour)
- `purchase_number` : référence eventuelle du bon de commande à indiquer sur la facture de solde
- `api_id` : mémorisation d'un ID spécifique pour la facture de solde
- `api_custom` : mémorisation d'une information libre pour la facture de solde

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
 -X POST "{{ request.url | api_url }}?api_id=99&api_custom=fin_de_chantier"
{% endapi_block %}

#### Réponse

{% api_block 'plaintext' %}
Status: 201 Created
Location: /firms/FIRM_ID/invoices/INVOICE_ID.json
{% endapi_block %}

{% api_block 'json' %}
{
  "id": 14302656,
  "customer_id": 25185,
  "title": "Réparation toiture",
  "language": "fr",
  "category_id": 1,
  "followup_id": -1,
  "invoiced_on": "2026-09-17",
  "term_on": "2026-10-02",
  "draft": false,
  "balance_year": 2026,
  "total": "700.0",
  "total_with_vat": "840.0",
  "currency": "EUR",
  "rebate_percentage": "0.0",
  "exchange_rate": "1.0",
  "estimated_rate": false,
  "vat_exemption": null,
  "vat_country": "FR",
  "tax_title": null,
  "tax_percent": null,
  "penalty": null,
  "pay_before": "15",
  "discount": null,
  "precompte": null,
  "activity_title": null,
  "service_personne": false,
  "accounting_entry": "706200",
  "information": null,
  "internal_note": null,
  "purchase_number": null,
  "created_at": "2026-09-17T15:07:04.379+02:00",
  "updated_at": "2026-09-17T15:07:04.335+02:00",
  "items": [
    {
      "id": 36303848,
      "quantity": "1.0",
      "measure": null,
      "title": "Refection de votre toiture",
      "unit_price": "1000.0",
      "vat": "0.2",
      "product_id": null,
      "position": 1,
      "total": "1000.0",
      "optional": false,
      "style": null,
      "nature": 9,
      "sap_nature": null
    },
    {
      "id": 36303849,
      "quantity": "1.0",
      "measure": null,
      "title": "Acompte n°2026-61",
      "unit_price": "-300.0",
      "vat": "0.2",
      "product_id": null,
      "position": 2,
      "total": "-300.0",
      "optional": false,
      "style": null,
      "nature": 9,
      "sap_nature": null
    }
  ],
  "api_id": 99,
  "api_custom": "fin_de_chantier",
  "delivery_on": null,
  "quote_id": 14302654,
  "invoice_ref": "2026-62",
  "external_ref": null,
  "full_invoice_ref": "2026-62",
  "payment_mode": 0,
  "paid_on": null,
  "payment_ref": null,
  "paid_in_main_currency": null,
  "estimated_total_in_main_currency": 840,
  "refund_id": 0,
  "pay_url": null,
  "balance": "840.0",
  "external": false,
  "overdue_at": null,
  "recurring_invoice_id": null,
  "paid_in_euros": null,
  "estimated_total_euro_paid": 840,
  "settlements": [],
  "files": [],
}
{% endapi_block %}

## Envoyer un devis par courriel

{% assign request = site.data.urls.quotes.email -%}
### {{ request.method }} {{ request.url }}

Permet d'envoyer un devis par courriel.

* Si vous avez définit un modèle d'envoi, ce modèle est utilisé pour générer le mail. Vous pouvez modifier le contenu du mail en précisant son titre et son message.
* Le champ `to` est automatiquement rempli avec l'adresse email enregistrée dans la fiche du client si vous ne précisez rien.
* Les champs `cc` et `bcc` sont automatiquement remplis avec les adresses que vous avez renseignées dans la page Paramètres / Email de votre compte si vous ne précisez rien.

#### Remarques

Cette fonctionnalité n'est accessible que si vous avez configuré votre propre serveur SMTP dans l'onglet "Paramètres" / "Email" de votre entreprise.

### Requête

{% api_block 'shell' %}
{% curl_cmd write: true -%}
-d '{
  "to": "machin@test.com",
  "cc": "bidule@test.com",
  "bcc": "boss@test.com",
  "subject": "Votre devis",
  "message": "Comme convenu, veuillez trouver ci-joint le devis pour nos travaux."
}' \
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' -%}
Status: 201 Created
{% endapi_block %}

## Ajouter une fichier

{% assign request = site.data.urls.quotes.upload -%}
### {{ request.method }} {{ request.url }}

Ajoute une pièce jointe au devis ID.

### Paramètres

* Le fichier doit être transmis sous forme de formulaire multipart (ie "multipart/form-data"), à l'aide de la variable `upload_file`.
* Par défaut, le fichier sera stocké avec le nom qu'il avait sur votre système. Si vous le souhaitez, vous pouvez forcer un autre nom de fichier à l'aide de la variable `filename`
* Si vous souhaitez rendre visible ce fichier au client, il suffit de l'indiquer en affectant la valeur 1 la variable `visible`

### Requête

Cette requête ajoute le fichier stocké dans "/tmp/test.pdf" du poste local au devis possédant l'ID 1, en le renommant en "justificatif.pdf" et en le rendant visible par le client

{% api_block 'shell' %}
{% curl_cmd -%}
-F "upload_file=@/tmp/test.pdf" \
"{{ request.url }}?filename=justificatif.pdf&visible=1"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' -%}
Status: 201 Created
Location: /firms/FIRM_ID/assets/1.json
{% endapi_block  %}
{% api_block 'json' -%}
{
  "id": 1,
  "quote_id": 1,
  "document_name":"justificatif.pdf",
  "document_size":18884,
  "download_url":"https://www.facturation.pro/firms/FIRM_ID/assets/1/download",
  "visible": true
}
{% endapi_block %}

## Liste des champs

{% include fields.md fields=site.data.fields.quote %}


### Ligne de facturation

Les lignes de facturations sont transmises sous forme d'un tableau de lignes, dans le champ ```items``` du devis.

{% include fields.md fields=site.data.fields.item %}



# Factures

## Liste des factures

{% assign request = site.data.urls.invoices.find -%}

### {{ request.method }} {{ request.url }}

Liste des factures, par groupe de {{ site.api.per_page }} résultats.<br/>
Chaque facture est composée d'un ensemble de lignes de facturation (items).

### Optimisation des requêtes

Par défaut, l'API retourne les informations de chaque facture, sauf les lignes de facturation et les fichiers joints, afin d'optimiser les performances de vos requêtes. Pour obtenir les lignes de facturation d'une facture spécifique (ou bien la liste des pièces jointes), il vous suffit de faire une requête sur la facture concernée.

Vous avez la possibilité d'inclure plus ou moins d'informations avec chaque facture retournée dans la réponse en utilisant les paramètres suivants :

- `with_details` :
  - 1 pour inclure les lignes de facturation et la liste des pièces jointes
  - 0 (par défaut) pour ne pas inclure les lignes de facturation et la liste des pièces jointes
- `with_settlements` :
  - 1 pour inclure la liste des règlements partiels enregistrés pour chaque facture
  - 0 (par défaut) pour ne pas inclure la liste des règlements partiels

### Paramètres optionnels

- `page` : numéro de page
- `api_id` : recherche exacte sur le champ api_id
- `api_custom` : recherche partielle sur le champ api_custom
- `invoice_ref` : recherche partielle sur le numéro de facture
- `full_invoice_ref` : recherche exacte sur le numéro de facture (incluant son eventuel prefixe)
- `payment_ref` : recherche partielle sur la référence du paiement
- `title` : recherche partielle sur le l'objet de la facture
- `customer_id` : afficher uniquement les factures d'un client spécifique
- `company` : recherche partielle sur le nom de société
- `last_name` : recherche partielle sur le nom de famille
- `bill_type`: recherche sur un type de facture spécifique. Les valeurs possibles sont :
  {% for item in site.data.specific.bills_type_choices.data -%}
  {% if item[1] and item[1] != '' -%}- {{ item[1] }} : {{ item[0] }}{% endif %}
  {% endfor %}
- `category_id`: recherche sur l'ID d'une catégorie spécifique (utiliser l'ID 0 pour retrouver les factures sans catégorie)
- `followup_id`: recherche sur l'ID d'un suivi commercial spécifique
- `accounting_entry`: recherche par code d'imputation (abonnement Entreprise)
- `user_id` : limiter les résultats aux factures gérées par un collaborateur spécifique

#### Recherche par périodes

Vous pouvez limiter votre recherche à une période spécifique en utilisant les paramètres optionnels suivants:

- `period_start` : période de début
- `period_end` : période de fin
- `period_type` : si ce champ est vide, la recherche par période se fait sur les périodes d'encaissement. Pour faire une recherche par périodes de facturation, utiliser la valeur "billed" (sans guillemets)

Le format des périodes peut être AAAA-MM (année-mois) ou bien AAAA-MM-JJ (année-mois-jour)

#### Tri

Par défaut, les factures sont triées par ordre décroissant de numéro de facture.
Vous pouvez trier les résultats selon différentes méthodes en utilisant les paramètres suivants

- `sort` :
  - asc: tri croissant
  - desc: tri décroissant
- `order` : type de tri
  - customer: tri par nom mnémotechnique de client
  - paid: tri par date de paiement
  - total: tri par montant total de facturation
  - billed: tri par date de facturation
  - term: tri par date d'échéance
  - created: tri par date de création d'une facture (ie date à laquelle l'enregistrement a été créé)
  - updated: tri par date de dernière modification d'une facture (ie date à laquelle l'enregistrement a été modifié pour la dernière fois)

#### Obtention d'enregistrements spécifiques

Vous avez la possibilité d'obtenir un ensemble de factures spécifiques en transmettant une liste d'ID séparés par une virgule dans le champ `ids` (vous pouvez aussi transmettre un tableau d'ID). Dans ce cas, tous les paramètres optionnels sont ignorés à l'exception des paramètres de tri et de pagination.

### Requête

{% api_block 'shell' %}
{% curl_cmd %} "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' %}
[
  {
    "api_custom": null,
    "api_id": null,
    "category_id": null,
    "currency": "EUR",
    "customer_id": 180366,
    "customer_name": "Big Corp",
    "external_ref": null,
    "discount": null,
    "draft": false,
    "id": 411588,
    "information": null,
    "invoice_ref": "201307-4",
    "invoiced_on": "2013-07-29",
    "language": "fr",
    "paid_on": null,
    "pay_before": "60fm",
    "payment_mode": 0,
    "payment_ref": null,
    "penalty": "0.0",
    "precompte": null,
    "quote_id": null,
    "rebate_percentage": "0.0",
    "service_personne": false,
    "tax_percent": null,
    "tax_title": null,
    "term_on": "2013-09-30",
    "title": "Facturation mensuelle",
    "total": "700.0",
    "vat_exemption": null,
    "items": [
      {
        "id": 949167,
        "nature": 9,
        "optional": false,
        "position": 1,
        "product_id": null,
        "quantity": "1.0",
        "style": null,
        "title": "Affichage pub 1",
        "total": "500.0",
        "unit_price": "500.0",
        "vat": "0.200"
      },
      {
        "id": 949168,
        "nature": 9,
        "optional": false,
        "position": 2,
        "product_id": null,
        "quantity": "1.0",
        "style": null,
        "title": "Affichage pub 2",
        "total": "200.0",
        "unit_price": "200.0",
        "vat": "0.200"
      }
    ]
  },
  {
    "api_custom": null,
    "api_id": null,
    "category_id": null,
    "currency": "EUR",
    "customer_id": 180366,
    "customer_name": "Big Corp",
    "external_ref": null,
    "discount": null,
    "draft": false,
    "id": 411587,
    "information": null,
    "invoice_ref": "201307-3",
    "invoiced_on": "2013-07-29",
    "language": "fr",
    "paid_on": null,
    "pay_before": "60fm",
    "payment_mode": 0,
    "payment_ref": null,
    "penalty": "0.0",
    "precompte": null,
    "quote_id": null,
    "rebate_percentage": "0.0",
    "service_personne": false,
    "tax_percent": null,
    "tax_title": null,
    "term_on": "2013-09-30",
    "title": "Facturation mensuelle",
    "total": "700.0",
    "paid_in_main_currency": null,
    "vat_exemption": null,
    "items": [
      {
        "id": 949165,
        "nature": 9,
        "optional": false,
        "position": 1,
        "product_id": null,
        "quantity": "1.0",
        "style": null,
        "title": "Affichage pub 1",
        "total": "500.0",
        "unit_price": "500.0",
        "vat": "0.200"
      },
      {
        "id": 949166,
        "nature": 9,
        "optional": false,
        "position": 2,
        "product_id": null,
        "quantity": "1.0",
        "style": null,
        "title": "Affichage pub 2",
        "total": "200.0",
        "unit_price": "200.0",
        "vat": "0.200"
      }
    ]
  }
]
{% endapi_block %}

## Créer une facture

{% assign request = site.data.urls.invoices.create -%}
### {{ request.method }} {{ request.url }}

Création d'une nouvelle facture. On obtient en retour le code JSON de l'enregistrement créé, avec l'ID qui lui a été attribué.<br/>
Une facture doit au moins contenir une ligne de facturation (champs items)<br/>
Le total de chaque ligne de facturation ainsi que le total de la facture sont calculés automatiquement et ne doivent pas être transmis.

#### Remarques

* Si vous souhaitez créer une facture en mode brouillon, ajoutez le paramètre `type_doc=draft` à l'url.
* Si vous souhaitez **importer une facture externe** (i.e. enregistrer dans votre compte une **facture créée dans un autre outil**, pour en tenir compte dans les statistiques et les exports de votre entreprise), ajoutez le paramètre `external=1` à l'url. Dans ce cas, vous devez obligatoirement préciser le numéro de la facture d'origine dans le champs "external_ref".

### Requête

{% api_block 'shell' %}
{% curl_cmd write: true-%}
-X POST -d '{
  "currency": "EUR",
  "customer_id": 1,
  "invoiced_on": "2013-07-29",
  "language": "fr",
  "pay_before": "60fm",
  "penalty": "0.0",
  "title": "Facturation mensuelle",
  "items": [
    {
      "position": 1,
      "quantity": "1.0",
      "title": "Affichage pub 1",
      "unit_price": "500",
      "vat": "0.200"
    },
    {
      "position": 2,
      "quantity": "1.0",
      "title": "Affichage pub 2",
      "unit_price": "200",
      "vat": "0.200"
    }
  ]
}' \
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' -%}
Status: 201 Created
Location: /firms/FIRM_ID/invoices/1.json
{% endapi_block %}

{% api_block 'json' -%}
{
  "api_custom": null,
  "api_id": null,
  "category_id": null,
  "currency": "EUR",
  "customer_id": 180366,
  "external_ref": null,
  "discount": null,
  "draft": false,
  "id": 411588,
  "information": null,
  "invoice_ref": "201307-4",
  "invoiced_on": "2013-07-29",
  "language": "fr",
  "paid_on": null,
  "pay_before": "60fm",
  "payment_mode": 0,
  "payment_ref": null,
  "penalty": "0.0",
  "precompte": null,
  "quote_id": null,
  "rebate_percentage": "0.0",
  "service_personne": false,
  "tax_percent": null,
  "tax_title": null,
  "term_on": "2013-09-30",
  "title": "Facturation mensuelle",
  "total": "700.0",
  "vat_exemption": null,
  "items": [
    {
      "id": 949167,
      "nature": 9,
      "optional": false,
      "position": 1,
      "product_id": null,
      "quantity": "1.0",
      "style": null,
      "title": "Affichage pub 1",
      "total": "500.0",
      "unit_price": "500.0",
      "vat": "0.200"
    },
    {
      "id": 949168,
      "nature": 9,
      "optional": false,
      "position": 2,
      "product_id": null,
      "quantity": "1.0",
      "style": null,
      "title": "Affichage pub 2",
      "total": "200.0",
      "unit_price": "200.0",
      "vat": "0.200"
    }
  ]
}
{% endapi_block %}

## Détails d'une facture

{% assign request = site.data.urls.invoices.show -%}
### {{ request.method }} {{ request.url }}

Obtenir le détail de la facture n° ID<br/>
Chaque facture est composée d'une ou plusieurs lignes de facturation (items)

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' -%}
{
  "api_custom": null,
  "api_id": null,
  "category_id": null,
  "currency": "EUR",
  "customer_id": 1,
  "external_ref": null,
  "discount": null,
  "draft": false,
  "id": 1,
  "information": null,
  "invoice_ref": "201307-4",
  "invoiced_on": "2013-07-29",
  "language": "fr",
  "paid_on": null,
  "pay_before": "60fm",
  "payment_mode": 0,
  "payment_ref": null,
  "penalty": "0.0",
  "precompte": null,
  "quote_id": null,
  "rebate_percentage": "0.0",
  "service_personne": false,
  "tax_percent": null,
  "tax_title": null,
  "term_on": "2013-09-30",
  "title": "Facturation mensuelle",
  "total": "700.0",
  "paid_in_main_currency": null,
  "vat_exemption": null,
  "items": [
    {
      "id": 949167,
      "nature": 9,
      "optional": false,
      "position": 1,
      "product_id": null,
      "quantity": "1.0",
      "style": null,
      "title": "Affichage pub 1",
      "total": "500.0",
      "unit_price": "500.0",
      "vat": "0.200"
    },
    {
      "id": 949168,
      "nature": 9,
      "optional": false,
      "position": 2,
      "product_id": null,
      "quantity": "1.0",
      "style": null,
      "title": "Affichage pub 2",
      "total": "200.0",
      "unit_price": "200.0",
      "vat": "0.200"
    }
  ]
}
{% endapi_block -%}

## Modifier une facture

{% assign request = site.data.urls.invoices.update -%}
### {{ request.method }} {{ request.url }}

Mise à jour d'une facture. Lorsque la facture est un brouillon, l'ensemble des données est modifiable, par contre, une fois la facture finalisée, tout ce qui influe sur le montant de la facturation ne peut plus être modifié. Pour annuler une facture, vous devez faire un avoir.

La mise à jour d'une facture sert essentiellement à enregistrer le règlement de la facture lorsque le règlement est différé, ou bien à mettre à jour le champ d'informations et les conditions de règlement.

Il n’est pas nécessaire de fournir tous les champs, vous pouvez inclure uniquement ceux que vous souhaitez modifier dans la requête. Les champs non inclus resteront inchangés.
Par contre, si vous souhaitez modifier les lignes de facturation, vous devez systématiquement fournir la liste complète des lignes de facturation, y compris celles que vous ne souhaitez pas modifier.

### Paramètres

* `type_doc` : par défaut une facture reste dans son état (brouillon ou finalisée) lors de sa mise à jour. Si vous souhaitez changer le status d'une facture brouillon, utilisez la valeur `final` pour finaliser la facture, ou bien `draft` pour rester en mode brouillon. Une facture finalisée ne peut pas changer de status.

#### Remarques

Pour enregistrer différents modes de règlement sur une facture, utilisez le mécanisme des [règlements multiples](/api/reglements). Veuillez noter que le système de règlement multiple est uniquement prévu pour enregistrer les différents modes de règlement d'une facture, il ne s'agit pas d'un système de gestion des paiements en plusieurs fois. Pour un paiement en plusieurs fois, les méthodes légales sont de facturer vos prestations sous forme de X factures d'acompte et d'une facture de solde, ou bien de passer par un organisme de crédit pour mettre en place des solutions de crédit gratuit ou payant pour vos clients.

### Requête

Dans l'exemple ci dessous, on enregistre le règlement de la facture par Paypal le 6 juin 2020

{% api_block 'shell' %}
{% curl_cmd write: true -%}
-X PATCH -d '{"paid_on":"2020-04-06","payment_mode":1}' \
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' -%}
Status: 200 OK
{% endapi_block %}

Le corps de la réponse contient l'objet JSON mis à jour.

## Supprimer une facture

{% assign request = site.data.urls.invoices.destroy -%}
### {{ request.method }} {{ request.url }}

Supprime la facture identifiée par son ID à condition que cette facture soit un brouillon.
Si la facture a été finalisée, elle ne sera pas supprimée et vous recevrez un message d'erreur.

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
-X DELETE "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' %}
Status: 200 OK
{% endapi_block %}

## Télécharger une facture

{% assign request = site.data.urls.invoices.download -%}
### {{ request.method }} {{ request.url }}

Télécharger la facture n° ID au format PDF

#### Remarques

Lorsqu'une facture est réglée, le système vous retourne par défaut la facture acquittée. Si vous souhaitez obtenir la facture originale (sans les informations de règlement), ajoutez le paramètre `original=1` à l'url.

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
 -o facture.pdf "{{ request.url | api_url }}?original=1"
{% endapi_block %}

### Réponse

Vous obtenez le fichier PDF de la facture demandée

## Avoir sur une facture

{% assign request = site.data.urls.invoices.refund -%}
### {{ request.method }} {{ request.url }}

Effectue un avoir de la facture n° ID

### Paramètres optionnels

* `api_id` : mémorisation d'un ID spécifique pour l'avoir
* `api_custom` : mémorisation d'une information libre pour l'avoir

### Requête


{% api_block 'shell' %}
{% curl_cmd write: true -%}
-X POST "{{ request.url | api_url }}?api_id=32&api_custom=remboursement+suite+plainte+client"
{% endapi_block %}

### Réponse

{% api_block 'json' -%}
{
  "api_custom": "remboursement suite plainte client",
  "api_id": 32,
  "category_id": null,
  "currency": "EUR",
  "customer_id": 180366,
  "external_ref": null,
  "discount": "0.0",
  "draft": false,
  "id": 411589,
  "information": null,
  "invoice_ref": "201307-5",
  "invoiced_on": "2013-07-29",
  "language": "fr",
  "paid_on": "2013-07-29",
  "pay_before": "60fm",
  "payment_mode": 99,
  "payment_ref": null,
  "penalty": "0.0",
  "precompte": null,
  "quote_id": null,
  "rebate_percentage": "0.0",
  "service_personne": false,
  "tax_percent": null,
  "tax_title": null,
  "term_on": "2013-09-30",
  "title": "Facturation mensuelle",
  "total": "-700.0",
  "paid_in_main_currency": "-837.2",
  "vat_exemption": null
}
{% endapi_block %}

## Envoyer une facture par courriel

{% assign request = site.data.urls.invoices.email -%}
### {{ request.method }} {{ request.url }}

Permet d'envoyer une facture finalisée par courriel.

* Si vous avez définit un modèle d'envoi, ce modèle est utilisé pour générer le mail. Le système utilise le modèle "Factures" pour les factures non payées et non échues, le modèle "Relance" pour les factures non payées et échues, et enfin le modèle "Confirmation de règlement" pour les factures réglées.<br/>Vous pouvez modifier le contenu du mail en précisant son titre et son message.
* Le champ `to` est automatiquement rempli avec l'adresse email enregistrée dans la fiche du client si vous ne précisez rien.
* Les champs `cc` et `bcc` sont automatiquement remplis avec les adresses que vous avez renseignées dans la page Paramètres / Email de votre compte si vous ne précisez rien.


#### Remarques

* Cette fonctionnalité n'est accessible que si vous avez configuré votre propre serveur SMTP dans l'onglet "Paramètres" / "Email" de votre entreprise.
* Seules les factures finalisées peuvent être envoyée par courriel: les brouillons ou les factures externes ne peuvent pas être transmise par courriel.

### Requête

{% api_block 'shell' %}
{% curl_cmd write: true -%}
-d '{
"to": "machin@test.com",
"cc": "bidule@test.com",
"bcc": "boss@test.com",
"subject": "Votre facture",
"message": "Veuillez trouver ci-joint la facture pour nos travaux."
}' \
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' -%}
Status: 201 Created
{% endapi_block %}

## Règlements partiels

La liste des règlements partiels enregistrés pour une facture est retournée dans le détail d'une facture, dans la clé `settlements`.
Si vous souhaitez ajouter ou supprimer des règlements partiels, vous pouvez consulter la [documentation disponible ici](/api/reglements/).

## Ajouter un fichier

{% assign request = site.data.urls.invoices.upload -%}
### {{ request.method }} {{ request.url }}

Ajoute une pièce jointe à la facture ID.

### Paramètres

* Le fichier doit être transmis sous forme de formulaire multipart (ie "multipart/form-data"), à l'aide de la variable `upload_file`.
* Par défaut, le fichier sera stocké avec le nom qu'il avait sur votre système. Si vous le souhaitez, vous pouvez forcer un autre nom de fichier à l'aide de la variable `filename`
* Si vous souhaitez rendre visible ce fichier au client, il suffit de l'indiquer en affectant la valeur 1 la variable `visible`

### Requête

Cette requête ajoute le fichier stocké dans "/tmp/test.pdf" du poste local à la facture possédant l'ID 1, en le renommant en "justificatif.pdf" et en le rendant visible par le client

{% api_block 'shell' %}
{% curl_cmd -%}
-F "upload_file=@/tmp/test.pdf" \
"{{ request.url }}?filename=justificatif.pdf&visible=1"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' -%}
Status: 201 Created
Location: /firms/FIRM_ID/assets/1.json
{% endapi_block %}

{% api_block 'json' -%}
{
  "id": 1,
  "invoice_id": 1,
  "document_name":"justificatif.pdf",
  "document_size":18884,
  "download_url":"https://www.facturation.pro/firms/FIRM_ID/assets/1/download",
  "visible": true
}
{% endapi_block %}

## Liste des champs

{% include fields.md fields=site.data.fields.invoice %}

### Ligne de facturation

Les lignes de facturations sont transmises sous forme d'un tableau de lignes, dans le champ ```items``` de la facture

{% include fields.md fields=site.data.fields.item %}



# Factures récurrentes

## Liste des factures récurrentes

{% assign request = site.data.urls.recurring_invoices.find -%}

### {{ request.method }} {{ request.url }}

Liste des factures récurrentes, par groupe de {{ site.api.per_page }} résultats.<br/>
Chaque facture récurrente est composée d'un ensemble de lignes de facturation (items) ainsi que d'informations spécifiques à la récurrence et à la transmission éventuelle de la facture par courriel.

### Optimisation des requêtes

Par défaut, l'API retourne les informations de chaque facture récurrente, sauf les lignes de facturation et le contenu des courriels, afin d'optimiser les performances de vos requêtes. Pour obtenir les lignes de facturation d'une facture spécifique (ou bien le contenu du courriel), il vous suffit de faire une requête sur la facture récurrente concernée.

Vous avez la possibilité d'inclure plus ou moins d'informations avec chaque facture récurrente retournée dans la réponse en utilisant les paramètres suivants :

- `with_details` :
  - 1 pour inclure les lignes de facturation et le courriel
  - 0 (par défaut) pour ne pas inclure les lignes de facturation et le contenu du courriel

### Paramètres optionnels

- `page` : numéro de page
- `title` : recherche partielle sur le l'objet de la facture
- `company` : recherche partielle sur le nom de société
- `last_name` : recherche partielle sur le nom de famille
- `email` : recherche partielle sur une adresse email utilisée dans le courriel associé à la facture récurrente
- `status`: recherche sur l'état des factures récurrentes. Les valeurs possibles sont :
  {% for item in site.data.specific.recurring_status.data -%}
  {% if item[1] and item[1] != '' -%}- {{ item[1] }} : {{ item[0] }}{% endif %}
  {% endfor %}
- `frequency` : recherche sur la fréquence de la facture récurrente. Les valeurs possibles sont :
  {% for item in site.data.specific.recurring_frequency.data -%}
  {% if item[1] and item[1] != '' -%}- {{ item[1] }} : {{ item[0] }}{% endif %}
  {% endfor %}
- `category_id`: recherche sur l'ID d'une catégorie spécifique (utiliser l'ID 0 pour retrouver les factures sans catégorie)

#### Tri

Par défaut, les factures sont triées par ordre décroissant de numéro de facture.
Vous pouvez trier les résultats selon différentes méthodes en utilisant les paramètres suivants

- `sort` :
  - asc: tri croissant
  - desc: tri décroissant
- `order` : type de tri
  - customer: tri par nom mnémotechnique de client
  - paid: tri par date de paiement
  - total: tri par montant total de facturation
  - last_run: date de dernière exécution
  - next_run: date de prochaine exécution


#### Obtention d'enregistrements spécifiques

Vous avez la possibilité d'obtenir un ensemble de factures spécifiques en transmettant une liste d'ID séparés par une virgule dans le champ `ids` (vous pouvez aussi transmettre un tableau d'ID). Dans ce cas, tous les paramètres optionnels sont ignorés à l'exception des paramètres de tri et de pagination.

### Requête

{% api_block 'shell' %}
{% curl_cmd %} "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' %}
[
  {
    "id": 1,
    "customer_id": 1,
    "title": null,
    "language": "fr",
    "category_id": 1,
    "followup_id": -1,
    "invoiced_on": "2025-09-08",
    "term_on": null,
    "draft": true,
    "balance_year": null,
    "total": "500.0",
    "total_with_vat": "500.0",
    "currency": "EUR",
    "rebate_percentage": "0.0",
    "exchange_rate": null,
    "estimated_rate": false,
    "vat_exemption": "Autoliquidation art. 196 directive UE 2006/112/CE",
    "vat_country": "FR",
    "tax_title": null,
    "tax_percent": null,
    "penalty": null,
    "pay_before": "15",
    "discount": null,
    "precompte": null,
    "activity_title": null,
    "service_personne": false,
    "accounting_entry": "706200",
    "information": "",
    "internal_note": "",
    "purchase_number": "",
    "created_at": "2025-09-08T14:42:01.191+02:00",
    "updated_at": "2025-09-08T14:42:01.191+02:00",
    "api_id": null,
    "api_custom": null,
    "soft_deleted": false,
    "hard_delete_on": null,
    "mailing": false,
    "payment_mode": 3,
    "paid_on": null,
    "next_run_on": "2025-09-09",
    "last_run_on": "2025-08-09",
    "occurrence": null,
    "frequency": 30
  },
  {
    "id": 2,
    "customer_id": 2,
    "title": null,
    "language": "fr",
    "category_id": 8116,
    "followup_id": -1,
    "invoiced_on": "2015-01-20",
    "term_on": null,
    "draft": false,
    "balance_year": null,
    "total": "10000.0",
    "total_with_vat": "12000.0",
    "currency": "EUR",
    "rebate_percentage": "0.0",
    "exchange_rate": null,
    "estimated_rate": false,
    "vat_exemption": null,
    "vat_country": "FR",
    "tax_title": null,
    "tax_percent": null,
    "penalty": "0.0",
    "pay_before": "60",
    "discount": "0.0",
    "precompte": null,
    "activity_title": null,
    "service_personne": false,
    "accounting_entry": "706000",
    "information": "",
    "internal_note": "",
    "purchase_number": "",
    "created_at": "2015-01-20T16:57:06.000+01:00",
    "updated_at": "2015-04-15T04:05:10.205+02:00",
    "api_id": null,
    "api_custom": null,
    "soft_deleted": false,
    "hard_delete_on": null,
    "mailing": false,
    "payment_mode": 0,
    "paid_on": null,
    "next_run_on": "2015-07-15",
    "last_run_on": "2015-04-15",
    "occurrence": null,
    "frequency": 90
  }
]
{% endapi_block %}

## Créer une facture récurrente

{% assign request = site.data.urls.recurring_invoices.create -%}
### {{ request.method }} {{ request.url }}

Création d'une nouvelle facture. On obtient en retour le code JSON de l'enregistrement créé, avec l'ID qui lui a été attribué.<br/>
Une facture doit au moins contenir une ligne de facturation (champs items)<br/>
Le total de chaque ligne de facturation ainsi que le total de la facture sont calculés automatiquement et ne doivent pas être transmis.

### Requête

{% api_block 'shell' %}
{% curl_cmd write: true-%}
-X POST -d '{
  "frequency": "30",
  "draft": "0",
  "customer_id": "1",
  "next_run_on": "2026-09-09",
  "currency": "EUR",
  "title": "Emplacement publicitaire",
  "items": [
    {
      "position": "1",
      "style": "",
      "title": "Affichage publicité",
      "product_id": "",
      "quantity_measure": "1",
      "vat": "0.2",
      "unit_price": "250",
      "nature": "9"
    }
  ],
  "rebate_percentage": "0",
  "language": "fr",
  "pay_before": "30",
  "mailing": "1",
  "email": {
    "to": "laurent@test.com",
    "cc": "",
    "bcc": "",
    "subject": "Votre facture",
    "message": "Bonjour\r\n\r\nVeuillez trouver ci-joint la facture %{reference} à régler avant le %{echeance}.\r\nEn vous remerciant,\r\n\r\nCordialement,\r\nAds Corp"
  }
}' \
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' -%}
Status: 201 Created
Location: /firms/FIRM_ID/invoices/1.json
{% endapi_block %}

{% api_block 'json' -%}
{
  "api_custom": null,
  "api_id": null,
  "category_id": null,
  "currency": "EUR",
  "customer_id": 180366,
  "external_ref": null,
  "discount": null,
  "draft": false,
  "id": 411588,
  "information": null,
  "invoice_ref": "201307-4",
  "invoiced_on": "2013-07-29",
  "language": "fr",
  "paid_on": null,
  "pay_before": "60fm",
  "payment_mode": 0,
  "payment_ref": null,
  "penalty": "0.0",
  "precompte": null,
  "quote_id": null,
  "rebate_percentage": "0.0",
  "service_personne": false,
  "tax_percent": null,
  "tax_title": null,
  "term_on": "2013-09-30",
  "title": "Facturation mensuelle",
  "total": "700.0",
  "vat_exemption": null,
  "items": [
    {
      "id": 949167,
      "nature": 9,
      "optional": false,
      "position": 1,
      "product_id": null,
      "quantity": "1.0",
      "style": null,
      "title": "Affichage pub 1",
      "total": "500.0",
      "unit_price": "500.0",
      "vat": "0.200"
    },
    {
      "id": 949168,
      "nature": 9,
      "optional": false,
      "position": 2,
      "product_id": null,
      "quantity": "1.0",
      "style": null,
      "title": "Affichage pub 2",
      "total": "200.0",
      "unit_price": "200.0",
      "vat": "0.200"
    }
  ]
}
{% endapi_block %}

## Détails d'une facture récurrente

{% assign request = site.data.urls.recurring_invoices.show -%}
### {{ request.method }} {{ request.url }}

Obtenir le détail de la facture récurrente n° ID.<br/>
Chaque facture est composée d'une ou plusieurs lignes de facturation (items)

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' -%}
{
  "id": 1,
  "customer_id": 1,
  "title": null,
  "language": "fr",
  "category_id": 1,
  "followup_id": -1,
  "invoiced_on": "2025-09-08",
  "term_on": null,
  "draft": true,
  "balance_year": null,
  "total": "500.0",
  "total_with_vat": "500.0",
  "currency": "EUR",
  "rebate_percentage": "0.0",
  "exchange_rate": null,
  "estimated_rate": false,
  "vat_exemption": "Autoliquidation art. 196 directive UE 2006/112/CE",
  "vat_country": "FR",
  "tax_title": null,
  "tax_percent": null,
  "penalty": null,
  "pay_before": "15",
  "discount": null,
  "precompte": null,
  "activity_title": null,
  "service_personne": false,
  "accounting_entry": "706200",
  "information": "",
  "internal_note": "",
  "purchase_number": "",
  "created_at": "2025-09-08T14:42:01.191+02:00",
  "updated_at": "2025-09-08T14:42:01.191+02:00",
  "api_id": null,
  "api_custom": null,
  "soft_deleted": false,
  "hard_delete_on": null,
  "mailing": false,
  "payment_mode": 3,
  "paid_on": null,
  "next_run_on": "2025-09-09",
  "last_run_on": "2025-08-09",
  "occurrence": null,
  "frequency": 30,
  "items": [
    {
      "id": 10000,
      "quantity": "1.0",
      "measure": null,
      "title": "Prestation %{mois}",
      "unit_price": "500.0",
      "vat": "0.0",
      "product_id": null,
      "position": 1,
      "total": "500.0",
      "optional": false,
      "style": null,
      "nature": 9,
      "sap_nature": null
    }
  ],
  "invoice_ids": [
    10,
    25
  ],
  "email": {
    "id": 222,
    "to": "laurent@test.com",
    "cc": null,
    "bcc": null,
    "subject": "Votre facture",
    "message": "Bonjour Laurent\r\n\r\nVeuillez trouver ci-joint la facture %{reference} à régler avant le %{echeance}.\r\nEn vous remerciant,\r\n\r\nCordialement,\r\nJohn\r\nTest Corp"
  }
}

{% endapi_block -%}

## Modifier une facture récurrente

{% assign request = site.data.urls.recurring_invoices.update -%}
### {{ request.method }} {{ request.url }}

Mise à jour de la facture récurrente n° ID. Il n'est pas nécessaire de fournir tous les champs, vous pouvez inclure uniquement ceux que vous souhaitez modifier dans la requête. Les champs non inclus resteront inchangés.


### Requête

{% api_block 'shell' %}
{% curl_cmd write: true -%}
-X PATCH -d '{"title":"Emplacement publicitaire premium", "information": "Vous bénéficiez désormais d'un emplacement premium pour votre publicité."}' \
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' -%}
Status: 200 OK
{% endapi_block %}

Le corps de la réponse contient l'objet JSON mis à jour.

## Supprimer une facture récurrente

{% assign request = site.data.urls.recurring_invoices.destroy -%}
### {{ request.method }} {{ request.url }}

Supprime la facture identifiée par son ID à condition que cette facture soit un brouillon.
Si la facture a été finalisée, elle ne sera pas supprimée et vous recevrez un message d'erreur.

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
-X DELETE "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' %}
Status: 200 OK
{% endapi_block %}

## Liste des champs

{% include fields.md fields=site.data.fields.recurring_invoice %}

### Ligne de facturation

Les lignes de facturations sont transmises sous forme d'un tableau de lignes, dans le champ ```items``` de la facture récurrente

{% include fields.md fields=site.data.fields.item %}

### Email

Si vous activez l'envoi automatique des nouvelles factures (i.e. lorsque le paramètre `mailing` est à `1`), vous devez indiquer les informations relatives à l'email dans le champ ```email``` de la facture récurrente.

{% include fields.md fields=site.data.fields.email %}



# Fichiers

## Liste des pièces jointes aux devis

{% assign request = site.data.urls.files.quotes -%}
### {{ request.method }} {{ request.url }}

Liste de toutes les pièces jointes aux devis, par groupe de {{ site.api.per_page }} résultats.

### Paramètres optionnels

* `page` : numéro de page
* `quote_id` : ID du devis, cela permet de récupérer la liste des pièces jointes d'un devis spécifique, sachant que cette liste est aussi renvoyée dans la requête permettant d'obtenir le détail d'un devis.

#### Tri

Par défaut, les pièces jointes sont triées par ordre décroissant de création.
Vous pouvez trier les résultats selon différentes méthodes en utilisant les paramètres suivants
* `sort`:
  - asc: tri croissant
  - desc: tri décroissant
* `order` : type de tri
  - title: tri par nom de fichier
  - size: tri par taille de fichier
  - updated: tri par date de mise à jour
  - created: tri par date de création

### Requête

{% api_block 'shell' %}
{% curl_cmd %} "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' %}
[
  {
    "id": 1,
    "quote_id": 1,
    "document_name": "contrat prestation.pdf",
    "document_size": 18884,
    "download_url": "https://www.facturation.pro/firms/FIRM_ID/assets/1/download",
    "title": "Devis n°1"
  },
  {
    "id": 2,
    "quote_id": 2,
    "document_name": "contrat vente.pdf",
    "document_size": 33442,
    "download_url": "https://www.facturation.pro/firms/FIRM_ID/assets/2/download",
    "title": "Devis n°2"
  }
]
{% endapi_block %}

## Liste des pièces jointes aux factures

{% assign request = site.data.urls.files.invoices -%}
### {{ request.method }} {{ request.url }}

Liste de toutes les pièces jointes aux factures, par groupe de {{ site.api.per_page }} résultats.

### Paramètres optionnels

* `page` : numéro de page
* `invoice_id` : ID de de la facture, cela permet de récupérer la liste des pièces jointes d'une facture spécifique, sachant que cette liste est aussi renvoyée dans la requête permettant d'obtenir le détail d'une facture.

#### Tri

Par défaut, les pièces jointes sont triées par ordre décroissant de création.
Vous pouvez trier les résultats selon différentes méthodes en utilisant les paramètres suivants
* `sort`:
  - asc: tri croissant
  - desc: tri décroissant
* `order` : type de tri
  - title: tri par nom de fichier
  - size: tri par taille de fichier
  - updated: tri par date de mise à jour
  - created: tri par date de création

### Requête

{% api_block 'shell' %}
{% curl_cmd %} "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' %}
[
  {
    "id": 1,
    "invoice_id": 1,
    "document_name": "contrat prestation.pdf",
    "document_size": 18884,
    "download_url": "https://www.facturation.pro/firms/FIRM_ID/assets/1/download",
    "title": "Facture n°1"
  },
  {
    "id": 2,
    "invoice_id": 2,
    "document_name": "contrat vente.pdf",
    "document_size": 33442,
    "download_url": "https://www.facturation.pro/firms/FIRM_ID/assets/2/download",
    "title": "Facture n°2"
  }
]
{% endapi_block %}

## Liste des fichiers clients

{% assign request = site.data.urls.files.customers -%}
### {{ request.method }} {{ request.url }}

Liste de toutes les pièces jointes aux fiches clients, par groupe de {{ site.api.per_page }} résultats.

#### Paramètres optionnels

* `page` : numéro de page
* `customer_id` : ID du client, cela permet de récupérer la liste des pièces jointes d'un client spécifique

#### Tri

Par défaut, les pièces jointes sont triées par ordre décroissant de création.
Vous pouvez trier les résultats selon différentes méthodes en utilisant les paramètres suivants
* `sort`:
  - asc: tri croissant
  - desc: tri décroissant
* `order` : type de tri
  - title: tri par nom de fichier
  - size: tri par taille de fichier
  - updated: tri par date de mise à jour
  - created: tri par date de création

### Requête

{% api_block 'shell' %}
{% curl_cmd %} "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' %}
[
  {
    "id": 1,
    "customer_id": 1,
    "document_name": "contrat prestation.pdf",
    "document_size": 18884,
    "download_url": "https://www.facturation.pro/firms/FIRM_ID/assets/1/download",
    "title": "Facture n°1"
  },
  {
    "id": 2,
    "customer_id": 2,
    "document_name": "contrat vente.pdf",
    "document_size": 33442,
    "download_url": "https://www.facturation.pro/firms/FIRM_ID/assets/2/download",
    "title": "Facture n°2"
  }
]
{% endapi_block %}

## Liste des fichiers divers

{% assign request = site.data.urls.files.others -%}
### {{ request.method }} {{ request.url }}

Liste de tous les fichiers de la rubrique "autres fichiers", par groupe de {{ site.api.per_page }} résultats.

#### Paramètres optionnels

* `page` : numéro de page

#### Tri

Par défaut, les fichiers sont triés par ordre décroissant de création.
Vous pouvez trier les résultats selon différentes méthodes en utilisant les paramètres suivants
* `sort`:
  - asc: tri croissant
  - desc: tri décroissant
* `order` : type de tri
  - title: tri par nom de fichier
  - size: tri par taille de fichier
  - updated: tri par date de mise à jour
  - created: tri par date de création

### Requête

{% api_block 'shell' %}
{% curl_cmd %} "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse
{% api_block 'json' %}
[
  {
    "id": 1,
    "title": "Contrat de prestation",
    "document_name": "contrat prestation.pdf",
    "document_size": 18884,
    "download_url": "https://www.facturation.pro/firms/FIRM_ID/assets/1/download",
    "visible": true
  },
  {
    "id": 2,
    "title": "Contrat de vente"
    "document_name": "contrat vente.pdf",
    "document_size": 33442,
    "download_url": "https://www.facturation.pro/firms/FIRM_ID/assets/2/download",
    "visible": true
  }
]
{% endapi_block %}

## Liste des pièces jointes aux achats

{% assign request = site.data.urls.files.purchases -%}
### {{ request.method }} {{ request.url }}

Liste de toutes les pièces jointes aux achats, par groupe de {{ site.api.per_page }} résultats.

### Paramètres optionnels

* `page` : numéro de page
* `purchase_id` : ID de l'achat, cela permet de récupérer la liste des pièces jointes d'un achat spécifique, sachant que cette liste est aussi renvoyée dans la requête permettant d'obtenir le détail d'un achat.

#### Tri

Par défaut, les pièces jointes sont triées par ordre décroissant de création.
Vous pouvez trier les résultats selon différentes méthodes en utilisant les paramètres suivants
* `sort`:
  - asc: tri croissant
  - desc: tri décroissant
* `order` : type de tri
  - title: tri par nom de fichier
  - size: tri par taille de fichier
  - updated: tri par date de mise à jour
  - created: tri par date de création

### Requête

{% api_block 'shell' %}
{% curl_cmd %} "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' %}
[
  {
    "id": 1,
    "purchase_id": 1,
    "document_name": "facture_123.pdf",
    "document_size": 18884,
    "download_url": "https://www.facturation.pro/firms/FIRM_ID/assets/1/download",
    "title": "Location serveur dédié"
  },
  {
    "id": 2,
    "purchase_id": 2,
    "document_name": "bill_321.pdf",
    "document_size": 33442,
    "download_url": "https://www.facturation.pro/firms/FIRM_ID/assets/2/download",
    "title": "Comptabilité 05/2014"
  }
]
{% endapi_block %}

## Ajouter un fichier

Pour ajouter une pièce jointe, consultez la documentation de la fonction `upload` pour chaque type de document:

* [devis](/api/devis/upload.html)
* [facture](/api/factures/upload.html)
* [achat](/api/achats/upload.html)
* [client](/api/clients/upload.html)

## Supprimer un fichier

{% assign request = site.data.urls.files.destroy -%}
### {{ request.method }} {{ request.url }}

Supprime le fichier identifié par son ID.

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
-X DELETE "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' %}
Status: 200 OK
{% endapi_block %}



# Fournisseurs

## Liste des fournisseurs

{% assign request = site.data.urls.suppliers.find -%}
### {{ request.method }} {{ request.url }}

liste des fournisseurs, par groupe de {{ site.api.per_page }} résultats.

### Paramètres optionnels

* `page` : numéro de page
* `api_id` : recherche exacte sur le champ api_id
* `api_custom` : recherche partielle sur le champ api_custom
* `company` : recherche partielle sur le nom de société
* `category_id`: recherche sur l'ID d'une catégorie spécifique (utiliser l'ID 0 pour retrouver les fournisseurs sans catégorie)
* `with_sepa`: par défaut, les données SEPA ne sont pas exportées. Seule la clé API de l'administrateur de la société permet d'exporter les données SEPA, et vous devez explicitement demander ces informations en utilisant la valeur 1.
* `country` : recherche sur le code pays
* `account_code` : recherche sur une partie du code du compte fournisseur (abonnement Entreprise)
* `accounting_entry` : recherche sur le code d'imputation par défaut (abonnement Entreprise)

#### Tri

Par défaut, les fournisseurs sont triés par ordre croissant de nom mnémotechnique.
Vous pouvez trier les résultats selon différentes méthodes en utilisant les paramètres suivants
* `sort` :
  - asc: tri croissant
  - desc: tri décroissant
* `order` : type de tri
  - created: tri par date de création
  - updated: tri par date de dernière modification

#### Obtention d'enregistrements spécifiques

Vous avez la possibilité d'obtenir un ensemble de fournisseurs spécifiques en transmettant une liste d'ID séparés par une virgule dans le champ `ids` (vous pouvez aussi transmettre un tableau d'ID). Dans ce cas, tous les paramètres optionnels sont ignorés à l'exception des paramètres de tri et de pagination.


### Requête

{% api_block 'shell' %}
{% curl_cmd %} "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' %}
[
  {
    "account_code": "401AMAZON",
    "category_id": 4855,
    "city": "",
    "civility": null,
    "company_name": "amazon",
    "country": null,
    "email": null,
    "fax": "",
    "first_name": "",
    "id": 49091,
    "last_name": "",
    "mobile": "",
    "notes": "",
    "phone": "",
    "short_name": "amazon",
    "siret": null,
    "street": "",
    "vat_number": null,
    "website": null,
    "zip_code": ""
  },
  {
    "account_code": "401APPLE",
    "category_id": 4857,
    "city": "",
    "civility": null,
    "company_name": "apple",
    "country": null,
    "email": null,
    "fax": "",
    "first_name": "",
    "id": 49090,
    "last_name": "",
    "mobile": "",
    "notes": "",
    "phone": "",
    "short_name": "apple",
    "siret": null,
    "street": "",
    "vat_number": null,
    "website": null,
    "zip_code": ""
  }
]
{% endapi_block %}

## Créer un fournisseur

{% assign request = site.data.urls.suppliers.create -%}
### {{ request.method }} {{ request.url }}

Création d'un nouveau fournisseur. On obtient en retour le code JSON du fournisseur créé, avec l'ID qui lui a été attribué.

### Requête

{% api_block 'shell' %}
{% curl_cmd write: true-%}
-X POST -d '{"company_name":"Office Depot"}' \
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' -%}
Status: 201 Created
Location: /firms/FIRM_ID/suppliers/49097.json
{% endapi_block %}

{% api_block 'json' %}
{
  "account_code": "401OFFICEDE",
  "category_id": null,
  "city": null,
  "civility": null,
  "company_name": "Office Depot",
  "country": null,
  "email": null,
  "fax": null,
  "first_name": null,
  "id": 49097,
  "last_name": null,
  "mobile": null,
  "notes": null,
  "phone": null,
  "short_name": "Office Depot",
  "siret": null,
  "street": null,
  "vat_number": null,
  "website": null,
  "zip_code": null
}
{% endapi_block %}

## Détails d'un fournisseur

{% assign request = site.data.urls.suppliers.show -%}
### {{ request.method }} {{ request.url }}

Obtenir le détail du fournisseur n°ID.

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' -%}
{
  "account_code": "401APPLE",
  "category_id": 4857,
  "city": "",
  "civility": null,
  "company_name": "apple",
  "country": null,
  "email": null,
  "fax": "",
  "first_name": "",
  "id": 49090,
  "last_name": "",
  "mobile": "",
  "notes": "",
  "phone": "",
  "short_name": "apple",
  "siret": null,
  "street": "",
  "vat_number": null,
  "website": null,
  "zip_code": ""
}
{% endapi_block %}

## Modifier un fournisseur

{% assign request = site.data.urls.suppliers.update -%}
### {{ request.method }} {{ request.url }}

Mise à jour d'un fournisseur existant. Il n’est pas nécessaire de fournir tous les champs, vous pouvez inclure uniquement ceux que vous souhaitez modifier dans la requête. Les champs non inclus resteront inchangés.

### Requête

{% api_block 'shell' %}
{% curl_cmd write: true -%}
-X PATCH -d '{"city":"Palo Alto","country":"US","street": "1 infinite loop"}' \
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' %}
Status: 200 OK
{% endapi_block %}

Le corps de la réponse contient l'objet JSON mis à jour.

## Supprimer un fournisseur

{% assign request = site.data.urls.suppliers.destroy -%}
### {{ request.method }} {{ request.url }}

Supprime le fournisseur identifié par son ID, **ainsi que tous les achats associés** à ce fournisseur.

#### Remarque

Certains fournisseurs sont gérés automatiquement par l'application (RSI, URSSAF, Facturation.pro, ...) et ne peuvent pas être supprimé dès lors que des achats ont été enregistrés pour ce fournisseur. Ces fournisseurs sont créés (ou recréés en cas de suppression) par le système quand c'est nécessaire.

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
-X DELETE "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' %}
Status: 200 OK
{% endapi_block %}

## Liste des champs

{% include fields.md fields=site.data.fields.supplier %}



# Catalogue produits

## Liste des produits

{% assign request = site.data.urls.products.find -%}
### {{ request.method }} {{ request.url }}

liste des produits, par groupe de {{ site.api.per_page }} résultats.

### Paramètres optionnels

* `page` : numéro de page
* `ref` : recherche partielle sur la référence produit
* `title` : recherche partielle sur le libellé du produit
* `api_id` : recherche exacte sur le champ api_id
* `api_custom` : recherche partielle sur le champ api_custom

#### Tri

Par défaut, les produits sont triés par ordre croissant de libellé.
Vous pouvez trier les résultats selon différentes méthodes en utilisant les paramètres suivants:
* `sort`:
  - asc: tri croissant
  - desc: tri décroissant
* `order` : type de tri
  - ref: tri par référence
  - created: tri par date de création d'un devis (ie date à laquelle l'enregistrement a été créé)
  - updated: tri par date de dernière modification d'un devis (ie date à laquelle l'enregistrement a été modifié pour la dernière fois)

### Requête

{% api_block 'shell' %}
{% curl_cmd %} "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' %}
[
  {
    "api_custom": null,
    "api_id": null,
    "category_id": 4868,
    "id": 46125,
    "nature": 9,
    "ref": "PRESTASHOP",
    "title": "Developpement module Prestashop",
    "unit_price": "100.0",
    "vat": "0.200"
  },
  {
    "api_custom": null,
    "api_id": null,
    "category_id": 4868,
    "id": 46126,
    "nature": 9,
    "ref": "WORDPRESS",
    "title": "Developpement module Wordpress",
    "unit_price": "150.0",
    "vat": "0.200"
  }
]
{% endapi_block %}

## Créer un produit

{% assign request = site.data.urls.products.create -%}
### {{ request.method }} {{ request.url }}

Création d'un nouveau produit. On obtient en retour le code JSON du produit créé, avec l'ID qui lui a été attribué.

### Requête

{% api_block 'shell' %}
{% curl_cmd write: true-%}
-X POST -d '{"ref":"PAIMENT","title":"Developpement passerelle de paiement","unit_price":200.0,"vat":0.200}' \
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' -%}
Status: 201 Created
Location: /firms/FIRM_ID/products/46127.json
{% endapi_block %}

{% api_block 'json' -%}
{
  "id": 46127,
  "ref": "PAIMENT",
  "title": "Developpement passerelle de paiement",
  "unit_price": "200.0",
  "vat": "0.200"
}
{% endapi_block %}

## Détails d'un produit

{% assign request = site.data.urls.products.show -%}
### {{ request.method }} {{ request.url }}

Obtenir le détail du produitn° ID.

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' -%}
{
  "api_custom": null,
  "api_id": null,
  "category_id": 4868,
  "id": 1,
  "nature": 9,
  "ref": "PRESTASHOP",
  "title": "Developpement module Prestashop",
  "unit_price": "100.0",
  "vat": "0.200"
}
{% endapi_block %}

## Modifier un produit

{% assign request = site.data.urls.products.update -%}
### {{ request.method }} {{ request.url }}

Mise à jour d'un produit existant. Il n’est pas nécessaire de fournir tous les champs, vous pouvez inclure uniquement ceux que vous souhaitez modifier dans la requête. Les champs non inclus resteront inchangés.

### Requête

{% api_block 'shell' %}
{% curl_cmd write: true -%}
-X PATCH -d '{"title":"Optimisation module Prestashop","api_custom":"CUSTOM_SHOP"}' \
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' %}
Status: 200 OK
{% endapi_block %}

Le corps de la réponse contient l'objet JSON mis à jour.

## Supprimer un produit

{% assign request = site.data.urls.products.destroy -%}
### {{ request.method }} {{ request.url }}

Supprime le produit identifié par son ID. Cette opération ne supprime pas les lignes de facturation associées à ce produit.

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
-X DELETE "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' %}
Status: 200 OK
{% endapi_block %}

## Liste des champs

{% include fields.md fields=site.data.fields.product %}



# Règlements

## Liste des règlements

{% assign request = site.data.urls.settlements.find -%}
### {{ request.method }} {{ request.url }}

Liste les différents règlements enregistrés pour la facture n° INVOICE_ID.

### Requête

{% api_block 'shell' %}
{% curl_cmd %} "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' %}
[
  {
    "id": 14064,
    "invoice_id": 1,
    "total": "1000.0",
    "payment_mode": 2,
    "paid_on": "2015-09-07",
    "payment_ref": null
  },
  {
    "id": 14065,
    "invoice_id": 1,
    "total": "2000.0",
    "payment_mode": 4,
    "paid_on": "2015-09-03""payement_ref": "ma référence"
  }
]
{% endapi_block %}

## Créer un règlement

{% assign request = site.data.urls.settlements.create -%}
### {{ request.method }} {{ request.url }}

Enregistre un nouveau règlement partiel pour la facture n° INVOICE_ID. On obtient en retour le code JSON du règlement créé, avec l'ID qui lui a été attribué

#### Remarque

Lorsque le règlement enregistré solde la facture, la facture est automatiquement marquée comme payée à la date et avec le mode de règlement du dernier règlement enregistré.

### Requête

{% api_block 'shell' %}
{% curl_cmd write: true-%}
-X POST -d '{
"invoice_id": 1,
"total": "100.0",
"payment_mode": 1,
"paid_on": "2021-01-15",
"payment_ref": "XYZ"
}' \
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' -%}
Status: 201 Created
Location: /firms/FIRM_ID/invoices/1/settlements/1.json
{% endapi_block %}

{% api_block 'json' -%}
{
  "id": 1,
  "invoice_id": 1,
  "total": "100.0",
  "payment_mode": 1,
  "paid_on": "2021-01-15",
  "payment_ref": "XYZ"
}
{% endapi_block %}

## Détails d'un règlement

{% assign request = site.data.urls.settlements.show -%}
### {{ request.method }} {{ request.url }}

Obtenir le détail du règlement n° ID pour la facture n° INVOICE_ID

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' -%}
{
  "id": 14064,
  "invoice_id": 1,
  "total": "1000.0",
  "payment_mode": 2,
  "paid_on": "2015-09-07",
  "payment_ref": null
}
{% endapi_block %}

## Supprimer un règlement

{% assign request = site.data.urls.settlements.destroy -%}
### {{ request.method }} {{ request.url }}

Supprime le règlement identifié par son ID. A noter que la suppression de l'un des règlements d'une facture entièrement soldée remet automatiquement la facture dans l'état "non payée".

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
-X DELETE "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' %}
Status: 200 OK
{% endapi_block %}



# Suivis commerciaux

## Liste des suivis commerciaux

{% assign request = site.data.urls.followups.find -%}
### {{ request.method }} {{ request.url }}

liste des suivis commerciaux, par groupe de {{ site.api.per_page }} résultats.

### Paramètres optionnels

* `page` : numéro de page
* `title` : recherche partielle sur le libellé du suivi
* `status` : rechercher par type de suivi (i.e. type d'affectation)

#### Remarques:

Il existe deux codes de suivis gérés par le système, qui sont non modifiables et non supprimables, et qui n'apparaissent donc pas dans la liste des suivis que vous avez défini. Il s'agit des codes suivants:

* En cours (id: 0)
* Terminé (id: -1)

Ces codes s'utilisent sur les devis et les factures comme n'importe lequel de vos suivis personnalisés, en utilisant l'id indiqué ci dessus dans le champs `followup_id` du devis ou de la facture.

### Requête

{% api_block 'shell' %}
{% curl_cmd %} "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' %}
[
  {
    "id": 4866,
    "status": 1,
    "title": "A facturer"
  },
  {
    "id": 4867,
    "status": 0,
    "title": "A relancer"
  },
  {
    "id": 4857,
    "status": 2,
    "title": "Envoyer produits"
  }
]
{% endapi_block %}

## Créer un suivi commercial

{% assign request = site.data.urls.followups.create -%}
### {{ request.method }} {{ request.url }}

Création d'un nouveau suivi commercial. On obtient en retour le code JSON du suivi créé, avec l'ID qui lui a été attribué.

### Requête

{% api_block 'shell' %}
{% curl_cmd write: true-%}
-X POST -d '{"title":"En attente de réponse","status":"1"}' \
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' -%}
Status: 201 Created
Location: /firms/FIRM_ID/followups/1234.json
{% endapi_block %}

{% api_block 'json' -%}
{
  "id": 1234,
  "status": 1,
  "title": "En attente de réponse"
}
{% endapi_block %}

## Détails d'un suivi commercial

{% assign request = site.data.urls.followups.show -%}
### {{ request.method }} {{ request.url }}

Obtenir le détail du suivi commercial n° ID.

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'json' -%}
{
  "id": 1,
  "status": 1,
  "title": "En attente de facturation"
}
{% endapi_block %}

## Modifier un suivi commercial

{% assign request = site.data.urls.followups.update -%}
### {{ request.method }} {{ request.url }}

Mise à jour d'un suivi commercial existante. Il n’est pas nécessaire de fournir tous les champs, vous pouvez inclure uniquement ceux que vous souhaitez modifier dans la requête. Les champs non inclus resteront inchangés.

### Requête

{% api_block 'shell' %}
{% curl_cmd write: true -%}
-X PATCH -d '{"title":"Relancer le client","status":"2"}' \
"{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' %}
Status: 200 OK
{% endapi_block %}

Le corps de la réponse contient l'objet JSON mis à jour.

## Supprimer un suivi commercial

{% assign request = site.data.urls.followups.destroy -%}
### {{ request.method }} {{ request.url }}

Supprime le suivi commercial identifié par son ID. Cette opération ne supprime pas les documents rattachés à ce suivi.

### Requête

{% api_block 'shell' %}
{% curl_cmd -%}
-X DELETE "{{ request.url | api_url }}"
{% endapi_block %}

### Réponse

{% api_block 'plaintext' %}
Status: 200 OK
{% endapi_block %}

## Liste des champs

{% include fields.md fields=site.data.fields.followup %}



# Valeurs spécifiques

## language

{% include values.md entries=site.data.specific.language.data field='language' %}

## currency

Voici la liste des toutes les devises utilisables dans notre outil

{% include values.md entries=site.data.specific.currency.data field='currency' %}

## payment_mode (facture)

Voici les valeurs spécifiques de modes de règlement pour une vente

{% include values.md entries=site.data.specific.payment_mode_bill.data field='payment_mode' %}

## payment_mode (achat)

Voici les valeurs spécifiques de modes de règlement pour un achat

{% include values.md entries=site.data.specific.payment_mode_purchase.data field='payment_mode' %}

## pay_before

Voici les valeurs spécifiques des délais de paiement

{% include values.md entries=site.data.specific.pay_before.data field='pay_before' %}


**Remarque**

Si vous avez définit des valeurs personnalisées de délais de règlement, les valeurs correspondantes sont documentées directement dans la page de gestion des délais personnalisés (i.e. dans la rubrique Paramètres / Facturation)

## nature (facturation)

Voici les différentes nature possible pour les lignes de facturation lorsque vous gérez une auto-entreprise ou une micro-entreprise

{% include values.md entries=site.data.specific.nature.data field='nature' %}

## nature (achat)

Voici les différentes nature d'achats possible

{% include values.md entries=site.data.specific.purchase_nature.data field='nature' %}

## status (catégorie)

Voici les valeurs spécifiques d'affectation pour une catégorie

{% include values.md entries=site.data.specific.status_category.data field='status' %}

## status (suivi commercial)

Voici les valeurs spécifiques d'affectation pour un suivi commercial

{% include values.md entries=site.data.specific.status_followup.data field='status' %}

## quote_status

Voici les valeurs spécifiques d'état d'un devis

{% include values.md entries=site.data.specific.quote_status.data field='quote_status' %}



# RAPPELS

Garde à l'esprit ces détails d'implémentation clés :
- L'API est de type REST
- API Base URL : {% api_host %}
- Les opérations de liste prennent en charge la pagination.
- La liste exaustive des champs de chaque objet manipulé est fournie dans la documentation, et l'ensemble de ces champs est systématiquement retourné dans les opérations de liste, il n'est donc pas nécessaire de faire de requête pour obtenir le détail de chaque objet lors d'une opération de liste.
- Les erreurs doivent être systématiquement analysée en exposant la reponse JSON retournée.
- Prendre soin de traiter correctement les erreurs liées aux limites imposées sur la fréquence des requêtes

Pour aider les développeurs :

1. Utiliser des noms de méthode et des paramètres exacts.
2. Fournir des exemples de code complets.
3. Tenir compte de la gestion des erreurs.
4. Expliquer les limitations pertinentes.
5. Proposer des modèles optimaux pour leur cas d'utilisation.

