[[_Internal]]

* input validations with breeze?

+++

* angular material - cdk: https://material.angular.io/cdk/categories/component-composition
* material design: https://material.io/guidelines/motion/material-motion.html#  
* animations example - http://slides.yearofmoo.com/ng4-animations-preview/demo/  
* material design example - https://codepen.io/kyleledbetter/pen/gbQOaV

* examples? showcase (number,color,approved)?, wealth (initialvalue?) + history + timesheet + Bestof forcrowd / top30coins
* how to - 4 missions: html, ui (new project), api (update), db (delete)
* freelancer! (backlog - reqirements - user stories)
* entity level attributes!
* functions

***

LIVE  
* @forcrowd + emails + gitter + etc.
* exception.backbone@forcrowd.org
* contact.backbone@forcrowd.org
* social logins - facebook, google

+++

* Don't allow field RatingEnabled + DataType change!  
* Account controller RowVersion field check
* Check detached state - delete first and then add it again, see whether it has correct values?

+++

COMPUTED FIELDS
* conflict case: server is keep updating entities with computed fields, but if the client has also some changes - either create a separate entity for computed fields, or introduce signalr to update client immediately to minimize the risk
* web worker with admin token + signalr
* scan method: Order by modified on + iterate until date is smaller than last scan date

+++

new wealtheconomycontext is probably wrong! and now resourcepoolmanager is the same!
all should be done through owin.get<set> set?

// TODO Later!
//// Managers
//app.Use(
//    (context, next) =>
//    {
//        context.Set(nameof(ResourcePoolManager), ResourcePoolManager.Create());
//        return next.Invoke();
//    });

+++

* improve singleusetoken - try to login immediately but then what and how to return (external login)
https://stackoverflow.com/questions/31081190/granting-access-token-manually-mvc-web-api

* These singleusetoken records need to be cleaned? - LIVE select SingleUseToken, * from [user] order by CreatedOn desc

* breezejs - 404 return status 0? - also error object?

* resourcepoolapicontroller - resourcepoolmanager dispose?

* secured user (dto?) - instead of resetvalues() method!

* Microsoft login is gone for know, follow this issue:
https://github.com/aspnet/AspNetKatana/issues/48

And this can be updated:
https://stackoverflow.com/questions/22229593/get-e-mail-of-user-authenticated-with-microsoft-account-in-asp-net-identity

---

COMMUNITY

* https://github.com/forCrowd/Backbone/community
* https://opensource.guide/starting-a-project/#launching-your-own-open-source-project
* http://keepachangelog.com/en/1.0.0/
