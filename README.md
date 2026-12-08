# Ex.06 Book Front Cover Page Design
## Name: YUVARAJ C
## Ref no.: 26012582
## Date: 08/12/2026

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
<html>
<head>
    <title>Lionel Messi Book Cover</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: #111;
            font-family: Georgia, serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .book {
            width: 380px;
            height: 550px;
            position: relative;
            overflow: hidden;
            border: 5px solid #d4af37;
            box-shadow: 0 0 30px black;
            background:
                linear-gradient(to bottom, 
                rgba(0,0,0,0.15),
                rgba(0,0,0,0.9)),
                url("https://images.unsplash.com/photo-1522778119026-d647f0596c20?w=800")
                center/cover;
            color: white;
            text-align: center;
        }

        .top {
            padding-top: 35px;
            color: #ffd700;
            font-size: 15px;
            letter-spacing: 5px;
        }

        h1 {
            margin-top: 20px;
            font-size: 48px;
            color: #ffd700;
            text-shadow: 3px 3px 5px black;
            letter-spacing: 3px;
        }

        .subtitle {
            font-size: 16px;
            letter-spacing: 3px;
            margin-top: 10px;
        }

        .quote {
            position: absolute;
            bottom: 105px;
            width: 100%;
            padding: 0 20px;
            font-size: 17px;
            font-style: italic;
            line-height: 1.5;
        }

        .author {
            position: absolute;
            bottom: 35px;
            width: 100%;
            font-size: 18px;
            letter-spacing: 3px;
            color: #ffd700;
        }

        .number {
            position: absolute;
            bottom: 10px;
            right: 15px;
            font-size: 11px;
            color: white;
        }

    </style>
</head>

<body>

    <div class="book">

        <div class="top">
            THE LEGEND
        </div>

        <h1>LIONEL<br>MESSI</h1>

        <div class="subtitle">
            THE MAGIC OF FOOTBALL
        </div>

        <div class="quote">
            "Dreams become reality through
            passion, dedication and hard work."
        </div>

        <div class="author">
            THE STORY OF A LEGEND
        </div>

        <div class="number">
            01
        </div>

    </div>

</body>
</html>

```

## OUTPUT:
![alt text](<Screenshot 2026-12-08 083218.png>)

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
