# Final Project Progress 12/7/26

For my final, I created Little Moments, an online photobooth where users can take photos, decorate a photo strip, and download it.

I wanted my website to be simple to use while still feeling fun and personal.

My main audience is people who enjoy taking photos, using photobooths, and creating memories.

I used a neutral color palette, clean typography, and a minimal layout inspired by HEYTEA’s branding. I added a Snoopy illustration as it's one of my favorite cartoon cacharacters.

## Sitemap

- Camera screen
  - Take four photos with a countdown
  - Upload existing photos
- Decorating screen
  - Photo strip preview
  - Frame colors
  - Decorations
  - Filters
  - Caption
  - Download photo strip
  - Return to camera

Both screens are part of one HTML page and switch using JavaScript.

## Techniques

- HTML and CSS
- Flexbox and CSS Grid
- CSS variables
- Responsive media queries
- JavaScript event listeners
- Arrays, objects, and loops
- Camera access with `getUserMedia()`
- Countdown using `async`, `await`, and timers
- HTML Canvas for the photo strip
- PNG download using `canvas.toBlob()`

## Design Process

I originally had the camera and customization options on the same screen. I separated them so users take their photos first and then decorate their strip.

I also removed extra text and boxes, made the photo strip larger, and moved the customization options beside it to reduce empty space.

## Code Explanation

The countdown uses a loop to show 3, 2, and 1, with a one-second pause between each number. It runs before each of the four photos.

The photos are stored in an array. The `render()` function draws them onto a canvas with the selected frame color, decorations, filter, and caption. The canvas updates whenever the user changes a setting and is saved as a PNG when they click Download.

## Challenges

One issue was that the Snoopy image did not load when its separate image file was missing. The image is now embedded in the HTML so it can display without a separate assets folder.

Another challenge was organizing the layout so the photo strip and customization options were close together without making the screen feel crowded.

## Images

- The Snoopy illustration is embedded in the HTML.
- Uploaded and captured photos are cropped to fit the strip without stretching.
- The finished photo strip downloads as a 600 × 1720 pixel PNG.
- Photos stay in the browser and are cleared when the page is refreshed.

## Next Steps

- Add movable stickers
- Offer different photo-strip layouts
- Crop and make the photos movable in the strip
- Let users choose the countdown length
- Allow users to retake individual photos
- Make a feedback area for improvment (maybe)

## Live Website
Live Website (https://siakimm.github.io/sia-final/)
