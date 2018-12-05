To run iMuSE and iMuSE-server locally using docker:

Clone this repository
```
git clone https://github.com/lrgr/mutation-signature-explorer-docker.git
```

Enter into this repository
```
cd mutation-signature-explorer-docker
```

### The data directory
Notice the `obj` folder within `mutation-signature-explorer-docker`.
This is where iMuSE-server will look for data.
Run `pwd` in this directory and make note of the absolute path.

### The docker-compose file
Notice the `docker-compose.yml` file within `mutation-signature-explorer-docker`.

Update this file:
change the backend -> volumes path to the absolute path of your `obj` directory.
```
version: '2'
services:
  frontend:
    depends_on:
    - backend
    image: lrgr/imuse:latest
    ports:
    - "8000:80"
  backend:
    image: lrgr/imuse-server:latest
    ports:
    - "8100:80"
    volumes:
    - /path/to/your/obj:/obj    <--------- UPDATE
```

### Adding signatures
TODO

### Adding data
TODO


