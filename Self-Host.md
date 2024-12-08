You can self-host the spotify antirecommender app with the following instructions:

## Create an spotify app
Go to the [spotify for devs url](https://developer.spotify.com/dashboard) and create a new app. Be aware that you have to put the correct redirect link.

## Host it on your own infra!

1. Download the [docker compose file](https://github.com/Pablito2020/anti-recommender/blob/main/compose.yaml) for this project.
2. Edit the compose.yaml file, adding your custom app id.
3. Execute:
```
$ docker compose up -d
```