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

* forbenefit, forprofit organizations in all-in-one

* How to easily add the user to admin role and remove - insert into userrole doesn't work - usermanager.addtorole doesn't work?

* Don't allow - RatingEnabled + Data type change!  
  * Check these: dataTypeChanged$ indexEnabledChanged$

+++

elementCellIndexSet - take care of this!

// TODO Is this correct? It looks like it didn't affect anything?
this.ParentCellSet.forEach(parentCell => {
	parentCell.setIndexIncome();
});

if (this.ElementField.DataType === ElementFieldDataType.Element && this.SelectedElementItem !== null) {
	// item's index income / how many times this item has been selected (used) by higher items
	// TODO Check whether ParentCellSet gets updated when selecting / deselecting an item
	value = this.SelectedElementItem.totalIncome() / this.SelectedElementItem.ParentCellSet.length;
} else {
	if (this.ElementField.IndexEnabled) {
		value = this.ElementField.indexIncome() * this.numericValuePercentage();
	}
}

+++

indexenabled tests!
one field with true, one with false!
index enabled = false -> no income!

+++

* check detached state - delete first and then add it again, see whether it has correct values?

+++

COMPUTED FIELDS
* conflict case: server is keep updating entities with computed fields, but if the client has also some changes - either create a separate entity for computed fields, or introduce signalr to update client immediately to minimize the risk
* web worker with admin token + signalr
* scan method: Order by modified on + iterate until date is smaller than last scan date

* admin+sample - live db haspassword update - why?

+++

* Account controller RowVersion field check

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

account controller - instead of returning updatedUser - let the client request new user? - is this possible?

improve singleusetoken - try to login immediately but then what and how to return (external login)
https://stackoverflow.com/questions/31081190/granting-access-token-manually-mvc-web-api

also probably these singleusetoken fields needs to be cleaned? - LIVE
select SingleUseToken, * from [user] order by CreatedOn desc

breezejs - 404 return status 0? - also error object?`

user resource pool rate -> resource pool total -> resource pool others'? and others

create sample cmrps through front-end?

breezejs is using overwrites changes - try to introduce something like "merge unchanged properties"!

exceptions - parse sourcemap doesn't work again? update: probably it works.. test it on live!

two resourcepoolcontroller?

swagger - THIS IS GOOD AND EASY TO INSTALL BUT DOESNT COVER WITH ODATA V3?

resourcepoolapicontroller - resourcepoolmanager dispose?

---

COMMUNITY

* https://github.com/forCrowd/WealthEconomy/community
* https://opensource.guide/starting-a-project/#launching-your-own-open-source-project

* http://keepachangelog.com/en/1.0.0/

---

* secured user (dto?) - instead of resetvalues() method!

* ng build outDir structure - with npm build -> gulp "build" -> ng build + move + edit

* Microsoft login is gone for know, follow this issue:
https://github.com/aspnet/AspNetKatana/issues/48

And this can be updated:
https://stackoverflow.com/questions/22229593/get-e-mail-of-user-authenticated-with-microsoft-account-in-asp-net-identity

---

* contributors page - mission2 - Reviewed on + sync.
let them create a new cmrp, through client, webapi, sql-server?

