# DSF Middleware Setup

The DSF middleware connects your site to the central platform. This allows it to receive feasibility query requests as
well as reporting back any results of these queries.

## Prerequisites

1. Make sure to have a working DSF installation by following the official instructions for either
    - [HiGHmed members](https://github.com/highmed/highmed-dsf/wiki/HiGHmed-DSF-0.9.0-Deployment)
    - [non HiGHmed members](https://github.com/highmed/highmed-dsf/wiki/NUM%E2%80%90CODEX-DSF-0.9.0-Deployment)

## Step 1 - Adjust FHIR configuration

Add the following entries to your `bundle.xml` located at `/opt/fhir/conf/bundle.xml`.

```xml
<!-- Forschungsdatenportal für Gesundheit (FDPG) -->
<entry>
   <fullUrl value="urn:uuid:c5bb849c-c7c9-4418-8840-7b34488774c6"/>
   <resource>
      <Organization xmlns="http://hl7.org/fhir">
         <meta>
            <tag>
               <system value="http://highmed.org/fhir/CodeSystem/read-access-tag"/>
               <code value="ALL"/>
            </tag>
         </meta>
         <extension url="http://highmed.org/fhir/StructureDefinition/extension-certificate-thumbprint">
            <valueString value="aba665c49a7e5cea2f284a37cc872e8aaae38529738d245721b80f71a957a2581738f6d614cdfbb0cdd13a117163fa9f52ca44390d94d20b1d14105e73ab9706"/>
         </extension>
         <identifier>
            <system value="http://highmed.org/sid/organization-identifier"/>
            <value value="forschen-fuer-gesundheit.de"/>
         </identifier>
         <active value="true"/>
         <name value="Forschungsdatenportal für Gesundheit"/>
         <endpoint>
            <reference value="urn:uuid:e6ead183-910c-446f-88c5-85c1f0f03250"/>
            <type value="Endpoint"/>
         </endpoint>
      </Organization>
   </resource>
   <request>
      <method value="POST"/>
      <url value="Organization"/>
      <ifNoneExist value="identifier=http://highmed.org/sid/organization-identifier|forschen-fuer-gesundheit.de"/>
   </request>
</entry>

        <!-- Forschungsdatenportal für Gesundheit (FDPG) Endpoint -->
<entry>
<fullUrl value="urn:uuid:e6ead183-910c-446f-88c5-85c1f0f03250"></fullUrl>
<resource>
   <Endpoint xmlns="http://hl7.org/fhir">
      <meta>
         <profile value="http://highmed.org/fhir/StructureDefinition/endpoint"></profile>
         <tag>
            <system value="http://highmed.org/fhir/CodeSystem/read-access-tag"></system>
            <code value="ALL"></code>
         </tag>
      </meta>
      <identifier>
         <system value="http://highmed.org/sid/endpoint-identifier"></system>
         <value value="dsf.forschen-fuer-gesundheit.de"></value>
      </identifier>
      <status value="active"></status>
      <connectionType>
         <system value="http://terminology.hl7.org/CodeSystem/endpoint-connection-type"></system>
         <code value="hl7-fhir-rest"></code>
      </connectionType>
      <name value="FHIR Endpoint Forschungsdatenportal für Gesundheit (FDPG)" />
      <managingOrganization>
         <reference value="urn:uuid:c5bb849c-c7c9-4418-8840-7b34488774c6"></reference>
         <type value="Organization"></type>
      </managingOrganization>
      <payloadType>
         <coding>
            <system value="http://hl7.org/fhir/resource-types"></system>
            <code value="Task"></code>
         </coding>
      </payloadType>
      <payloadMimeType value="application/fhir+json"></payloadMimeType>
      <payloadMimeType value="application/fhir+xml"></payloadMimeType>
      <address value="https://dsf.forschen-fuer-gesundheit.de/fhir"></address>
   </Endpoint>
</resource>
<request>
   <method value="PUT" />
   <url value="Endpoint?identifier=http://highmed.org/sid/endpoint-identifier|dsf.forschen-fuer-gesundheit.de" />
</request>
</entry>

        <!-- Local Organization -->
<entry>
<fullUrl value="urn:uuid:cf62edc2-cc5d-43ed-ac0e-caf09f7326c3" />
<resource>
   <Organization xmlns="http://hl7.org/fhir">
      <meta>
         <tag>
            <system value="http://highmed.org/fhir/CodeSystem/read-access-tag" />
            <code value="ALL" />
         </tag>
      </meta>
      <extension url="http://highmed.org/fhir/StructureDefinition/extension-certificate-thumbprint">
         <valueString value="${org.highmed.dsf.fhir.server.organization.thumbprint}" />
      </extension>
      <identifier>
         <system value="http://highmed.org/sid/organization-identifier" />
         <value value="${org.highmed.dsf.fhir.server.organization.identifier.value}" />
      </identifier>
      <active value="true" />
      <name value="${org.highmed.dsf.fhir.server.organization.name}" />
      <endpoint>
         <reference value="urn:uuid:bdf2fb60-1f59-4585-a4ec-08148f8bc552" />
         <type value="Endpoint" />
      </endpoint>
   </Organization>
</resource>
<request>
   <method value="PUT" />
   <url value="Organization?identifier=http://highmed.org/sid/organization-identifier|${org.highmed.dsf.fhir.server.organization.identifier.value}" />
</request>
</entry>

        <!-- Local Organization Endpoint -->
<entry>
<fullUrl value="urn:uuid:bdf2fb60-1f59-4585-a4ec-08148f8bc552" />
<resource>
   <Endpoint xmlns="http://hl7.org/fhir">
      <meta>
         <profile value="http://highmed.org/fhir/StructureDefinition/endpoint" />
         <tag>
            <system value="http://highmed.org/fhir/CodeSystem/read-access-tag" />
            <code value="ALL" />
         </tag>
      </meta>
      <identifier>
         <system value="http://highmed.org/sid/endpoint-identifier" />
         <value value="${org.highmed.dsf.fhir.server.fqdn}" />
      </identifier>
      <status value="active" />
      <connectionType>
         <system value="http://terminology.hl7.org/CodeSystem/endpoint-connection-type" />
         <code value="hl7-fhir-rest" />
      </connectionType>
      <name value="NUM-CODEX Endpoint ${org.highmed.dsf.fhir.server.organization.name}" />
      <managingOrganization>
         <reference value="urn:uuid:cf62edc2-cc5d-43ed-ac0e-caf09f7326c3" />
         <type value="Organization" />
      </managingOrganization>
      <payloadType>
         <coding>
            <system value="http://hl7.org/fhir/resource-types" />
            <code value="Task" />
         </coding>
      </payloadType>
      <payloadMimeType value="application/fhir+json" />
      <payloadMimeType value="application/fhir+xml" />
      <address value="${org.highmed.dsf.fhir.server.base.url}" />
   </Endpoint>
</resource>
<request>
   <method value="PUT" />
   <url value="Endpoint?identifier=http://highmed.org/sid/endpoint-identifier|${org.highmed.dsf.fhir.server.fqdn}" />
</request>
</entry>

        <!-- Medizininformatik-Initiative -->
<entry>
<fullUrl value="urn:uuid:e0af5409-2d52-4b32-826a-52ade12bc267"/>
<resource>
   <Organization xmlns="http://hl7.org/fhir">
      <meta>
         <profile value="http://highmed.org/fhir/StructureDefinition/organization-parent"/>
         <tag>
            <system value="http://highmed.org/fhir/CodeSystem/read-access-tag"/>
            <code value="ALL"/>
         </tag>
      </meta>
      <identifier>
         <system value="http://highmed.org/sid/organization-identifier"/>
         <value value="medizininformatik-initiative.de"/>
      </identifier>
      <active value="true"/>
      <name value="Medizininformatik-Initiative"/>
   </Organization>
</resource>
<request>
   <method value="PUT"/>
   <url value="Organization?identifier=http://highmed.org/sid/organization-identifier|medizininformatik-initiative.de"/>
</request>
</entry>

        <!-- Medizininformatik-Initiative | Forschungsdatenportal für Gesundheit (FDPG) -->
<entry>
<fullUrl value="urn:uuid:6ff25757-4300-44b8-ab6e-c258762edf4c"/>
<resource>
   <OrganizationAffiliation xmlns="http://hl7.org/fhir">
      <meta>
         <profile value="http://highmed.org/fhir/StructureDefinition/organization-affiliation"/>
         <tag>
            <system value="http://highmed.org/fhir/CodeSystem/read-access-tag"/>
            <code value="ALL"/>
         </tag>
      </meta>
      <active value="true"/>
      <organization>
         <reference value="urn:uuid:e0af5409-2d52-4b32-826a-52ade12bc267"/>
         <type value="Organization"/>
      </organization>
      <participatingOrganization>
         <reference value="urn:uuid:c5bb849c-c7c9-4418-8840-7b34488774c6"/>
         <type value="Organization"/>
      </participatingOrganization>
      <code>
         <coding>
            <system value="http://highmed.org/fhir/CodeSystem/organization-type"/>
            <code value="HRP"/>
         </coding>
         <coding>
            <system value="http://highmed.org/fhir/CodeSystem/organization-role"/>
            <code value="HRP"/>
         </coding>
      </code>
      <endpoint>
         <reference value="urn:uuid:e6ead183-910c-446f-88c5-85c1f0f03250"/>
         <type value="Endpoint"/>
      </endpoint>
   </OrganizationAffiliation>
</resource>
<request>
   <method value="POST"/>
   <url value="OrganizationAffiliation"/>
   <ifNoneExist value="primary-organization:identifier=http://highmed.org/sid/organization-identifier|medizininformatik-initiative.de&amp;participating-organization:identifier=http://highmed.org/sid/organization-identifier|forschen-fuer-gesundheit.de"/>
</request>
</entry>

        <!-- Medizininformatik-Initiative | Local Organization -->
<entry>
<fullUrl value="urn:uuid:3ce22c55-efec-4558-b03a-6074a003bfcd"/>
<resource>
   <OrganizationAffiliation xmlns="http://hl7.org/fhir">
      <meta>
         <profile value="http://highmed.org/fhir/StructureDefinition/organization-affiliation"/>
         <tag>
            <system value="http://highmed.org/fhir/CodeSystem/read-access-tag"/>
            <code value="ALL"/>
         </tag>
      </meta>
      <active value="true"/>
      <organization>
         <reference value="urn:uuid:e0af5409-2d52-4b32-826a-52ade12bc267"/>
         <type value="Organization"/>
      </organization>
      <participatingOrganization>
         <reference value="urn:uuid:cf62edc2-cc5d-43ed-ac0e-caf09f7326c3"/>
         <type value="Organization"/>
      </participatingOrganization>
      <code>
         <coding>
            <system value="http://highmed.org/fhir/CodeSystem/organization-type"/>
            <code value="MeDIC"/>
         </coding>
         <coding>
            <system value="http://highmed.org/fhir/CodeSystem/organization-role"/>
            <code value="MeDIC"/>
         </coding>
      </code>
      <endpoint>
         <reference value="urn:uuid:bdf2fb60-1f59-4585-a4ec-08148f8bc552"/>
         <type value="Endpoint"/>
      </endpoint>
   </OrganizationAffiliation>
</resource>
<request>
   <method value="POST"/>
   <url value="OrganizationAffiliation"/>
   <ifNoneExist value="primary-organization:identifier=http://highmed.org/sid/organization-identifier|medizininformatik-initiative.de&amp;participating-organization:identifier=http://highmed.org/sid/organization-identifier|${org.highmed.dsf.fhir.server.organization.identifier.value}"/>
</request>
</entry>
```

## Step 2 - Install feasibility plugin

Take the
[feasibility DSF plugin](https://github.com/medizininformatik-initiative/feasibility-dsf-process/releases/download/v0.6.1/feasibility-dsf-process-0.6.1.jar) and mount it to your DSF BPE instance.

_Make sure to mount the plugin to `/opt/bpe/process/` within the container._

## Step 3 - Install Plugins

Take the
following JAR files and mount them to your DSF BPE instance.

* [official HAPI FHIR Client](https://repo1.maven.org/maven2/ca/uhn/hapi/fhir/hapi-fhir-client/5.1.0/hapi-fhir-client-5.1.0.jar)
* [Java rate-limiting library Bucket4J](https://repo1.maven.org/maven2/com/bucket4j/bucket4j-core/8.2.0/bucket4j-core-8.2.0.jar)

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

_Check out the
[official plugin documentation](https://github.com/medizininformatik-initiative/feasibility-dsf-process/tree/main/feasibility-dsf-process)
for more information on these settings and their default values._

### Connect to a FHIR server serving a self-signed certificate

_This only applies to setups that do **not** use the FLARE component!_

Connecting to a FHIR server serving a self-signed certificate requires an adjusted Java trust store. The store has to
contain the certificate chain for said self-signed certificate.

1. Create a Java trust store in `PKCS12` format containing the certificate chain. A tool for doing so can be found in this repository in [util/certs](https://github.com/medizininformatik-initiative/feasibility-deploy/tree/main/util/certs).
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
the [FLARE](https://github.com/rwth-imi/flare-query) component as a mediator. It will take care of translating
feasibility queries into a FHIR search format. This format allows to communicate with FHIR servers that do not support
CQL.

1. Consult
   the [official documentation](https://github.com/medizininformatik-initiative/feasibility-deploy/tree/main/feasibility-triangle)
   on how to configure the FLARE component.

2. Add the following environment variables to your DSF BPE instance to bind the feasibility process to your FLARE
   instance.

| Optional | Environment Variable                    | Value                                 |
|----------|-----------------------------------------|---------------------------------------|
|          | CLIENT_FLARE_WEBSERVICE_BASE_URL        | Base URL to the FLARE component.      |
| *        | CLIENT_FLARE_WEBSERVICE_CONNECT_TIMEOUT | Connection timeout in `ms`.           |
|          | EVALUATION_STRATEGY                     | `structured-query`                    |

## Step 5 - Share site information with central platform

Share the following information with the central platform using [this form](https://confluence.imi.med.fau.de/display/ABIDEMI/Feasibility+Setup+DSF+Client) (requires appropriate access rights in order to log in):
- SHA-512 fingerprint of your DSF certificate
- Identifier of your DSF organization
- Endpoint URL of your DSF FHIR installation

## Step 6 - Start / Restart DSF instance

Simply restart your DSF instance according to your infrastructure setup.

If you chose to connect to a FHIR server through FLARE you may need to start / restart this component as well.
