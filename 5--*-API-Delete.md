# Query "Delete" advert

## CAUTION : THIS ACTION IS FINAL

## Delete advert

yourdomain.com/api/delete/advert/{id}

### Parameters

#### Mandatory :

 - id (advert.id)

#### Exemple

yourdomain.com/api/delete/advert/1

#### Return Success :

```
{
 'success'   =>  true,
 'code'      =>  200,
 'message'   => 'Annonce supprimé avec succès',
}
```

#### Return Failure:

```
{
 'success'   =>  false,
 'code'      =>  412,
 'message'   => 'Aucun article n'a été trouvé avec cet id'
}
```