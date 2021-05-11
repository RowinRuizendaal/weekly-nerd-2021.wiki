### Question to be answered

You have been knocking on code 24/7 for 3 months now. Hopefully, you have learned a lot, you have been challenged regularly, you know (even better) where your limits are and how you can and want to develop further as a "frontender". Or not ...

In the different courses you have taken, techniques and methods have been discussed that a "real" frontender also does: prototypes, experimentation, complicated code, simple code, research, testing, reading, documentation, and a lot of HTML, CSS, and JS, on the client and the server. Which topics have impressed you the most? A guest speaker or a test? An insight during a Discord session with one of the student assistants? For each subject, write what you have learned and what you will bring with you as a frontender.



### Web app from Scratch

While making the assignment of WAFS, I thought to myself why are we doing it like this and why is my API key public, everyone can steal my key now and making new requests over and over which can cause to rate limit. I've learned within this course that splitting your code is the best way to write code if your code is bigger and bigger, recalling some functions that you've written earlier (re-usable). Also, I've learned something new about a hash router that I've never heard of earlier, this is quite powerful for smaller apps to use!


### CSS to the rescue

When I first started making website's, I was used a class or ID for everything that I wrote, with CSS to the rescue it has come clear that it is not necessary to do this, within this course it was the goal to not using any classes or id's so sometimes you will have weird declarations that you've never used before such as:


```CSS
:nth-child(1)

:last-of-type

```

and much more, this gave me an insight of this was the best way to do it, or it was something to think about if you need classes or ids for everything. I've come to the conclusion that it could be handy if the section/div or w/e is scoped and not used in components, you can better style it with classes if you have to re-use that certain piece of code, it gives a better overview and everyone will understand what the CSS code does. If you are not using classes or id's it can be tricky to read the CSS code, also you will have not really an idea of where that section/div is placed within the DOM.

### Progressive web app

Everything that we've learned is handy for PWA, PWA is actually almost the same that we've made before (WAFS) but this was serverside instead of clientside. The one thing that new for me was: the service worker, with this service worker I was able to make the website even work offline, with the power of browser caching I was able to cache the browser that the user visited, and re-open the cache when the user seemed to be offline. This is really powerful when you are creating websites where the internet connection is not that great or even not available.



### Browser Technologies

Browser Technologies is one of the hardest courses in my opinion because you need to think differently than before. Thinking about what loop to use, what functions, and what operators to keep everything balanced for all browsers. Looking at what browser supports gave me a better overview of what a specific browser is capable of and how outdated it was. Also, Javascript is supported differently and CSS, and the writing fallback for CSS was something new for me, I had never thought of writing this in CSS because some old browsers were outdated. This was a good insight for me to write the CSS/javascript better as that most browsers can use it.

Also supporting browsers with javascript disabled was a puzzle, sometimes it was difficult to make something that already worked with javascript without javascript, but eventually, it worked with and without javascript.


### Real-time-web

Real-time-web was a cool course, I've learned a lot during this course, it began with a simple chat app. I thought that it was more difficult to make something like that, but it turned out that it was actually pretty simple to make something like that, now that I know the basics of sockets this might come in handy for later when I am creating an app for my self with for example a chat page, where you can chat with people in different rooms, etc.

### human-centered design

I think the guest lecture of Johan Huijkman was one of the best lectures I've had for a couple of reasons: I thought that checking boxes for web accessibility was the best that you could do for people who have problems navigating through the web, but Johan told us that even if you check all the accessibility boxes your website is still not accessible for everyone.

This has come clear when I was testing with Marijn that the best solutions for accessibility are still not enough for someone with a 'handicap'
