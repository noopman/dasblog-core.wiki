The DasBlog Blogging Engine reintroduced with ASP.NET Core.

One of the primary goals of this project is to preserve the essence of the original dasBlog engine while taking advantage of the modern cross platform goodness of .NET Core. If you are a dasBlog classic users the transition to dasBlog Core should be really straightforward.

The folder structure of the site consists of **[Content](https://github.com/poppastring/dasblog-core/wiki#content-folder)**, **[Config](https://github.com/poppastring/dasblog-core/wiki#config-folder)** and **[Themes]( https://github.com/poppastring/dasblog-core/wiki#themes-folder)** folders.

## "Content" folder
The _Content_ folder contains all the files necessary for your blog posts this includes XML files, with the content and attributes of the blog post. The XML name file format are named as follows "2019-08-15.dayentry.xml". It also contains all the images uploaded with the blog post during creation and editing in a _binary_ sub folder.

The _Content_ folder structure is compatible with the [original dasBlog Engine](https://github.com/shanselman/dasblog) and any files can be directly copied in place.

## "Config" folder
The original dasBlog Engine had three configuration files and we have emulated the essence, however, they may not be fully compatible.

For convenience during deployment files are named based on the environment, for example, for a "Production" environment dasBlog core looks for _"site.Production.config"_.

Additional information on each these config files can be found here:-
- [site.{Environment}.config](https://github.com/poppastring/dasblog-core/wiki/1.-Site-Configuration)
- [meta.{Environment}.config](https://github.com/poppastring/dasblog-core/wiki/3.-Meta-Configuration)
- [siteSecurity.{Environment}.config](https://github.com/poppastring/dasblog-core/wiki/2.-Site-Security-Configuration)

We have also added a configuration file designed to redirect from old dasblog URLs (.aspx), so if you are coming from old dasBlog URLs you automatically get redirected (HTTP 301) to the new URL format.
- [IISUrlRewrite.{Environment}.config](https://github.com/poppastring/dasblog-core/wiki/4.-IIS-URL-Rewrite-Configuration)

## "Themes" folder
Sub folders in the _Themes_ folder each represents the name and the content of a theme. The default distribution of dasBlog core comes with three themes (dasblog, fulcrum and median). In order to switch themes you will need to modify the _Theme_ element in the [Site Configuration file](https://github.com/poppastring/dasblog-core/wiki/1.-Site-Configuration).

Additional information on [how to create and configure themes can be found here](https://github.com/poppastring/dasblog-core/wiki/5.-Theme-Design).