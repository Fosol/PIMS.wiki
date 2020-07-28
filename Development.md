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

4.  Configure your system hosts file to include **keycloak**. More information - [here](h/README)

    ```
    127.0.0.1 keycloak
    ```

5.  Regrettablye due to Keycloak deprecating import scripts, the setup requires a few manual steps.
    More information - [here](https://github.com/bcgov/PIMS/tree/master/tools/keycloak/sync)

    ```bash
    docker-compose up -d keycloak
    ```

6.  After getting Keycloak running successfully continue with starting the rest of the Docker containers.

    ```bash
    docker-compose up -d
    ```

7.  Once running you can now start using the solution - [http://localhost:3000](http://localhost:3000)

    ```
    http://localhost:3000
    ```

## Make Scripts

To simplify development once the initial setup is complete you can use the `make` commands.  If running Windows, you will need to install `make`.

```bash
make help
```

| Command          | Description                                             |
| ---------------- | ------------------------------------------------------- |
| build            | Builds the local development containers                 |
| clean            | Removes local containers, images, volumes, etc          |
| client-test      | Runs the client tests in a container                    |
| convert          | Convert Excel files to JSON                             |
| database-clean   | Re-creates an empty docker database - ready for seeding |
| database-refresh | Refreshes the docker database                           |
| database-seed    | Imports a JSON file of properties into PIMS             |
| docker           | Starts existing containers for local development        |
| keycloak-sync    | Syncs accounts with Keycloak and PIMS                   |
| restart          | Recreates local docker environment                      |
| run              | Runs the local development containers                   |
| server-run       | Starts local server containers                          |
| server-test      | Runs the server tests in a container                    |
| stop             | Closes the local development containers                 |