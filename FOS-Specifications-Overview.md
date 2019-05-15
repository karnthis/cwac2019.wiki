# General Information
## Back-end API
Documentation of version 1 endpoints can be found [here](https://api.cwac2019.irl.technology/swagger)

Documentation of version 2 endpoints can be found [here](https://api.cwac2019.irl.technology/v2/swagger)

## Site Goals
To provide an interface for users to verify applicant eligibility, manage eligibility critera, track inventories and referrals as they relate to eligibility verification

Project Success Critera:
- Functioning Authentication and access control.
- User (all) management by program admin
- Agency (all) management by program admin
- Own account management by user
- Own agency management by user
- Compare entered eligibility values against [eligibility critera](https://github.com/karnthis/cwac2019/wiki/Eligibility) of all partner agencies
	- User's agency receives priority if successfully matched
	- Present successful matches that have available inventory
	- For selected match with inventory, create new [referral to the agency](https://github.com/karnthis/cwac2019/wiki/Referrals)
- Own agency [eligibility management](https://github.com/karnthis/cwac2019/wiki/Eligibility)
- Own agency [inventory management](https://github.com/karnthis/cwac2019/wiki/Inventory)
- Own agency [referral management](https://github.com/karnthis/cwac2019/wiki/Referrals)