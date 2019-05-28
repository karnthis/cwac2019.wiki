# General Information
## Back-end API
Documentation of endpoints can be found [here](https://api.cwac2019.irl.technology/v2/swagger)

## Site Goals
To provide an interface for users to verify applicant eligibility, manage eligibility critera, track inventories and referrals as they relate to eligibility verification.

Project Success Critera:
- Functioning Authentication and access control.
- Compare entered eligibility values against [eligibility critera](https://github.com/karnthis/cwac2019/wiki/Eligibility) of all partner agencies
	- User's agency receives priority if successfully matched
	- Present successful matches that have available inventory
	- For selected match with inventory, create new [referral to the agency](https://github.com/karnthis/cwac2019/wiki/Referral)

- Own agency management by user:
	- [Eligibility management](https://github.com/karnthis/cwac2019/wiki/Eligibility)
	- [Inventory management](https://github.com/karnthis/cwac2019/wiki/Inventory)
	- [Referral management](https://github.com/karnthis/cwac2019/wiki/Referral)
	- [Address management](https://github.com/karnthis/cwac2019/wiki/Address)
	- [Event management](https://github.com/karnthis/cwac2019/wiki/Event)

- Own account management by user:
	- [User details management](https://github.com/karnthis/cwac2019/wiki/User)

### Stretch Goals
- User (all) management by program admin
- Agency (all) management by program admin