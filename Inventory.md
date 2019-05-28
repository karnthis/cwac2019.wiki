# Inventory Page Information
## Expected API Endpoints

1. `/inv/myOrg` : `GET`
2. `/inv/myOrg` : `PUT`
3. `/inv/myOrgDispense` : `PUT`

Documentation of endpoints can be found [here](https://api.cwac2019.irl.technology/v2/swagger/#/Inventory)

## Inventory Outline

### On Load
- Client can view current own-org inventory [1]. Options would be available to update the inventory total to input integer [2], or to "dispense" [3] a single inventory item. User should receive a confirmation of success/fail. Displayed inventory should update [1] after action completion.