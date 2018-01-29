[[_Internal]]

* move wealth + globalgoalsfund backend to backbone
* add new clients: history (timeline) forcrowd + answers forcrowd

***

* material design https://material.io/guidelines/layout/principles.html
* animations example http://slides.yearofmoo.com/ng4-animations-preview/demo/  
* material design example https://codepen.io/kyleledbetter/pen/gbQOaV
* Github community https://github.com/forCrowd/Backbone/community
* ? https://opensource.guide/starting-a-project/#launching-your-own-open-source-project
* Changelog http://keepachangelog.com/en/1.0.0/

***

* backbone client exception handler / client name!
* ssl for backbone
* First Mission article to Backbone + Copy "Issue" to Backbone
* examples? showcase (number,color,approved)?, wealth (initialvalue?) + history + timesheet + Bestof forcrowd / top30coins
* how to - 4 missions: html, ui (new project), api (update), db (delete)
* freelancer! (backlog - reqirements - user stories)
* entity level attributes!
* functions
* unit tests - both client + server

***

* WebApi - Log all responses with status != OK?
* Input validations with breeze?
* Don't allow field RatingEnabled + DataType change!  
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
