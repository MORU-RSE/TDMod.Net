---
entry_type: post
title: Migrating Shiny applications from shinyapps.io to Posit Connect Cloud
date: 2026-12-08
draft: false
author: Tanaphum Wichaita
summary: As shinyapps.io is being phased out, we have migrated our Shiny
  applications to Posit Connect Cloud. Find out how to access your favourite
  applications using their new URLs and learn about the current migration
  status.
tags:
  - Web
  - Shiny
  - Shinyapps
  - posit
cover:
  image: shinyapps-io-to-posit-connect-cloud-20261208-093336-cki4fl.webp
  alt: Shiny_to_posit
  caption: Migrating Shiny applications from shinyapps.io to Posit Connect Cloud
---
## Moving from shinyapps.io to Posit Connect Cloud

As Posit is gradually phasing out **shinyapps.io** in favour of **Posit Connect Cloud**, we have migrated our Shiny applications to the new platform using Posit's official migration tool.

Applications previously hosted under `moru.shinyapps.io` are now available on Posit Connect Cloud under the `maemod-moru` account.

## How to Access Your Applications

Following the migration, application URLs have changed to the following format.

**Previous URL**

`https://moru.shinyapps.io/{app-name}/`

**New URL**

`https://maemod-moru-{app-name}.share.connect.posit.cloud/`

### Example

For the **ABIapp** application:

- **Previous URL:** [https://moru.shinyapps.io/ABIapp/](https://moru.shinyapps.io/ABIapp/)
- **New URL:** [https://maemod-moru-abiapp.share.connect.posit.cloud/](https://maemod-moru-abiapp.share.connect.posit.cloud/)

If you have previously used an application hosted on `moru.shinyapps.io`, you can try accessing it on the new platform by replacing `{app-name}` with the original application name in lowercase.

We recommend updating your bookmarks and any shared links to the new URLs.

## Migration Status and Known Issues

During the migration process, we encountered several technical issues, particularly with older applications that relied on outdated versions of R, deprecated packages, or incompatible package dependencies.

We have resolved most of these issues, and **nearly all applications are now operational on Posit Connect Cloud**.

However, some applications rely on external services that require authentication tokens. In cases where these tokens have expired, the respective application owners will need to renew or replace them to restore full functionality.

