# Development notes for the OPAL converter component

## Architecture

![architecture](https://github.com/projekt-opal/converter/blob/master/doc/converter-architecture.png)

The configuration of used queues (bindings) can be found in [converter-configuration](https://github.com/projekt-opal/converter-configuration).

## Configuration

* The converter is configured by
  * Configuration variables in the .env file, see the [readme](https://github.com/projekt-opal/converter/blob/master/README.md) file
  * The [docker-compose.yml](https://github.com/projekt-opal/converter/blob/master/docker-compose.yml) file
  * Branches on the [converter-configuration](https://github.com/projekt-opal/converter-configuration) repository

## Starting locally

* If you also run the [opaldata](https://github.com/projekt-opal/opaldata) component locally, both components want to use the **Elasticsearch port 9200**. To handle this, change that port in docker-compose.yml.
* Comments on the configuration can be found in [Issue 12](https://github.com/projekt-opal/converter/issues/12#issuecomment-648720629).

## Reading data

* dataset-fetcher uses the variables starting with `CRAWLER_TRIPLESTORE_`
* dataset-file-fetcher uses the variable `DATASET_FOLDER`