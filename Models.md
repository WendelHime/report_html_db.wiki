This section pretends to define Report_HTML_DB::Models packages

# Report_HTML_DB::Models::Services
A service application can't have errors when running application, so you have to "try catch" every request from actions using the models that you want, so, every request, can return two possible responses:
* BaseResponse
* PagedResponse 

## Report_HTML_DB::Models::Services::BaseResponse
This class represents a simple response from Services application, that is, if you're returning a simple object, use this class, if you want a paginated response see [Report_HTML_DB::Models::Services::PageResponse](#PageResponse). <br />
### Properties:
 - status_code: String - a status from response
 - message: String - message from response
 - elapsed_ms: String - time in miliseconds from request
 - response: String - a object response

### Methods:
### setResponse($self, $response)
Method used to set response<br />
Returns response from Report_HTML_DB::Models::Services::BaseResponse object instance

### getResponse($self)
Method used to get response<br />
Returns response from Report_HTML_DB::Models::Services::BaseResponse object instance

### setStatusCode($self, $status_code)
Method used to set status code<br />
Returns status code from Report_HTML_DB::Models::Services::BaseResponse object instance

### getStatusCode($self)
Method used to get status code<br />
Returns status code from Report_HTML_DB::Models::Services::BaseResponse object instance

### setMessage($self, $message)
Method used to set message<br />
Returns message from Report_HTML_DB::Models::Services::BaseResponse object instance

### getMessage($self)
Method used to get message<br />
Returns message from Report_HTML_DB::Models::Services::BaseResponse object instance

### setElapsedMs($self, $elapsed_ms)
Method used to set elapsed miliseconds from request<br />
Returns elapsed time in ms from Report_HTML_DB::Models::Services::BaseResponse object instance

### getElapsedMs($self)
Method used to get elapsed time from request in miliseconds<br />
Returns elapsed time in ms from Report_HTML_DB::Models::Services::BaseResponse object instance