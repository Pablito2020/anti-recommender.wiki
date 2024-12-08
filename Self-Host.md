You can self-host the spotify antirecommender app with the following instructions:

## Create an spotify app
Go to the [spotify for devs url](https://developer.spotify.com/dashboard) and create a new app. Be aware that you have to put the correct redirect link.

## Host it on your own infra!

1. Download the [docker compose file](https://github.com/Pablito2020/anti-recommender/blob/main/compose.yaml) for this project.
2. Edit the compose.yaml file, adding your custom app id, so:

```
  frontend:
    image: ghcr.io/pablito2020/frontend-antirecommender:latest
    ports:
      - "5173:5173"
    volumes:
      - ./env.js:/mnt/env.js
```

And in the env.js file:
```
window.env = {
  SPOTIFY_CLIENT_ID: "YOUR_SPOTIFY_CLIENT_APP_ID_HERE",
  FRONTEND_URL: "http://localhost:5173",
  BACKEND_URL: "http://localhost:9000",
};
```

3. Execute:
```
$ docker compose up -d
```