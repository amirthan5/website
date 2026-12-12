# Ex.05 Restaurant Website
# Date: 16/11/2026
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:

home.html

```
<!DOCTYPE html>
<html>
<head>
    <title>The Urban Bites</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1 class="site-title">THE URBAN BITES</h1>
        <p class="tagline">WHERE EVERYTHING IS DELICIOUS</p>
    </header>

    <nav>
        <a class="nav-link" href="home.html">Home</a>
        <a class="nav-link" href="menu.html">Menu</a>
        <a class="nav-link" href="administration.html">Administration</a>
        <a class="nav-link" href="contact.html">Contact Us</a>
    </nav>

    <div class="banner">
        <h2 class="banner-title">Where Every Bite Feels Like Home.</h2>
        <p class="banner-text">
            Savor the comfort of familiar favorites
            alongside exciting new flavors—crafted 
            to make every meal a celebration.
        </p>
    </div>

    <div class="home-boxes">

        <div class="card">
            <img class="card-img" src="ourmenu.jpeg">
            <h2 class="card-title">Our Menu</h2>
            <p>Explore a delicious variety of dishes prepared with fresh ingredients and love.</p>
            <a class="card-button" href="menu.html">Explore Menu</a>
        </div>

        <div class="card">
            <img class="card-img" src="ourrestaurant.jpeg">
            <h2 class="card-title">Our Restaurant</h2>
            <p>Enjoy a wonderful dining experience with great food and a welcoming atmosphere.</p>
            <a class="card-button" href="menu.html">Discover More</a>
        </div>

        <div class="card">
            <img class="card-img" src="contactus.jpeg">
            <h2 class="card-title">Contact Us</h2>
            <p>Our team would be delighted to hear from you. Contact us whenever you want.</p>
            <a class="card-button" href="contact.html">Contact Now</a>
        </div>

    </div>

</body>
</html>
```

menu.html

```
<!DOCTYPE html>
<html>
<head>
    <title>Our Menu - The Urban Bites</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1 class="site-title">THE URBAN BITES</h1>
        <p class="tagline">WHERE EVERYTHING IS DELICIOUS</p>
    </header>

    <nav>
        <a class="nav-link" href="home.html">Home</a>
        <a class="nav-link" href="menu.html">Menu</a>
        <a class="nav-link" href="administration.html">Administration</a>
        <a class="nav-link" href="contact.html">Contact Us</a>
    </nav>

    <h2 class="page-heading">OUR URBAN BITES MENU</h2>

    <div class="menu-box">

        <div class="food-card">
            <img class="food-img" src="chocodonut.jpeg">
            <h3 class="food-name">Chocolate Donut</h3>
            <p class="food-price">RS.150</p>
        </div>

        <div class="food-card">
            <img class="food-img" src="grillburg.jpeg">
            <h3 class="food-name">Grilled Burger</h3>
            <p class="food-price">RS.280</p>
        </div>

        <div class="food-card">
            <img class="food-img" src="vegnood.jpeg">
            <h3 class="food-name">Veg Noodles</h3>
            <p class="food-price">RS.190</p>
        </div>
        
        <div class="food-card">
            <img class="food-img" src="ic.jpeg">
            <h3 class="food-name">Ice Cream</h3>
            <p class="food-price">RS.190</p>
        </div>

        <div class="food-card">
            <img class="food-img" src="italpasta.jpeg">
            <h3 class="food-name">Italian Pasta</h3>
            <p class="food-price">RS.120</p>
        </div>

        <div class="food-card">
            <img class="food-img" src="cheesepizza.jpeg">
            <h3 class="food-name">Cheese Pizza</h3>
            <p class="food-price">RS.200</p>
        </div>

        <div class="food-card">
            <img class="food-img" src="ff.jpeg">
            <h3 class="food-name">French Fries</h3>
            <p class="food-price">RS.170</p>
        </div>

        <div class="food-card">
            <img class="food-img" src="cburg.jpeg">
            <h3 class="food-name">Classic Burger</h3>
            <p class="food-price">RS.280</p>
        </div>

         <div class="food-card">
            <img class="food-img" src="margpizza.jpeg">
            <h3 class="food-name">Margherita Pizza</h3>
            <p class="food-price">RS.290</p>
        </div>

        <div class="food-card">
            <img class="food-img" src="cb.jpeg">
            <h3 class="food-name">Chicken Biryani</h3>
            <p class="food-price">RS.180</p>
        </div>

        <div class="food-card">
            <img class="food-img" src="wspasta.jpeg">
            <h3 class="food-name">White Sauce Pasta</h3>
            <p class="food-price">RS.180</p>
        </div>

        <div class="food-card">
            <img class="food-img" src="fgsalad.jpeg">
            <h3 class="food-name">Fresh Garden Salad</h3>
            <p class="food-price">RS.250</p>
        </div>

    </div>

</body>
</html>
```

administration.html

```
<!DOCTYPE html>
<html>
<head>
    <title>Administration - The Urban Bites</title>
    <link rel="stylesheet" href="style.css">

</head>
<body>

    <header>
        <h1 class="site-title">THE URBAN BITES</h1>
        <p class="tagline">WHERE EVERYTHING IS DELICIOUS</p>
    </header>

    <nav>
        <a class="nav-link" href="home.html">Home</a>
        <a class="nav-link" href="menu.html">Menu</a>
        <a class="nav-link" href="administration.html">Administration</a>
        <a class="nav-link" href="contact.html">Contact Us</a>
    </nav>

    <h2 class="page-heading">MEET OUR TEAM</h2>
    <p class="page-description">The hardworking geniuses behind The Urban Bites.</p>

    <div class="admin-box">

        <div class="admin-card">
            <img class="admin-img" src="gd.jpeg">
            <h3 class="admin-name">Gordon Ramsay</h3>
            <p class="admin-job">Head Chef</p>
        </div>

        <div class="admin-card">
            <img class="admin-img" src="ak.jpeg">
            <h3 class="admin-name">Ajith Kumar</h3>
            <p class="admin-job">Managing Director</p>
        </div>

        <div class="admin-card">
            <img class="admin-img" src="ns.jpg">
            <h3 class="admin-name">Nikitha Sankhar</h3>
            <p class="admin-job">Human Resources Manager</p>
        </div>

        <div class="admin-card">
            <img class="admin-img" src="pr.jpeg">
            <h3 class="admin-name">Priyanka Reddy</h3>
            <p class="admin-job">Restaurant Manager</p>
        </div>

        <div class="admin-card">
            <img class="admin-img" src="kh.jpeg">
            <h3 class="admin-name">Kamal Haasan</h3>
            <p class="admin-job">Marketing Manager</p>
        </div>

        <div class="admin-card">
            <img class="admin-img" src="aj.jpeg">
            <h3 class="admin-name">Angelina Jolie</h3>
            <p class="admin-job">Customer Relations Manager</p>
        </div>

    </div>

</body>
</html>
```

contact.html

```
<!DOCTYPE html>
<html>
<head>
    <title>Contact Us - The Urban Bites</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1 class="site-title">THE URBAN BITES</h1>
        <p class="tagline">WHERE EVERYTHING IS DELICIOUS</p>
    </header>

    <nav>
        <a class="nav-link" href="home.html">Home</a>
        <a class="nav-link" href="menu.html">Menu</a>
        <a class="nav-link" href="administration.html">Administration</a>
        <a class="nav-link" href="contact.html">Contact Us</a>
    </nav>

    <h2 class="page-heading">CONTACT US</h2>
    <p class="page-description">Our team would be delighted to hear from you. Contact us whenever you want.</p>

    <div class="contact-box">

        <div class="contact-card">
            <h3 class="contact-title">Our Address</h3>
            <p>12, Saveetha Nagar Main Road,<br>
            Chennai, Tamil Nadu - 602105</p>
        </div>

        <div class="contact-card">
            <h3 class="contact-title">Phone Number</h3>
            <p>+91 55555 55555</p>
        </div>

        <div class="contact-card">
            <h3 class="contact-title">Email Address</h3>
            <p>theurbanbites@gmail.com</p>
        </div>

    </div>
    
</body>
</html>
```

style.css

```
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: BEIGE;
    color: BLACK;
}

header {
    background-color: lightblue;
    text-align: center;
    padding: 10px;
}

.site-title {
    font-size: 38px;
}

.tagline {
    font-size: 14px;
}

nav {
    background-color: BLACK;
    text-align: center;
    padding: 18px;
}

.nav-link {
    color: white;
    text-decoration: none;
    margin-left: 20px;
    margin-right: 20px;
    font-weight: bold;
}

.nav-link:hover {
    color: lightblue;
}

.banner {
    background-image: url("banner.jpeg");
    background-size: cover;
    background-position: center;
    color: white;
    text-align: center;
    padding: 80px;
}

.banner-title {
    font-size: 36px;
}

.banner-text {
    font-size: 18px;
}

.home-boxes {
    text-align: center;
    padding: 40px;
}

.card {
    display: inline-block;
    vertical-align: top;
    background-color: lightblue;
    width: 280px;
    height: 340px;
    padding: 25px;
    margin: 15px;
    border-radius: 10px;
}

.card-title {
    color: BLACK;
}

.card-button {
    display: inline-block;
    background-color: BLACK;
    color: white;
    padding: 10px 18px;
    text-decoration: none;
    border-radius:10px;
}

.card-button:hover {
    background-color: DARKRED;
}

.card-img {
    width: 280px;
    height: 150px;
}

.page-heading {
    text-align: center;
    font-size: 32px;
    padding-top: 10px;
}

.page-description {
    text-align: center;
    font-size: 17px;
}

.menu-box {
    text-align: center;
    width: 1150px;
    margin-left: auto;
    margin-right: auto;
    padding: 20px;
}

.food-card {
    display: inline-block;
    background-color: lightblue;
    width: 220px;
    padding: 15px;
    margin: 12px;
    border-radius: 10px;
}

.food-img {
    width: 220px;
    height: 160px;
}

.food-name {
    color: BLACK;
}

.food-price {
    font-size: 18px;
    font-weight: bold;
    color: DARKRED;
}

.admin-box {
    text-align: center;
    width: 1000px;
    margin-left: auto;
    margin-right: auto;
    padding: 20px;
}

.admin-card {
    display: inline-block;
    background-color: lightblue;
    width: 240px;
    padding: 20px;
    margin: 15px;
    border-radius: 10px;
}

.admin-img {
    width: 160px;
    height: 160px;
    border-radius: 50%;
}

.admin-name {
    color: BLACK;
}

.admin-job {
    color: DARKRED;
    font-weight: bold;
}

.contact-box {
    text-align: center;
    padding: 20px;
    height: 300px;
}

.contact-card {
    display: inline-block;
    vertical-align: top;
    background-color: lightblue;
    height:100px;
    width: 280px;
    padding: 25px;
    margin: 15px;
    border-radius: 10px;
}

.contact-title {
    color: DARKRED;
    font-size: 22px;
}
```

# OUTPUT:

<img src="home1.png">
<img src="home2.png">

<img src="menu1.png">
<img src="menu2.png">

<img src="admin1.png">
<img src="admin2.png">

<img src="contactus.png">

# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
