[[_Internal]]

* angular material - cdk: https://material.angular.io/cdk/categories/component-composition
* material design: https://material.io/guidelines/motion/material-motion.html#  
* animations example - http://slides.yearofmoo.com/ng4-animations-preview/demo/  
* material design example - https://codepen.io/kyleledbetter/pen/gbQOaV
* Github community - https://github.com/forCrowd/Backbone/community
* ? - https://opensource.guide/starting-a-project/#launching-your-own-open-source-project
* Changelog - http://keepachangelog.com/en/1.0.0/

***

* examples? showcase (number,color,approved)?, wealth (initialvalue?) + history + timesheet + Bestof forcrowd / top30coins
* how to - 4 missions: html, ui (new project), api (update), db (delete)
* freelancer! (backlog - reqirements - user stories)
* entity level attributes!
* functions
* asp.net core
* unit tests - both client + server

***

LIVE  
* @forcrowd + emails + gitter + etc.
* exception.backbone@forcrowd.org
* contact.backbone@forcrowd.org
* social logins - facebook, google

***

* Input validations with breeze?
* Don't allow field RatingEnabled + DataType change!  
* Account controller RowVersion field check
* improve singleusetoken - try to login immediately but then what and how to return (external login)
https://stackoverflow.com/questions/31081190/granting-access-token-manually-mvc-web-api
  * These records need to be cleaned? - LIVE select SingleUseToken, * from [user] order by CreatedOn desc
* Secured user (dto?) - instead of resetvalues() method!
* Microsoft login is gone for know, follow this issue:
https://github.com/aspnet/AspNetKatana/issues/48
* And this can be updated?
https://stackoverflow.com/questions/22229593/get-e-mail-of-user-authenticated-with-microsoft-account-in-asp-net-identity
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
