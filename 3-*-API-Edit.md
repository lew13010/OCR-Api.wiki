# Query list "POST" to edit

## Edit advert

yourdomain.com/api/edit/advert/{id}?{parameters}

### Parameters

#### Mandatory :

 - id (advert.id)

#### Optional :

 - title
 - category (slugCat) *API verifies if the category exist in Database.*
 - city (name) *API verifies if the city exist in Database.*
 - description
 - price (integer)
 - images

#### Exemple

yourdomain.com/api/edit/advert/1?title=Title&category=Category&city=Paris&description=My description...&price=10

#### Return Success :

```
{
 'success'   =>  true,
 'code'      =>  200,
 'message'   => 'Annonce modifiée avec succès',
 'id'        =>  1
}
```

#### Return Failure :

```
{
 'success'   =>  false,
 'code'      =>  412,
 'message'   => "Veuillez saisir l'id de l'article"
}
```