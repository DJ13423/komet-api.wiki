# Common Error Codes

`401 Unauthorized`: You did not provide the `token` header or your token is invalid.

`402 Forbidden`: You are trying to access a resource that your token doesn't have permission to read/write to.

`404 Not Found`: You are trying to read from a resource that doesn't exist.

`409 Conflict`: There is a conflict with the data you are sending to the server and the current data on the server. This can happen when you try to make a post request to create a resource that already exists.

***

Error code: 401
This error code is related to authorization credentials. It will usually appear when the user does not have authorization to enter the page. Luckily, this is something that can be tackled by the user in a few easy steps – sometimes it’s just the cache that needs to be cleared from a browser, and then a trusty old refresh of the chosen page.

***

Error code: 403
A 403 error code is another code that relates to permission. This message will usually appear with the above error code when a user has signed in but does not have permission to access the requested page. 

***

Error code: 404
The most famous and well-known error code of them all – the 404. This is a response from the server informing the user that it cannot find the page they are looking for. It’s an indicator of the page not working properly and needs to be fixed. For a website owner, the silver lining to this page is that it’s a great opportunity to make the message into something fun and engaging that could potentially go viral!

***

Error code: 408
Unlike the other error codes, this is a time-out code that the user might have caused by stopping the request before the server has retrieved the information. It can also be an indicator of a slow-running server so it’s best to monitor the server if this message appears. 

***

Error code: 500
Like the 404 error code for customers, 500 is the most common error code internally for those monitoring server issues. It usually indicates an issue with the user request not being able to communicate with the server which results in an error 500 message appearing.  

***

Error code: 502
This error message indicates something more serious with the server connection. It’s a connectivity issue as the server the user is requesting the information from is not connected and indicates a Bad Gateway problem. A solution to this would be to use a [server monitoring](https://statuscake.com/features/server) tool that can alert you when the server goes down.

***

Error code: 503
If your website is currently offline the users trying to access the server will get this error code. Usually, this occurs when there is planned maintenance work or unplanned downtime on the server. 

***

Error code: 504
The timeout error occurs when the server is taking longer than the required period for a response. This error message is generated in this case and it could be an indicator that there is an issue with the server or simply a one-off issue that caused the response time to take longer than usual.

***

Error code: 409 Conflict
The request could not be completed due to a conflict with the current state of the resource. This code is only allowed in situations where it is expected that the user might be able to resolve the conflict and resubmit the request. The response body SHOULD include enough information for the user to recognize the source of the conflict. Ideally, the response entity would include enough information for the user or user agent to fix the problem; however, that might not be possible and is not required.

Conflicts are most likely to occur in response to a PUT request. For example, if versioning were being used and the entity being PUT included changes to a resource which conflict with those made by an earlier (third-party) request, the server might use the 409 response to indicate that it can't complete the request. In this case, the response entity would likely contain a list of the differences between the two versions in a format defined by the response Content-Type.