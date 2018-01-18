### Friend Requests II: Who Has the Most Friends
In social network like Facebook or Twitter, people send friend requests and accept others' requests as well.

Table request_accepted holds the data of friend acceptance, while requester_id and accepter_id both are the id of a person.

| requester_id | accepter_id | accept_date|
|--------------|-------------|------------|
| 1            | 2           | 2016_06-03 |
| 1            | 3           | 2016-06-08 |
| 2            | 3           | 2016-06-08 |
| 3            | 4           | 2016-06-09 |

Write a query to find the the people who has most friends and the most friends number. For the sample data above, the result is:

| id | num |
|----|-----|
| 3  | 3   |

**Follow-up:**
In the real world, multiple people could have the same most number of friends, can you find all these people in this case?

```SQL
select user_id as id, count(*) as num
from
(
    select requester_id as user_id, accepter_id as friend_id
    from request_accepted
    union
    select accepter_id as user_id, requester_id as friend_id
    from request_accepted
) as t
group by id
order by num desc
limit 1;
```
In social network like Facebook or Twitter, people send friend requests and accept others’ requests as well. Now given two tables as below:

Table: friend_request

| sender_id | send_to_id |request_date|
|-----------|------------|------------|
| 1         | 2          | 2016_06-01 |
| 1         | 3          | 2016_06-01 |
| 1         | 4          | 2016_06-01 |
| 2         | 3          | 2016_06-02 |
| 3         | 4          | 2016-06-09 |
Table: request_accepted

| requester_id | accepter_id |accept_date |
|--------------|-------------|------------|
| 1            | 2           | 2016_06-03 |
| 1            | 3           | 2016-06-08 |
| 2            | 3           | 2016-06-08 |
| 3            | 4           | 2016-06-09 |
| 3            | 4           | 2016-06-10 |

Write a query to find the overall acceptance rate of requests rounded to 2 decimals, which is the number of acceptance divide the number of requests.

For the sample data above, your query should return the following result.

|accept_rate|
|-----------|
|       0.80|
Note:
The accepted requests are not necessarily from the table friend_request. In this case, you just need to simply count the total accepted requests (no matter whether they are in the original requests), and divide it by the number of requests to get the acceptance rate.

It is possible that a sender sends multiple requests to the same receiver, and a request could be accepted more than once. In this case, the ‘duplicated’ requests or acceptances are only counted once.

If there is no requests at all, you should return 0.00 as the accept_rate.

Explanation: There are 4 unique accepted requests, and there are 5 requests in total. So the rate is 0.80.

**Follow-up**:
Can you write a query to return the accept rate but for every month?
How about the cumulative accept rate for every day?

### 
```SQL
select if(total=0, 0.00, round(1.0 * accepted / total, 2)) as accept_rate
from
(select count(*) as accepted 
 from (select requester_id, accepter_id, count(*) 
       from request_accepted 
       group by requester_id, accepter_id) as r0) as r1, 
(select count(*) as total 
 from (select sender_id, send_to_id, count(*) 
       from friend_request 
       group by sender_id, send_to_id) as a0) as a1;

```