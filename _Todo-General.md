[[_Internal]]

* First Mission - Update the article + screenshots + issues

* backbone client exception handler / client name!

* Github community https://github.com/forCrowd/Backbone/community
* ? https://opensource.guide/starting-a-project/#launching-your-own-open-source-project

* Material
https://material.io/guidelines/components/
https://material.io/guidelines/patterns

***

* how to - 4 missions: html, ui (new project), api (update), db (delete)
* freelancer! (backlog - reqirements - user stories)
* entity level attributes!
* functions (cell a = cell b * cell c)
* unit tests - both client + server

***

* WebApi - Log all responses with status != OK?
* Input validations with breeze?
* Account controller RowVersion field check
* Merge Register & GetToken flows? And remove SingleUseToken?
* Create DTOs for WebApi, for fine-grained control?
* One child element can't have multiple parents
* Implement soft delete
* Entity Framework - Disable proxy classes, performance improvement?
* Study and use IDisposable

***

BreezeJS Improvement

* 404 case?
* Error is not an object?
* Libraries folder changes?

***

COMPUTED FIELDS
* conflict case: server is keep updating entities with computed fields, but if the client has also some changes - either create a separate entity for computed fields, or introduce signalr to update client immediately to minimize the risk
* web worker with admin token + signalr
* scan method: Order by modified on + iterate until date is smaller than last scan date
