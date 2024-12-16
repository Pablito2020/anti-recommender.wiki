You can self-host the spotify antirecommender app with the following instructions:

## Create an spotify app
Go to the [spotify for devs url](https://developer.spotify.com/dashboard) and create a new app. Be aware that you have to put the correct redirect link.

## Get your spotify token from the web ui
You'll have to get a valid spotify web token first! This can be a pain at first, but you only have to do it one time, since the backend will save and update the token accordingly on his sqlite database.

For doing open a new incognito tab (so you don't have the cookies saved) and go to [developer.spotify.com](https://developer.spotify.com/). Then, filter the requests and get the token (it's the first second request, not the second one):
![request](https://github.com/user-attachments/assets/102aed31-1028-4475-b8fd-46db7e6691bd)

Now you can convert it to a string using, for example, the node repl:

```bash
$ node
Welcome to Node.js v20.18.1.
Type ".help" for more information.
> JSON.stringify(PASTE_THE_JSON_HERE)
```

## Host it on your own infra!

Now that you've your APP\_ID, and a token, let's deploy it via docker compose!

1. Download the [docker compose file](https://github.com/Pablito2020/anti-recommender/blob/main/compose.yaml) for this project.
2. Edit the compose.yaml file, adding your custom app id, and token. Example:

```
services:
  backend:
    image: ghcr.io/pablito2020/backend-antirecommender:latest
    ports:
      - "8000:8000"
    environment:
      APP_ID: "YOUR_APP_ID"
      # Probably it doesn't change
      USER_ID: "cfe923b2d660439caf2b557b21f31221"
      SQLITE_PATH="./sqlite.db"
      INITIAL_TOKEN: "YOUR_INITIAL_TOKEN"
    volumes:
      - ./sqlite.db:./sqlite.db

  frontend:
    image: ghcr.io/pablito2020/frontend-antirecommender:latest
    ports:
      - "5173:5173"
    volumes:
      - ./env.js:/mnt/env.js
```

3. Execute:
```
$ docker compose up -d
```