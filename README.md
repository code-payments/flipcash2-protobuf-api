# Flipcash Protobuf API

[![Release](https://img.shields.io/github/v/release/code-payments/flipcash2-protobuf-api.svg)](https://github.com/code-payments/flipcash2-protobuf-api/releases/latest)
[![GitHub License](https://img.shields.io/badge/license-MIT-lightgrey.svg?style=flat)](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/LICENSE.md)

The APIs and models for communication between Flipcash clients and server.

## Services

- [Account](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/account/v1/account_service.proto)
- [Activity Feed](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/activity/v1/activity_feed_service.proto)
- [Bank (Plaid)](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/bank/plaid/v1/bank_service.proto)
- [Blob Storage](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/blob/v1/blob_storage_service.proto)
- [Blocklist](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/blob/v1/blocklist_service.proto)
- [Chat](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/chat/v1/chat_service.proto)
- [Community](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/community/v1/community_service.proto)
- [Contact List](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/contact/v1/contact_list_service.proto)
- [Email Verification](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/email/v1/email_verification_service.proto)
- [Event Streaming](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/event/v1/event_streaming_service.proto)
- [IAP](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/iap/v1/iap_service.proto)
- [KYC (Coinbase)](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/kyc/coinbase/v1/kyc_service.proto)
- [Messaging](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/messaging/v1/messaging_service.proto)
- [Moderation](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/moderation/v1/moderation_service.proto)
- [Offramp (Coinbase)](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/offramp/coinbase/v1/offramp_service.proto)
- [Payment Request](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/paymentrequest/v1/paymentrequest_service.proto)
- [Phone Verification](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/phone/v1/phone_verification_service.proto)
- [Poll](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/poll/v1/poll_service.proto)
- [Profile](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/profile/v1/profile_service.proto)
- [Push](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/push/v1/push_service.proto)
- [Reporting](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/reporting/v1/reporting_service.proto)
- [Resolver](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/resolver/v1/resolver_service.proto)
- [Settings](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/settings/v1/settings_service.proto)
- [Third Party](https://github.com/code-payments/flipcash2-protobuf-api/blob/main/proto/thirdparty/v1/third_party_service.proto)

## Code Generation

Generated code can be found under the `generated/` directory. The following languages are directly supported:
- Go
- TypeScript/JavaScript (via [Protobuf-ES](https://github.com/bufbuild/protobuf-es))

To generate all code, run:

```bash
make
```

Or to generate a specific language, run:

```bash
make {go, protobuf-es}
```
