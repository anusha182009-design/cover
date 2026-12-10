# Ex.06 Book Front Cover Page Design
## Date:10-12-2026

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
<html>
<head>
<title>Legend Book Cover</title>
<style>
* {
    box-sizing: border-box;
}
body {
    margin: 0;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: #e9e1d2;
    font-family: Georgia, serif;
}
.book {
    width: 340px;
    height: 490px;
    padding: 28px;
    text-align: center;
    color: #f7e7b2;
    background: linear-gradient(145deg, #172b25, #304b3b 55%, #101d19);
    border: 3px solid #c6a45c;
    outline: 1px solid #c6a45c;
    outline-offset: -11px;
    box-shadow: 12px 14px 25px #655d50;
    position: relative;
}
.top {
    margin-top: 24px;
    font-size: 12px;
    letter-spacing: 5px;
    color: #dfc47d;
}
h1 {
    margin: 48px 0 12px;
    font-size: 39px;
    line-height: 1.15;
    letter-spacing: 2px;
    text-shadow: 2px 3px 4px #000;
}
.line {
    width: 95px;
    height: 2px;
    margin: 22px auto;
    background: #d6b66d;
}
.symbol {
    font-size: 78px;
    margin: 25px 0;
}
.subtitle {
    font-size: 15px;
    letter-spacing: 3px;
    line-height: 1.8;
}
.bottom {
    position: absolute;
    bottom: 42px;
    left: 0;
    width: 100%;
    font-size: 11px;
    letter-spacing: 4px;
    color: #dfc47d;
}
</style>
</head>
<body>
<div class="book">
    <div class="top">A TALE OF GREATNESS</div>
    <h1>THE<br>LEGEND</h1>
    <div class="line"></div>
    <div class="symbol">✦</div>
    <div class="subtitle">DREAM • DISCOVER<br>CREATE YOUR STORY</div>
    <div class="bottom">AN UNFORGETTABLE JOURNEY</div>
</div>
</body>
</html>

~~~

## OUTPUT:

![alt text](<Screenshot 2026-12-10 204631.png>)

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
