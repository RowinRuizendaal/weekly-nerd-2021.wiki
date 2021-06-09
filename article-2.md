# CSS vs SCSS

During my study, the first thing that we are taught is basic CSS, how to style a website and how to make it responsive with media queries or using flexbox/grid, but when I did my first internship I discovered that companies are using SCSS, which had me a bit confused because SCSS looked a lot like CSS and it did not make sense for me whether I should be using CSS or SCSS, in this article I will discover what the advantages or Disadvantages are with CSS & SCSS.

## Cascading style sheets (CSS)

CSS is a styling language that is used by front-enders (developers) for website development, It is being used to make the website more attractive and it is one of the three fundamental keys of web development, the other two are: Javascript and HTML

## CSS syntax

```CSS
p {
 color: blue;
 font-size: 2rem;
 text-decoration: underline   
}

```

This example will decorate the p tag within our DOM (Document Object Model), the P (paragraph) tag will have a color of blue, font-size of 2rem (32px) and it will have an underline as decoration.

### Advantages of CSS

1. Consistency: Everyone that is starting with web development is going to use CSS, and knows the basics of CSS, because of this CSS is the tool to use everywhere on any website.

2. Easy: Learning CSS is easy to learn and simplifies website development, all the CSS code is in one file and that the same place.

3. Speed: CSS is very fast in speed when the browser loads it actually loads the CSS earlier than the rest, CSS is very lightweight to use since it is the only text written to make something more attractive.

4. Responsive: In 2021 responsiveness is a must for every website, a website needs to be accessible from any kind of device that the user is using.

5. Crawl: CSS helps in enabling SEO for your site. By incorporating CSS into your web pages, it makes it easier for the search engine to locate your page in the search result [Google SEO, Mobile first](https://www.frankwatching.com/archive/2015/04/02/googles-seo-update-is-je-site-al-mobile-friendly-checklist/)



### Disadvantages of CSS

1. There are many versions of CSS like CSS1, CSS2, CSS2.1 & CSS3, if you are new to CSS this may something that can cause confusion on what kind of version the best is, to begin with.

2. Cross-browser: If it works on one browser, it doesn't mean that it works on every other browser, there are different browsers that can see read the CSS otherwise than the other browser for example you have a Chromium browser and a 'Firefox browser' witch is not a chromium browser, the CSS may be confusing for the browser and is displaying something else then the browser you are testing with.


## Sassy cascading style sheets (SCSS)

SCSS is a preprocessor language that is interrupted or compiled into CSS. It is a special type of SASS(Syntactically Awesome Style Sheets). Scripting of SCSS is done in Saasscript. SCSS contains all the features of CSS with a few extras added on specialty features as well.


## SCSS syntax

```CSS
.quiz {
    .container {
        .correct {
            margin-top: 2rem;
            background-color: #00A994;
            padding: 0.8rem 1rem;
            border-radius: 0.5rem;
            color: white;
            opacity: 0.9;
            margin-bottom: 2rem;
            &::before {
                content: 'i';
                color: white;
                background-color: #00A994;
                display: inline-block;
                text-align: center;
                width: 1.5rem;
                height: 1.5rem;
                border-radius: 1.5rem;
                margin-right: 0.5rem;
            }
        }
    }
}
```

### Advantage of SCSS

1. With SCSS you are writing less CSS code because you can nest your code

2. It has good documentation that you can find [here](https://sass-lang.com/documentation)

3. It is compatible with all versions of CSS (written here above)


### Disadvantage of SCSS

1. Debugging SCSS is twice as hard as programming

2. Larger CSS files, Since you can import different SCSS files with each other everything is nested somewhere else which can use for larger CSS files

3. Loss of benefits: Using Sass may cause losing benefits of the browser's built-in element inspector



## Comparing CSS with SCSS

1. SCSS is using less code than CSS because that the code is being loaded faster

2. SCSS supports nesting

3. If your project is growing on a big scale, the downside of CSS is that you can't really see that well where you had written that piece of code (styling)


> Styling with SASS = 150% increase in productivity (when compared to CSS)

[quote from](https://youtu.be/G_Dolh3BL6g?t=52)


## my opinion about CSS or SCSS

I think the best way to start programming is to start with HTML/CSS and javascript, CSS contains the basics that almost everyone knows when they are starting to work for a company as a programmer/front-ender, besides that everyone knows it CSS is a lot bigger and difficulties then you think! Each time they are updating new things about CSS, for example, have you ever heard of: ```.marker: {} ``` or anything within this [list](https://css-tricks.com/almanac/properties/) it contains a lot of 'unknown things' even the day today, I don't know all of the properties that CSS has to offer.

So I think the best way to start is when you are new and learning CSS, if you get the hang of CSS it is possible to migrate to SCSS, when you are using SCSS for this first time you will notice that it is a big difference on how to use them both.


## My experience with SCSS during the minor:

To begin with, SCSS I've downloaded a new [visual studio code plugin](https://marketplace.visualstudio.com/items?itemName=ritwickdey.live-sass) which granted me the power of SCSS without download any packages, the plugin allowed me to write SCSS and compiled it, and built it in a separate CSS file. if you are curious about the CSS file that was built you can check it out here:

[SCSS compiled](https://github.com/RowinRuizendaal/Multiplayer-Snake/blob/feature/individual-project/public/css/main.css)

[SCSS source](https://github.com/RowinRuizendaal/Multiplayer-Snake/blob/feature/individual-project/public/css/main.scss)

![sql](assets/scss-1.png)

An example of SCSS

![sql](assets/scss-2.png)

An example of the SCSS being compiled to CSS

As we can see the CSS file is getting bigger and bigger, while writing SCSS keeps a better overview, provides sometimes a fallback for browsers, this way we can write faster CSS than we could do it before.

## Usage of variables 

### css

```css
:root {
  --main-bg-color: brown;
}

section {
    background-color: var(--main-bg-color)
}
```


### SCSS

```scss
$background: brown

section {
    background-color: $background
}

```

### SCSS functions

SCSS also supports the use of custom functions that accept the parameter and are used to prevent unused repetitions, these functions are known as mixins

```scss
/// Return a copy of $list with all elements for which $condition returns `true`
@function remove-where($list, $condition) {
  $new-list: ();
  $separator: list.separator($list);
  @each $element in $list {
    @if not meta.call($condition, $element) {
      $new-list: list.append($new-list, $element, $separator: $separator);
    }
  }
  @return $new-list;
}

```

```scss
SCSS SYNTAX
@mixin reset-list {
  margin: 0;
  padding: 0;
  list-style: none;
}

@mixin horizontal-list {
  @include reset-list;

  li {
    display: inline-block;
    margin: {
      left: -2px;
      right: 2em;
    }
  }
}

nav ul {
  @include horizontal-list;
}
```

will be in CSS:

```CSS

nav ul {
  margin: 0;
  padding: 0;
  list-style: none;
}
nav ul li {
  display: inline-block;
  margin-left: -2px;
  margin-right: 2em;
}


```

### if statements in scss

```scss
@mixin square($size, $radius: 0) {
  width: $size;
  height: $size;

  @if $radius != 0 {
    border-radius: $radius;
  }
}

.avatar {
  @include square(100px, $radius: 4px);
}

```

## Error in SCSS

```SCSS

@mixin reflexive-position($property, $value) {
  @if $property != left and $property != right {
    @error "Property #{$property} must be either left or right.";
  }

```

## Warn in SCSS

```scss
@mixin prefix($property, $value, $prefixes) {
  @each $prefix in $prefixes {
    @if not index($known-prefixes, $prefix) {
      @warn "Unknown prefix #{$prefix}.";
    }

    -#{$prefix}-#{$property}: $value;
  }
  #{$property}: $value;
}

.tilt {
  // Oops, we typo'd "webkit" as "wekbit"!
  @include prefix(transform, rotate(15deg), wekbit ms);
}

```

As we can see we have unlimited choices within SCSS, this will prevent us from error handling when the project is getting bigger and bigger, also it will be handy for new developers who access the stylesheet for the first time, they will be provided with feedback, this will cause a reduction of time while debugging CSS. Meanwhile, in CSS it can take a bit longer for us to find that specific bug.


So you might wonder if I preffer CSS or SCSS, well after I did my research I found out that SCSS can do alot more than just CSS, SCSS also has alot of features wich I never heared of before and I will definitelly try these ones out later.

I think the use of SCSS is much better for growing projects and is handy to maintain structure in your projects, CSS seems more like a styling thing to have for a personal project.

### Sources

Brad Hussey. (2016, December 8). Sass vs. CSS: Which is Faster!? Let’s race them and see. YouTube. https://www.youtube.com/watch?t=52%29&v=G_Dolh3BL6g&feature=youtu.be

Casey, K. (2021, April 23). Difference between CSS and SCSS. Codersera.Com. https://codersera.com/blog/difference-between-css-and-scss/

Sass: Functions. (n.d.). Https://Sass-Lang.Com. Retrieved June 7, 2021, from https://sass-lang.com/documentation/values/functions

Sass: @mixin and @include. (n.d.). Https://Sass-Lang.Com/. Retrieved June 7, 2021, from https://sass-lang.com/documentation/at-rules/mixin



