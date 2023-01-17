The Angular UI app uses a .net core Web API which is available here: https://github.com/Davearia/OnYerBikeWebApi.git

By running this Web API in Visual Studio on the initial start it will attempt to create and populate a MS SQL server DB instance locally using the setting in: OnYerBikeWebApi\WebApi\appsettings.Development.json

`"ConnectionStrings": {
    "AppDb": "data source=(local);initial catalog=OnYerBike;Integrated Security=True;Encrypt=False;"
  }`

Edit it accordingly if you want it somewhere other than local.

From there you can see in Swagger all the available endpoints.