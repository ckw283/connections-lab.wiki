note - apologies for how disjointed and nonlinear this documentation is, I was writing as I went and my process was very all over the place

code - https://github.com/ckw283/connections-lab/blob/main/project1/index.html
project - https://ckw283.github.io/connections-lab/project1/

For Project 1, my idea was to create a data set of non-men Cartoon Network animated show solo creators. The dataset didn't seem to exist when I searched online so I went into the Cartoon Network wiki website as well as Wikipedia. At first I was going to do all non-men creators, but since I was inspired by Rebecca Sugar who was the first solo non-man creator, I decided to do only solo creators (I saw some had partnered with their male husbands to create the shows). This seemed to be quite a small list: just Rebecca Sugar and Julia Pott. 

I had two wireframe ideas but I really liked having it look like a television with a remote control and a channel guide to browse. 

For the .json dataset, I used the astronaut dataset we used in class and changed the name and replaced some information to be what I needed. 

To design the channel guide and remote, I looked up pictures and tried to mimic them. My channel guide would only have two channels and my remote didn't need a lot of buttons (since the other buttons would be useless), so I wanted to minimize my design of them. 

Since I feel more comfortable designing visually than coding, I focused first on the wireframe. How it would look, and what interactions the users would have. I drew this out and I knew I wanted to have an image corresponding to each cartoon creator, but I wasn't sure how to include an image in .json. I looked it up, but the answers confused me. Regardless, I thought I'd prepare by gathering the images I needed anyway. 

Following the video, I added an error catch to catch any errors I might have while coding. 
![IMG_3782](https://github.com/ckw283/connections-lab/assets/143620691/82419634-2091-4672-9fb0-cc3f4c454e48)
![IMG_3781](https://github.com/ckw283/connections-lab/assets/143620691/7737fc1e-f81d-4569-b694-095678c993aa)

I added a style sheet and changed the background color to make sure it was connected properly. 
Looking at my wireframe, I tried dividing it into sections that made sense and coding from there in HTML. I had a lot of trouble lining things up with flex and display so decided to just get everything out on HTML and then deal with it later. When I had everything in HTML, I played around a bit with the styles and alignment. I'm honestly not sure exactly what I did but I kept playing around with it until it was something I was satisfied with.

I took a break from VS Code to draw the remote controller in p5.js.

I created a button to "change channels" while I didn't know how to put my sketch into VS Code. I used the same method I did with my project last week with the Smiskis by replacing the image upon Event Listener button click. This time, I added an if statement so it would toggle back and forth between the two options. 
I did the same for a power button. I wanted to make the screen all black upon click and if it was already black, it would go back to turn on. At first this wasn't working and I found out it was because I was using "#000000" to change the color but javascript was not recognizing that so I changed to "RGB(0, 0, 0)" and it worked. I also had to set the background image to none, since if I didn't then the image would override the black background.

I followed what we did in class to move my remote sketch into VS Code. I tried styling the canvas with flex (I referenced flexbox froggy) since I wanted the remote to be on the right side of the screen with justify-content flex-end, but it did not work. I tried float, which got the remote to the right side and the bottom which I deemed good enough as I worked on the interactions.

I wanted to transfer the actions that happened when I pressed the buttons to when I pressed them on the p5 sketch. I used the mousePressed function and used the coordinates based on the canvas, starting with a console log to make sure it was working. I then copied and pasted what was under my Event Listener click to the function. I did the same with my channel button. However, this made it so that I couldn't go back and forth between turning the TV on and off. I tried adding "document.body.style.backgroundImage = 'url("images/bgimage.jpg")';" to one of the requirements of the if statement, but that only resulted in an error. I also tried entering the changeChannel function into the if statement but the error said that was not defined. I'm not sure why exactly it worked, but when I copied the function defining changeChannel after the mousePressed, it worked! So I did the same with the power button. My guess is that maybe it was because those functions were defined in the Window Loaded event listener, so they only took place after the page loaded but that was also after the mousePressed function was called. 

I also wanted to highlight the channel that was on in some way. I tried to change the color of the text by using document.getElementById('creator1name').style.color but that did not work. I found out it was because I was using pink text on a pink background, so I changed the color. 
