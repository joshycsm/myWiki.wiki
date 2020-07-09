pros and cons of react!

know react basics in this section!

We will build react commerce act. learn react router, adding redux so ready to scale and add payments using a stripe api.

have a fully fledged user commerce apt. use firebase!

Key points:

Redux to store state, React Router to move between pages, and stripe to actually make online purchases. learn react basics. work on react project. after fundamentals buidling main components of application, we introduce to advance topics of css in js. styled components! Redux-saga to handle asyncronous data, learn hooks, context api and graphQL. done alot in application. implement firebase and stripe backend so app can process payments. design patters! performance scale application make performant! PWA and implement app as progressive app and use jest for testing!!!

skills acquired. an app that implements all of these. learn when to use redux when to use context api. make smart decisions with any react app. go zero to mastery and throw in jokes! new or advanced, let's learn it! online community is real good 40k developers chatting every day help each other out work through programs together and discuss latest and greatest in programming. 

Let's get started!

React Concepts. Best of the Best!

What problems does it solve? Why it makes front end development easy? What principles do we need to learn to be better than the average react developer. foundation for best practices. goal to be a react developer to think on your own. make good architechural decisions and lead projects vs just following tutorials.

there are a few important principles. Why React? Before React. UI Layer. Declarative. Unidirectional Data Flow. Component Architecture.

new to React? some principles will be difficult but we will keep revisiting them. may learn a thing or two so hang in. Be able to explain to other programmers the benefit of reACT WITHOUT even typing a single line of code.

React.js came out in 2013 but what did we have before? The frontend landscape had html display text js for interactivity on the website css styles. simple form to send to the backend to store info. say click link, wwe request new html file and new page from the server and gets sent to the frontend and that's how it worked for many years. 

Problem is all of this run on different browsers by different developers. As we wanted to use more and more javascript had to account for all these different browsers that sometimes work differently and had to have our javascript accomodate for this. thus, jquery.

in dom can remove elmeents and update elements back in the day didn't have this had a unified easy api. instead of developer figure how to work with dom in diffrent browsers, jquery solved to take care of that for us. manipulate the dom however you want with a specific jquery syntax. started getting massive applications to log in look at message feed, chat with friends! libraries like backbone.js came up. allowed us to organize javascript files. easier to work with dom birth of single page application. use to have html files for each page. request from server specific files containing jquery each time we click on link for js html css. ajax had different system. focus less on html and alot more on javascript. instead, applications act like more desktop application. only load the file once. 

In 2010 angular.js created by google made it easier. allowed to build large applications by building containers. had alot of power since built by google. large js files organized into containers. better containers liek controllers views models... modelviewController. idea of organzizing code for teams as team get larger. as things get bigger and bigger more must happen. more and more complexity. framework like angular come out data flowing everywhere hard to find bugs. more and more people and growing lines of code and developers working on app more and more issues creating errors pointing to each other and couldnt keep up so needed to change code base. need good architechure think how we organize manipulate code and how data flows through our program. solution in 2013 released React to developer community!!!

really really good!

React developed a whole new way to build frontend applications. way angular architect didnt allow good applications to be built. call it angular with js. ppl moved to react. rebuilt entire library and so facebook backed react. most popular frontend tool with most job demand use by airbnb twitter pinterest walmart. gretest principle made what it is today. uber netflix reddit wix paypal stripe tumbler!!! What principles made react so great from just facebook to deveopers all over the word!

Success of Reactd comes down to 4 things

1. Dont touch the dom i'll do it!
this was imperative programming. directly change specific parts of your app.
hey if user is logged in change the icon to the user profile. also show profile page. js goes and updates dom to show profile page modify dome to show friends and display chat after 5 secs. prob is see relationships between events and edge cases.
more declaraitve approach came up! takes long time for dom chage to happen. repaint change elmenet and add it and reflow. changing dom was very expensive operation. react takes care of best way to change dom so just declare me how you want app to look! react will hold javascript object show how things will look! react just says show me how to make page look. never touch dom just tell me what page should look like. declarative paradigm is this! this is the state or how data should look! don't have to directly one by one say how it should work. just this is state of app and react does it for us. all different states accounted for in one big javscript object to show how our app should look. less complexity better code quality and faster developer times. build interfaces without touching the dom! react to it and change everything so get the display you want!

Com
2. Component Architecture-
2. Building websites like lego blocks. reusable components!
ie navigation component. and compenent surrounded by another componeent. small or large can be used in different places. can move to different projects and reuse them. just plain javascript functions.

use react developer tools from chrome store! Bu9ild basic to do list!
react date picker componenet!
3. One way data flow!
3. Unidriectironal data flow!
React is just a javascript library that allows us to create interactivity for our website. all data within state! this idea of components! weire html inside js files. state works with components called JSX HTML like syntax inside JS. give react library compnents we built and state of our application. think of it as a function. react library is a function. create a virtualdom. javascript version of the dom! installed react plugin to display something that looks like elements tab but isn't exact but really a js object. state / data has to change in our map. say we click on button, react is going to intercept that and say hey someone clicked the sign out button. how we gonna change the state. we will make isloggedin to false. combine new state and components and update dom. data only flows one way. virtual dom/ js object. as soon as state changes will trickle down info to change things. data can never move up. state can live in different components and so data can never go up! best to see it in code! explore and revisit one way data flow! key takeaway of having this restriction of data going down from state of application... state change trickles down to different components is restriction on how data can move. so easy to debug code! can see where state logged in lives. and so can see where bug lives. only look where data exists...state. and where it flows through..down only... data down... actions up! unlike arrows and pints in angular app things get confusing so fast!

4. UI Library.. UI, the rest is up to you!
remember angular came with things built in... a framework... tons of containers and tools necessary to build appliaciton. if cook you get knives pots pans drawers...this is how you cook opinionated....
only work with view. user interface. can use other modules libraries customized to your needs. not like kitchen but stove to cook soup on. everything like knife cutting board spoon is all up to you to make your soup. learn once use on everything! which technology stack is ok. rest is up to you!only focus with ui so can move to other places other then web. can have different robots focusing on diffrernt views.. hey change this ui... have react native possible! change view in an ios app android app... may not know anyting about dom only need to know views in the mobile app. app360 VR apps! this robot focus. mac os etc.. terminal command prompt... just worte on browser can build desktop vr mobile applications. cross platform took off with react! import core react library and react dom library ( only interactwith web browswer)!

How to be a great developer?

Lots of libraries taken similar concepts . not all , but some. angular rebuilt. vue. react. react had initial jump and still most popular library with most job demand!

havent writtencode... key things we encounter in course!
1. Declarative, jsx, components, state, props, virtualDOM. React is a declarative paradigm! give it some state, components with something called jsx sometimes jsx receives properties called props. give it a state declarative in a virutaldom libraryt o update!

Best React developer will come down to good senior developer
1. Decide on components! what is a compoenent? how much we want to break down the componeent? how do we build these reusable components as we see? Decide how to break down the app into different components is a very important skill!

2 decide the state and where it lives? Where to put state or in multiple locations very important in architecting app. place state in appropiate component!

3. What changeds when state changes. What to rerender? has huge affects on performance!

WEb devloper monthly!

Section overview.. react basics...! skip this entire section if know react basics... we will deploy on github pages! a bit easy.. determine what direction you want to go... build basics so can build ecommerce application using react! few assumptions! know how to use terminal slash commmand prompt... sublime text or vs code works! or whatever! code along!
install node and create react app!
need version 10.16.9 LTS or higher... can user nvm.. node version manager.. can switch from terminal. easy way to just download node from node.js website!
install create react app! react.js to docs.. create a new react app!
update npm 5.2+!
using version 16.8!...

npx newer... version 15.6 older require npm install -g create-react-app then just create-react-app...
now in newer version is npx create-react-app!

can use codesandbox if necessary!

when learn libraries frameworks or tools like react best to look at documentation!

docs best place to start!

main concepts covered in react but way to learn library not like reading dictionary but understand how to build bigger apps how to architect app. instead of learning dictionary learn principle and concepts that allow us to do advance things and build real life applications. set up environment build first app will be fun!

Create REact App!
`npx create-react-app`
`cd my-app`
`npm start`

webpack and babel to do it yourself!

`nvm install 10.15.3`
`nvm use 10.15.3`
create react building out are project.. the webpack babel..etc
``