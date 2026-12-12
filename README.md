# Ex.07 Restaurant Website
## Date:12-12-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
<!DOCTYPE html>
<html>
<head>
    <title>Arabian Nights</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #fff8f0;
        }

        header {
            background-color: #6b2737;
            color: white;
            text-align: center;
            padding: 25px;
        }

        header h1 {
            font-size: 35px;
        }

        nav {
            background-color: #333;
            padding: 18px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 20px;
            font-size: 17px;
            font-weight: bold;
        }

        nav a:hover {
            color: #ffcc80;
        }

        .banner {
            background-image:
            linear-gradient(rgba(0,0,0,0.4), rgba(0,0,0,0.4)),
            url("https://images.unsplash.com/photo-1517248135467-4c7edcad34c4");

            background-size: cover;
            background-position: center;
            height: 400px;
            color: white;
            text-align: center;
            padding-top: 140px;
        }

        .banner h1 {
            font-size: 45px;
            margin-bottom: 15px;
        }

        .banner p {
            font-size: 22px;
        }

        section {
            padding: 40px;
            text-align: center;
        }

        h2 {
            color: #6b2737;
            margin-bottom: 25px;
            font-size: 30px;
        }

        .about p {
            font-size: 18px;
            line-height: 1.8;
        }

        .menu-container {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 25px;
        }

        .food {
            background-color: white;
            padding: 15px;
            border-radius: 12px;
            box-shadow: 0 0 10px #ccc;
        }

        .food img {
            width: 100%;
            height: 190px;
            object-fit: cover;
            border-radius: 10px;
        }

        .food h3 {
            margin: 12px;
        }

        .food p {
            color: #6b2737;
            font-weight: bold;
        }

        .admin-container {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 25px;
        }

        .admin {
            background-color: white;
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 0 10px #ccc;
        }

        .admin img {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            object-fit: cover;
        }

        .admin h3 {
            margin: 12px;
            color: #6b2737;
        }

        #contact {
            background-color: #f4d6c6;
        }

        #contact p {
            font-size: 18px;
            margin: 15px;
        }

        footer {
            background-color: #6b2737;
            color: white;
            text-align: center;
            padding: 25px;
            line-height: 2;
        }

        @media(max-width: 700px) {
            .menu-container,
            .admin-container {
                grid-template-columns: 1fr;
            }

            nav a {
                display: inline-block;
                margin: 8px;
            }

            .banner h1 {
                font-size: 30px;
            }
        }
    </style>
</head>

<body>

<!-- HEADER -->

<header>
    <h1>ARABIAN NIGHTS RESTAURANT</h1>
    <p>Delicious Food, Happy Life!</p>
</header>

<!-- NAVIGATION -->

<nav>
    <a href="#home">HOME</a>
    <a href="#menu">MENU</a>
    <a href="#admin">ADMINISTRATION</a>
    <a href="#contact">CONTACT US</a>
</nav>

<!-- HOME PAGE -->

<div class="banner" id="home">
    <h1>Welcome to ARABIAN NIGHTS Restaurant</h1>
    <p>Fresh Food | Best Taste | Best Service</p>
</div>

<section class="about">
    <h2>ABOUT OUR RESTAURANT</h2>

    <p>
        Welcome to Arabian Nights Restaurant!
        We provide delicious and healthy food
        with excellent quality and affordable prices.
        Our restaurant offers different varieties
        of food prepared with fresh ingredients.
        Visit us with your family and friends
        and enjoy our tasty dishes.
    </p>
</section>

<!-- MENU PAGE -->

<section id="menu">
    <h2>OUR FOOD MENU</h2>

    <div class="menu-container">

        <div class="food">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd">
            <h3>Chicken Burger</h3>
            <p>Rs. 120</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591">
            <h3>Pizza</h3>
            <p>Rs. 250</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1569718212165-3a8278d5f624">
            <h3>Noodles</h3>
            <p>Rs. 130</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1">
            <h3>Grilled Chicken</h3>
            <p>Rs. 280</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587">
            <h3>Chocolate Cake</h3>
            <p>Rs. 150</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1603894584373-5ac82b2ae398">
            <h3>Chicken Curry</h3>
            <p>Rs. 200</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1555507036-ab1f4038808a">
            <h3>Donut</h3>
            <p>Rs. 80</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1559847844-5315695dadae">
            <h3>French Fries</h3>
            <p>Rs. 100</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1565958011703-44f9829ba187">
            <h3>Strawberry Cake</h3>
            <p>Rs. 160</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38">
            <h3>Special Pasta</h3>
            <p>Rs. 190</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1601050690597-df0568f70950">
            <h3>Samosa</h3>
            <p>Rs. 30</p>
        </div>

    </div>
</section>

<!-- ADMINISTRATION PAGE -->

<section id="admin">
    <h2>OUR ADMINISTRATION</h2>

    <div class="admin-container">

        <div class="admin">
            <img src="https://randomuser.me/api/portraits/men/32.jpg">
            <h3>Arun Kumar</h3>
            <p>Managing Director</p>
        </div>

        <div class="admin">
            <img src="https://randomuser.me/api/portraits/women/44.jpg">
            <h3>Priya</h3>
            <p>General Manager</p>
        </div>

        <div class="admin">
            <img src="https://randomuser.me/api/portraits/men/45.jpg">
            <h3>Rahul</h3>
            <p>Head Chef</p>
        </div>

        <div class="admin">
            <img src="https://randomuser.me/api/portraits/women/68.jpg">
            <h3>Divya</h3>
            <p>HR Manager</p>
        </div>

        <div class="admin">
            <img src="https://randomuser.me/api/portraits/men/75.jpg">
            <h3>Vijay</h3>
            <p>Accountant</p>
        </div>

        <div class="admin">
            <img src="https://randomuser.me/api/portraits/women/65.jpg">
            <h3>Meena</h3>
            <p>Customer Support</p>
        </div>

    </div>
</section>

<!-- CONTACT US PAGE -->

<section id="contact">
    <h2>CONTACT US</h2>

    <p><b>Address:</b> Anna Nagar, Chennai, Tamil Nadu</p>

    <p><b>Phone:</b> +91 6345678321</p>

    <p><b>Email:</b> gowthamisree.g07@gmail.com</p>

    <p><b>Opening Hours:</b> 10 AM - 10 PM</p>

</section>

<!-- FOOTER -->

<footer>
    <h3>Arabian Nights Restaurant</h3>
    <p>Thank You for Visiting Us!</p>
    <p>© 2026 All Rights Reserved</p>
    <p>Designed and Developed by Gowthami</p>
</footer>

</body>
</html>


## OUTPUT:
<img width="1897" height="921" alt="Screenshot 2026-12-12 114852" src="https://github.com/user-attachments/assets/aae8fc2f-541e-47f3-8ac3-68e356b83ba3" />
<img width="1886" height="887" alt="Screenshot 2026-12-12 115504" src="https://github.com/user-attachments/assets/f48370d4-3392-426b-a654-f5f0e79975c6" />
<img width="1875" height="900" alt="Screenshot 2026-12-12 115520" src="https://github.com/user-attachments/assets/bf7ecf36-c2fc-4772-9a26-9400c5b27e34" />
<img width="1882" height="885" alt="Screenshot 2026-12-12 115535" src="https://github.com/user-attachments/assets/a98c209a-f2ff-466b-a449-240c3ee22493" />
<img width="1888" height="587" alt="Screenshot 2026-12-12 115601" src="https://github.com/user-attachments/assets/a7512912-6500-4cef-a0ee-6649df6ea782" />


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
