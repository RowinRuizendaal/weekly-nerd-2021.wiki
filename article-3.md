# CSS is more difficult than you think

For new front-ender css seems simple and pretty straight forward, what they don't know is that CSS can sometimes be more trickier then javascript/php or any language itself, there are alot of diffrent options and each option has their own problem. Ultimately, you may have to consult a lot of resources to fix something. Styling one element on a global level is easy. But when does it get difficult?


## Debugging your css

Css is a error-friendly language wich means that you can make mistakes within your css file and the browser shows it without showing you an error or something else, that may be cool since you can't break anything really but at the other side this makes it alot more trickier.

Your code edition will tell you that you did something wrong at most of the time such as: missing a ; or }, but most of the time if you make a mistake your code editior/browser will not tell you this, so with CSS you are on your own.

You can have a look [here](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Debugging_CSS) to see what are the best things to do while debugging your CSS code.

## Browser support(s)

With the arrival of new CSS features such as grid, flexbox, gap it means that a difficulter task is made easier for developers, but not every css property is working on all browsers, it is important to have fallbacks to cover your old browsers that does not support the new css features.

```css
@supports(--css: variables) {
     :root {
        --wit: #FFFF;
        --backgroundColor: #1a1f2b;
        --blauw: rgb(38, 114, 236);
        --roze: #e94560;
    }
}

.section {
    height: 100vh;
    background-color: var(--roze) #e94560;
}

```

You need to keep in mind with the support of '@supports', sometimes this method is less supported then the feature that you want to use, this way everything inside your `@supports` will mostly work for browsers, but some browser will have a complete other layout, missing color or anything else. Using new features that require you to write fallbacks seems useless, but within a few years all browsers will support these features. You can now use them for prototypes.

To check the what browser supports what css property you can use [canIuse](https://caniuse.com/)




## Selectors and pseudo-classes

Everyone can give a element a class or id name, but it is not nessasary that give every element a class or id that you want to style, there are alot selectors wich can style your element as you desire, classes and id's are super handy to use it also give more insight and it is better to use classes or id's when you are passing your code to someone else, so everyone knows what that line of code does and where it stands.



## Animations

CSS animations are ideal for simpel and straight forwards animations that doesn't the require the help of Javascript, animations are diffuclt to make in the begin, but if you can get the hang of it, the end result is super nice.

have a look at my favorite CSS aniamtions:

[Impossible checkbox](https://codepen.io/jh3y/pen/LYNZwGm)

[Rocket launch](https://codepen.io/jh3y/pen/rNOqzbN)


## Values and units

Besides using px and % there are alot of diffrent units to use such as: 'em', 'vw', 'rem', 'vh', these untits are scalebale for devices so using pixels of everything in your design can cause for bad scalability.





## Cascading and Inheritance

Stlying elements are not that difficult, but when it comes to write css for components and elements on a production website, you don't want to write the same code over and over for the same result, so you have to pick good classnames and declare them in a way that it is only used within that component.

```css
textarea {
    width: 10px;
}

section .input textarea {
    width: 100px;
}

.about .input textarea {
    width: 100%
}

```


You often want to style textarea the same. If you have more than 1 textarea's on your website, you only want to define the style once. If you do this consistently you will be able to reuse styles easily and your code will be as DRY as possible.

see also this [article](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Cascade_and_inheritance)

