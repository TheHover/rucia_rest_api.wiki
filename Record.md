## Create

Create a new record (patient) with curp

```
POST record
```

### Input

| Name | Type | Description |
|------|------|-------------|
| curp | string | Optional. Curp of the patient. If not provided it will be generated from other data. | 
| name | string | **Required**. Name of the patient. |
| lastname | string | **Required**. Lastname of the patient. |
| lastname2 | string | **Required**. Second lastname of the patient. |
| gender | string | **Required**. The gender for the patient, can be: male or female. |
| nationality | object | **Required**. The nationality for the patient with id and name. Should be provided using a catalog. |
| birthdate | string | **Required**. The birthdate of the patient, must be in format: dd/MM/yyyy. |
| entity_birth | object | **Required**. The entity birth for the patient with id and name. Should be provided using a catalog. |
| town_birth | object | **Required**. The town birth for the patient with id and name. Should be provided using a catalog. |
| rightholder | object | **Required**. The rightholder of the patient with id, name and no institutional as optional. This will be a static value provided according to the rightholder consuming the endpoint |
| entity_residence | object | **Required**. The entity of residence for the patient with id and name. Should be provided using a catalog. |
| town_residence | object | Optional. The town of residence for the patient with id and name. Should be provided using a catalog. |
| locality_residence | object | Optional. The locality of residence for the patient with id and name. Should be provided using a catalog. |
| street_and_number | string | Optional. Street and number for the patient. |
| neighbourhood | string | Optional. The neighbourhood for the patient. |
| zipcode | string | Optional. The zipcode for the patient. |
| phones | string | Optional. Phones separated by commas for the patient. |
| emails | string | Optional. Emails separated by commas for the patient. |
| is_native | boolean | Optional. If patient is considered as native. |
| native_group | object | Optional. If patient is considered as native indicates the group with id and name. Should be provided using a catalog. |
| speak_native_languages | boolean | Optional. If patient speaks some native language. |
| native_language | object | Optional. The native languages for the patient (if any). Should be provided using a catalog. |
| diagnostics | array | Optional. An array of diagnostics. Refer to diagnostics object to see details. |
| treatments | array | Optional. An array of treatments. Refer to treatments object to see details. |
| references | array | Optional. An array of references. Refer to treatments object to see details. |
| institution_id | string | **Required**. The institution id where user is being registered. Should be provided as a static value. |
| owner | string | **Required**. The owner of the record. Should be provided as a static value. |
| actual_state | string | **Required**. The actual state of the patient. Should be alive or defunction. |
| filling_date_format | string | **Required**. The date where fills the info, provided in format dd/MM/yyyy. |
| registered_by | string | **Required**. The id of the user registering the patient. Should be provided as a static value. |
| data_validation | boolean | **Required**. If the provided info is valid or not. |

#### Diagnostics
| Name | Type | Description |
|------|------|-------------|
| metastasis | boolean | If patient with metastasis in diagnostic. |
| laterality | object | The laterality of solid tumor. Should be taken from catalog. |
| cytogenetic_cieo | object | The cytogenetic of solid tumor. Should be taken from catalog. |
| cytogenetic_others | string | If other cytogenetic not provided in catalog. |
| differentiation_histologic | object | The differentiation histologic of the solid tumor. Should be taken from catalog. |
| sitprim | boolean | Prime site of the solid tumor. |
| risk_leukemia | object | The risk of leukemia. Should be taken from catalog |
| confirmation_diagnostic_date | string | The date of confirmation diagnostic. Should be in format dd/MM/yyyy. |
| characteristics_neoplasia | object | If solid tumor or leukemia. |
| diagnostic_criteria | array | Array of objects with id and name. Should be taken from catalog. |
| tumor_morphology_cieo | object | The morphology of neoplasia. Should be taken from catalog (strict) |
| type_tumor_cieo | object | The topography of neoplasia. Should be taken from catalog (strict)|
| classification_iccc | object | The iccc classification of neoplasia. Should be taken from catalog (strict) |


#### Treatments
| Name | Type | Description |
|------|------|-------------|
| treatment_date | string | The date of the treatment (initial). Should be in format dd/MM/yyyy. |
| treatment_type | string | The type of treatment. Should be taken from a catalog. |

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
  "id": "12345abcd1234abcd",
}
```

```json
Status 400 Bad Request
```

```json
Status 500 Server Internal Error
```