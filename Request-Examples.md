## No Includes
## GET Contacts v09
curl "http://localhost:4000/v09/contacts?page%5Bsize%5D=1000" \
     -H 'Accept: application/vnd.api+json' \
     -H 'Authorization: admin1'

## GET Contacts v10
curl "http://localhost:4000/v10/contacts?page%5Bsize%5D=1000" \
     -H 'Accept: application/vnd.api+json' \
     -H 'Authorization: admin1'

## GET Contacts v11
curl "http://localhost:4000/v11/contacts?page%5Bsize%5D=1000" \
     -H 'Accept: application/vnd.api+json' \
     -H 'Authorization: admin1'

## Include creator
## GET Contacts v09
curl "http://localhost:4000/v09/contacts?include=creator&page%5Bsize%5D=1000" \
     -H 'Accept: application/vnd.api+json' \
     -H 'Authorization: admin1'

## GET Contacts v10
curl "http://localhost:4000/v10/contacts?include=creator&page%5Bsize%5D=1000" \
     -H 'Accept: application/vnd.api+json' \
     -H 'Authorization: admin1'

## GET Contacts v11
curl "http://localhost:4000/v11/contacts?include=creator&page%5Bsize%5D=1000" \
     -H 'Accept: application/vnd.api+json' \
     -H 'Authorization: admin1'
