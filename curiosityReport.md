# Curiosity Report: Automated Accessibility Testing

---

## Why I'm interested

I got a BYU job where I became the accessibility specialist and was supposed to check accessibility for BYU's websites. I did it all by hand and made websites and all the files on them accessible for those with accessibility needs. As I did it all by hand I was wondering if it could be automated or what processes could be streamlined. I got a different job and never got to explore the possibilities of automated accessibility testing! This was my chance to explore the automation of the process.

## What it is

For the general population, you do what you want on a website and leave. There are groups of people who need tools to help them see and interact with a web page. Some people are color blind and need extra contrast between colors to help them understand the page. Other people are blind and use a screen reader to read out and navigate the web page. The process to make a page accessible involves updating images, text fields, URLs, and any file hosted on the site in order to support these accessibility tools. It is generally a long and tedious process where someone has to manually test colors, links, and navigation with the screen reader. With recent AI advancements I wonder if there are tools out there that can help speed the process up!

## Experimentation

There are a few tools out there that I already know about so I was researching ones that I didn't already know about and ones that work with AI to automate things. Here's 2 I looked at

- https://www.powermapper.com/products/mapper/
- https://accessibe.com/

### Powermapper SortSite Tool

Powermapper does a great job at putting everything into one click. True automation reduces overhead for the user or client and they seem to do well at it. It seems like they've created a product that combines the automation of playwright to test UI and the principles of accessibility that is recognized in a tool like WAVE or Accessibe. It also helps to optimize per search engine or browser so that the site doesn't load slower on one browser. Something that seems unique about this product is the wide range of elements that it can test. Their own site lists these out pretty well:

<img width="888" height="280" alt="image" src="https://github.com/user-attachments/assets/09c8339b-c57d-41dd-aca4-00aa7c0c4aea" />

- HTML for issues like broken links, spelling mistakes and accessibility issues
- CSS for styling issues like poor text contrast and incompatible CSS properties
- Images for issues like corrupt images and flashing GIFs that trigger seizures
- JavaScript to apply DOM changes to find problems created by scripting
- PDF for broken links, untagged content and missing ALT text
- Office documents for broken links
- Media to find movies or audio that interfere with screen readers

Their pay model is also nice, allowing you to buy the desktop app through a one time license instead of a subscription. This also allows universities or companies or governments with sensitive information can run the software in a secure, controlled environment without accessing the cloud.

### Accessibe Widget

Accessibe comes at the WCAG accessibility guidelines differently. It is a widget instead of a desktop app. This means it will run in your browser and add an overlay, showing you everything that works and doesn't work live. It allows you to edit on the go and get live updates. It uses AI to analyze, give suggestions, and apply adjustments. It seems to be geared more towards the non-technical site owner who needs to fix something and eosn't have a QA and dev ops team to fix it.

**Here's a couple strengths I've identified:**

- it won't update source code, separating the accessibility from the developer and giving it to the UI
- it lets you test for different disability types individually, letting you focus on one set of needs at a time
- it won't slow the site down trying to load extra things, it loads asynchronously in the browser
- the set up is really easy, making it easy to use right away
- the toolbar on the front end is nice, allowing live changes
- it fixes bugs as you go instead of giving you a list of things to fix
- when you set it up it assigns you a real person to walk you through the basics of accessibility and using the tool, though I skipped that because I'm just poking around for now

**I've also found some weaknesses:**

- because it doesn't change the source code, if major changes are made then the accessibility needs to be re-done
- you pay based on the traffic that your site receives and on a monthly subscription based model
- it was fined 1 million dollars in 2025 for false advertising and false claims about fixing everything with AI in 48 hours
- accessibility advocates don't like it

### WAVE Chrome Extension

This extension is easy to install and overlays on top of the page identifiable icons that tell you what accessibility items are already on the page. It sorts the elements out by errors, contrast errors, alerts, features, structural elements, and ARIA elements. It also allows you to see the WCAG guidelines applying to each requirement and check the reading order of the page too. It was made by Utah State University too so that's cool!

---

## Experiments

I applied the Accessibe tool to JWT pizza to test it. All you need to do is click on the button and mess with the settings. Something I learned from testing the tool was that it only changes things on the client's side. I thought this could apply changes, but I quickly realized that because it isn't changing the source code it is all caching and cookies from the browser side to remember my accessibility preferences. It provides lots of options and would help people to use my site without me changing things, but that puts more on the user. It feels a lot more like a quick fix than a permanent solution.

1. add the following line of code to your base index.html
   - <script> (function(){ var s = document.createElement('script'); var h = document.querySelector('head') || document.body; s.src = 'https://acsbapp.com/apps/app/dist/js/app.js'; s.async = true; s.onload = function(){ acsbJS.init(); }; h.appendChild(s); })(); </script> 
2. click on the blue guy in the bottom right corner on the new site
3. edit the options to your liking

<img width="1898" height="981" alt="Screenshot 2026-11-30 230903" src="https://github.com/user-attachments/assets/92627b4d-624a-4dee-9d52-11f493cce4bb" />

I also tried the WAVE evaluation tool, a Chrome extension that analyzes the page's aria elements, colors, and other accessibility features. Overall it makes the page feel really cluttered by adding all the elements in the middle. It's helpful for seeing what's wrong and seeing what rule it's breaking, but it mostly just gives you a list instead of suggesting ways to fix it. If you are looking for state of the art automated testing, then this isn't the tool. It also seemed to mess with the styling and some of the colors on the page even though styles was turned on.

1. install the extension from the extension store
2. enable it from the browser bar
3. analyze the results given
<img width="1887" height="977" alt="image" src="https://github.com/user-attachments/assets/dd5afaea-f2b1-4dd8-a608-bef57567b074" />

I tried one more tool that I didn't write about because it's an existing tool and doesn't support automation. Google's lighthouse developer tool analyzes the page and tells you how fast it loads and tests basic accessibility too. It took a few clicks to get to and only analyzed one page, taking about 30 seconds. It was hard to use and doesn't seem like the state of the art technology that I was hoping for in automated accessibility testing.

1. right click and inspect the web page
2. go to the top and find lighthouse under the tools
3. pick the options and analyze the page (run the tool)

<img width="1905" height="940" alt="Screenshot 2026-11-30 230850" src="https://github.com/user-attachments/assets/18d10322-85a4-4439-8803-088cfec7ef02" />

---

## What I've learned

Overall I've discovered that the paid tools seem to be really nice and that the free tools are clunky. There's not much in between. I also know there are a lot of accessibility rules out there to follow and that it was helpful to have references to the rules I need to follow as I was trying to learn more about these accessibility standards. I liked that element from the WAVE tool, though I would have liked to have tried the PowerMapper SortSite tool and see some of its suggestions. It looks a little older in the screenshots and reviews I've seen, but a lot of people really like it. The accessibility community seems to respect the company more too because of the history that they've had doing good things. I wonder if I started an open source project that started integrating AI and accessibility tools if that could gain some traction. I would probably build it with the app download feature like PowerMapper, the references to WCAG guidelines like the WAVE tool, the latency checks of Google's lighthouse, and an easy click button like Accessibe. There were features I liked in each part, but overall I'm not finding the specific type of thing I'm looking for. I think that means I've found a way I can put a product out there to bless lots of people because of the skills I've learned in this class. I would like to work on something like this as a personal project and figure out what else I can add.
