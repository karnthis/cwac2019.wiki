# Dashboard Page Information
## Expected API Endpoints

1. `/elig/allOrg` : `GET`
2. `/inv/allOrgs` : `GET`
3. `/cal/allSummary` : `GET`
4. `/inv/myOrgDispense` : `PUT`
5. `/refer/addOne` : `POST`
6. `/cal/oneFull/{class_id}` : `GET`

Documentation of endpoints can be found [here](https://api.cwac2019.irl.technology/v2/swagger/#/)

## Dashboard Outline

Dashboard is the focus of the app. Intention is to have a form to fill in with applicant's details and comparing directly to the fetched eligibility items [1]. All successful compares should then offer check for available inventory [2]. If user's own org has a match and inventory, should present chance to dispense inventory item [4]. If no match or no inventory for user's org, should present referral [5] choices to other matched and inventoried orgs.

Additional goal is to have a calendar of events [3] on the dashboard. Items can be expanded for more details
