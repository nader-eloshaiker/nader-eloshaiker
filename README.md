# Nader Eloshaiker

Lead frontend engineer in Melbourne. I also build plugins for OpenMediaVault, the open source network storage system for homes and small businesses, and find and patch security vulnerabilities in it.

## WheelHub
[WheelHub](https://wheelhub.io) is a rail startup I founded, now in open beta. It's a multi-tenant SaaS on AWS that tracks train wheel wear: it places each gauge reading on its wheel, shows which wheels are closest to their limits, and forecasts lathe work. We're a small team in Australia, building it with train maintainers.

- **Frontend:** React, TypeScript, Vite, TanStack Router and Query, Tailwind CSS, shadcn/ui and Storybook, in English and German
- **Backend:** serverless Go on AWS Lambda, with DynamoDB, S3, SQS, Cognito and CloudFront
- **Contract first:** one OpenAPI contract generates the TypeScript client, the API mocks and the Go server code
- **Infrastructure as code:** AWS is defined in Terraform, with the plan shown on each pull request
- **Architecture:** domain-driven services, event-driven processing of measurements, and written decision records
- **Quality:** Vitest and Go tests, security scans and automated releases in GitHub Actions, plus Playwright tests against the full local stack

## OpenMediaVault plugins
- [QNAP](https://github.com/nader-eloshaiker/openmediavault-qnap): fan control, LEDs and buttons after replacing QTS
- [NVIDIA GPU](https://github.com/nader-eloshaiker/openmediavault-nvidiamanagement): GPU monitoring, driver checks and alerts
- [Spindown](https://github.com/nader-eloshaiker/openmediavault-spindown): puts idle disks to sleep when they won't do it themselves
- [Standby system disk](https://github.com/nader-eloshaiker/openmediavault-standbysystemdisk): keeps a bootable copy of the system disk
- [Atrium UI](https://github.com/nader-eloshaiker/openmediavault-atrium-ui): a new web interface (in development)

## Also
- [Boot Bridge](https://github.com/nader-eloshaiker/boot-bridge): boots Linux from QNAP SATA disks the firmware can't read
- [Screen Geometry](https://github.com/nader-eloshaiker/screen-geometry-app): compares screen sizes

## Security work on OpenMediaVault
Credited in [about 30 security and hardening commits](https://github.com/search?q=repo%3Aopenmediavault%2Fopenmediavault+Eloshaiker&type=commits), as patch author or reporter.

Approved for Anthropic's [Cyber Verification Program](https://support.claude.com/en/articles/14604842-cyber-verification-program) (Defense Access). My first review under it led to 17 of these fixes.

Highlights:

- [Email 2FA could be switched on or off without mailbox access](https://github.com/openmediavault/openmediavault/commit/27161c42f4943b5fc5037d4f1c45f090b5881672) (co-authored)
- [A user could take over another user's home directory by creating it first](https://github.com/openmediavault/openmediavault/commit/5d37452502aa8ba58eefddd56460f69216f2c22f) (patch)
- [Any logged-in user could change the Kubernetes plugin's settings](https://github.com/openmediavault/openmediavault/commit/cf23e81709ca8436a47576b2ab0dc600170274c2) (patch)
- [A crafted link could trigger any admin action in a logged-in admin's session](https://github.com/openmediavault/openmediavault/commit/7d8ca678650dc8131682972758a7fecbea332dd2) (reported)
- [Accounts with no password set could log in over SMB](https://github.com/openmediavault/openmediavault/commit/ac4b94c3105e7e898dcb11e5fc41de0e7f7143d7) (reported)

Thanked by name in the [OpenMediaVault 8.9.4 release notes](https://www.openmediavault.org/blog/2026/12/new-update-available-6b62c1a7/).

## Merged into OpenMediaVault
- [Stop dashboard widgets waking sleeping disks](https://github.com/openmediavault/openmediavault/pull/2373)
- [Modernised dashboard charts](https://github.com/openmediavault/openmediavault/pull/2294)

[LinkedIn](https://www.linkedin.com/in/nadereloshaiker)
