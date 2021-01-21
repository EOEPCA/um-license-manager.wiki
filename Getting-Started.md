# Getting started ⚡️

* ▶️ [Getting Started (this page)](#license-manager-getting-started)
* ⏬ [Deploy and Configure the PEP](Deploy-And-Configure-the-License-Manager)
* ⏬ [Platform Resource Management](Platform-Resource-Management)
* ⏬ [Access Enforcement](Access-Enforcement)

# License Manager Preparation

## Container

The License Manager is packaged and delivered as a [Docker](https://docker.com) container.

You can either

👷‍♀️ [Build and deploy your own PEP Service](Deploy-And-Configure-the-License-Manager)

or

🚢 Use the [latest release version](https://github.com/EOEPCA/um-license-manager/releases) available on Docker Hub as [eoepca/um-license-manager:latest](https://hub.docker.com/r/eoepca/um-license-manager)

In this guide, we assume using a locally packaged License Manager so we will refer to `um-license-manager:latest` as the docker image. Please substitute with your image tag.

## Pre-Requirements

The License Manager can serve as a self-standing capabilities catalogue but, in order to intercept and enforce policy-based access control based on UMA the following endpoints need to be configured:

* OIDC and UMA Endpoints (exposed by a Login Service), enabling ticket generation and Policy Enforcement as well as Policy Decision

If you do not have these endpoints available, please follow the Login Service wiki to setup a dedicated instance.

> ⏭️ Next step: [Deploy and Configure the License Manager](Deploy-And-Configure-the-License-Manager)
