# Ex.06 Book Front Cover Page Design
## Date:3.12.2026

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
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Book Cover Design</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background-color: #e8e4dc;
            font-family: Georgia, serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 30px;
        }

        .book-cover {
            width: 380px;
            height: 540px;
            background:
                linear-gradient(
                    to bottom,
                    rgba(0,0,0,0.05),
                    rgba(0,0,0,0.75)
                ),
                url("https://images.unsplash.com/photo-1470770841072-f978cf4d019e")
                center / cover;
            color: white;
            text-align: center;
            padding: 35px 25px;
            box-shadow: 0 12px 30px rgba(0,0,0,0.3);
            border: 5px solid white;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .top {
            font-size: 14px;
            letter-spacing: 5px;
            color: #f4d59b;
            margin-top: 15px;
        }

        h1 {
            font-size: 43px;
            line-height: 1.2;
            margin-top: 75px;
            text-transform: uppercase;
            text-shadow: 2px 3px 8px black;
        }

        .line {
            width: 80px;
            height: 3px;
            background-color: #d9ad65;
            margin: 25px 0;
        }

        .description {
            font-size: 15px;
            line-height: 1.8;
            letter-spacing: 1px;
            color: #f5f0e6;
        }

        .author {
            margin-top: auto;
            margin-bottom: 20px;
            font-size: 19px;
            font-weight: bold;
            letter-spacing: 4px;
            color: #f4d59b;
        }

        .edition {
            font-size: 11px;
            letter-spacing: 3px;
            margin-bottom: 10px;
        }
    </style>
</head>

<body>

    <div class="book-cover">

        <div class="top">AN INSPIRING STORY</div>

        <h1>
            THE<br>
            JOURNEY<br>
            BEYOND
        </h1>

        <div class="line"></div>

        <div class="description">
            Every Journey Begins<br>
            With A Single Step
        </div>

        <div class="author">
            THARUN S
        </div>

        <div class="edition">
            FIRST EDITION • 2026
        </div>

    </div>

</body>
</html>

```

## OUTPUT:
![alt text](<Screenshot 2026-12-03 110009.png>)

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
