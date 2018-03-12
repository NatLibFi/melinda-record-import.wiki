# Blob upload
1. **POST /blobs**
1. Authentication is done against external service
1. Authorization is done comparing user groups returned from the authentication service against groups in the import profile. Authorization succeeds iff the user belongs to any groups specified in the profile.
1. The blob is written to db and is made available at /blobs/{id}/content. Metadata is available at /blobs/{id}. The state is set to *PENDING_TRANSFORMATION*
# Transformation
1. Transformer polls for blobs: **GET /blobs/?state=PENDING_TRANSFORMATION**, retrieves first available blob: *GET /blobs/{id}* and calls **POST /profiles/{id}** with **op=transformationStarted**
1. Transformer retrieves profile specified in blob metadata: **GET /profiles/{id}** and starts transformation according to profile
1. If the transformation fails call **POST /blobs/{id}** with **op=transformationFailed**
1. If the transformation succeeds
    1. Validate the transformed records with [marc-record-validate](https://github.com/NatLibFi/marc-record-validators-melinda) according to profile.
    1. Call **POST /blobs/{id}** with **op=transformationDone** and publish the generated records in to the import queue. Set **validate.messages** to the **failedRecords** property for those records which had **failed** set to true in the validation result
# Import
1. Importer polls for records in queue
1. After fetching record the blob state is checked: **GET /blobs/{id}**. If state is *ABORTED** the record is discarded
1. Importer retrieves profile specified in blob metadata: **GET /profiles/{id}** and starts import according to profile
1. **POST /blobs/{id}** with **op=recordProcessed**
