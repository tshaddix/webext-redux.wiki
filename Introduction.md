This package is a basic utility library for building Chrome Extensions with [React](https://github.com/facebook/react) and [Redux](https://github.com/reactjs/redux). It aims to be as hands-off as possible, allowing developers to integrate it into existing extensions without changing their build process, project structure, etc.

## Core Idea

I went over the motivation and architecture in [a talk](https://www.youtube.com/watch?v=k88OIWJENgE) at [SoCal React](http://www.meetup.com/socal-react/). If you'd rather read than watch the talk, I will discuss the core ideas below.

### Chrome Extension Architecture

I'm going to assume that you're familiar with the [basics of Chrome Extensions](https://developer.chrome.com/extensions/overview). If you are, then you're familiar with this problem:

![](http://i.imgur.com/INi6hUn.png)

Chrome Extensions can be composed of multiple UI-pages and content-scripts. Every time a new tab is launched, a new content-script is injected into the page. Every time a Popup is opened, an entirely new instance of the app within the popup is built. This makes state management particularly painful. The only part of a Chrome Extension which persists with the lifetime of the Chrome browser is the *background page* (a.k.a the *event page*).

The Chrome team is very aware of these limitations, and built in the functionality of [Message Passing](https://developer.chrome.com/extensions/messaging), which allows data to be passed between non-persistent pages (such as content-scripts and popups) and the background page:

![](http://i.imgur.com/u707gsn.png)

This pattern lends itself to a familiar architecture. The UI-pages and content scripts act as UI components, while the background page can be considered the application state store:

![](http://i.imgur.com/iB2Q2Ax.png)

Taking this a step further, we can architect our extensions around React for our UI components, and Redux for our application state store. This package aims to make this extremely simple.

### react-chrome-redux

TBC

![](http://i.imgur.com/KJiwWmf.png)