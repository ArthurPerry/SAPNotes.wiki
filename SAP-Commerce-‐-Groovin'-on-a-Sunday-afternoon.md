# Groovy scripts for SAP Commerce

[SAP Help Portal](https://help.sap.com/docs/SAP_COMMERCE_CLOUD_PUBLIC_CLOUD/d97b2ab46fde43a78640036ebf68e106/146b253dc86a431aae4594e873785e56.html)

## Retrieve Client Secret for ExposedOAuthCredential
```
import de.hybris.platform.servicelayer.search.FlexibleSearchService;
import de.hybris.platform.apiregistryservices.model.ExposedOAuthCredentialModel;
import de.hybris.platform.servicelayer.search.SearchResult;

FlexibleSearchService fss = spring.getBean 'flexibleSearchService';
SearchResult<ExposedOAuthCredentialModel> rs = fss.search("select {pk} from {ExposedOAuthCredential} where {id} = 'kyma-trial'"); 
println 'Result count: ' + rs.count
rs.result.each {
    println 'client : ' + it.id + ' password : ' + it.password;

}
return "Groovy Rocks!"

```