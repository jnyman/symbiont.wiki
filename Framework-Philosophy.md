Is Symbiont a library? An engine? A framework?

Symbiont is a framework because it provides inversion of control and that is one of the key differences between a library and a framework.

A library is essentially a set of objects you can instantiate so that you can call methods on them. Each message call does some work and returns control to your application.

A framework embodies a bit of design. In order to use the framework you need to insert your behavior into various places in the framework by some mechanism that the framework provides. The framework's code then calls your code at these points. That's an important point: your code isn't so much calling the framework as it is the reverse.

Along with this, both libraries and frameworks will tend to define an API. So think of a library as a certain function of an application, a framework as the skeleton of the application, and an API is connector to put those together.

Consider some of how Symbiont functions:

* A driver is specified by tests and that driver will be used by the framework.
* Page and activity definitions are used as the means to specify application interfaces.
* Assertion declarations state facts about the page or activity.
* Element declarations are used to specify web elements and to drive browser actions.

What these points taken together mean is that your tests themselves are a type of interface that Symbiont can hook into, looking for particular aspects. If those aspects are found, Symbiont will hook into them and utilize them as part of the test execution.

## By Comparison ... Consider jQuery

Just as jQuery is a JavaScript framework, whose purpose is to make it much easier to use JavaScript on your web site, Symbiont is an automated testing framework, whose purpose is to make it easier to use Ruby to execute automated tests against an application.

jQuery is also an abstraction layer, since it takes a lot of the functionality that you would have to write many lines of JavaScript to accomplish and wraps it into functions that you can call with a single line of code. Likewise, Symbiont is an abstraction layer over Watir-WebDriver and Selenium-WebDriver. Symbiont allows you to use simple logic constructs that would normally require you to use Watir, Selenium or even direct WebDriver calls.

Just as jQuery tries to simplify a lot of the complicated things from JavaScript, like AJAX calls and DOM manipulation, so that you can do those things without knowing a lot about JavaScript, Symbiont tries to do the same thing for Watir and WebDriver and even, to an extent, Ruby. This is because Symbiont provides a specific and very minimal DSL.

jQuery does not replace JavaScript, and while it does offer some syntactical shortcuts, the code you write when you use jQuery is still JavaScript code. The same applies to Symbiont. It does not replace Ruby nor does it replace Watir or WebDriver. Further, Symbiont proxies itself to Watir-WebDriver so that if you are familiar with the Watir-WebDriver API you can continue to use what you know when you are using Symbiont.
