# ntn-accounts-salesforce-jde-sync-eapi

MuleSoft Experience API that receives Salesforce Account outbound messages (SOAP) and forwards each account to the accounts sync Process API (`ntn-accounts-sf-jde-sync-papi`), which syncs it to JD Edwards.

```
Salesforce outbound message (SOAP/XML)
        |
        v
ntn-accounts-salesforce-jde-sync-eapi  --JSON over HTTPS-->  accounts sync PAPI  -->  JD Edwards
        |
        +--> error alert email (Microsoft 365 / Graph)
```

## Requirements

| Component | Version |
|---|---|
| Mule runtime (EE) | 4.9.2 (minimum 4.9.0) |
| Java | 17 |
| Maven | 3.x, with access to the MuleSoft EE repositories |
| MUnit | 3.4.0 |

Connectors and modules are listed in [pom.xml](pom.xml).

## API

Base URL when running locally: `http://localhost:8081/api/v1`

| Method | Path | Description |
|---|---|---|
| `POST` | `/accounts` | Accepts a Salesforce outbound message and syncs each account in it |
| `GET` | `/accounts` | Routed to the same flow as `POST` |

The contract is in [ntn-accounts-salesforce-jde-sync-eapi.raml](src/main/resources/api/ntn-accounts-salesforce-jde-sync-eapi.raml). A sample request body is in [sfInput.xml](src/test/resources/sfInput.xml).

```powershell
curl.exe -X POST http://localhost:8081/api/v1/accounts -H "Content-Type: application/xml" --data-binary "@src/test/resources/sfInput.xml"
```

### Response

The API replies with a Salesforce acknowledgement:

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/">
  <soapenv:Body>
    <notificationsResponse xmlns="http://soap.sforce.com/2005/09/outbound">
      <Ack>true</Ack>
    </notificationsResponse>
  </soapenv:Body>
</soapenv:Envelope>
```

> **Note:** `Ack` is `true` even when the Process API call fails. Salesforce therefore does not resend the message. Failures are reported by email only.

## Processing

1. Extract every `Notification` from the SOAP envelope.
2. For each one, map the `sObject` fields to JSON ([jsonPapi.dwl](src/main/resources/dwl/jsonPapi.dwl)).
3. Send the JSON to the Process API (`POST /accounts`).
4. If that call fails, send an alert email and continue with the next notification.
5. Return the acknowledgement.

### Search type

`searchType` is derived from `NTN_Company_Name__c`, `Type` and `Status__c`:

| Company | Type | Status | searchType |
|---|---|---|---|
| NBCC | Customer | Active | `C` |
| NBCC | Customer | Not active | `CX` |
| NBCC | End User | Active | `EU` |
| NBCC | End User | Not active | `EUX` |
| Any other combination | | | `Invalid-Search-Type` |

## Configuration

Two runtime properties are required:

| Property | Description |
|---|---|
| `mule.env` | `local`, `dev`, `uat` or `prod` |
| `encrypt.key` | Key that decrypts the secure properties (Blowfish). Get it from the team; never commit it |

Property files are in [src/main/resources/properties](src/main/resources/properties):

- `common.yaml`: settings shared by all environments
- `<env>-properties.yaml`: HTTP listener, Process API host, alert recipients, Outlook settings
- `<env>-secure-properties.yaml`: encrypted Outlook client ID and secret, and SMTP credentials

Alert recipients are set in `smtp.to` (comma separated). Alerts are sent through the Outlook 365 connector from `outlook.user`.

The `local` profile expects a Process API at `0.0.0.0:8082`. The request configuration always uses HTTPS, so a local stub must serve HTTPS.

## Running locally

**Anypoint Studio**

1. Import the project as an existing Mule project.
2. In the run configuration, add these VM arguments:

   ```
   -M-Dmule.env=local -M-Dencrypt.key=<key>
   ```

3. Run the application.

**Build a deployable package**

```powershell
mvn clean package -DskipMunitTests
```

The application JAR is written to `target/`.

## Tests

The MUnit suite is in [ntn-account-update-test-suite.xml](src/test/munit/ntn-account-update-test-suite.xml).

```powershell
mvn clean test "-Dmule.env=local" "-Dencrypt.key=<key>"
```

An HTML coverage report is generated under `target/`.

## Project structure

```
src/main/mule/
  api.xml                  HTTP listener and APIkit router
  ntn-account-update.xml   Account sync flow and email alert sub-flow
  health.xml               Health check flows
  global.xml               Global configurations
src/main/resources/
  api/                     RAML specification and examples
  dwl/                     DataWeave scripts
  properties/              Environment properties
src/test/                  MUnit tests and test data
```

## Known limitations

- The health check flow (`get-health`) is not exposed: there is no `/health` resource in the RAML and no flow calls it. Its dependency check also points to a mock service (`postman-echo.com`).
- `api.xml` defines no APIkit error handler, so request errors such as an unknown path or method are not mapped to specific status codes.
