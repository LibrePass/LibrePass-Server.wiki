# Server

The LibrePass Server project contains a set of APIs, database, and other services needed for the backend of the LibrePass project.

The server is written in Kotlin using Spring Boot framework and Spring Boot JPA for Database integration.

## Self-hosting

### Setup

#### Generate an RSA key pair for JWT

First. You must generate an RSA key pair for Json Web Token.
You can use the following command to generate a key pair:

```bash
# Generate a private key
openssl genpkey -algorithm RSA -out privateKey.pem

# Generate a public key
openssl rsa -pubout -in privateKey.pem -out publicKey.pem
```

#### Set up environment variables

Next. You will need to set up environment variables.

- Copy the example file .env.schema to .env
- Fill in the environment variables
- If you want to use a different database server you need to configure `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_USER`, `POSTGRES_PASSWORD` and `POSTGRES_DB`.

### Build the server

#### Docker

##### Prerequisites

- Docker

If you want to build docker image, run the following command:

```bash
# Clone the repository
git clone https://github.com/LibrePass/server.git
cd server

# Build the image
sudo docker build -t medzik/librepass .
```

#### Without Docker

##### Prerequisites

- Java 17

If you want to build the server without Docker, run the following command:

```bash
# Clone the repository
git clone https://github.com/LibrePass/server.git
cd server

# Build and download dependencies
./mvnw clean package
```

### Run the server

#### Docker (recommended)

If you want to use Docker with docker-compose, create a file called `docker-compose.yml` and add the following content:

```yaml
version: '3'

services:
  librepass:
    image: medzik/librepass

    # Use environment variables from .env file
    env_file:
      - '.env'

    volumes:
      - ./privateKey.pem:/app/privateKey.pem:Z
      - ./publicKey.pem:/app/publicKey.pem:Z
      # If you want to use SSL you need to add the following lines
      - ./ssl-keystore.p12:/app/ssl-keystore.p12:Z

    ports:
      - '80:8080' # http port
      - '443:8443' # https port

    depends_on:
      - postgres

  postgres:
    image: 'postgres:latest'

    volumes:
      - ./db-data:/var/lib/postgresql/data:Z

    # Use environment variables from .env file
    env_file:
      - '.env'
```

Then run the following command:

```bash
sudo docker-compose up -d
```

#### Without Docker

If you want to run the server without Docker, run the following command:

```bash
# Delete the -sources.jar and -javadoc.jar files
rm ./server/target/server-*-sources.jar
rm ./server/target/server-*-javadoc.jar

# Run the server
java -jar ./server/target/server-*.jar
```
