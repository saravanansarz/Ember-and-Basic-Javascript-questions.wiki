Javascript questions

1.what is a “closure” in JavaScript? Provide an example
2.What is the difference between undefined and not defined in JavaScript?
3.Write a mul function which will produce the following outputs when invoked (Ananomyus function)
4.Difference between Call ,bind and Apply
5.What is an Object?
6.What is scope variable in JavaScript?
7.What is prototype in JavaScript?
8.Difference bw let and var , const
9.== and === explain
10. Arrow functions
11. lexical scoping and lamda functions
12. Event bubbling and event propagation
13. What is callback?
14. event.preventDefault() vs. return false and stopPropogation
15. this._super(...arguments) explain
16. What is a Web Worker? 
When executing scripts in an HTML page, the page becomes unresponsive until the script is finished.
A web worker is a JavaScript that runs in the background, independently of other scripts, without affecting the performance of the page. You can continue to do whatever you want: clicking, selecting things, etc., while the web worker runs in the background.
17. localStorage and Session Storage
18 . Hoisting 
Hoisting is the JavaScript interpreter's action of moving all variable and function declarations to the top of the current scope. However, only the actual declarations are hoisted.
19. What is event delegation
One of the hot methodologies in the JavaScript world is event delegation, and for good reason. Event delegation allows you to avoid adding event listeners to specific nodes; instead, the event listener is added to one parent. That event listener analyzes bubbled events to find a match on child elements.
20.What is the event loop in Javascript?
The Event Loop is a queue of callback functions. When an async function executes, the callback function is pushed into the queue. The JavaScript engine doesn't start processing the event loop until the code after an async function has executed.

Ember Questions

1. Ember project setup (normal and pods setup)
2. Diff between service and mixins
3. Diff between filterBy and MapBy
4. While transition will the route model will be called ?
5. Define Promise
6. Handling exceptions
7. Different Type of adapters
8. Define serializer ( serialize , deserialize , normalize)
9. Difference between Router and Route in ember.js 
10. Ember testing 
11. Define fixture
12. What is Ember-data?
13. How to create instances in Ember.js?
14. What's the difference between tilde(~) and caret(^) in package.json?
15. Difference between yield , outlet , render , partial, control
16. Define helpers
17. Define linkto helper and transitionTo explain
18. Constants and mixins
19. tagName in component className classBindings
20. Different Computed properties (not bool equal filter )
21. Queryrecord and findRecord explain
22. this.send and this.sendAction difference
23. Ember Validations (isErrors , changedAttributes,isDirty) relationships
24. Route model beforeModel afterModel setupController
25. Ember inlector rules
26. isEmpty vs isPresent vs isBlank
27. isAny vs isEvery
28. getOwner functionality
29. Computed vs observers
30. Debugging with ember js 
31. Difference between adding computed prop in components and model
32. {async: true} in the model usage

React JS questions
1.What do you mean by Redux
 ANS: Many times there is a need to handle the data of an app in a reliable manner. For such tasks, Redux is used. It accurately performs its task and always makes sure that the entire data has been controlled. It is also possible to apply filters in case only a specific part of data is required.

2.What do you know about Flux?
ANS: Flux is a basic illustration that is helpful in maintaining unidirectional data stream

3. What is JSX?JavaScript XML.
It is basically a novel dialect of the popular JavaScript that simply integrates the HTML templates into the code of JavaScript. Need Babel or webpack tools

4.Do you think ReactJS has any limitations? If so, tell a few?
Yes, there are a few drawbacks which are associated with this platform. The leading drawback of the ReactJS is the size of its library. It is very complex and creates a lot of confusion among the developers. Also, there are lots of developers all over the world which really don’t like the JSX and inline templating. In addition to this, there is another major limitation of ReactJS and i.e. only cover one layer of the app and i.e.View. Thus to manage the development, developers have to depend on several other technologies which consume time.

5.What are the feature of ReactJS?
1. JSX
2. Components
3. One direction flow (Unidirectional Flux)

6.What are the Advantages of ReactJS?
• Uses virtual DOM which is JavaScript object which will improve apps performance.
• Can be used on client and server side
• Component and Data patterns improve readability.
• Improves SEO Performance
• Can be used with other framework also.

7. How the parent and child components exchange information?
. They simply make use of them through props

8.Give one basic difference between props and state?
Pros are immutable while the state is mutable. Both of them can update themselves easily.

9.How do you tell React to build in Production mode and what will that do
Webpack's DefinePlugin strategy to set NODE_ENV to production

10.When would you use a Class Component over a Functional Component?

If your component has state or a lifecycle method(s), use a Class component. or else, use a Functional component.
Adding nodeman for refreshing

11.What are controlled and uncontrolled components?
There are components in the ReactJS that maintain their own internal state. They are basically considered as uncontrolled components. On the other side, the components which don’t maintain any internal state are considered as controlled components in ReactJS. Controlled components can easily be controlled by several methods. Most of the React components are controlled components.

12.What are pure functional Components?

Traditional React Components as we have seen so far are making a class with class Example extends React.Component or React.createClass(). These make stateful components on the off chance that we at any point set the state (i.e. this.setState(), getInitialState(), or this.state = {} inside a constructor()). 

13.Is it possible to use the word “Class” in JSX. Why or why not?
No, it is not possible in the JSX. This is because the word “Class” is a reticent (occupied) word in the JavaScript. However, you can use you are free to use the word “ClassName”. If you use the word “Class” the JSX will be translated to JavaScript immediately.

14.What do you know about React Router?

Rendering the components is an important task in ReactJS. React router is used to decide which components is to be rendered and which one should not. It also performs dictation during several activities.

15.What do you know about synthetic events?

ReactJS is capable to simply transform original events of browsers by monitoring the behavior of browser. This is done to make sure that events have logical properties beyond the browsers that are different. Actually, they act as cross browser envelope around the logical event system of the browser.

16.What are the features of React? 

Major features of React are listed below:

It uses the virtual DOM instead of the real DOM.
It uses server-side rendering.
It follows uni-directional data flow or data binding.

Interview Questions for AngularJS:

1.How do you share data between controllers?
Create an AngularJS service that will hold the data and inject it inside of the controllers.

2.What is the difference between ng-show/ng-hide and ng-if directives?
ng-show/ng-hide will always insert the DOM element, but will display/hide it based on the condition. ng-if will not insert the DOM element until the condition is not fulfilled.

3.What is a digest cycle in AngularJS?
In each digest cycle Angular compares the old and the new version of the scope model values.
We can also use $apply() if we want to trigger the digest cycle manually.

4.Angular 1.4 to Angular 1.5
Changing .directive to .component to adapt to the new Angular 1.5 components.

5.What is the difference between one-way binding and two-way binding?
– One way binding implies that the scope variable in the html will be set to the first value its model is bound to (i.e. assigned to)
– Two way binding implies that the scope variable will change it’s value everytime its model is assigned to a different value

6.Explain what is a $scope in AngularJS
Scope is an object that refers to the application model. It is an execution context for expressions. Scopes are arranged in hierarchical structure which mimic the DOM structure of the application. Scopes can watch expressions and propagate events. Scopes are objects that refer to the model. They act as glue between controller and view.

This question is important as it will judge a developer's knowledge about a $scope object, and it is one of the most important concepts in AngularJS. Scope acts like a bridge between view and model.

7.What are Directives?
Directives are markers on a DOM element (such as an attribute, element name, comment or CSS class) that tell AngularJS’s HTML compiler ($compile) to attach a specified behavior to that DOM element


8.What is a singleton pattern and where we can find it in Angularjs?
Is a great pattern that restricts the use of a class more than once. We can find singleton pattern in angular in dependency injection and in the services.

9.What is an interceptor? What are common uses of it?
An interceptor is a middleware code where all the $http requests go through.

10.$watch  usage This can be achieved by using $watch function in the controller.

How to add dependencies 
Have u heard about gulp , yarn , bower, eslint , editorconfig,yml 

