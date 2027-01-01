# Camel Designer's new mapping system

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

by Bruno Meseguer in Tooling

Camel Designer's new mapping system

\\

A new input mapping system has been added to _Camel Designer_. But what that even means ?!?

Well, better to be seen, but if explained, it’s an effort to provide a more intuitive configuration system for _Camel_ route steps. On one hand, it simplifies the view of a route by compacting route steps, and on the other hand, it provides an easy drag-and-drop mapping ability to map process variables to activity inputs.

For example, to configure an endpoint, such as an HTTP activity, the mapping view allows the developer to configure a full HTTP invocation by mapping component options, headers and payload.

## Detailed blog article

To really understand how this new configuration system works, head to the following blog post that deep dives into it:

-   [**Gearing up _Camel Designer_**](https://brunonetid.github.io/2022/06/28/camel-designer-configuration.html)

In the blog above, this new functionality is covered in great detail. Furthermore, it showcases how combining _Camel Designer_ and [_**Camel JBang**_](../../../../manual/camel-jbang.md) empowers the developer to code with super fast trial-and-error cycles. The combo shines when used for exploratory work and prototyping.

## Quick video demonstration

If you’re not that interested in the nitty-gritty details, here’s a video recording showcasing _Camel Designer_ and _Camel JBang_, walking you through the process of building and running one of the examples included in the blog article.

[YouTube video](https://www.youtube-nocookie.com/embed/JP2fslD704w?autoplay=0&controls=1&end=0&loop=0&mute=0&start=0)

  

## Related resources

\\

-   In-detail blog post about [_Camel Designer_’s](https://brunonetid.github.io/2022/06/28/camel-designer-configuration.html) configuration system.
-   Official [_Camel JBang_’s](../../../../manual/camel-jbang.md) documentation.
-   Find [_Camel Designer_](https://marketplace.visualstudio.com/items?itemName=brunoNetId.camel-designer) in _VS Code_’s marketplace.