# Ex.06 Book Front Cover Page Design
## Date:07.12.2026

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
~~~
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Book Cover</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      margin: 0;
      display: grid;
      place-items: center;
      background: #eee9df;
      font-family: Georgia, "Times New Roman", serif;
    }

    .book-cover {
      width: min(90vw, 420px);
      aspect-ratio: 2 / 3;
      padding: 42px 30px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
      overflow: hidden;
      position: relative;
      color: #fff8e7;
      text-align: center;
      background:
        radial-gradient(circle at 50% 58%, #e8a84e 0 13%, transparent 13.5%),
        linear-gradient(160deg, #163b4d, #236b69 55%, #132f42);
      border: 8px solid #d7b56d;
      box-shadow: 0 18px 40px #0003;
    }

    .book-cover::before,
    .book-cover::after {
      content: "";
      position: absolute;
      width: 220px;
      height: 220px;
      border: 1px solid #fff8e755;
      border-radius: 50%;
    }

    .book-cover::before {
      top: 34%;
      left: -90px;
    }

    .book-cover::after {
      right: -90px;
      bottom: 12%;
    }

    .eyebrow,
    h1,
    .subtitle,
    .author {
      position: relative;
      z-index: 1;
    }

    .eyebrow {
      margin: 0;
      font: 700 0.8rem Arial, sans-serif;
      letter-spacing: 0.25em;
      text-transform: uppercase;
    }

    h1 {
      margin: 0;
      font-size: clamp(2.5rem, 10vw, 4rem);
      line-height: 0.95;
      text-transform: uppercase;
      text-shadow: 0 3px 8px #0005;
    }

    .subtitle {
      max-width: 260px;
      margin: 14px 0 0;
      font: 1rem/1.5 Arial, sans-serif;
    }

    .sun {
      position: absolute;
      top: 42%;
      left: 50%;
      width: 100px;
      height: 100px;
      transform: translate(-50%, -50%);
      border: 2px solid #ffe2a3;
      border-radius: 50%;
      box-shadow: 0 0 35px #ffd27a88;
    }

    .author {
      margin: 0;
      font: 700 1rem Arial, sans-serif;
      letter-spacing: 0.2em;
      text-transform: uppercase;
    }
  </style>
</head>

<body>
  <main class="book-cover">
    <p class="eyebrow">A story of courage and discovery</p>

    <div>
      <h1>The<br>Hidden<br>Horizon</h1>
      <p class="subtitle">Some journeys change the way you see the world.</p>
    </div>

    <div class="sun" aria-hidden="true"></div>

    <p class="author">Alex Morgan</p>
  </main>
</body>
</html>
~~~

## OUTPUT:
![alt text](<Screenshot 2026-12-07 181152.png>)

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
