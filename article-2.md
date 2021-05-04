# CSS vs SCSS

## Cascading style sheets (css)

CSS is a styling language that is used by front-enders (developers) for website development, It is being used to make website more attractive and it is one of the three fundamental keys of web development, the other two are: Javascript and HTML

## CSS syntax

```CSS
p {
 color: blue;
 font-size: 2rem;
 text-decoration: underline   
}

```

This example will decorate the p tag within our DOM (Document Object model), the P (paragraph) tag will have a color of blue, font-size of 2rem (32px) and it will have a underline as decoration.

### Advantages of CSS

1. Consistency: Everyone that is starting with web development is going to use CSS, and knows the basic of CSS, because of this CSS is the tool to use evrywhere on any website.

2. Easy: Learning CSS is easy to learn and cimplifies website development, all the css code is in one file and that the same place.

3. Speed: CSS is very fast in speed, when the browser loads it acually loads the CSS earlier then the rest, CSS is very lightweight to use since it is only text written to make something more attractive.

4. Responsive: In 2021 responsiveness is a must for every website, a website needs to be accesbiel from any kind of device that the user is using.

5. Crawl: CSS helps in enabling SEO for your site. By incorporating CSS into your web pages, it make it easier for the search engine to locate your page in the search result [Google SEO, Mobile first](https://www.frankwatching.com/archive/2015/04/02/googles-seo-update-is-je-site-al-mobile-friendly-checklist/)



### Disadvantages of CSS

1. There are many versions of CSS like: CSS1, CSS2, CSS2.1 & CSS3, if you are new to CSS this may something that can cause confussion on what kind of version the best is to begin with.

2. Cross-browser: If it works on one browser, it doesn't mean that it works on every other browser, there are diffrent browsers that can see read the CSS otherwise then the other browser for example: you have a Chromium browser and a 'Firefox browser' witch is not a chromium browser, the CSS may be confussing for the browser and is displaying something else then your browser you are testing with.


## Sassy cascading style sheets (SCSS)

SCSS is a preprocessor language that is interrupted or compiled into CSS. It is a special type of SASS(Syntactically Awesome Style Sheets). Scripting of SCSS is done in Saasscript. SCSS contains all the features of CSS with a few extra added on speciality features as well.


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

1. With SCSS you are writing less css code, because you can nest your code

2. It has good documentation that you can find [here](https://sass-lang.com/documentation)

3. It is compatible with all versions of CSS (written here above)


### Disadvantage of SCSS

1. Debugging SCSS is twice as hard as programming

2. Larger CSS files, Since you can import diffrent SCSS files with each other everything is nested somewhere else wich can use to larger CSS files

3. Loss of benefits: Using Sass may cause losing benefits of the browser's built-in element inspector



## Comparing CSS with SCSS

1. SCSS is using less code then CSS because of that the code is being loaded faster

2. SCSS supports nesting

3. If your project is growing with a big scale, the downside of CSS is that you can't really see that well where you had written that piece of code (styling)


> Styling with SASS = 150% increase in productivity (when compared to CSS)

[quote from](https://youtu.be/G_Dolh3BL6g?t=52)



### Sources

Casey, K. (2021, April 23). Difference between CSS and SCSS. Codersera.Com. https://codersera.com/blog/difference-between-css-and-scss/

Hussey, B. (2016, December 8). Sass vs. CSS: Which is Faster!? Let’s race them and see. YouTube. https://www.youtube.com/watch?t=52%29&v=G_Dolh3BL6g&feature=youtu.be

