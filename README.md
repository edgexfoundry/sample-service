# sample-service
[![Build Status](https://github.com/edgexfoundry/sample-service/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/edgexfoundry/sample-service/actions/workflows/build.yml) [![Code Coverage](https://codecov.io/gh/edgexfoundry/sample-service/branch/main/graph/badge.svg?token=QrtB3XMRUl)](https://codecov.io/gh/edgexfoundry/sample-service) [![Go Report Card](https://goreportcard.com/badge/github.com/edgexfoundry/sample-service)](https://goreportcard.com/report/github.com/edgexfoundry/sample-service) [![GitHub Latest Dev Tag)](https://img.shields.io/github/v/tag/edgexfoundry/sample-service?include_prereleases&sort=semver&label=latest-dev)](https://github.com/edgexfoundry/sample-service/tags) ![GitHub Latest Stable Tag)](https://img.shields.io/github/v/tag/edgexfoundry/sample-service?sort=semver&label=latest-stable) [![GitHub License](https://img.shields.io/github/license/edgexfoundry/sample-service)](https://choosealicense.com/licenses/apache-2.0/) ![GitHub go.mod Go version](https://img.shields.io/github/go-mod/go-version/edgexfoundry/sample-service) [![GitHub Pull Requests](https://img.shields.io/github/issues-pr-raw/edgexfoundry/sample-service)](https://github.com/edgexfoundry/sample-service/pulls) [![GitHub Contributors](https://img.shields.io/github/contributors/edgexfoundry/sample-service)](https://github.com/edgexfoundry/sample-service/contributors) [![GitHub Committers](https://img.shields.io/badge/team-committers-green)](https://github.com/orgs/edgexfoundry/teams/devops-core-team/members) [![GitHub Commit Activity](https://img.shields.io/github/commit-activity/m/edgexfoundry/sample-service)](https://github.com/edgexfoundry/sample-service/commits)


## Not for production use
Sample service is a basic hello-world application that is used by the EdgeX DevOps working group for build automation / validation of the CI and release workflows.

The base functionality is derived from the 'device-random' service. This is a working service that will generate a random int8 value when queried.

To start the sample-service with a minimal EdgeX 4.0 stack, run these commands from the root of this repository. `make docker` tags the image as `0.0.0-dev`, which the compose file uses, unless there is a `VERSION` file.
```
make docker
docker compose -f example/docker-compose.yml up -d
```

Confirm that `sample-service` is running:
```
docker compose -f example/docker-compose.yml ps
```

The service registers the device `sample-service01`. List its commands:
```
curl http://localhost:59882/api/v3/device/name/sample-service01
```

Read a random int8 value:
```
curl http://localhost:59882/api/v3/device/name/sample-service01/GenerateRandomValue_Int8
```

Set the range of the random values. The maximum itself is never returned:
```
curl -X PUT -H 'Content-Type: application/json' -d '{"Min_Int8":"10","Max_Int8":"20"}' \
  http://localhost:59882/api/v3/device/name/sample-service01/RandomRange_Int8
```

Stop the stack and delete its data:
```
docker compose -f example/docker-compose.yml down -v
```

Useful References:

[edgex-compose](https://github.com/edgexfoundry/edgex-compose)

[edgex-examples](https://github.com/edgexfoundry/edgex-examples)

[device-random](https://github.com/edgexfoundry/device-random)
