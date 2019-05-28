# Calendar Page Information
## Expected API Endpoints

1. `​/cal​/userOrgSummary` : `GET`
2. `​/cal​/oneFull​/{class_id}` : `PUT`
3. `​​/cal​/addOne` : `PUT`
4. `​​/cal​/updateMyOne​/{class_id}` : `PUT`

Documentation of endpoints can be found [here](https://api.cwac2019.irl.technology/v2/swagger/#/Calendar)

## Calendar Outline

User can view all existing events for their organization [1]. Options would be available to view event details [2], and update the event as desired [4]. User should receive a confirmation of success/fail. Displayed event should update [1] after action completion. User could additionally add a new event for their organization [3].
