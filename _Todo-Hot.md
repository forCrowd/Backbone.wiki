[[_Internal]]

* initial CORS situation! dev needs to call "Update-Database" at the moment?
since database is not there, this part fails

//using (var db = new BackboneContext())
//{
//    var allowedOrigins = db.Project
//        .Select(project => project.Origin)
//        .Distinct()
//        .ToArray();

//    foreach (var allowedDomain in allowedOrigins)
//    {
//        policy.Origins.Add(allowedDomain);
//    }
//}
			
also it adds defaultclientorigin at least two times?

* also use projects, instead of elements?
