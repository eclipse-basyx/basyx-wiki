# Adding Third-Party Services

The wizard step *Additional Services* offers containers that are not part of BaSyx, such as Mnestix Browser or pgAdmin. The list comes from one YAML file in the Starter Kit repository, [`public/third-party-services.yaml`](https://github.com/eclipse-basyx/basyx-starter-kit/blob/main/public/third-party-services.yaml). Each entry describes the containers to add to the generated `docker-compose.yml` and the settings the user can change in the wizard.

The file is part of the application. To offer a service on [basyx.org](https://basyx.org), open a pull request against the [Starter Kit repository](https://github.com/eclipse-basyx/basyx-starter-kit). To offer it only in your organization, add it to a fork and host your own build. If you need a container in a single setup, add it to the downloaded `docker-compose.yml` instead.

```{warning}
The catalogue is public. Do not put credentials or private image references into it.
```

## Example

This entry adds [Adminer](https://www.adminer.org/), a web client for databases, and presets the PostgreSQL server of the setup. `version` and `services` are already in the file, so append only the list item.

```yaml
version: 1
services:
  - id: adminer
    name: Adminer
    description: Database client for the PostgreSQL database of this setup.
    tags: [database, administration]
    compose:
      adminer:
        image: adminer:5.4.1
        ports: ['127.0.0.1:8088:8080']
        restart: unless-stopped
    configuration:
      - key: databaseServer
        label: Database server
        type: text
        environment: ADMINER_DEFAULT_SERVER
        default: '{{ services.aas-environment.config.POSTGRES_HOST }}:{{ services.aas-environment.config.POSTGRES_PORT }}'
        required: true
        description: Host and port shown in the login form.
      - key: design
        label: Design
        type: select
        environment: ADMINER_DESIGN
        default: nette
        options:
          - title: Nette
            value: nette
          - title: Flat
            value: flat
```

With the default values the Starter Kit adds this container to `docker-compose.yml`:

```yaml
adminer:
  image: adminer:5.4.1
  ports:
    - 127.0.0.1:8088:8080
  restart: unless-stopped
  environment:
    ADMINER_DEFAULT_SERVER: db:5432
    ADMINER_DESIGN: nette
```

In the Adminer login form, select PostgreSQL as the system.

## Service Entry

The file starts with `version: 1` and a `services` list. Each service has these keys:

| Key | Required | Description |
| --- | --- | --- |
| `id` | yes | Unique ID of the entry. |
| `name` | yes | Name shown in the wizard. |
| `description` | yes | Short description shown below the name. |
| `compose` | yes | One or more containers in Docker Compose syntax, keyed by their Compose service ID. |
| `tags` | no | Labels shown in the wizard. The filter field searches them too. |
| `configuration` | no | Settings the user can change. See [Configuration Fields](#configuration-fields). |
| `unsupportedArchitectures` | no | Maps `amd64` or `arm64` to the reason why the service does not run there. The wizard disables the service for that architecture and shows the reason. |
| `legacyComposeIds` | no | Compose service IDs that an earlier version of the entry used. They are removed when a user restores an older configuration. |

### Containers

The content of `compose` is copied into the generated file, so keys such as `volumes`, `depends_on`, `healthcheck` and `command` work as in Docker Compose. These rules apply:

- Each container needs an `image`.
- Compose service IDs must be unique across the whole catalogue.
- The IDs of the containers the wizard can add itself are reserved: `aas-environment`, `db`, `basyx_configuration`, `aas-ui`, `influxdb`, `telegraf`, `datalink`, `keycloak`, `keycloak-certificate`, `mqtt`, `kafka`, `kafka-init`, `rabbitmq`, `otel-collector`, `prometheus`, `tempo`, `loki`, `alloy` and `grafana`. The catalogue does not load if an entry uses one of them as `id`, as Compose service ID or in `legacyComposeIds`.
- Use `depends_on` only for containers of the same entry and for `aas-environment`. The other containers are optional, and Docker Compose rejects a dependency on a missing container.
- Write ports as strings, for example `127.0.0.1:8088:8080`. The existing entries bind to `127.0.0.1`, so the service is reachable only from the host. The user cannot continue if two containers in the setup share a host port.
- Use bind mounts such as `./adminer:/data` for persistent data. An entry cannot declare named volumes, because only the content of `compose` is copied.
- A configuration file that a container mounts has to be in the ZIP file. The catalogue cannot create files. Add the file in [`pages/get-started/download.vue`](https://github.com/eclipse-basyx/basyx-starter-kit/blob/main/pages/get-started/download.vue), as done for `pgadmin/servers.json`.

## Configuration Fields

Each item under `configuration` becomes an input in the wizard.

| Key | Required | Description |
| --- | --- | --- |
| `key` | yes | Name of the setting. Use letters, digits and underscores. |
| `label` | yes | Label of the input. |
| `type` | yes | `text`, `number`, `password`, `switch` or `select`. |
| `environment` | no | Environment variable that receives the value. |
| `service` | no | Compose service ID that receives the environment variable. Required with `environment` if the entry has more than one container. |
| `default` | no | Initial value. Use a number for `number`, `true` or `false` for `switch` and one of the option values for `select`. |
| `arm64Default` | no | Initial value on ARM64, for `text` and `select` fields with a string `default`. Use it for images with a separate ARM64 tag. |
| `description` | no | Help text below the input. Not shown for `switch`. |
| `required` | no | With `true` the user cannot continue while the value is empty. A required `switch` has to be on. |
| `minLength` | no | Minimum number of characters for `text` and `password` fields. |
| `format` | no | `base-url` accepts only HTTP(S) URLs without credentials, query parameters or fragment, and removes trailing slashes. Only for `text` fields. |
| `options` | for `select` | List of `title` and `value` pairs. Both are strings. |
| `generate` | no | `hex-32` or `base64-32` creates a value from 32 random bytes and hides the field. Only for `password` fields without a `default`. |

A setting reaches the container in one of two ways. With `environment`, the value is added to the environment of the container and replaces a variable of the same name from `compose`. Empty values are left out. Without `environment`, insert the value in `compose` with `{{ config.<key> }}`:

```yaml
compose:
  example:
    image: example/server:{{ config.imageTag }}
    environment:
      ConnectionStrings__Default: Host=example-database;Password={{ config.databasePassword | connectionString }}
```

Put a value in quotes if it starts with `{{`, for example `POSTGRES_PASSWORD: '{{ config.databasePassword }}'`. Without them the catalogue is not valid YAML.

`connectionString` puts the value in double quotes and doubles quotes inside it, which ADO.NET connection strings need. Dollar signs in values are escaped for Docker Compose in both cases.

### Secrets

Use the type `password` for secrets, and `generate` if the user does not need to know the value.

The Starter Kit stores the configuration in the URL so that users can share it. It leaves out settings by the name of their `key`, not by their type. The `key` of a secret must therefore contain `password`, `token`, `secret`, `privateKey`, `apiKey`, `credential`, `salt` or `connectionString`, or `pass` as a separate word as in `db_pass`. The same applies to the name of every environment variable or Compose key that receives the value, through `environment` or through `{{ config.<key> }}`.

The Starter Kit checks this for every `password` field. If a value would end up in shared links, the whole catalogue does not load and the error names the field. For example, these are rejected:

- a password field with the key `adminLogin`
- a password inserted into a variable named `DATABASE_URL`
- a password passed as a separate argument, such as `command: ['--password', '{{ config.adminPassword }}']`

Pass the secret in an environment variable with a matching name instead, for example `APP_PASSWORD`.

## Values from Core Services

The `default` of a `text` field can refer to other containers in the setup, so that a service is connected to BaSyx without user input. It can also refer to a container of the same entry. For example, `http://localhost:{{ services.adminer.externalPort }}` follows the host port the user sets in *Container Config*. Users can also enter the placeholders themselves. The help icon in the field lists the ones available in the current setup.

| Placeholder | Value |
| --- | --- |
| `{{ services.<id>.host }}` | Host name inside the Compose network, which is the Compose service ID. |
| `{{ services.<id>.port }}` | Port inside the Compose network, from the first entry in `ports`. |
| `{{ services.<id>.externalPort }}` | Port published on the host, from the first entry in `ports`. |
| `{{ services.<id>.containerName }}` | `container_name`, or the Compose service ID if none is set. |
| `{{ services.<id>.image }}` | Image including the tag. |
| `{{ services.<id>.config.<NAME> }}` | Environment variable `<NAME>` of the container. |

`<id>` is the Compose service ID. For other third-party services it can also be the `id` of the entry, which stands for its first container. If `<id>` is the `id` of an entry, `config.<NAME>` takes the `key` of a field instead of the environment variable. This also applies if the container has the same ID.

These placeholders are resolved only in configuration fields. In `compose`, use `{{ config.<key> }}` and give that field a default with the placeholder.

Most services need the URL of the AAS Environment. It provides the repositories, registries and discovery on one port:

```yaml
- key: basyxUrl
  label: BaSyx URL
  type: text
  environment: BASYX_URL
  default: 'http://{{ services.aas-environment.host }}:{{ services.aas-environment.port }}'
```

This resolves to `http://aas-environment:8082` and follows changes to the port in *Container Config* when the setup is downloaded. It does not include a context path. Browsers cannot resolve this host name. If the browser calls BaSyx directly, use `{{ services.aas-environment.config.GENERAL_EXTERNALURL }}`.

### Available Core Services

These containers are in every setup. The ports are the defaults.

| ID | `host` | `port` | `externalPort` | Useful `config` names |
| --- | --- | --- | --- | --- |
| `aas-environment` | `aas-environment` | `8082` | `8082` | `GENERAL_EXTERNALURL`, `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DBNAME`, `POSTGRES_USER`, `ABAC_ENABLED` |
| `aas-ui` | `aas-ui` | `3000` | `3000` | `ALLOW_EDITING`, `ALLOW_UPLOADING` |

`config` works for every environment variable in the generated `docker-compose.yml`, apart from sensitive ones. The [BaSyx Go configuration reference](../../user_documentation/basyx_components/go/common/configuration.md) describes the variables of the AAS Environment.

For the database, use the `POSTGRES_*` variables of `aas-environment` as in the [example](#example). They also work when the user connects BaSyx to an external PostgreSQL server.

These containers exist only if the user selects them in the wizard. The local database `db` is selected by default:

| ID | `host` | `port` | `externalPort` | Useful `config` names |
| --- | --- | --- | --- | --- |
| `db` | `db` | none | none | `POSTGRES_DB`, `POSTGRES_USER` |
| `influxdb` | `influxdb` | `8086` | `8086` | `DOCKER_INFLUXDB_INIT_ORG`, `DOCKER_INFLUXDB_INIT_BUCKET` |
| `datalink` | `datalink` | `8081` | `8095` | none |
| `mqtt` | `mqtt` | `1883` | `1883` | none |
| `rabbitmq` | `rabbitmq` | `5672` | `5672` | `RABBITMQ_DEFAULT_USER` |
| `kafka` | `kafka` | `9092` | `9092` | none |

`db` publishes no port. `{{ services.db.port }}` and `{{ services.db.externalPort }}` therefore show an error in the wizard, and the user cannot continue. The same applies to other containers without `ports`. `externalPort` also needs a host port in the entry, as in `8088:8080`.

Inside the Compose network, connect to Kafka at `kafka:19092`. The listener on port 9092 is for clients on the host.

If a placeholder names a container that is not in the setup or a variable that is not set, the wizard shows an error and the user cannot continue. Use the optional containers in a `default` only if the service cannot work without them. Do not use Keycloak or the observability containers there, because the user selects them in later steps.

Placeholders cannot read secrets. This covers `password` fields and variables with a sensitive name, such as `POSTGRES_PASSWORD` or `RABBITMQ_DEFAULT_PASS`. Add a `password` field and let the user enter the value.

## Testing an Entry

1. Start the Starter Kit with `pnpm dev`, open *Additional Services* and add the service. An invalid catalogue shows an error on this page.
2. Check the resolved values under *Additional Services* in the *Output* panel, then download the setup.
3. Run `docker compose up -d` in the unzipped folder and check that the service reaches BaSyx.
4. Add the `id` to the expected list in [`tests/unit/thirdPartyServices.test.ts`](https://github.com/eclipse-basyx/basyx-starter-kit/blob/main/tests/unit/thirdPartyServices.test.ts), in the order of the catalogue. Then run the checks from the [contributing guide](https://github.com/eclipse-basyx/basyx-starter-kit/blob/main/CONTRIBUTING.md#pull-requests).

The wizard shows `label` and `description` as written in the catalogue. To translate them, add the English text under `catalogue` in `i18n/locales/en.json` and the translations under the same key in the other files in `i18n/locales`. The English text must match the catalogue exactly.
