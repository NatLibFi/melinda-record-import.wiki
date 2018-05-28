System for importing record batches to [Melinda](https://www.kansalliskirjasto.fi/en/services/metadata-reserve-services/melinda).

## Micro services

The system is implemented as micro services. Each service also depends on shared code implemented as a [Javascript module](https://github.com/NatLibFi/melinda-record-import-commons).

### API

[API](https://github.com/NatLibFi/melinda-record-import-api) provides methods for uploading blobs, altering blob states and profile management.

### Controller

[Controller](https://github.com/NatLibFi/melinda-record-import-controller) dispatches **Transformer**- and **Importer**-containers for scalability.

### Transformer

[Transformer](https://github.com/NatLibFi/melinda-record-import-transformers) transforms blobs to records and publishes them in to the import queue.

### Importer

[Importer](https://github.com/NatLibFi/melinda-record-import-importers) fetches records from the import queue and imports them to Melinda.

## Import queue

AMQP queue for transformed records.

## Overview of the flow

![Overview of the flow"](images/architecture.png "Overview of the flow")
