## Buildinamsterdam

### Fenna de Wilde, Creative developer Build in Amsterdam

> We build digital flagships stores

Fenna told us about the specific case: Mamut, where they went on expedition with Dani Arnold where they were going to Sibearia to get content for the new website for Mamut to promote their clothing. With the content they got from the expedition, it was time to make a design and make the design to a reality.

### Strategy

#### Inform about the product

#### Wireframes


### Stack

- NextJS
- Contentful
- Vercel

### Challenges:

- 6 weeks to make a working website
- Animations at 60 FPS


### Key principles:

- Use opacity or transform
- Avoid layout trashing (Occurs when Javascript repeatedly writes and then reads from the DOM causing a document reflow)
- Animate with a RAFloop (a single reflow-and-repain cycle for simultaneous animations, Stops in inactive tabs)
- Stop everything out of view intersection observer API (Lazy load media, pause videos, pause animations, hide fixed elements)


### some notes

- optimize for browsers
- transform: translateZ or translate3d to trigger GPU
- visibility: hidden instead of opacity: 0 can be a live safer
- Performance tab can be useful to check your frames/second and animation phases

