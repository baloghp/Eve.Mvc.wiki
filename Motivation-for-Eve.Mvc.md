# Motivation for Eve.Mvc

After for a long time working on a custom ASP.NET MVC system, I finally had to resume working on an old project written in MVC 4 and Razor. The application was running seamlessly for more than a year, now I had to extend it with some new functionality, completely alien to what existed there. Making a new app for the feature was not a real good option.

### Extending an existing MVC app

The new features would require different jquery versions and different static resources. It would be a more modern solution, much of the html manipulation and the data presentation would be done on client side aided by JavaScript. The interruption for the legacy site should be minimal, and with a safe procedure to revoke the new feature.

Obviously a simple plug and play or plugin system would make the most sense like the ones that exist for [windows applications](https://www.google.co.uk/search?hl=en&q=winform+plugin+system&meta=&gws_rd=ssl). Usually these are drag and drop dll based approaches.

The problem of course is how to bundle the static resources and the code dll, so they ship together and are still usable by the ASP.NET MVC runtime. The EmbeddedResourceFileSystem in Owin seemed to provide a good solution for static file access. However it only gives a good solution to deliver static content, static html effectively.

Razor views should also be part of the bundle. In order to do that the a new VirtualProvider for the embedded file system seemed to be a sufficient solution. Have to mention however that there has been work on other approaches for making Razor views to separate dll-s, such as [RazorGenerator](https://razorgenerator.codeplex.com/), with a completely different approach.

### Full separation + Full application control

The plugins should fit into the application seamlessly. Best way to do that is just to insert the new dll into the bin directory and restart the app, and the new feature is suddenly available for you. [MEF](https://msdn.microsoft.com/en-us/library/dd460648(v=vs.110).aspx) provides the perfect discovery capabilities for such feature. Since MEF unchecked can load anything into the appdomain, it is appropriate for the application to have control over the MEF container used by the plugin system and view engine.

However doing such a drag and drop code insertion may be OK in a development environment, or during POC implementations, in real applications one has to have a way to interrupt and check plugins being loaded into memory. Thus the IAppBuilder extension that introduces the plugin system must have check, modify and cancel options, on loading any plugin.

### Rendering HTML simply

My extension to the legacy app would mostly need html rendered without too much rendering logic. However it would be still nice to reuse common parts of the html, and have the notion of master page, partial views and sections. When trying to achieve this with razor views, one have to apply a specific path structure for the views, including extra web.config files in directories.

Thus the need for a new view engine. I could solve the html parts loaded independent and put together. The minimal processing of html can be solved with a view code that is associated to the views/partial views.

### Templates and spaghetti code

There has been a blog post few years back condemning the template engines, and promoting template animation [here](http://www.workingsoftware.com.au/page/Your_templating_engine_sucks_and_everything_you_have_ever_written_is_spaghetti_code_yes_you).

The Embedded View Engine works very much the way described there. 

### Designer's output should stay as-is (as much as possible)

One advantage of the Embedded View Engine approach is that the output I'm getting from designers are only extended with special html tags, nothing is removed, only sliced up to partial  views occasionally, however these slices (header, footer, content, nav etc...) are the same slices the designers use and reuse when creating the interfaces. It actually makes work much simpler and discussion on design elements easier.

### Access HTML as HTML

In the view code html is available as HTML. No extra abstraction is needed. 

In really large legacy apps I often faced situations where to fix an html related bug (e.g.: adapt to new browser behaviour), the only workable approach was to render the view into a string, then scrape and modify the html before sending it to the browser. This is a very hacky approach. I became convinced that the less abstraction is between you and the actual medium you're working on is better, especially in such a rapid changing field as web development.

### Opt-in view processing

One of the things I wanted to avoid is to write an all-knowing view engine, that would spend time on analysing and modifying the view for numerous different occasions, such as data-binding, localization, view bag etc..., you can add any other favourite feature here. The view engine is responsible only to assemble an html stream. anything else should be an optional processing on this html.

Thus even in the core library features like data-binding and localization are extensions. The actual page view has to explicitly opt-in if they want to use them. Thus you're not getting data-binding logic run if your partial view has no need for it. Similarly, if you do not need localization, the view will not parse the html stream looking for possible localization mark-up.

### Allow extendibility by an easy pattern

In addition to extend the view processing capabilities should be easy and follow a pattern. [Extension Methods](https://msdn.microsoft.com/en-gb/library/bb383977.aspx) and [fluent interface](https://en.wikipedia.org/wiki/Fluent_interface#C.23) are perfect choices for this.

