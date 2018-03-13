## Create

Create a new record (patient) with folio

```
POST record/third_parties
```

### Input

| Name | Type | Description |
|------|------|-------------|
| curp | string | Optional. Curp of the patient. | 
| name | string | **Required**. Name of the patient. |
| lastname | string | **Required**. Lastname of the patient. |
| lastname2 | string | **Required**. Second lastname of the patient. |
| gender | string | **Required**. The gender for the patient, can be: male or female. |
| nationality | object | **Required**. The nationality for the patient, must be got from [this catalog](http://rucia.org/js/catalogs/nationality.json). |
| birthdate | string | **Required**. The birthdate of the patient, must be in format: YYYY-MM-DD. |
| entity_birth | object | **Required**. The entity birth for the patient, must be got from [this catalog](http://rucia.org/js/catalogs/entities.js). |

### Example
```json
{
	"name": "JUAN",
	"lastname": "JUAN",
	"lastname2": "JUAN",
	"gender": "male",
	"nationality": {
		"id": "01",
		"name": "MEXICANA"
	},
	"birthdate": "2016-01-01",
	"entity_birth": {
		"id": "01",
		"name": "AGUASCALIENTES"
	}
}
```

### Response

```json
Status 200 Ok

{
  "id": "hsjfjdhdkdkldld",
  "folio": "JUJJ160117997"
}
```

```json
Status 400 Bad Request
```

```json
Status 500 Server Internal Error
```

## Search 

Search a record (patient info)

```
GET record/:folio
```

### Parameters

| Name | Type | Description |
|------|------|-------------|

### Response

```json
Status 200 Ok

{
	"record": {
		"suspicion_date": "2015-01-01",
		"pre_medical_unit_name": "HOSPITAL GENERAL TIJUANA",
		"suspicion_date_ts": 1420070400,
		"entity_birth_id": "17",
		"entity_birth_name": "MORELOS",
		"pre_medical_unit_id": "BCSSA000913",
		"definitive_diagnostic": "Diagnostico 2",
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

```json
Status 404 Not Found
```

```json
Status 500 Server Internal Error
```