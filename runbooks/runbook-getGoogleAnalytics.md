# Runbook 
## _getGoogleAnalytics_ ADF Pipeline

See [GA4 Ingestion Pipeline] for details of the data flow.

## Support Notes

### Common Failures

#### Get_gbqObjectDetail

* __Required parameter is missing: query__ 
    > Failure happened on 'Source' side. ErrorCode=UserErrorOdbcOperationFailed,  
    > 'Type=Microsoft.DataTransfer.Common.Shared.HybridDeliveryException,  
    > Message=ERROR [HY000] [Microsoft][BigQuery] (100)  
    > HTTP Error 400: required (Required parameter is missing: query).,  
    > Source=Microsoft.DataTransfer.Runtime.GenericOdbcConnectors,''  
    > Type=System.Data.Odbc.OdbcException,  
    > Message=ERROR [HY000] [Microsoft][BigQuery] (100)  
    > HTTP Error 400: required (Required parameter is missing: query).,  
    > Source=Microsoft ODBC Driver for Google BigQuery,'

    __Response Action__ 
    * Ignore - No new data exists at this time in Gooble Big Query

---

#### BatchToParquet 

* ___GOAWAY___ error from ___Google BigQuery___ driver
    > Failure happened on 'Source' side.  
    > ErrorCode=UserErrorOdbcOperationFailed,'Type=Microsoft.DataTransfer.Common.Shared.HybridDeliveryException,  
    > Message=ERROR [HY000] [Microsoft][BigQuery] (310)  
    > Storage API Error: Error: { code: UNAVAILABLE, message: GOAWAY received },  
    > Source=Microsoft.DataTransfer.ClientLibrary.Odbc.OdbcConnector,'' Type=System.Data.Odbc.OdbcException,Message=ERROR [HY000]  
    > [Microsoft][BigQuery] (310) Storage API Error:  
    > Error: { code: UNAVAILABLE, message: GOAWAY received },Source=Microsoft ODBC Driver for Google BigQuery,'

    __Response Action__ 
    * If pipeline fails, rerun pipeline without modification.  
        * This should be a transient error handled automaticaly by retry logic.

* ___Stream removed___ error from ___Google BigQuery___ driver
    > Failure happened on 'Source' side. ErrorCode=UserErrorOdbcOperationFailed,  
    > 'Type=Microsoft.DataTransfer.Common.Shared.HybridDeliveryException,  
    > Message=ERROR [HY000] [Microsoft][BigQuery] (310) Storage API Error:  
    > Error: { code: UNKNOWN, message: Stream removed },  
    > Source=Microsoft.DataTransfer.ClientLibrary.Odbc.OdbcConnector,''  
    > Type=System.Data.Odbc.OdbcException,  
    > Message=ERROR [HY000] [Microsoft][BigQuery] (310) Storage API Error:   
    > Error: { code: UNKNOWN, message: __Stream removed__ },  
    > Source=__Microsoft ODBC Driver for Google BigQuery__,'

    __Response Action__ 
    * Rerun pipeline without modification.

* __On Repeated Failure__ 
    * Modify _Loop Batches_ activity to run sequentially  
    * Rerun pipeline

> [!NOTE]  
> __Explanation__  
> Google limits the total row count which can be returned by a query
> (1M as of 2024-01)  
> This indicates that the limit was exceeded, either in a single query
> or multiple large queries running simultaneously

---

[GA4 Ingestion Pipeline]:https://github.com/willsql4food/LakehouseToolkit/wiki/GA4-ingestion-pipeline