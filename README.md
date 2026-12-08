# Ex05 – Image Carousel Using React.js

## Date: 08-12-2026

## Name: RAAGAVI R M

## Reg No: 212224220074

## AIM

To create an Image Carousel using React.js with previous and next navigation controls and automatic image rotation.

## ALGORITHM

### STEP 1 – Initial Setup
Create a React application and prepare a list of images to display in the carousel.

### STEP 2 – State Management
Use the `useState` hook to maintain the current image index. Initialize `currentIndex` to 0.

### STEP 3 – Navigation Controls
- Next Image: Increment the current index.
- Previous Image: Decrement the current index.
- Use the modulo operator to loop through the images.

### STEP 4 – Displaying the Image
Use the current index to display the corresponding image from the image list.

### STEP 5 – Auto-Rotation
Use `setInterval()` to automatically change the displayed image every 3 seconds.

### STEP 6 – Cleanup
Use `useEffect()` and `clearInterval()` to clean up the timer when the component is removed.

## PROGRAM

The complete source code is available in the following files:

- `Carousel.js` – Handles carousel functionality.
- `Carousel.css` – Defines the carousel styling.
- `App.js` – Renders the Carousel component.

## OUTPUT

The application displays an image carousel with previous and next navigation buttons. Images automatically change every 3 seconds.

## RESULT

The program for creating an Image Carousel using React.js was successfully implemented and executed.