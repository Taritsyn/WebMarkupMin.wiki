Prior to WebMarkupMin version 2.0, configuration of ASP.NET extensions were made by using the `Web.config` file. Now during configuration instead of the declarative approach (using the configuration file) is used in the imperative approach (using the program code).

The rejection of the declarative approach was due to the following reasons:

1. Microsoft for several years, uses an imperative approach for configuration of individual parts of ASP.NET (for example, Web API or [Web Optimization Framework](http://aspnetoptimization.codeplex.com/)).
2. ASP.NET 5 no longer supports the `Web.config` files.