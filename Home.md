The DasBlog Blogging Engine reintroduced with ASP.NET Core.

One of the primary goals of this project is to preserve the essence of the original dasBlog engine while taking advantage of the modern cross platform goodness of .NET Core (we will also use a more modern URL format)

The main folder structure of the site consist of the three folders **Content**, **Config** and **Themes**.

## "Content" folder
The content folder contains all the files necessary for your blog posts this includes XML files with the content and attributes of the blog post, files are named as follows "2019-08-15.dayentry.xml". It also contains all the images uploaded with the blog post during creation and editing in a _binary_ sub folder.

The Content folder structure is compatible with the [original dasBlog Engine](https://github.com/shanselman/dasblog) and any files can be directly copied in place.

## "Config" folder
The original dasBlog Engine had three configuration files and we have emulated the essence, however, they may not be fully compatible. For convenience during deployment files are named based on the environment, for example, for a "Production" environment dasBlog core looks for "site.Production.config".

Additional information on each these config files can be found here:-
- [site.{Environment}.config](https://github.com/poppastring/dasblog-core/wiki/1.-Site-Configuration)
- [meta.{Environment}.config](https://github.com/poppastring/dasblog-core/wiki/2.-Site-Security-Configuration)
- [siteSecurity.{Environment}.config](https://github.com/poppastring/dasblog-core/wiki/3.-Meta-Configuration)

We have also added a configuration file designed to redirect from old dasblog URL (.aspx), this would allow old dasBlog URLs to be successfully redirected to the new URL format.
- [IISUrlRewrite.{Environment}.config](https://github.com/poppastring/dasblog-core/wiki/4.-IIS-URL-Rewrite-Configuration)

## "Themes" folder

