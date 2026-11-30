# dress for the wthr *currently under development*

![dress for the wthr](social-preview.png)

An app that tells you what to wear. You photograph your clothes, and every morning it picks an outfit for the weather. Like it? Drag it out the door. Not feeling it? Back to the wardrobe you go. and we'll send you another outfit to try.

**Try it:** https://ashjcurtis.github.io/dress-forthe-wthr/

Please note this is version 1, I will be making more updates shortly.

## Why I made it

I'm forever trying to decide what to wear when I wake up, even when it's a casual work from home day. 

And that's part of the problem. It's too easy to just stick on a pair of joggers and a hoodie. I have a nagging feeling that I should be wearing some of my nicer garms, as I feel better about myself and about life when I do.

But the weather in the UK is a cruel mistress. And when I'm woken up at 6am by the boy, the weather at that time isn't necessarily what it's going to be when 11am hits. 

So I've made this app to solve both of those issues. Hopefully you find it useful.

Drop me a line with any feedback.

## Note: AI

The rest of this readme has been written by Claude. You might find it useful, but it's not in my voice.

## Put it on your phone

**iPhone:** open the link in Safari. Tap Share, then **Add to Home Screen**.

**Android:** open the link in Chrome. Tap **Install** when it asks. If it doesn't ask, open the menu and choose **Add to Home screen**.

## How it decides

It checks the forecast for where you are. Then it works out how warm it will actually feel, because 12°C and windy isn't the same as 12°C and still.

Every day gets a band:

- Cold: below 10°C
- Mild: 10 to 15°C
- Warm: 16 to 20°C
- Hot: 21 to 24°C
- Scorchio: 25°C and up

If rain is likely, you'll get something waterproof. If it's windy, you'll get an extra layer.

It also learns. Keep an outfit and it'll pick those clothes more often. Skip one and you won't see that combination again.

## Your clothes stay on your phone

Your photos and your wardrobe never leave your phone. There's no account and no server. The only thing the app sends anywhere is your town, to get the weather from [Open-Meteo](https://open-meteo.com/).

That does mean if you lose your phone, you lose your wardrobe. Go to **Settings** and tap **Save a backup** every so often.

## How it's made

Plain HTML, CSS and JavaScript, hosted on GitHub Pages. The clothes are cut out by [IMG.LY's background removal](https://github.com/imgly/background-removal-js), which is licensed under AGPL-3.0.

Made by Ash Curtis.
