# InfoHound - Wiki
Welcome to the InfoHound's Wiki. Here you will find detailed explanations of the different parts of the tool. If you are having a hard time finding something, or you feel something is missing, we encourage you to open a new issue requesting the desired information.

## Configuration file


## Troubleshooting
### All tasks with "running" state [pending to solve]
This happens after restarting InfoHound several times. Why? I don't know. But it can be easily solved by updating the state in the Postgress database.
```
psql -U USERNAME -W infohound_db
update infohound_tasks set celerey_id=Null;
```
Remember that the default USERNAME and PASSWORD is "postgress", you can change them in the `infohound_project/settings.py` file.
For Docker, you can access Postgres with the following command:
```
docker exec -it CONTAINER psql -U USERNAME -W infohound_db
```


