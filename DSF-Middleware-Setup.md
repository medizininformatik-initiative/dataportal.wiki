# DSF Middleware Setup

The DSF middleware connects your site to the central platform. This allows it to receive feasibility query requests as
well as reporting back any results of these queries.

## Prerequisites

1. Make sure to have a working DSF installation by following the official instructions for 
    - Version 0.9.x (**deprecated version since November 2023, please update**)
        - [HiGHmed members][1]
        - [non HiGHmed members][2]
    - Version 1.x.y (current version)
        - [DSF Installation Guide][3]

## Step 1 - Adjust FHIR configuration

Send a mail requesting the current allow list FHIR bundle for the MII to gth-gecko@hs-heilbronn.de and follow the instructions given in the response.

## Step 2 - Install feasibility plugin

Take the feasibility DSF plugin:

- for DSF version 0.9x: [feasibility DSF plugin version 0.6.2][4] (**deprecated**)
- for DSF version 1.x.y: [feasibility DSF plugin version 1.0.0.4][5]

and mount it to your DSF BPE instance.

_Make sure to mount the plugin to `/opt/bpe/process/` within the container._

## Step 3 - Install Plugins (_DSF version 0.9.x only_)

If your using DSF version 0.9.x and the feasibility plugin version 0.6.2 take the
following JAR files and mount them to your DSF BPE instance.

* [official HAPI FHIR Client][6]
* [Java rate-limiting library Bucket4J][7]

_Make sure to mount these plugins to `/opt/bpe/plugin/` within the container._

## Step 4 - Reconfigure DSF BPE installation

_The feasibility DSF plugin gets configured using environment variables. All environment variables within this step
require you to add the prefix `DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_` to them. It has simply been
left out for brevity._

Add the following additional environment variables to your DSF BPE instance as you see fit, according to your
infrastructure setup.

| Environment Variable                 | Description                                                                                                 |
|--------------------------------------|-------------------------------------------------------------------------------------------------------------|
| CLIENT_STORE_PROXY_HOST              | Forward proxy host.                                                                                         |
| CLIENT_STORE_PROXY_PORT              | Forward proxy port.                                                                                         |
| CLIENT_STORE_PROXY_USERNAME          | Username for a forward proxy if it requires one.                                                            |
| CLIENT_STORE_PROXY_PASSWORD          | Password for a forward proxy if it requires one.                                                            |
| CLIENT_STORE_AUTH_BEARER_TOKEN       | Bearer token used for authentication against a client target. Do not prefix this with `Bearer `!            |
| CLIENT_STORE_AUTH_BASIC_USERNAME     | Username for basic authentication against a FHIR server client target.                                      |
| CLIENT_STORE_AUTH_BASIC_PASSWORD     | Password for basic authentication against a FHIR server client target.                                      |
| CLIENT_STORE_TIMEOUT_CONNECT         | Timeout for establishing a connection to a FHIR server client target in ms.                                 |
| CLIENT_STORE_TIMEOUT_CONNECT_REQUEST | Timeout for requesting a connection to a FHIR server client target in ms.                                   |
| CLIENT_STORE_TIMEOUT_SOCKET          | Timeout for blocking a read / write network operation to a FHIR server without failing in ms.               |
| CLIENT_STORE_KEY_STORE_PATH          | Path to a Java key store used for authenticating against a FHIR server or proxy using a client certificate. |
| CLIENT_STORE_KEY_STORE_PASSWORD      | Password for opening the Java key store used for authenticating against a FHIR server or proxy.             |
| EVALUATION_OBFUSCATE                 | Defines whether the feasibility evaluation result shall be obfuscated.                                      |
| EVALUATION_OBFUSCATION_SENSITIVITY   | Sets the sensitivity of the Laplace distribution function used for obfuscating the result.                  |
| EVALUATION_OBFUSCATION_EPSILON       | Sets the epsilon value of the Laplace distribution function used for obfuscating the result.                |
| RATE_LIMIT_COUNT                     | Sets the hard limit for the maximum allowed number of requests during the configured rate limit interval after no further requests will be processed.
| RATE_LIMIT_INTERVAL_DURATION         | Sets the size of the time window used for calculating the request rate. The value is required to be given in the [ISO 8601 format][8] (e.g. "PT1H30M10S").

_Check out the
[official plugin documentation][9]
for more information on these settings and their default values._

The plugin consists of 2 seperate BPE processes where only one of them needs to be running. Which process is needed depends on the role of the DSF organization in the Medizininformatik-Initiative. The BPE provides the option to exclude processes from being actively deployed by specifying the process identifier and version (first 2 version numbers of the feasibility plugin, e.q. `1.0` for plugin version `1.0.0.4`) as value of the BPE environment variable `DEV_DSF_BPE_PROCESS_EXCLUDED`. Below are the exclusions listed by organization role:

  - **DIC:**
  ```yaml
         DEV_DSF_BPE_PROCESS_EXCLUDED: |
           medizininformatik-initiativede_feasibilityRequest|1.0
  ```
  - **DMS:**
  ```yaml
         DEV_DSF_BPE_PROCESS_EXCLUDED: |
           medizininformatik-initiativede_feasibilityRequest|1.0
  ```
  - **HRP:**
  ```yaml
         DEV_DSF_BPE_PROCESS_EXCLUDED: |
           medizininformatik-initiativede_feasibilityExecute|1.0
  ```

  _Additional processes may be listed in your process exclude config._

### Connect to a FHIR server serving a self-signed certificate

_This only applies to setups that do **not** use the FLARE component!_

Connecting to a FHIR server serving a self-signed certificate requires an adjusted Java trust store. The store has to
contain the certificate chain for said self-signed certificate.

1. Create a Java trust store in `PKCS12` format containing the certificate chain. A tool for doing so can be found in this repository in [util/certs][10].
2. Mount the trust store to your DSF BPE instance (depending on your infrastructure setup)
3. Add the following environment variables to your DSF BPE instance to configure usage of the trust store.

| Environment Variable              | Value                                                             |
|-----------------------------------|-------------------------------------------------------------------|
| CLIENT_STORE_TRUST_STORE_PATH     | Path to the mounted trust store within the DSF BPE instance.      |
| CLIENT_STORE_TRUST_STORE_PASSWORD | Password for the mounted trust store within the DSF BPE instance. |

### Connect to FHIR server with CQL support

Using a FHIR server that does support CQL allows for direct communication with it using the feasibility DSF plugin.

Add the following environment variables to your DSF BPE instance to bind the feasibility process directly to your FHIR
server.

| Environment Variable  | Value                        |
|-----------------------|------------------------------|
| CLIENT_STORE_BASE_URL | Base URL to the FHIR server. |
| EVALUATION_STRATEGY   | `cql`                        |

### Connect to FHIR server without CQL support

Using a FHIR server that does **not** support CQL requires the usage of
the [FLARE][11] component as a mediator. It will take care of translating
feasibility queries into a FHIR search format. This format allows to communicate with FHIR servers that do not support
CQL.

1. Consult
   the [official documentation][12] on how to configure the FLARE component.

2. Add the following environment variables to your DSF BPE instance to bind the feasibility process to your FLARE
   instance.

| Optional | Environment Variable                    | Value                                 |
|----------|-----------------------------------------|---------------------------------------|
|          | CLIENT_FLARE_BASE_URL        | Base URL to the FLARE component.      |
| *        | CLIENT_FLARE_CONNECT_TIMEOUT | Connection timeout in `ms`.           |
|          | EVALUATION_STRATEGY                     | `structured-query`                    |

## Step 5 - Share site information with central platform

Share the following information with the central platform using [this form][13] (requires appropriate access rights in order to log in):
- SHA-512 fingerprint of your DSF certificate
- Identifier of your DSF organization
- Endpoint URL of your DSF FHIR installation

## Step 6 - Start / Restart DSF instance

Simply restart your DSF instance according to your infrastructure setup.

If you chose to connect to a FHIR server through FLARE you may need to start / restart this component as well.

[1]: <https://github.com/highmed/highmed-dsf/wiki/HiGHmed-DSF-0.9.0-Deployment>
[2]: <https://github.com/highmed/highmed-dsf/wiki/NUM%E2%80%90CODEX-DSF-0.9.3-Deployment>
[3]: <https://dsf.dev/stable/maintain/install.html>
[4]: <https://github.com/medizininformatik-initiative/feasibility-dsf-process/releases/download/v0.6.2/feasibility-dsf-process-0.6.2.jar>
[5]: <https://github.com/medizininformatik-initiative/feasibility-dsf-process/releases/download/v1.0.0.4/feasibility-dsf-process-1.0.0.4.jar>
[6]: <https://repo1.maven.org/maven2/ca/uhn/hapi/fhir/hapi-fhir-client/5.1.0/hapi-fhir-client-5.1.0.jar>
[7]: <https://repo1.maven.org/maven2/com/bucket4j/bucket4j-core/8.2.0/bucket4j-core-8.2.0.jar>
[8]: <https://en.wikipedia.org/wiki/ISO_8601#Durations>
[9]: <https://github.com/medizininformatik-initiative/feasibility-dsf-process/tree/main/feasibility-dsf-process>
[10]: <https://github.com/medizininformatik-initiative/feasibility-deploy/tree/57ce23330d24c577a96d4d47aa03c0f1916865ee/util/certs>
[11]: <https://github.com/medizininformatik-initiative/flare>
[12]: <https://github.com/medizininformatik-initiative/feasibility-deploy/tree/main/feasibility-triangle>
[13]: <https://confluence.imi.med.fau.de/display/ABIDEMI/Feasibility+Setup+DSF+Client>