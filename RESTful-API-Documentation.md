### How to Get Approximate User Reputation in SO

#### Example:

`GET /StackOverflowRESTfulWebService/api/StackOverflow/getReputation/:userId/:date`  

By passing a valid `userId` and `date`, the following will be returned: 
*    user id
*    user's display name
*    estimated reputation 
*    time elapsed

#### Parameters

<table border="1">

<thead>

<tr>

<th>Name</th>

<th>Type</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>`userId`</td>

<td>`string`</td>

<td>The id associated with the user</td>

</tr>

<tr>

<td>`date`</td>

<td>`string`</td>

<td>Date to which reputation refers</td>

</tr>

</tbody>

</table>

#### Response

```
Status: 200 OK  
{  
   "id":"6",  
   "name":"wax eagle",  
   "reputation":"2702",  
   "time":"0 days, 0 hours, 0 minutes, 20 seconds"  
}
```