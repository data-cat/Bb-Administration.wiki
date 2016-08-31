Click log-type table describing user activity in the system.

This query lists click activity in order of timestamp (activity completed/written to db) for given user during given time range.

Modify WHERE clauses:

* **WHERE ACTIVITY_ACCUMULATOR.TIMESTAMP > TO_DATE('_19-MAY-16 00:00:33_', 'DD-MON-YY HH24:MI:SS')**
**AND ACTIVITY_ACCUMULATOR.TIMESTAMP < TO_DATE('_20-MAY-16 00:00:33_', 'DD-MON-YY HH24:MI:SS')** to limit date range
* **AND USERS.USER_ID='_sample.userid_'** to filter for user based on Blackboard username.


[library.blackboard.com](http://library.blackboard.com/ref/fea8bb86-1720-4b14-bb81-542d973b5338/tables/as_core/activity_accumulator.html) documentation: ACTIVITY_ACCUMULATOR table