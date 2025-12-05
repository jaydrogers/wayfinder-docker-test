# Laravel Wayfinder + Simple Docker Set Up Demo App
This application is a simple dockerized Laravel application with Wayfinder.

### How this project was created
1. Cloned the official Laravel starter kit: https://github.com/laravel/vue-starter-kit
2. Added a basic docker-compose.yml file to get the application up and running

## Running this on your machine
Follow these steps to get the application up and running on your machine:

### Install Docker
You can download Docker Desktop from here: https://docs.docker.com/get-started/get-docker/

### Clone the repository
```bash
git clone https://github.com/jaydrogers/wayfinder-docker-test.git
```

### Copy the .env.example file to .env
```bash
cp .env.example .env
```

### Install dependencies
**PHP Dependencies**
```bash
docker compose run php composer install
```

**Node Dependencies**
```bash
docker compose run node yarn install
```

### Start the application
> [!CAUTION]
> Make sure to close any other applications that are listening on ports 80 or 443 before starting the application (Laravel Herd, etc.)

```bash
docker compose up
```

Press `Ctrl + C` to stop the application when you are done.