# Jak uruchomić
1. Wchodzimy do katalogu specjalisci
2. Używamy polecenia docker-compose -f database/init.yaml up -d

# Jak zaciągnąć zmiany
1. docker rm -f database-specjalisci
2. docker-compose -f database/init.yaml up -d

# Jak się podłączyć
Nazwa serwera: database-specjalisci
Adres: localhost
Port: 5438
Username: postgres
Hasło: !qqG9zfE^Ze!4k