# Development notes for the OPAL converter component

## Architecture

![architecture](https://github.com/projekt-opal/converter/blob/master/doc/converter-architecture.png)

## Configuration

* The converter is configured by
  * Configuration variables in the .env file, see the [readme](https://github.com/projekt-opal/converter/blob/master/README.md) file
  * The [docker-compose.yml](https://github.com/projekt-opal/converter/blob/master/docker-compose.yml) file
  * Branches on the [converter-configuration](https://github.com/projekt-opal/converter-configuration) repository

## Reading data

* dataset-fetcher uses the variables starting with `CRAWLER_TRIPLESTORE_`
* dataset-file-fetcher uses the variable `DATASET_FOLDER`