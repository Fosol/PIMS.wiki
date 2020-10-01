# Development

Development is currently supported through the use of Docker containers, and or local development with VS Code and Visual Studio 2019.
Although any IDE that supports the languages should work.

## Initial Setup

1.  Create a fork of the repository [https://github.com/bcgov/pims](https://github.com/bcgov/pims).

2.  Clone the forked branch you want work on.

    ```bash
    git clone https://github.com/bcgov/pims
    ```

3.  Generate the `.env` files required to run the solution.
    After generating you may want to edit them with appropriate usernames and passwords (if you don't want the defaults).

    ```bash
    ./scripts/gen-env-files.sh
    ```

4.  Configure keycloak. This requires logging into keycloak and updating your `.env` files with the correct client secret.

    ```bash
    docker-compose up -d keycloak
    ```

    Login to keycloak with your username and password (look at your `.env` file for this information).

    [http://localhost:8080](http://localhost:8080)

    Copy the **pims-service-account** client secret (on the Credentials tab) and update all your `.env` files with the client secret.

    **/backend/api/.env** - `Keycloak__ServiceAccount__Secret={client secret}`

    **/tools/keycloak/sync/.env** - `Auth__Keycloak__Secret={client secret}`

    **/tools/import/.env** - `Auth__Keycloak__Secret={client secret}`

5.  Update your `hosts` file to include `127.0.0.1 keycloak`

    - This is only required if you want to run the API locally instead of within a container.
    - Windows: edit file `C:\Windows\System32\drivers\etc\hosts`
    - Mac: edit file `/private/etc/hosts`
    - Add the line `127.0.0.1 keycloak` so that the domain name will resolve when running the API locally.

6.  Setup your local development container enviroment. This will require installing `.NET Core CLI` and the `.NET Core EF CLI`.

    - [.NET Core SDK](https://dotnet.microsoft.com/download/dotnet-core/3.1)
    - [EF CLI](https://docs.microsoft.com/en-us/ef/core/miscellaneous/cli/dotnet)

    **Seed Data** You will need to request a JSON file that contains properties for the import to work.

    ```bash
    make setup
    ```

    Or if you want to do this manually.

    ```bash
    docker-compose build --no-cache
    docker-compose up -d
    cd ./backend/dal
    dotnet ef database update
    cd ../../tools/keycloak/sync
    dotnet run
    cd ../../import
    dotnet run
    cd ../../
    ```

7.  Once running you can now start using the solution - [http://localhost:3000](http://localhost:3000)

## Make Scripts

To simplify development once the initial setup is complete you can use the `make` commands. If running Windows, you will need to install `make`.

```bash
make help
```

| Command       | Description                                                         |
| ------------- | ------------------------------------------------------------------- |
| setup         | Setup local container environment, initialize keycloak and database |
| build         | Builds the local containers                                         |
| up            | Runs the local containers                                           |
| stop          | Closes the local containers                                         |
| down          | Closes the local containers                                         |
| restart       | Restart local docker environment                                    |
| refresh       | Recreates local docker environment                                  |
| clean         | Removes local containers, images, volumes, etc                      |
| db-update     | Update the database with the latest migration                       |
| db-clean      | Re-creates an empty docker database - ready for seeding             |
| db-refresh    | Refreshes the docker database                                       |
| db-seed       | Imports a JSON file of properties into PIMS                         |
| keycloak-sync | Syncs accounts with Keycloak and PIMS                               |
| server-run    | Starts local server containers                                      |
| client-test   | Runs the client tests in a container                                |
| server-test   | Runs the server tests in a container                                |
| convert       | Convert Excel files to JSON                                         |
