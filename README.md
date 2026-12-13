Compares data of Mevo and OpenStreetMap.

Code based on [RooveeOSM](https://github.com/starsep/RooveeOSM)

Website at https://starsep.com/MevoOSM/

## Docker
```
docker build -t mevoosm .
docker run --rm \
    -v "$(pwd)/cache:/app/cache" \
    --env FORGEJO_HOST=git.example.com:22 \
    --env FORGEJO_DEPLOY_KEY="$(base64 -w0 deploy_key)" \
    --env TZ=Europe/Warsaw \
    -t mevoosm
```

Part of icons from https://icons.getbootstrap.com
