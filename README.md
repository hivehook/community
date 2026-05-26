# Hivehook

Webhook infrastructure for modern teams. Inbound and outbound, 37 providers built-in.

This repo is the public hub for the Hivehook project: roadmap, issues, contributing, security policy, and pointers to everything else. The product itself is at [hivehook.com](https://hivehook.com).

## What is Hivehook

A managed webhook gateway. You point your providers (Stripe, GitHub, Twilio, and 34 others) at us, and we verify signatures, deduplicate, queue, retry, and reliably forward to your internal services. The outbound side lets you sign and ship your own webhooks to your customers' endpoints with the same reliability machinery.

- **Hosted**: [hivehook.com](https://hivehook.com), sign in and ship in minutes.
- **Pricing**: [hivehook.com/pricing](https://hivehook.com/pricing).
- **Docs**: [hivehook.com/docs](https://hivehook.com/docs).
- **Enterprise self-host**: [hivehook.com/enterprise](https://hivehook.com/enterprise) for on-prem or VPC deployments.

## Official client libraries

All MIT-licensed, all maintained against the same GraphQL API.

| Language | Repo | Package |
|----------|------|---------|
| TypeScript / JavaScript | [hivehook/sdk-typescript](https://github.com/hivehook/sdk-typescript) | `@hivehook/sdk` on npm |
| Python | [hivehook/sdk-python](https://github.com/hivehook/sdk-python) | `hivehook-sdk` on PyPI |
| Go | [hivehook/sdk-go](https://github.com/hivehook/sdk-go) | `github.com/hivehook/sdk-go` |
| Ruby | [hivehook/sdk-ruby](https://github.com/hivehook/sdk-ruby) | `hivehook` on RubyGems |
| PHP | [hivehook/sdk-php](https://github.com/hivehook/sdk-php) | `hivehook/sdk` on Packagist |
| Rust | [hivehook/sdk-rust](https://github.com/hivehook/sdk-rust) | `hivehook` on crates.io |
| .NET | [hivehook/sdk-dotnet](https://github.com/hivehook/sdk-dotnet) | `Hivehook.Sdk` on NuGet |
| Java | [hivehook/sdk-java](https://github.com/hivehook/sdk-java) | `com.hivehook:sdk` on Maven Central |
| Kotlin | [hivehook/sdk-kotlin](https://github.com/hivehook/sdk-kotlin) | `com.hivehook:sdk-kotlin` on Maven Central |

Plus the [Terraform provider](https://github.com/hivehook/terraform-provider-hivehook) for managing sources, destinations, subscriptions, and endpoints as code.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). The server is closed source, but the SDKs, the provider, and this hub repo welcome PRs.

## Security

Found a vulnerability? See [SECURITY.md](SECURITY.md). Do not file a public issue.

## Stay in touch

- Product updates: [hivehook.com/changelog](https://hivehook.com/changelog)
- Status: monitor on [Better Stack](https://uptime.betterstack.com) (we'll publish a status page once we have one)
- Questions: [hello@hivehook.com](mailto:hello@hivehook.com)
