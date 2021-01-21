In order to initialize a local License Manager instance, it will be necessary to:
* Pre-configure the License Manager
* Build the License Manager Docker Image
* Run the License Manager Docker Image

## Configuration

The License Manager gets all its configuration from the file located under `config/config.json`.

## Usage & functionality

For simplicity, docker is the best approach to run. Using Docker-Compose it is possible to both build and run the Login Service with the other needed components.

```sh
docker-compose up
```

## Deployment using Helm Charts

### Pre-requisites

Installed Helm v2 ([Official installation guide](https://v2.helm.sh/docs/using_helm/))

Installed Minikube (Can be achieved by following the instructions in the main [EOEPCA Repository](https://github.com/EOEPCA/eoepca))

### Configuration

The global values used in the definition of the charts can be modified in the [values.yaml](https://github.com/EOEPCA/um-license-manager/blob/develop/charts/license-manager/values.yaml) of the chart definition.

### Installation

In order to deploy this repository with Helm Charts is needed to navigate to the ```/charts``` path within the repo.
Run the following command specifying the name of the release:

```sudo helm install --name myRelease ./license-manager/```