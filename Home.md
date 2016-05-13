## General workflow

* Create a `RequestFactory` with your authentication information (clientToken/ClientKey) and target URL
* Use the `RequestFactory` to create a request
* Populate the request with your required parameters
* Call the appropriate post/update/delete/patch method on your request

## RequestFactory

The constructor for the request factory has four mandatory parameters

* ClientId - your peloton ClientId. You can find this on MyAccount if you do not know it.
* ClientKey - used for authentication, this can also be found on MyAccount if you do not know it.
* ApplicationName - used for support requests, this should be the name of your application. You can pick your own value, it does not have to line up with any value stored by peloton.
* URI - the URI of the server you want to process your requests - e.g. sbapi.peloton-technologies.com, or the production url api.peloton-technologies.com.
* OPTIONAL LanguageCode - the language you would like responses in - defaults to english.


## Requests
All requests correspond with the ones found in the documentation at sbapi.peloton-technologies.com

```
GetFundsTransferRequest
GetFundsTransferNotificationsTokenRequest
GetFundsTransferNotificationsRequest
GetTransferRequest
GetBankAccountCreateRequest
GetBankAccountDeleteRequest
GetCreditCardCreateRequest
GetCreditCardUpdateRequest
GetCreditCardDeleteRequest
GetCreditCardTransactionRequest
GetStatementsRequest
```

### Example
```
var requestFactory = new RequestFactory(123456, "Password123", "wiki", new Uri("https://sbtest.peloton-technologies.com"));
var request = requestFactory.GetStatementsRequest();
request.AccountToken = "62251FB823CB4A228108F6480F82229C";
request.FromDate = new DateTime(2016, 01, 01);
request.ToDate = new DateTime(2016, 01, 31);

var result = request.PostAsync().Result; // Synchronous execution
```


