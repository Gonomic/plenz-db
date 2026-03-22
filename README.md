# DB

MariaDB-repo voor database-definitie en database-logica.

## Inhoud

- `schema/`: tabellen en basale DDL
- `migrations/`: incrementele wijzigingen
- `procedures/`: stored procedures en functions
- `views/`: views
- `triggers/`: triggers
- `seeds/`: referentie- en testdata
- `docker/init/`: scripts die bij een verse containerstart kunnen meelopen

## Doel

Deze repo bevat niet de database-data zelf, maar wel alle database-objecten die in git thuishoren.
