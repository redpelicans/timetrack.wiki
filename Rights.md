# Timetrack's rights

client's side rights are implemented in `./src/client/auth/<entity>.js` and `./src/client/routes/<entity>.js`

server's side in `src/server/rights` and locally in controlers code.

One can access timetrack only with `access` role and a registered email

## Companies

* create: users with `roles` (means auths.roles and routes.authRoles) 
* edit: users with `roles` can edit companies except tenant ones only editable by `admin`
* delete: users with `roles` and targeted company should not have workers and missions. A tenant company can only be deleted by an `admin`
* view/list : everybody


## People


## Missions

## Notes