[[_Internal]]

. DecimalValueTotal, Count - When and how to update these two? Also RatingCount, FieldRatingTotal, Count?

* RunIISExpress.ps1 update
& 'C:\Program Files\IIS Express\iisexpress.exe' /config:'..\..\..\.vs\config\applicationhost.config' /site:WebApi /systray:true

* Source map generation? create a simple app and try it again?

* Performance? (font + material cdn) - Metadata - 17sn?

* ASP.NET Core + SignalR

* https://observatory.mozilla.org/analyze/backbone.forcrowd.org

* backbone client exception handler / client name!

* this.authService.getUser - check usage!

* server side - decimalvaluetotal + count + elementfieldratingtotal + count

***

* entity level attributes!
* functions (cell a = cell b * cell c)
* unit tests - both client + server
* App_data folder?
* Sql encrypt?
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

COMPUTED FIELDS
* conflict case: server is keep updating entities with computed fields, but if the client has also some changes - either create a separate entity for computed fields, or introduce signalr to update client immediately to minimize the risk
* web worker with admin token + signalr
* scan method: Order by modified on + iterate until date is smaller than last scan date
