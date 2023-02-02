**Steps to set up Web API**

The Angular UI app uses a .net core Web API which I developed and is available here: https://github.com/Davearia/OnYerBikeWebApi.git

By running this Web API in Visual Studio on the initial start it will attempt to create the OnYerBike MS SQL server DB instance locally using the setting in: OnYerBikeWebApi\WebApi\appsettings.Development.json

`"ConnectionStrings": {
    "AppDb": "data source=(local);initial catalog=OnYerBike;Integrated Security=True;Encrypt=False;"
  }`

Edit it accordingly if you want it somewhere other than local. With the Web API running can see in Swagger all the available endpoints.

As part of the DB creation process it creates and seeds tables, also as this application uses .net core's identity framework to facilitate JWT token authentication. It will also create and seed the identity tables, creating a super admin user and giving the required roles to them. This allows this Web API to use 0auth2 authentication so all endpoints are secure. 

When the OnYerBikeUi application starts up it makes this POST call to OnYerBikeWebApi:
```
http://localhost:5145/api/Auth/login
{
  "email": "admin@user.com",
  "password": "P@$$w0rd123"
}
```
It then stores the JWT token from the response to authenticate itself on any API calls.


**Designing and implementing an appropriate sample DB**

So the initial data source was the time honoured AdventureWorks, 2019 version to be precise. So I used ef core and created by DB code first creating my DB classes to create the new DB schema I based on some AdventureWorks tables. 

I found that is SSMS I could do a SQL query and parse it into json:
```
SELECT 
	p.[Name],
	pd.[Description],
	p.ProductSubcategoryID,
    p.[ProductNumber], 	
    p.[ListPrice],
  	p.[Size],
  	p.[Weight],
	pp.[ThumbNailPhoto],
    pp.[ThumbnailPhotoFileName],
    pp.[LargePhoto],
    pp.[LargePhotoFileName]
FROM 
	Production.Product p 
	INNER JOIN [Production].[ProductProductPhoto] ppp
		ON p.ProductID = ppp.ProductID
	INNER JOIN [Production].[ProductPhoto] pp
		ON ppp.ProductPhotoID = pp.ProductPhotoID
	INNER JOIN Production.ProductModel pm
		ON pm.ProductModelID = p.ProductModelID
	INNER JOIN Production.ProductModelProductDescriptionCulture pmp
		ON pmp.ProductModelID = pm.ProductModelID
	INNER JOIN Production.ProductDescription pd
		ON pd.ProductDescriptionID = pmp.ProductDescriptionID
WHERE
	pmp.CultureID IN
	(
		'EN'
	)
FOR JSON PATH, 
	INCLUDE_NULL_VALUES
```
So in the case of Products this query was the basis of my Products entity class

Generating all these json files allows me to easily seed all the data on the initial start up of the Web API. Example code from: OnYerBikeWebApi\Data\Seeding\DataInitialiser.cs

```
private static void SeedProductData(BikeShopDbContext context, string rootPath)
{
    if (!context.Products.Any())
    {
        var filePath = rootPath + "Products.json";
        var productsJson = File.ReadAllText(filePath);

        if (productsJson != null)
        {
            var products = JsonConvert.DeserializeObject<List<Product>>(productsJson);

            if (products != null)
            {
                context.Products.AddRange(products);
            }
        }

        context.SaveChanges();
    }
}
```

So now I have products, categories and sub categories to use in my Angular UI application.

**Tasks that are yet still undone**

   - Unit testing: fluent assertions, nUnit and Moq
   - Load testing: jMeter


