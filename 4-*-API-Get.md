# Query list "GET" to search

## Get adverts by category

yourdomain.com/api/get/adverts/category/{category}

### Parameters

#### Mandatory :

 - category (slugCat)

#### Exemple

yourdomain.com/api/get/adverts/category/category-1

#### Return Success :

```
{
 'success'   =>  true,
 'code'      =>  200,
  "message": "Les annonces de la categorie : categorie-1",
  "annonces": [
    {
      "id": 1,
      "title": "Title",
      "categorie": "Categorie 1",
      "city": "Paris",
      "price": null,
      "description": "image",
      "images": [
        null
      ]
}
```

#### Return Failure :

```
{
 'success'   =>  false,
 'code'      =>  412,
 'message'   => 'La categorie demandé est vide ou n'existe pas dans la BDD'
}
```

## Get adverts by city

yourdomain.com/api/get/adverts/city/{city}

### Parameters

#### Mandatory :

 - city (name)

#### Exemple

yourdomain.com/api/get/adverts/city/Paris

#### Return Success :

```
{
 'success'   =>  true,
 'code'      =>  200,
  "message": "Les annonces de la ville: Paris",
  "annonces": [
    {
      "id": 1,
      "title": "Title",
      "categorie": "Categorie 1",
      "city": "Paris",
      "price": null,
      "description": "image",
      "images": [
        null
      ]
}
```

#### Return Failure :

```
{
 'success'   =>  false,
 'code'      =>  412,
 'message'   => 'La ville demandé est vide ou n'existe pas dans la BDD'
}
```

## Get adverts by category and by city

yourdomain.com/api/get/adverts/category/{category}city/{city}

### Parameters

#### Mandatory :

 - category (slugCat)
 - city (name)

#### Exemple

yourdomain.com/api/get/adverts/category/Categorie-1/city/Paris

#### Return Success :

```
{
 'success'   =>  true,
 'code'      =>  200,
  "message": "Les annonces de la ville: Paris",
  "annonces": [
    {
      "id": 1,
      "title": "Title",
      "categorie": "Categorie 1",
      "city": "Paris",
      "price": null,
      "description": "image",
      "images": [
        null
      ]
}
```

#### Return Failure :

```
{
 'success'   =>  false,
 'code'      =>  412,
 'message'   => 'La ville/categorie demandé est vide ou n'existe pas dans la BDD'
}
```