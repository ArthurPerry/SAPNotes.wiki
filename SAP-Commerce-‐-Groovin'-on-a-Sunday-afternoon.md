# Groovy scripts for SAP Commerce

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