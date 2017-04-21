## DISCLAIMER

The extracted reputation is only an estimate (with a ~10% error). The following rules are not considered:

*   _Suggested edit is accepted:_ +2 (up to +1000 total per user)
*   _Bounty awarded to your answer:_ + full bounty amount
*   _One of your answers is awarded a bounty automatically:_ + half of the bounty amount (see more details about how bounties work)
*   _Example you contributed to is voted up:_ +5
*   _Proposed change is approved:_ +2
*   _First time an answer that cites documentation you contributed to is upvoted:_ +5
*   _You place a bounty on a question:_ - full bounty amount
*   _One of your posts receives 6 spam or offensive flags:_ -100

### Get Reputation

`GET /StackOverflowRESTfulWebService/api/StackOverflow/getReputation/:userId/:date`  
After entering `userId` and `date` , there will be returned the following results: user id, user's display name, estimated reputation, time elapsed.

### Parameters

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

### Response

```
Status: 200 OK  
{  
   "id":"6",  
   "name":"wax eagle",  
   "reputation":"2702",  
   "time":"0 days, 0 hours, 0 minutes, 20 seconds"  
}
```