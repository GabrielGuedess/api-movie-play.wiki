### Generate dump
```
docker exec -i db /bin/bash -c "PGPASSWORD=admin pg_dump --username admin db_movieplay" > ./backup/dump-$(date +%d-%
m-%y).sql
```

### Use dump
```
docker exec -i db /bin/bash -c "PGPASSWORD=admin psql --username admin db_movieplay" < ./backup/dump-$(date +%d-%m-%y).sql
```