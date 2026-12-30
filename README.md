
# Jonathon jr.

"Jonathon Junior" or, "JJ" is a handheld gaming console powered by a pi zero and modelled after the late DSi, Jonathon, who passed away when I was replacing the case and tore the LCD ribbon.
<img width="447" height="330" alt="Screenshot 2026-12-30 141146" src="https://github.com/user-attachments/assets/79e2661f-ba17-4729-ad74-e61ee6a06bdc" />

## Why I want to build this project:

It has always been one of my goals and dreams to create something of my own, and when I discovered handheld gaming/modding, It was like love at first sight🤯. I have been pursuing this project for a long time, always with rough outlines in my head of everything I would need. When I finally got a 3d printer, I thought I could finally start chasing said dream. But now, after 7 years running, it would finally come to an end, when I finally finish this project. I have 31 days counting today to finish this project.

## Main features & a lil backstory

I've always thought of things mechanically, so when I decided the project was to be folding, just like a DSi, I immediately browsed over many designs in my head. I wanted not just functionality, but longevity too, so friction and constantly adjusting screws were out of the question. I also wanted to especially play pokemon Emerald, since that was one of my favorites as a kid. Sadly, I am not experienced enough nor do I have the time to implement 2 screens. In the future though, that is 100% going to happen.


-----------------------------------------------------------------------------------------


created_at: "2026-01-12"

total_time: "24h 12m"

<img width="401" height="329" alt="Screenshot 2026-12-30 141131" src="https://github.com/user-attachments/assets/71c5e07e-f069-45ca-bd12-def02cec5a6e" />
<img width="408" height="304" alt="Screenshot 2026-12-30 141201" src="https://github.com/user-attachments/assets/3dfa0395-f7f3-4faa-9c51-b46df61afeb9" />
<img width="407" height="318" alt="Screenshot 2026-12-30 141217" src="https://github.com/user-attachments/assets/6c6eb40d-0d6e-4f45-bc39-f5ac36843fac" />

-----------------------------------------------------------------------------------------


Journal:

Day1:
 I scavenged my basement for a raspberry pi zero and an lcd screen I had lying around from when I was trying to fix Jonathon. I soldered the pi directly to the gpio connectors of the screen. I then measured out the screen and stuff so I could then start the first base of the design on Fusion 360.

 Day2:
  I found an even older HDMI to mini HDMI cable, and sticking with the dimensions trying to keep it skinny and body tea🥵. I ended up cutting it and resoldering it together with a soldering iron which has a tip that is like, 3mm wide. Very difficult, for 9mm of space. (wait until past me finds out I don't even need it in the future because the screen doesn't work with the pi zero)

 Day3:
   So uh turns out the screen doesn't work with the pi zero. very bummy. It kept flashing blue and I spent a lifetime trying to fix it. Turns out it works with the pi 3 and newer. I then found a screen by waveshare (waveshare I love you😍) and turns out I don't need the hdmi cable I wasted years of my lifespan on, since it uses only gpio connection. I also can't use the old pi zero now since the screen fried it the very first time I turned it on. Who genuinely makes a screen for "raspberry pi" and it doesn't work for the pi zero?

 Day4:
   Very stupid stuff, the screen dimensions given on amazon were all wrong and weird when compared with the given measurements and the screen aspect ratio. None of the math was adding up😭. I spent the good part of an hour just searching and comparing. I eventually landed on the waveshare one (bless waveshare) and started resizing all my measurements to it. Eventually, I finished more of the case and continued on.

 Day5:
  This entire day was spent on case design, with the "most productive design" series going on in my Fabricate journal. Almost 12 hours combined of all Fusion 360 case sessions. By the end, I was able to finish the scraps of the lower half and almost done most of the things for the upper half. Although, I'm still very unsure of the screen measurements, which means if they are wrong, I will have to resize everything again.

 Day6:
  So I started looking into power sources. All of them were too thick or didn't have what I needed so I found an old one lying around which just so happened to be almost perfect. It was ever so slightly too long, and I noticed a bit of a hang at the front of the battery bank. And so, I cut it open, just enough so it wouldn't fully expose the lithium ion battery inside, but just enough so the board for the ports were exposed. I then went through a bit of a hassle (written more in detail on fabricate) but eventually desoldered the USB-A port, and connected it to a micro-USB charger which I had cut open and soldered a switch into.

 Day7:
  I thought I would be done case design by the end of today. Wrong... It took me another couple hours, and then I printed it out on my A1 mini as a test, just to see if everything fit (obviously not the top half, I don't have the screen yet). Turns out, I need to raise it by 7mm. 7mm! I thought this thing would be a chonker, not just in weight but because the lower half would be 27mm tall. I wanted it to stay thing and tea🥵 just like the DSi. Turns out, I'm not a multibillion dollar company, and I can't make the whole thing just 21.5mm tall😥. Back to the big Fusion and add 7mm to the height.

pt2 of Day7:
 I made up my mind and decided to finally add triggers. The main reason why I hadn't so far was simply because the battery took up too much space. Therefore, there was no room to implement the fancy placements needed for triggers. Now that I added some height, I could fit in triggers and play even more games!(not happening btw I'm only playing pokemon emerald)!

Day8:
 I got back on after 1-2 days, and immediately went back into fixing problems with the test print. Among many things, the form factor was troubling me the most, since the battery was pretty fat. Nonetheless, I worked, and the first iteration for the triggers were done. I also added a fan exhaust for a tiny fan I planned to add. Afterall, this is a 3d printed case, and I don't want my pokemon melting on me. I also added in the final ports and everything, like the USB-C charging port, the power switch, and that iconic DS LED bar(s) as battery indication.
