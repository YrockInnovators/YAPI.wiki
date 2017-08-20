# Yapi

A simple web-api that serves as the middleware for yrock website and yrock mobile. This page discusses the processes of consuming the web-api...

## Series

This is the process where the device gets the available series.

| Method |      URL |
|----------|:-------------:|
| GET |  [HOST]/api/series |

### Sample output

```json
[
    {
        "Id": 1386,
        "Title": "Living Leaving",
        "Date": "2017-08-20T10:42:45.0442511+08:00",
        "Sermons": 1
    },
    {
        "Id": 1381,
        "Title": "Church 101",
        "Date": "2017-08-20T10:42:43.3377374+08:00",
        "Sermons": 0
    },
    {
        "Id": 1055,
        "Title": "DNA",
        "Date": "2017-08-20T10:42:41.6490532+08:00",
        "Sermons": 5
    }
]
```
    

The [old GHL.Cabin](http://esg-pc:3000/ghl/cabin) will still be available as a reference for learning ASP.Net Core.

## Getting Started

### Prerequisites

Here are the things you need

- [Visual Studio](https://www.visualstudio.com/)
- [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-2016)
- [SQL Server Management Studio](https://msdn.microsoft.com/en-us/library/mt238290.aspx)

## People to blame

The following personnel is/are responsible for managing this project.

- [alvin.chua@ghl.com](mailto:alvin.chua@ghl.com)
- [enrique.palomar@ghl.com](mailto:enrique.palomar@ghl.com)

## Developer's Guide

You may need to understand the nature of ASP-MVC before going through the entire solution. Because of abstraction and frequent changing of schema, we choose MVC, for it suits best.

The project uses the ff. technology:

- [MVC5](https://www.asp.net/mvc/mvc5)
- [.Net framework 4.6.1](https://www.microsoft.com/en-ph/download/details.aspx?id=49981)
- [EntityFramework 6](https://www.asp.net/entity-framework)
- [JQuery/BootStrap](http://getbootstrap.com/)
- [ASP.Net Identity](https://www.asp.net/identity)

Solution structure:

- GHL.Cabin.BLL
	- The Business Layer of the system
- GHL.Cabin.EF
	- Contains the EntityFramework module
	- All of the data-manipulations were done here
- GHL.Cabin.Test
	- Unit Test project
- GHL.Cabin.Web
	- The main project

Database:
1. Using SSMS, create a database and set its user permission and etc.
2. From the query editor, point to the newly created database.
2. Open the ```scripts\core``` folder end execute ```1 - GHL.Cabin.sql``` to generate the tables.

Additional:

1.Create ```ConnectionStrings.config``` that contains your connection. Follow the format below and edit the parameters accordingly:

```html
<connectionStrings>
	<add name="ADConnectionString" connectionString="LDAP://[DOMAIN]"/>
	<add name="GHL_CabinetContext" connectionString="metadata=res://*/CabinModel.csdl|res://*/CabinModel.ssdl|res://*/CabinModel.msl;provider=System.Data.SqlClient;provider connection string=&quot;data source=[SERVER];initial catalog=[DATABASE];persist security info=True;user id=[USERNAME];password=[PASSWORD];MultipleActiveResultSets=True;App=EntityFramework&quot;" providerName="System.Data.EntityClient" />
</connectionStrings>
```

2.Create ```Membership.config``` that contains the membership settings. (Copy/paste as is)

```html
<membership defaultProvider="MembershipADProvider">
	<providers>
		<add name="MembershipADProvider"
			 type="System.Web.Security.ActiveDirectoryMembershipProvider, System.Web, Version=2.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a"
			 connectionStringName="ADConnectionString"
			 attributeMapUsername="sAMAccountName"
			 enableSearchMethods="true"
		/>
	</providers>
</membership>
```

3.Place the two beside your ```Web.config```
