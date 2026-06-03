# Frontend Mentor - Clipboard landing page solution

This is a solution to the [Clipboard landing page challenge on Frontend Mentor](https://www.frontendmentor.io/solutions/responsive-landing-page-VcIRchcsnt). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

  - [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
  - [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Author](#author)

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size
- See hover states for all interactive elements on the page

### Screenshot

![](./screenshot.jpg)

### Links

- Solution URL: [solution URL ](https://github.com/moussaoui1228/clipboard-landing-page-master)
- Live Site URL: [ live site URL](https://clipboard-landing-page-master-seven-azure.vercel.app/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned
#####1-remember divs are your best freind my dear 

#####2- this takes the element and spread the space equally between them
 ``` css
  justify-content: space-between ;
```

#####3-  this is magic it allow to the element to take the heigh view of the screen when there is space is there is not space it will act notmally 

```css 
min-height: 100vh;
```
it acts like this

#####On normal and large screens: The browser says: "I must be at least 100% of the viewport height." Since your text and buttons fit easily, the browser stretches .page1 to fill the entire first screen. This pushes .keep-part down below the fold, perfectly out of sight until you scroll!
#####On extremely short screens: The browser says: "I must be at least 100% of the viewport height, but since the screen is so short and the content is too tall to fit, I will expand vertically to let the content flow naturally." No squishing!


#####4- this are you helper to align the elements in a colomn or a row  never forget them
```css
    display: flex ;
    flex-direction: column;
    align-items: center;
```


#####5- this spreads the margin aqually 
```css
    margin : auto ,
```

#####6-  better to use % then the px this last one exiges a steady measurment never to break however the % is flexible 

#####7- remeber When you set flex-direction: column:

The Main Axis is vertical (top-to-bottom): So justify-content now controls vertical spacing.
The Cross Axis is horizontal (left-to-right): So align-items now controls horizontal alignment!


#####8- 
The Concept: Natural Content Width vs. Equal-Width Columns
By default, when you put elements inside a Flexbox row, the browser calculates the width of each element based on the content inside it.

The Problem: Look at the paragraphs inside your three columns. The "Create blacklists" paragraph has a lot of words, while the "Sneak preview" paragraph is very short. Because the content lengths are different, the browser makes the "Create blacklists" column very wide, and the "Sneak preview" column narrow. This unevenness is what makes them look completely unaligned!
The Goal: We want all three columns to have the exact same width, regardless of how much text is inside them.
Hint 1: Sharing Flex Space Equally
How can we tell Flexbox that the three children should divide the available width of .supercharge-icons into three equal parts?

What to think about: In Flexbox, child elements have a property called flex which controls how they grow and shrink to share space.
What to try: Try targeting your three column classes in style.css and setting their flex property to 1. You can group them like this:

```css
.blacklist, .text, .preview 
    flex: 1;
```

This tells the browser: "I want all three columns to grow and share the available space equally (1 part each)."


## Author

- Frontend Mentor - [@moussaouisarah](https://www.frontendmentor.io/profile/moussaoui1228)
