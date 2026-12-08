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

### Carousel.js
```

import React, { useState, useEffect } from "react";
import "./Carousel.css";

function Carousel() {
  const images = [
    "https://picsum.photos/id/1015/800/400",
    "https://picsum.photos/id/1018/800/400",
    "https://picsum.photos/id/1020/800/400",
    "https://picsum.photos/id/1039/800/400"
  ];

  const [currentIndex, setCurrentIndex] = useState(0);

  const nextImage = () => {
    setCurrentIndex((prev) =>
      (prev + 1) % images.length
    );
  };

  const previousImage = () => {
    setCurrentIndex((prev) =>
      (prev - 1 + images.length) % images.length
    );
  };

  useEffect(() => {
    const timer = setInterval(nextImage, 3000);
    return () => clearInterval(timer);
  }, []);

  return (
    <div className="carousel-container">
      <h1>Image Carousel</h1>

      <div className="carousel">
        <img
          src={images[currentIndex]}
          alt={`Slide ${currentIndex + 1}`}
        />

        <button className="prev" onClick={previousImage}>
          &#10094;
        </button>

        <button className="next" onClick={nextImage}>
          &#10095;
        </button>
      </div>

      <p>
        Image {currentIndex + 1} of {images.length}
      </p>
    </div>
  );
}

export default Carousel;
```

### Carousel.css
```

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #eaf0f6;
}

.carousel-container {
  text-align: center;
  padding: 40px 15px;
}

.carousel-container h1 {
  color: #1e293b;
  margin-bottom: 25px;
}

.carousel {
  position: relative;
  max-width: 800px;
  margin: auto;
}

.carousel img {
  width: 100%;
  height: 400px;
  object-fit: cover;
  border-radius: 12px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
}

.carousel button {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  background: rgba(0, 0, 0, 0.6);
  color: white;
  border: none;
  padding: 15px;
  font-size: 22px;
  cursor: pointer;
  border-radius: 5px;
}

.carousel button:hover {
  background: #0d9488;
}

.prev {
  left: 15px;
}

.next {
  right: 15px;
}

.carousel-container p {
  color: #334155;
  font-weight: bold;
}

@media (max-width: 600px) {
  .carousel img {
    height: 250px;
  }
}
```

### App.js
```

import React from "react";
import Carousel from "./Carousel";

function App() {
  return (
    <div>
      <Carousel />
    </div>
  );
}

export default App;
```

## OUTPUT

<img width="1872" height="1123" alt="Screenshot 2026-12-08 104047" src="https://github.com/user-attachments/assets/d62ee1f2-be92-4624-89aa-ffeb3294bf5e" />

<img width="1900" height="1072" alt="Screenshot 2026-12-08 104123" src="https://github.com/user-attachments/assets/128b5583-380a-4021-bdb8-6ca3c69c2e5d" />

<img width="1902" height="1070" alt="Screenshot 2026-12-08 104138" src="https://github.com/user-attachments/assets/bc4e2fe4-bf20-49cd-8e41-66d569c455e3" />

<img width="1916" height="1077" alt="Screenshot 2026-12-08 104154" src="https://github.com/user-attachments/assets/d55e3bb0-6d35-4ea4-8958-e9000901e568" />

## RESULT

The program for creating an Image Carousel using React.js was successfully implemented and executed.
