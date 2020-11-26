Now that I searched for some information about Vue and how it works I wanted to dive more into actually coding something and fiddling around with Vue. But before I started going through the docs I thought it was a good idea to make a figma prototype for myself which I could use as example to make.

## Pre-work

I started by reading through the docs and see how Vue syntax works and how it's build up. A good thing from the docs was that it showed you all the directives with embed codepen examples so you can instantly see what the effect of something is. After reading through the first part of the documentation I fiddled around a bit more with codepen and directives. When I arrived at the installing part I was a bit lost, I saw things like Vue CLI which said 'This is for advanced people' so I stepped away from that. But there wasn't really another option. 

After spending quite some time on figuring out what and how Vue CLI works I noticed it was pretty simple, it just sets up a whole environment up out of the box so you don't have to do anything. After that I started to make a simple calculator based on a video but after that I noticed I didn't really learn a lot from it and decided to just straight dive into my own project.

## Building the basics

As I already stated above, making a Figma prototype for myself really helped me with structure and thoughts about what parts I could turn into Components. The thing that was clear to me was that I had 5 of these big slides that I wanted to use. So I thought it would be a good idea to turn these slides into their own Components. Each of these slides also had titles and a cheeky subtitle. These 2 items could be turned into their own components as well. So after that I had the basics of my application 'ready'. 

There were 5 slides where you could scroll through and they all had their own title + subtitle. Styling got along very nicely as well, not it was time to add more functionalities + the integration of D3 into the project. 

## Pull in D3

At the end of the second week I had already set up a pretty basic application with slides. I started implementing D3 in a really basic way, I got the data from the function that returns the data and then started building the map. This was an okay way for me to do it, but I wanted to send the data as a prop to the component and build the chart within that component. It would be way cleaner to do it that way in terms of code and in understanding how props work. 

Luckily Robert gave a really good lecture about how he accomplished to do the thing I wanted to make; sending the data as props to a component. This example really helped me to change up my code a bit to make it more understandable and less 'busy' in the file that builds the chart. After adding a bit of interaction with a chart I was happy with how it looked and worked. I wish I could've done a bit more with D3 but that wasn't that big of a requirement for frontend-applications.

I actually managed to add some extra interaction on my visualization compared to the one I made for front-end data.

## Finishing it off
Now that I implemented D3 in Vue which was already a big step for me it was time to make the rest of the data story which didn't require any data or D3. I had 3 slides left that had to be filled with: Compare vehicles to a parking spot, Visualization about bikes vs cars & what these numbers mean. 

### Comparing vehicles to parking spot
I already had a pretty nice idea about what to do with this, I had 2 images that I wanted to transition based on button interaction. Luckily there was a thing as conditional rendering that I could influence by button clicks. With transition groups that were available in Vue I could make nice transitions between the images.

### Bar chart about bikes & cars
So with this one I puzzled a lot. Firstly I just put this as an image because I thought it would be impossible to make something like that with D3, at least I didn't know how. After having the chart in my application for about 2 days I realized this would probably be not accepted at the final presentation. I decided to make it with code which I thought would take a long time which it actually didn't + it really helped me to understand more about the possibilities that Vue has in terms of DOM and rendering that with data.

### What these numbers mean
The last slide shows what the comparison numbers mean, this is done with 3 images and a small text with explanation. For example it could save x amount of emission per year if a car drives 5000km. The first time I actually hardcoded this until I noticed later that I could just turn this into a component feature where I could just send props with it so it saves styling in the file + not a lot of HTML.

**Sorry for the lack of images :(** 