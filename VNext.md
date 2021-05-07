
# Approaches for discussion and further exploration

### Dynamic controllers + views with dynamic types
Add our controllers and views to a feature collection at run time, stored as separate class libraries or even compiled/composed at runtime
#### Potential Advantages
Compose all the parts remotely (potentially ahead of time, cached in storage) and bind at runtime, based on some configuration
They become first-class citizens

#### Potential Disadvantages
More complex, possibility of 404 errors if not done right

#### TL;DR
Load assemblies via reflection during startup, from shared class libraries or dynamically generate them from code in plain text using the compiler

#### References
* https://docs.microsoft.com/en-us/aspnet/core/mvc/advanced/app-parts?view=aspnetcore-5.0
* https://www.strathweb.com/2018/04/generic-and-dynamically-generated-controllers-in-asp-net-core-mvc/


### Use a JavaScript layer to orchestrate components
Enable orchestration layer to stitch components at runtime
#### Potential Advantages
Pull in ASP.NET Core Views, Blazor, React modules/components
Compose all the parts in whichever way we see fit for each technology

#### Potential Disadvantages
View kicks off with JavaScript, in a more custom fashion
Requires a communication layer to pass events around 

#### TL;DR
Load ASP.NET Core View, JavaScript then takes over, components light up as configured

#### References
* https://awesome-swirles-33a9a7.netlify.app/admin/compiler


