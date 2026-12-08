# customs-guarantee-account-frontend

## About
This public-facing microservice is part of CDS Financials. It is designed to work in tandem with the [customs-financials-api](https://github.com/hmrc/customs-financials-api) back-end service.

It provides functionality for traders to view and manage their guarantee account (view account details, view guarantee transactions, request guarantee securities for a date range, and download them as CSV files).

| Key                             | Value                                                                                                              | 
|---------------------------------|--------------------------------------------------------------------------------------------------------------------|
| Digital service                 | CDS Financials                                                                                                     |
| Local port                      | `9395`                                                                                                             |
| Base path                       | `/customs/guarantee-account`                                                                                       |
| Back-end                        | [customs-financials-api](https://github.com/hmrc/customs-financials-api) (port `9878`)                             |
| Acceptance tests                | [customs-guarantee-account-acceptance-tests](https://github.com/hmrc/customs-guarantee-account-acceptance-tests)   |
| Performance tests               | [customs-guarantee-account-performance-tests](https://github.com/hmrc/customs-guarantee-account-performance-tests) |
| Stubs used in Local and Staging | [customs-financials-hods-stub](https://github.com/hmrc/customs-financials-hods-stub)                                |

## How to Run This Service

### Prerequisites
Use [Service Manager](https://github.com/hmrc/customs-guarantee-account-frontend#service-manager-profiles) to start all the services that CDS Financials depends on:

```bash
sm2 --start CUSTOMS_FINANCIALS_ALL
```

### Running the Service Locally
To run this service from source (for example, to test your own changes), stop the instance started by Service Manager and run it with sbt:
```bash
sm2 --stop CUSTOMS_GUARANTEE_ACCOUNT_FRONTEND
sbt run
```

The service starts on port `9395`. To access it, [sign in through the auth login stub](https://github.com/hmrc/customs-guarantee-account-acceptance-tests#enrolment-required), and you will be redirected to http://localhost:9876/customs/payment-records. Select View account for the guarantee account to access this service at http://localhost:9395/customs/guarantee-account.

## How to Test This Service

### Local

#### Unit Tests
```bash
sbt test
```

#### Pre-Push Check
There is an sbt command alias called `runAllChecks` that runs all tests, examines their coverage and checks if all the files are properly formatted.
It is good practice to run it just before pushing to GitHub.

```bash
sbt runAllChecks
```

#### Acceptance Tests (Smoke and Regression)
The acceptance tests for this service are in [customs-guarantee-account-acceptance-tests](https://github.com/hmrc/customs-guarantee-account-acceptance-tests). For information about how to run them, and which environments they run against, see [README](https://github.com/hmrc/customs-guarantee-account-acceptance-tests#how-to-run-the-tests).

#### Performance Tests
The performance tests for this service are in [customs-guarantee-account-performance-tests](https://github.com/hmrc/customs-guarantee-account-performance-tests). For information about how to run them, and which environments they run against, see [README](https://github.com/hmrc/customs-guarantee-account-performance-tests#how-to-run-the-tests).

### Manual Testing in QA and Staging
After the successful [deployment pipeline](https://build.tax.service.gov.uk/job/BordersAndTradeLiveServices/job/CDSFinancials/job/customs-guarantee-account-frontend-pipeline/), manual testing is performed in the QA and/or Staging environments. For more details see [Manual Service Verification in QA and Staging](https://github.com/hmrc/customs-guarantee-account-acceptance-tests#manual-testing-in-qa-and-staging).

## Service Catalogue
- [customs-guarantee-account-frontend in the MDTP Catalogue](https://catalogue.tax.service.gov.uk/repositories/customs-guarantee-account-frontend)

## Jenkins Pipeline
- Front End Build and Deployment Pipeline
  -  [Build pipeline](https://build.tax.service.gov.uk/job/BordersAndTradeLiveServices/job/CDSFinancials/job/customs-guarantee-account-frontend/)
  -  [Deployment pipeline](https://build.tax.service.gov.uk/job/BordersAndTradeLiveServices/job/CDSFinancials/job/customs-guarantee-account-frontend-pipeline/)
- The acceptance test Jenkins jobs (smoke and regression) are listed in the [customs-guarantee-account-acceptance-tests README](https://github.com/hmrc/customs-guarantee-account-acceptance-tests#jenkins-builds).
- The performance test Jenkins jobs are listed in the [customs-guarantee-account-performance-tests README](https://github.com/hmrc/customs-guarantee-account-performance-tests#jenkins-builds).

## Service Manager Profiles
These profiles are defined in [service-manager-config](https://github.com/hmrc/service-manager-config).

| Profile                         | Use                                                                                                                       | Services started                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|---------------------------------|---------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `CUSTOMS_FINANCIALS_ALL`        | Running and developing this service locally                                                                               | See [service-manager-config](https://github.com/hmrc/service-manager-config/blob/main/profiles.json)                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `CUSTOMS_GUARANTEE_ACCOUNT_ATS` | Running the [acceptance tests](https://github.com/hmrc/customs-guarantee-account-acceptance-tests#how-to-run-the-tests)   | `CUSTOMS_FINANCIALS_FRONTEND`, `CUSTOMS_FINANCIALS_SECURE_MESSAGING_FRONTEND`, `SECURE_MESSAGE_FRONTEND`, `SECURE_MESSAGE`, `CUSTOMS_MANAGE_AUTHORITIES_FRONTEND`, `CUSTOMS_GUARANTEE_ACCOUNT_FRONTEND`, `CUSTOMS_FINANCIALS_API`, `AUTH`, `AUTH_LOGIN_STUB`, `AUTH_LOGIN_API`, `USER_DETAILS`, `FEEDBACK_FRONTEND`, `BAS_GATEWAY`, `BAS_GATEWAY_FRONTEND`, `BAS_PROXY`, `BAS_STUBS`, `BAS_STUB_FRONTEND`, `CUSTOMS_FINANCIALS_HODS_STUB`, `IDENTITY_VERIFICATION`, `DATASTREAM`, `CUSTOMS_DATA_STORE`, `CUSTOMS_FINANCIALS_SESSION_CACHE`, `TRACKING_CONSENT_FRONTEND` |

| Service                              | Port | Repository                                                                          |
|--------------------------------------|------|-------------------------------------------------------------------------------------|
| `CUSTOMS_GUARANTEE_ACCOUNT_FRONTEND` | 9395 | This service                                                                        |
| `CUSTOMS_FINANCIALS_API`             | 9878 | [customs-financials-api](https://github.com/hmrc/customs-financials-api)             |
| `CUSTOMS_FINANCIALS_HODS_STUB`       | 9753 | [customs-financials-hods-stub](https://github.com/hmrc/customs-financials-hods-stub) |

## Endpoints

All paths are relative to `/customs/guarantee-account` and need an [authenticated user with the HMRC-CUS-ORG enrolment](https://github.com/hmrc/customs-guarantee-account-acceptance-tests#enrolment-required).

| Method | Path                              | Purpose                                                                                  | Sample request (query / form body)                        | Response                                                                   |
|--------|-----------------------------------|------------------------------------------------------------------------------------------|-----------------------------------------------------------|----------------------------------------------------------------------------|
| GET    | `/`                               | Guarantee account details and open guarantees                                            | `?page=2`                                                 | `200`<br>Account not found: `404`<br>Error: `303` → `/account-unavailable` |
| GET    | `/transaction/:ref`               | Details of a single guarantee transaction                                                | `?page=1`                                                 | `200`                                                                      |
| GET    | `/download-csv`                   | Download open guarantees as a CSV file                                                   | `?page=1`                                                 | `200` with CSV attachment<br>Error: `303` → `/csv-download-error`          |
| GET    | `/request-guarantee-securities`   | Request guarantee securities for a date range                                            | –                                                         | `200`                                                                      |
| POST   | `/request-guarantee-securities`   | Submit the date range.                                      | `start.month=4&start.year=2025&end.month=3&end.year=2026` | `303` → `/requested-guarantee-securities`<br>Invalid dates: `400`          |
| GET    | `/requested-guarantee-securities` | Results of the requested date range                                                      | –                                                         | `200`<br>No date range requested: `303` → `/request-guarantee-securities`  |
| GET    | `/download-requested-csv`         | Download the requested guarantee securities as a CSV file                                | `?from=2025-04-01&to=2026-03-01`                          | `200` with CSV attachment<br>Invalid dates: `400`                          |
| GET    | `/transactions-unavailable`       | Shown when the guarantee transactions cannot be retrieved                                | –                                                         | `200`                                                                      |
| GET    | `/account-unavailable`            | Shown when the guarantee account cannot be retrieved                                     | –                                                         | `200`                                                                      |
| GET    | `/csv-download-error`             | Shown when the CSV file cannot be downloaded                                             | `?pageState=1`                                            | `200`                                                                      |
| GET    | `/verify-your-email`              | Asks the user to verify their email address.                 | –                                                         | `200`                                                                      |
| GET    | `/not-subscribed-for-cds`         | Shown when the user does not have the HMRC-CUS-ORG enrolment. *No authentication needed* | –                                                         | `200`                                                                      |
| GET    | `/language/:lang`                 | Switch language                                                                          | `english` or `cymraeg`                                    | `303`                                                                      |
| GET    | `/logout-survey`                  | Sign out and go to the feedback survey. *No authentication needed*                       | –                                                         | `303` → `bas-gateway` sign-out                                             |
| GET    | `/logout`                         | Sign out. *No authentication needed*                                                     | –                                                         | `303` → `bas-gateway` sign-out                                             |

## Developer Notes

### Feature Flags
This service uses feature flags to enable or disable some of its features. You can change or override them in config under the `features.<featureName>` key.

The list of feature flags and what they are responsible for:

`fixed-systemdate-for-tests = [true/false]` - When enabled, the service uses a fixed system date instead of the current date.

### Scalafmt
The code is formatted with [sbt-scalafmt](https://scalameta.org/scalafmt/docs/installation.html#sbt), using the rules in `.scalafmt.conf`.

Check that all project files are formatted as expected:

```bash
sbt scalafmtCheckAll scalafmtSbtCheck
```

Format `*.sbt` and `project/*.scala` files:

```bash
sbt scalafmtSbt
```

Format all project files:

```bash
sbt scalafmtAll
```

## License
This code is open source software licensed under the [Apache 2.0 License](http://www.apache.org/licenses/LICENSE-2.0.html).
