## Search 

Search a record (patient info)

```json
GET /:curp/:owner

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
  "actually_work": true,
  "age_registration": 1,
  "another_medical_unit": true,
  "background_relatives_with_cancer": true,
  "birthdate": "2015-01-01",
  "birthdate_ts": 1278272782,
  "class": "record",
  "confirmation_date": "nil",
  "confirmation_date_ts": "nil",
  "curp": "MALM921118MPLRPR09",
  "data_validation": true,
  "definitive_diagnostic": "nil",
  "emails": "mail@sample.com,mail@sample2.com",
  "entity_birth_id": "01",
  "entity_birth_name": "AGUASCALIENTES",
  "entity_residence_id": "21",
  "entity_residence_name": "PUEBLA",
  "filling_date_format": "2016-08-21",
  "filling_date_format_ts": 3428374834,
  "gender": "woman",
  "id": "sdsdi8sd657ds6sd7sd6sd7",
  "initiate_treatment": true,
  "institution_id": "sid9sd87s8d8sd8sd",
  "is_native": false,
  "lastname": "Martinez",
  "lastname2": "López",
  "locality_residence_id": "0002",
  "locality_residence_name": "AHUACATLAN",
  "marital_status_id": "1",
  "marital_status_name": "SOLTERO(A)",
  "name": "MARIANA",
  "nationality_id": "01",
  "nationality_name": "MEXICANA",
  "neighbourhood": "Las Colonias de Hidalgo",
  "no_institutional": "AX00",
  "registered_by": "7272631723818239239",
  "owner": "s9272982382832",
  "phones": "7775682882,7272889827",
  "rightholder_id": "16",
  "rightholder_name": "COMISIÓN NACIONAL DE PROTECCIÓN SOCIAL EN SALUD",
  "scholarship_date": "nil",
  "scholarship_date_ts": "nil",
  "street_and_number": "Centro #4",
  "suspicion_date": "nil",
  "suspicion_date_ts": "nil",
  "town_birth_id": "007",
  "town_birth_name": "RINCON DE ROMOS",
  "town_residence_id": "071",
  "town_residence_name": "TEJALPA",
  "zipcode": "73160"
}
```

```
Status 404 Not Found
```

```
Status 500 Server Internal Error
```