# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS).

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

#### Desktop screenshot from live site

![desktop screenshot from live site](./screenshots/desktop.png)

#### Mobile screenshot from live site

![mobile screenshot from live site](./screenshots/mobile.png)

Add a screenshot of your solution. The easiest way to do this is to use Firefox to view your project, right-click the page and select "Take a Screenshot". You can choose either a full-height screenshot or a cropped one based on how long the page is. If it's very long, it might be best to crop it.

Alternatively, you can use a tool like [FireShot](https://getfireshot.com/) to take the screenshot. FireShot has a free option, so you don't need to purchase it.

Then crop/optimize/edit your image however you like, add it to your project, and update the file path in the image above.

### Links

- Solution URL: [Add solution URL here](https://github.com/ChauShunWai/blog-preview-card-main)
- Live Site URL: [Add live site URL here](https://illustrious-mochi-fb84b7.netlify.app/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- CSS Grid
- CSS logical properties
- CSS transition
- Responsive fluid font sizes
- [Vite](https://vite.dev/) - Build Tool

### What I learned

Every day you learn something new! There are quite a lot of gotchas that caught me off guard in this project.

1. I always knew you can't set width and height on inline element but I didn't know line-height doesn't work properly on `<span>` as well. When I was trying to recreating pixel perfect solution from the figma design. My `.tags` element was having a 17px height when font-size was 14px and line-height was 150%. I was losing my mind figuring why. Why was it not 21px? Where was the number 17 coming from? I then started to think: What is special about span that is different from div? Well, it is inline. What if I change it to inline-block? And BOOOOOM, the height is 21px again instead of 17px. I will definitely keep that in mind in later project development.

2. When display is set to inline-block, margin collapse doesn't work as intended. When I was marking the card, I put a 12px margin-block in all children within the card. Then, I realized the gap around the tag(s) is larger than the order. Soon I realized that the margin is not collapsing as intended because I set its display propertyy to inline-block. Would definitely keep that in mind.

Lastly, I learned to integrate Vite into the project by following the [Get Started](https://vite.dev/guide/) section. It's easy. You just install the devDependencies and put scripts in package.json. There are many reasons why I wanted to add Vite to the project. Minification, cache busting... The list goes on. BUT, the main one is that after the last frontendmentor challenge. I realized that if I go to {url}/readme.md, I can read my markdown file! Not just the markdown file, but EVERY file that was in the repo can be accessed by changing the URL. Lucky enough, I don't have anything important in the last project repo. No private key, no nothing. But it still made me want to start using a building tool that bundle only the needed files for me like Vite.

### Continued development

Semantic HTML and logical CSS properties are definitely something I still have to get used to. I am so used to using height, width, margin-top, padding-left... I could probably this project in minutes but I spent so much time scrolling through list of semantic HTML elements available to see if there's any semantic HTML elements I can use before resorting to div or span.

### AI Collaboration

I am just typing the code by hands (in the big 2026, soon to be 2027 LUL). Though, I used Google AI mode (just search in Google search bar and look at the AI overview) when I searched for stuff like can I use @media inside nesting CSS rule, how should I name my files, folder structure, etc.

Also, Google's AI overview helped me with an NPM error once. I couldn't run vite and it told me Windows smart app control was blocking it. Then, I immediately check when was vite@8.4.2 was released. By the time I was debugging that error, vite@8.4.2 was released only 1 hour ago, so I immediately downgraded the package to v8.4.0. And my npm scripts ran perfectly again.

## Author

- Website - [My Github profile](https://github.com/ChauShunWai)
- Frontend Mentor - [@ChauShunWai](https://www.frontendmentor.io/profile/ChauShunWai)

## Acknowledgments

Thank you Chris Burnell for creating the [clamp calculator](https://chrisburnell.com/clamp-calculator/) which helps me calculate my fluid font-size for each text preset.

Also, I copied a snippet of the [CSS Reset](https://www.joshwcomeau.com/css/custom-css-reset/) by Josh Comeau
