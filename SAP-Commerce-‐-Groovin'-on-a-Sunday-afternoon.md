# Groovy scripts for SAP Commerce

## Retrieve Client Secret for ExposedOAuthCredential
```
import de.hybris.platform.servicelayer.search.FlexibleSearchService;
import de.hybris.platform.apiregistryservices.model.ExposedOAuthCredentialModel;

fss = spring.getBean 'flexibleSearchService';
rs = fss.search("select {pk} from {ExposedOAuthCredential} where {id} = 'kyma-trial'"); 
rs.each{
    println 'client : ' + it.id + ' password : ' + it.password;
}

```