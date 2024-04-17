
## All tasks with "running" state [to be solved]
This happens after restarting InfoHound several times. Why? I don't know. But it can be easily solved by updating the state in the Postgres database.
```
psql -U USERNAME -W infohound_db
update infohound_tasks set celerey_id=Null;
```
Remember that the default USERNAME and PASSWORD is "postgres", you can change them in the `infohound_project/settings.py` file.
For Docker, you can access Postgres with the following command:
```
docker exec -it CONTAINER psql -U USERNAME -W infohound_db
```