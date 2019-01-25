# Step-by-step Tutorial

## Prerequisites

1) Install the Blazor SDK:

[https://blazor.net/docs/get-started.html](https://blazor.net/docs/get-started.html)

2) Install the Telerik UI for Blazor NuGet package.

[https://www.telerik.com/download-trial-file/v2-b/ui-for-blazor](https://www.telerik.com/download-trial-file/v2-b/ui-for-blazor), or install it from the

[https://docs.telerik.com/aspnet-mvc/getting-started/nuget-install#the-telerik-private-nuget-feed](https://docs.telerik.com/aspnet-mvc/getting-started/nuget-install#the-telerik-private-nuget-feed)

## Project setup

We recommend the usage of Blazor(Server-side in ASP.NET CORE) project.

1) Register the components in the application. In the `_ViewImports.cshtml` add the following:

``` cshtml
@addTagHelper *,Kendo.Blazor
```

2) **Telerik UI for Blazor** components use our [https://docs.telerik.com/kendo-ui/styles-and-layout/sass-themes](https://docs.telerik.com/kendo-ui/styles-and-layout/sass-themes). In index.html located in the /wwwroot folder of you application add the following, or perhaps create your own theme via [https://themebuilder.telerik.com/](https://themebuilder.telerik.com/):

``` html
<link href="//kendo.cdn.telerik.com/2019.1.115/styles/kendo.material-v2.min.css" rel="stylesheet">
```

### More information and useful articles

[Introducing the Telerik UI for Blazor Early Preview](https://www.telerik.com/blogs/introducing-the-telerik-ui-for-blazor-early-preview?utm_medium=email&utm_source=eloqua&utm_campaign=blazor-trial-nurture-beta&elqTrackId=b56b4af1d28f499eb1f09f3cd47a1f32&elq=324243faf98841649a7fa67d682e1a44&elqaid=16710&elqat=1&elqCampaignId=17327)