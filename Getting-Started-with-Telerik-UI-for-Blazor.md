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

2. **Telerik UI for Blazor** components use our [Sass-Based Themes](https://docs.telerik.com/kendo-ui/styles-and-layout/sass-themes). In index.html located in the /wwwroot folder of you application add the following CDN link, or perhaps create your own theme via [Telerik Web UI Theme Builder](https://themebuilder.telerik.com/):

``` html
<link href="//kendo.cdn.telerik.com/2019.1.115/styles/kendo.material-v2.min.css" rel="stylesheet">
```

3. **Dependency Management** (optional)

In place of the CDN link you may use the [LibMan client-side dependency manager](https://docs.microsoft.com/en-us/aspnet/core/client-side/libman/?view=aspnetcore-2.2) to install the themes locally. In your application root add the following libman.json file:

``` json
{
  "version": "1.0",
  "defaultProvider": "unpkg",
  "libraries": [
    {
      "library": "@progress/kendo-theme-default@3.0.0",
      "destination": "wwwroot/css/kendo-default",
      "files": [
        "dist/all.css"
      ]
    },
    {
      "library": "@progress/kendo-theme-bootstrap@3.0.0",
      "destination": "wwwroot/css/kendo-bootstrap",
      "files": [
        "dist/all.css"
      ]
    },
    {
      "library": "@progress/kendo-theme-material@2.0.0",
      "destination": "wwwroot/css/kendo-material",
      "files": [
        "dist/all.css"
      ]
    }
  ]
}

```

Next, create a link in index.html to the theme you would like to use in your application.

``` html
<!-- Choose one below -->
<!-- <link href="css/kendo-default/dist/all.css" rel="stylesheet" />
<link href="css/kendo-material/dist/all.css" rel="stylesheet" /> -->
<link href="css/kendo-bootstrap/dist/all.css" rel="stylesheet"/>
```

### More information and useful articles

[Introducing the Telerik UI for Blazor Early Preview](https://www.telerik.com/blogs/introducing-the-telerik-ui-for-blazor-early-preview?utm_medium=email&utm_source=eloqua&utm_campaign=blazor-trial-nurture-beta&elqTrackId=b56b4af1d28f499eb1f09f3cd47a1f32&elq=324243faf98841649a7fa67d682e1a44&elqaid=16710&elqat=1&elqCampaignId=17327)