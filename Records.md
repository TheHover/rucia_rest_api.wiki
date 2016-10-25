## Search 

Search a record (patient info)

```json
GET record/:curp

NOTE: to retrieve records without matching owner, send this with `*`
```

### Parameters

| Name | Type | Description |
|------|------|-------------|

### Response

```
Status 200 Ok
```
```json
{
	"record": {
		"lastname": "GALICIA",
		"lastname2": "PARADA",
		"suspicion_date": "2015-01-01",
		"pre_medical_unit_name": "HOSPITAL GENERAL TIJUANA",
		"suspicion_date_ts": 1420070400,
		"entity_birth_id": "17",
		"birthdate": "2012-10-10",
		"entity_birth_name": "MORELOS",
		"pre_medical_unit_id": "BCSSA000913",
		"curp": "GAPF121011HMSLRR06",
		"birthdate_ts": 1349827200,
		"definitive_diagnostic": "Diagnostico 2",
		"name": "FRANCISCO ENRIQUE",
		"confirmation_date_ts": 1475280000,
		"nationality_id": "01",
		"nationality_name": "MEXICANA",
		"confirmation_date": "2016-10-01",
		"age_registration": "4,0,14",
		"id": "cde8cfacfd9e453baa5f71b671282726",
		"psychosocial": {
			"help_date": "2016-02-01",
			"disability_description": "Descripción 1",
			"cancer_drugs": true,
			"no_cancer_drugs": true,
			"palliative_care": false,
			"prosthesis": true,
			"lodging": true,
			"feeding": false,
			"help_tcph": true,
			"emotional": true,
			"local_transportation": false,
			"foreign_transport": true,
			"healthcare": true,
			"basic_education": false,
			"entertainment": true,
			"disability": true,
			"funeral_expenses": true,
			"help_date_ts": 1454284800,
			"id": "12fb3fde01af4334bffb1ccdb00697b6"
		}
	}
}
```

```
Status 404 Not Found
```

```
Status 500 Server Internal Error
```