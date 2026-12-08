# Little Moments
A playful browser photobooth by Sia Kim. Take four photos, personalize the strip, and download a PNG keepsake.

## Run
Open this folder with VS Code and use Live Server on index.html. Camera access needs localhost or HTTPS and browser permission. Opening the HTML file directly still supports uploads and the sample booth in browsers that allow local scripts. Publish the FINAL folder on GitHub Pages for an HTTPS live demo.

Live site: add your published GitHub Pages URL here.

## Features
- Four timed camera captures, with three seconds to pose before each photo
- Upload one to four photos; fewer than four repeat to fill the strip
- Original illustrated sample booth so the experience can be explored without a camera
- Five paper colors, decorative motifs, a caption, and three photo filters
- Random frame styling and a 600 × 1720 PNG download
- Mobile layout, labeled controls, keyboard focus indicators, status announcements
- Photos remain in memory in the browser; they are not uploaded or saved after closing/reloading

## Design and process
The concept combines a traditional four-frame photobooth with a minimal everyday photo club identity: warm white, black sans-serif typography, fine borders, and an original line-drawn rabbit mascot. The layout groups capture, customization, and export into three numbered steps. HEYTEA was a visual reference for simplicity; no brand assets or logo are used. The sample rabbit illustrations are original drawings generated with canvas commands. There are no external images, frameworks, fonts, or network dependencies.

Implementation: structure the capture/customization/preview sections; style the responsive layout; request a camera stream; capture four stills; draw them onto one canvas; add customization; export that canvas. This README describes the implementation, not a personal account of Sia's learning. Add your own screenshots, changes, and observations after trying it.

## Code to present
The capture button's async handler uses a loop for the four frames. Inside each iteration, another loop displays 3, 2, 1 using a Promise-based wait function. It draws the camera video into a separate canvas for each frame, mirrors the image to match the preview, stores the frame in the photos array, and redraws the strip.

The render function fills a single output canvas, crops each image to fit its frame, applies the selected filter, and draws the caption and date. The download button uses canvas.toBlob to create a PNG and a temporary object URL for the download.

## Technical issues handled
- Camera permission denial or unsupported contexts: show a status message and offer uploads/sample mode.
- Camera disconnection during capture: stop capture and restore camera controls.
- Repeated capture clicks: disable capture and source controls while a session is running.
- Image proportions: use a centered cover crop so images are not stretched.
- Long captions: reduce text size until it fits.
- Unsupported uploads: show an error and allow another selection.

## Presentation outline (5–7 minutes)
1. Introduce the concept and intended audience: people who want a playful digital keepsake (30 seconds).
2. Demo the camera or upload flow, then change colors, details, filter, and caption and download (2–3 minutes).
3. Show the countdown loop or the canvas rendering code (1 minute).
4. Describe an actual challenge you encountered while testing and what you changed (1 minute). Do not claim an issue you did not personally encounter.
5. Next steps: draggable stickers, adjustable capture timing, additional strip layouts (30 seconds).

## Before presenting
- Test with your camera on Live Server or GitHub Pages and grant permission.
- Download and open a strip. Try uploading your own images.
- Try the narrow/mobile layout and keyboard navigation.
- Confirm the published live link works, including in a signed-out browser.
- Add the live URL and your own process notes to this README.
- Keep source files in the FINAL folder in your class GitHub repository.

## Validation status
Static HTML parsing, unique IDs, and JavaScript element references were checked. Full browser, webcam, upload, and PNG export testing still need to be completed in Live Server; this environment cannot start a local server or open local files in its browser.

## Latest design revision
Removed the preview card, decorative camera border, duplicate step list, and boxed dropdowns. Uses an open two-column composition, inline decoration/filter buttons, one main camera action, a caption counter, and a floating print preview. Design references: HEYTEA official homepage and minimal packaging studies. No HEYTEA assets are copied.

Validation: Node syntax and DOM/canvas-mock smoke checks pass for initial state, filter/decoration controls, demo rendering, caption count, random style, and download handler. These checks do not verify actual browser rendering, camera hardware, or the downloaded PNG.

## Two-screen flow
The capture screen contains only the camera and photo sources. After four captures or an upload/demo, showEditor switches to the decorating screen and stops the camera stream. Back to camera preserves the photos and styling; Continue to editing returns to the existing strip. The editor contains frame colors, decorations, filters, caption and PNG export.

Verification: mocked DOM tests cover full four-photo capture, automatic editor entry, camera track cleanup, uploads, Back/Continue navigation and existing editing/export handlers. Camera hardware and visual rendering still require browser testing.

## Compact editor revision
The strip sits near the center on desktop with editing controls directly to its right. Mobile stacks preview above controls. Sepia is replaced with Soft: brightness(1.08), contrast(.94), saturate(.85), applied consistently to camera preview and the exported canvas.

## Demo removed
The sample/demo button and generated sample illustrations have been removed. Use the camera or upload photos.

## Avatar and heading
The heading is “Smile for the camera.” The avatar is an AI-generated Snoopy illustration in assets/snoopy-camera.png. Snoopy is a Peanuts character, not an original Little Moments character. Include the assets folder when publishing.

## Embedded avatar
The Snoopy avatar is now embedded directly in index.html, so it loads even when the HTML is copied without the assets folder. The original PNG is also included.
