# Light Vibes — build one yourself

I wanted to point my phone at the light in a room and have my smart bulbs match it. A remote where the room's own light is the input. This is how I built it, including the two wrong turns, so you can skip them.

Live version: [justinmagine.com/experiments/light-vibes](https://justinmagine.com/experiments/light-vibes/)

## What it is

A single web page you open on your phone. Tap start, aim at a lamp or a window, tap sample. It reads the color of that light and sets your Philips Hue bulbs to it. No app to install, no backend.

## The questions I answered before writing any code

This is the part that saved me time. I did not start with the UI. I started with four questions, because any one of them could have killed the idea:

1. Can a web page even use the phone camera? Yes, but only over HTTPS (or localhost), and only after a tap.
2. Which bulbs do I own, and can I reach them? Hue on a bridge, in my case.
3. Can the browser talk to the bulbs directly? No. A secure page cannot call the bridge on your local network, the browser blocks it as mixed content.
4. So how does the color actually get from the page to the bulb? That question is the whole build, and the answer changed twice.

A starting prompt you can adapt: "I want a mobile web page that samples the color of ambient light through the camera and sends it to my smart lights. What can a phone browser actually reach, and where do I need a shortcut or a bridge in between?"

## How it works, in shape

Camera to canvas. Read a square in the center of the frame. Take the median color of that square, not the average. Median ignores a stray bright pixel, so a glint does not throw the reading off.

Convert that color into the bulb's own units. Hand it to one Apple Shortcut. The Shortcut sends it to the Hue bridge. The page itself holds no secrets: the bridge address and key live in the Shortcut, not in the app.

## The detours, which are the good part

First version: I quantized every sample to one of about twelve named scenes and fired a separate Shortcut per scene. It worked. But twelve shortcuts is a lot to build, and a lot to ask anyone else to set up.

Second version: collapse it to one Shortcut that takes the scene name as a variable. A web search told me a "Run Home Scene" action accepts a variable. That action did not exist in my version of Shortcuts. Wrong turn, cost me a rebuild.

Then I asked whether an AppleScript could just set the lights. It cannot. The Mac Home app has no AppleScript dictionary, so you cannot script HomeKit at all.

What cracked it: skip HomeKit entirely. The Hue bridge is its own little web server sitting on your wifi. One Shortcut with a "Get Contents of URL" action can send the exact color straight to it. That gave me continuous color instead of a fixed menu of scenes, from a single shortcut. It ended up better than where I started.

## What will trip you up

The camera needs HTTPS or localhost, plus a tap. On a plain http page there is no camera at all.

Warm-white and candlelight read as highly "saturated" in HSL, because the red channel is maxed out. If you ever sort colors into buckets, do not gate on saturation. Use a "white level," which is the smallest of the three color channels. That separates real white light from vivid color.

Getting the Hue key sends people to the wrong place. You do not register a cloud app. Press the physical link button on the bridge, then make one request to the bridge to mint a local key. The developer portal with the callback URL is the remote API, a different thing.

Shortcuts fights you on the request body. Its JSON body mode wants key/value fields, not a raw string. To send a prebuilt JSON body, set Request Body to "File" and hand it your text. And put the URL in the URL field, not in a header. Both of those cost me a confused screenshot.

Only color bulbs show color. A dimmable or plain-white bulb takes the brightness and ignores the rest. No error, it just will not turn blue. Point your shortcut at a color bulb to test.

## The one Shortcut, so anyone can copy it

Make a shortcut, give it a name. Add two actions. First, receive text input. Second, "Get Contents of URL" set to PUT, with the bridge endpoint in the URL field and the Request Body as a File set to the Shortcut Input. That is the entire thing. The page passes the color as the body, the Shortcut delivers it.

## Planned for v2

Map warm and cool light to color temperature for white-ambiance bulbs, which cannot do hue but can shift their white. Get closer color with proper CIE xy gamut mapping. Maybe a small local relay so the page can talk to the bridge itself and skip the Shortcut hop.

## What it cost

An M-class build. I predicted about 310k tokens, it came in around 350k, a ratio of 1.13. The core build actually landed under the estimate. The overrun was entirely the two driver reworks, learning what Shortcuts could and could not do. Same lesson I keep relearning: rework loops, not complexity, drive the cost.

## Worth stealing

When a device will not let the browser talk to it, one Shortcut with "Get Contents of URL" is a clean bridge, and it keeps every credential out of your app.

Verify platform facts on your actual device before you design around them. Two "facts" I got from search were wrong for my version of Shortcuts, and each one cost a rebuild.

Median-sample the center of the frame for a cheap, steady color read.
