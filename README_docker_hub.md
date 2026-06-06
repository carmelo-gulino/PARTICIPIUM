# Team 11 - Participium

### 1. Start the application

From the folder where you created the file, open a terminal and run:

```
docker compose up -d
```

Docker will download the necessary images and start the containers

### 2. Access the services

Once everything is started:

* **Frontend:** [http://localhost:5173](http://localhost:5173 "null")
* **Backend API:** [http://localhost:3000](http://localhost:3000 "null")
* **Database:** Accessible at `localhost:5432` (User: `postgres`, Pass: `postgres`). *Check advanced configuration for adminer config*

### 3. Users credentials

#### Citizen:

    username: citizen
    password: citizen

#### Admin:

    username: admin
    password: admin

#### Staff:

    username: staff1
    password: staff1

    username: staff2
    password: staff2

    username: staff3
    password: staff3


### Advanced Configuration (Optional)

#### 1. Personal credential configuration

If you want to modify default passwords or ports, you can create a `.env` file in the same folder as `docker-compose.yml`:

```
POSTGRES_USER=my_user
POSTGRES_PASSWORD=my_password
POSTGRES_DB=my_db
```

If you do not create this file, default values will be used (`postgres`/`postgres`).

#### 2. Adminer installation and usage

[Adminer](https://hub.docker.com/_/adminer/) is a full-featured database management tool written in PHP
You can add it in the `docker-compose.yml`

```
    adminer:

        image: adminer
        restart: always
        ports:
        - 8080:8080
        environment:
        - ADMINER_DESIGN=galkaev
```

**Adminer:** [http://localhost:8080](http://localhost:8080 "null")
