# connect-payment-integration-template

This repository provides a [connect](https://docs.commercetools.com/connect) template for payment integration connector. This boilerplate code acts as a starting point for integration with external payment service provider.

## Template Features

- Typescript language supported.
- Uses Fastify as web server framework.
- Uses [commercetools SDK](https://docs.commercetools.com/sdk/js-sdk-getting-started) for the commercetools-specific communication.
- Uses [connect payment SDK](https://github.com/commercetools/connect-payments-sdk) to manage request context, sessions and JWT authentication.
- Includes local development utilities in npm commands to build, start, test, lint & prettify code.

## Prerequisite

#### 1. commercetools composable commerce API client

When the connector is deployed, Connect generates the API client the processor uses, with the scopes listed under `inheritAs.apiClient.scopes` in `connect.yaml`, and provides `CTP_PROJECT_KEY`, `CTP_CLIENT_ID`, `CTP_CLIENT_SECRET`, `CTP_SCOPE`, `CTP_AUTH_URL` and `CTP_API_URL` to it at runtime. You do not create that API client yourself.

The API client you use to create the deployment needs the `manage_api_clients` scope, otherwise Connect refuses the deployment with `403 access denied`. To run the processor locally, create an API client with the same scopes, see [Running Application](./processor/README.md#running-application).

#### 2. various URLs from commercetools composable commerce

Various URLs from commercetools platform are required to be configured so that the connect application can handle session and authentication process for endpoints.
Connect provides `CTP_API_URL` and `CTP_AUTH_URL` together with the generated API client. `CTP_SESSION_URL`, `CTP_CHECKOUT_URL`, `CTP_JWKS_URL` and `CTP_JWT_ISSUER` are part of the deployment configuration.

## Getting started

The template contains two modules :

- Enabler: Acts as a wrapper implementation in which frontend components from PSPs embedded. It gives control to checkout product on when and how to load the connector frontend based on business configuration. In cases connector is used directly and not through Checkout product, the connector library can be loaded directly on frontend than the PSP one.
- Processor : Acts as backend services which is middleware to 3rd party PSPs to be responsible for managing transactions with PSPs and updating payment entity in composable commerce. `connect-payment-sdk` will be offered to be used in connector to manage request context, sessions and other tools necessary to transact.

Regarding the development of processor module, please refer to the following documentations:

### Currencies

A special note regarding the usage of currencies and working with them. commercetools provides monetary values in cent amounts which adheres to the <https://en.wikipedia.org/wiki/ISO_4217> standard.

This means that for the currency `EUR` the minor units will be expressed with fraction digits of 2. I.e. a value of 1 euro and 50 cents will be expressed as `150`. Some currencies have 0 or even 4 fraction digits.

It's important to note that individual PSP could differ from this standard and/or require special attention when passing data between the connector and psp. So it's important to convert properly on the input and output layer when interacting with PSP.

commercetools provides the library [connect-payments-sdk](https://github.com/commercetools/connect-payments-sdk) which includes various utility function to help with these conversions.

- [Development of Processor](./processor/README.md)

#### 1. Develop your specific needs

To proceed payment operations via external PSPs, users need to extend this connector with the following task

- API communication: Implementation to communicate between this connector application and the external system using libraries provided by PSPs. Please remember that the payment requests might not be sent to PSPs successfully in a single attempt. It should have needed retry and recovery mechanism.

#### 2. Register as connector in commercetools Connect

Follow guidelines [here](https://docs.commercetools.com/connect/getting-started) to register the connector for public/private use.

## Deployment Configuration

In order to deploy your customized connector application on commercetools Connect, it needs to be published. For details, please refer to [documentation about commercetools Connect](https://docs.commercetools.com/connect/concepts)
In addition, in order to support connect, the tax integration connector template has a folder structure as listed below

```
├── enabler
│   ├── src
│   ├── test
│   └── package.json
├── processor
│   ├── src
│   ├── test
│   └── package.json
└── connect.yaml
```

Connect deployment configuration is specified in `connect.yaml` which is required information needed for publishing of the application. Following is the deployment configuration used by Enabler and Processor modules

```
deployAs:
  - name: enabler
    applicationType: assets
  - name: processor
    applicationType: service
    endpoint: /
    configuration:
      standardConfiguration:
        - key: CTP_SESSION_URL
          description: Session API URL
          required: true
          default: https://session.europe-west1.gcp.commercetools.com
        - key: CTP_CHECKOUT_URL
          description: Checkout API URL (example - https://checkout.europe-west1.gcp.commercetools.com).
          required: true
          default: https://checkout.europe-west1.gcp.commercetools.com
        - key: CTP_JWKS_URL
          description: JWKs url (example - https://mc-api.europe-west1.gcp.commercetools.com/.well-known/jwks.json)
          required: true
          default: https://mc-api.europe-west1.gcp.commercetools.com/.well-known/jwks.json
        - key: CTP_JWT_ISSUER
          description: JWT Issuer for jwt validation (example - https://mc-api.europe-west1.gcp.commercetools.com)
          required: true
          default: https://mc-api.europe-west1.gcp.commercetools.com
        - key: STORED_PAYMENT_METHODS_ENABLED
          description: If set to "true" then the stored payment methods feature is enabled. Default value is "false".
          required: false
        - key: STORED_PAYMENT_METHODS_PAYMENT_INTERFACE
          description: The payment method payment interface value used in the commerceotools payment methods. Default value is "psp-template".
          required: false
        - key: STORED_PAYMENT_METHODS_INTERFACE_ACCOUNT
          description: The payment method interface account value used in the commerceotools payment methods.
          required: false

# Connect generates the API client and provides CTP_PROJECT_KEY, CTP_CLIENT_ID, CTP_CLIENT_SECRET, CTP_SCOPE,
# CTP_AUTH_URL and CTP_API_URL at runtime. The deploying API client needs the manage_api_clients scope.
inheritAs:
  apiClient:
    scopes:
      - manage_payments
      - manage_orders
      - view_sessions
      - view_api_clients
      - introspect_oauth_tokens
      - manage_types
      - manage_payment_methods
      - manage_recurring_payment_jobs
```

Here you can see the details about various variables in configuration

- `CTP_PROJECT_KEY`, `CTP_CLIENT_ID`, `CTP_CLIENT_SECRET`, `CTP_SCOPE`, `CTP_AUTH_URL`, `CTP_API_URL`: provided by Connect at runtime through `inheritAs` in `connect.yaml`. They describe the commercetools project and the API client that Connect generates for the processor, so they are not part of the deployment configuration.
- `CTP_SESSION_URL`: The URL for session creation in commercetools platform. Connectors relies on the session created to be able to share information between enabler and processor. The default value is `https://session.europe-west1.gcp.commercetools.com`.
- `CTP_JWKS_URL`: The URL which provides JSON Web Key Set. Default value is `https://mc-api.europe-west1.gcp.commercetools.com/.well-known/jwks.json`
- `CTP_JWT_ISSUER`: The issuer inside JSON Web Token which is required in JWT validation process. Default value is `https://mc-api.europe-west1.gcp.commercetools.com`
- `STORED_PAYMENT_METHODS_ENABLED`: Indicates if the stored payment methods feature is enabled or not. Must be a string value of "true" or "false". Default it's "false".
- `STORED_PAYMENT_METHODS_PAYMENT_INTERFACE`: A string value which is used to set the corresponding "paymentInterface" value on the CT payment-methods. If this value gets changed then previously created payment-methods won't be retrieved and would need to be manually migrated over.
- `STORED_PAYMENT_METHODS_INTERFACE_ACCOUNT`: A string value which is used to set the corresponding "interfaceAccount" value on the CT payment-methods. If this value gets changed then previously created payment-methods won't be retrieved and would need to be manually migrated over.

## Feature

### stored payment methods

The feature stored payment methods allows the payment details to be tokenised to the next time the customers goes through Checkout they won't have to re-enter the payment details.

Currently supported payment-methods for storing:

- `card`

#### Setting up stored payment methods

1. update the env configuration
   1. set `STORED_PAYMENT_METHODS_ENABLED` to `true`. By default it is not enabled.
   2. set `STORED_PAYMENT_METHODS_PAYMENT_INTERFACE` to any string value.
   3. optionally set `STORED_PAYMENT_METHODS_INTERFACE_ACCOUNT` to any string value.
2. the API client that Connect generates already has the `manage_payment_methods` and `manage_recurring_payment_jobs` scopes. When running locally, make sure your API client has them too, otherwise the health check fails while the feature is enabled.
3. ensure that before Checkout is instantiated the `cart.customerId` is set to the correct customer.

#### CT payment-methods and tokens

When a payment method is tokenized for the first time the psp template connector will create a new CT payment-method. The payment-method is attached to the `cart.customerId` as well as the `paymentInterface` and `interfaceAccount` are set based on the previously configured env values.

The next time the same customer goes through Checkout (either using drop-ins or web-components) they will see the stored payment method as a option to pay with.

If the cart being checked out is a recurring cart (has line items or custom line items with `recurrenceInfo` set), the connector also links the payment method involved - freshly tokenized or an already-stored one - to the payment via a commercetools recurring payment job, so commercetools Checkout can charge it for the cart's future occurrences.

### Server-to-server recurring payments

Once a payment method has been tokenized (see [stored payment methods](#stored-payment-methods) above), a backend system - for example the system responsible for commercetools recurring orders - can charge that stored payment method directly, server-to-server. This is a different flow from the client-to-server flows described above: there is no shopper session and no redirect involved, since the shopper is not present when the charge happens.

#### Endpoint

`POST /operations/transactions`

For the full request/response contract, see [Create transaction](./processor/README.md#create-transaction) in the processor documentation.

#### Requirements

- The stored payment methods feature must be enabled (see [Setting up stored payment methods](#setting-up-stored-payment-methods)) - a token to charge must already exist.
- The caller must present an OAuth2 token with the `manage_project` and `manage_checkout_transactions` scopes.

## Development

In order to get started developing this connector certain configuration are necessary, most of which involve updating environment variables in both services (enabler, processor).

#### Configuration steps

#### 1. Environment Variable Setup

Navigate to each service directory and duplicate the .env.template file, renaming the copy to .env. Populate the newly created .env file with the appropriate values.

```bash
cp .env.template .env
```

#### 2. Spin Up Components via Docker Compose

With the help of docker compose, you are able to spin up all necessary components required for developing the connector by running the following command from the root directory;

```bash
docker compose up
```

This command would start 3 required services, necessary for development

1. JWT Server
2. Enabler
3. Processor

## Included components

This project includes sample code for four types of payment methods:

- Card
- Invoice
- Purchase Order
- Custom Test Method

All of them contain example code only and should not be used in production, but rather as a guide for developing your own payment methods. Some of them, such as "card," "invoice," or "purchase-order," are standard types supported by Checkout. This means that their name, logo, and default description will automatically appear in the checkout component and can later be customized in the Merchant Center.

The "customtestmethod" is not a standard type, and to be used, it requires this information to be configured in the Merchant Center.
