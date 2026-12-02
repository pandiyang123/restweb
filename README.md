# Ex.07 Restaurant Website
## Date:30-11-2026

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
### index.html
```

<!DOCTYPE html>
<html>
<head>
    <title>Little Lemon</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- HEADER -->
    <header>
        <img src="images/logo.jpeg" alt="Little Lemon Logo">
    </header>

    <!-- NAVIGATION -->
    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <!-- BANNER -->
    <section class="banner">
        <h1>30% Off This Weekend</h1>

        <p>
            Enjoy a special weekend offer at Little Lemon!
            Explore our delicious dishes, prepared with fresh
            ingredients and authentic flavours. Bring your
            family and friends and enjoy a wonderful dining
            experience with us.
        </p>
    </section>

    <!-- MAIN CONTENT -->
    <main>

        <section class="card">
            <h2>Our New Menu</h2>

            <img src="images/menu.jpeg" alt="Our New Menu">

            <p>
                Discover our latest menu featuring delicious
                starters, freshly prepared main courses and
                delightful desserts. Every dish is carefully
                prepared using quality ingredients to give
                you a memorable dining experience.
            </p>

            <a href="menu.html">See our new menu</a>
        </section>

        <section class="card">
            <h2>Book a table</h2>

            <img src="images/booking.jpeg" alt="Book a Table">

            <p>
                Planning a family dinner or a special
                celebration? Reserve your table at Little
                Lemon and enjoy delicious food in a warm
                and welcoming atmosphere. We look forward
                to serving you!
            </p>

            <a href="contact.html">Book your table now</a>
        </section>

        <section class="card">
            <h2>Opening Hours</h2>

            <img src="images/chef.jpeg" alt="Our Chef">

            <p>
                Visit Little Lemon and enjoy freshly prepared
                meals throughout the week. Our friendly team
                is ready to welcome you and serve your
                favourite dishes.
            </p>

            <div class="timings">
                Mon - Fri: 2pm - 10pm<br>
                Sat: 2pm - 11pm<br>
                Sun: 2pm - 9pm
            </div>
        </section>

    </main>

    <!-- FOOTER -->
    <footer>

        <div class="footer-top">
            <img src="images/logo.jpeg" alt="Little Lemon Logo">
            <hr>
        </div>

        <p>
            Designed and Developed by
            <span>JAYATHANIKAIVEL</span>
        </p>

    </footer>

</body>
</html>
```

### menu.html
```

<!DOCTYPE html>
<html>
<head>
    <title>Little Lemon - Menu</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- HEADER -->
    <header>
        <img src="images/logo.jpeg" alt="Little Lemon Logo">
    </header>

    <!-- NAVIGATION -->
    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <!-- MENU HEADING -->
    <h1 class="page-title">Our Delicious Menu</h1>

    <p class="page-description">
        Explore our delicious collection of freshly prepared
        dishes made with quality ingredients and love.
    </p>

    <!-- FOOD ITEMS -->
    <main class="menu-container">

        <section class="food-card">
            <img src="images/menu.jpeg" alt="Grilled Vegetable Skewers">
            <h2>Grilled Vegetable Skewers</h2>
            <p>Fresh vegetables grilled with special herbs and spices.</p>
            <h3>₹180</h3>
        </section>

        <section class="food-card">
            <img src="images/booking.jpeg" alt="Garden Fresh Salad">
            <h2>Garden Fresh Salad</h2>
            <p>A refreshing salad prepared with fresh vegetables.</p>
            <h3>₹150</h3>
        </section>

        <section class="food-card">
            <img src="images/chef.jpeg" alt="Chef's Special Pasta">
            <h2>Chef's Special Pasta</h2>
            <p>Delicious pasta tossed in a rich and creamy sauce.</p>
            <h3>₹250</h3>
        </section>

        <section class="food-card">
            <img src="images/menu.jpeg" alt="Paneer Tikka">
            <h2>Paneer Tikka</h2>
            <p>Soft paneer cubes marinated with aromatic spices.</p>
            <h3>₹220</h3>
        </section>

        <section class="food-card">
            <img src="images/booking.jpeg" alt="Veg Biryani">
            <h2>Veg Biryani</h2>
            <p>Flavourful rice cooked with vegetables and spices.</p>
            <h3>₹200</h3>
        </section>

        <section class="food-card">
            <img src="images/chef.jpeg" alt="Mushroom Pizza">
            <h2>Mushroom Pizza</h2>
            <p>Freshly baked pizza topped with mushrooms and cheese.</p>
            <h3>₹280</h3>
        </section>

        <section class="food-card">
            <img src="images/menu.jpeg" alt="Crispy French Fries">
            <h2>Crispy French Fries</h2>
            <p>Golden crispy potato fries served with tomato sauce.</p>
            <h3>₹120</h3>
        </section>

        <section class="food-card">
            <img src="images/booking.jpeg" alt="Veg Sandwich">
            <h2>Veg Sandwich</h2>
            <p>A tasty sandwich filled with fresh vegetables and cheese.</p>
            <h3>₹130</h3>
        </section>

        <section class="food-card">
            <img src="images/chef.jpeg" alt="Tomato Soup">
            <h2>Tomato Soup</h2>
            <p>Warm and creamy tomato soup with fresh herbs.</p>
            <h3>₹100</h3>
        </section>

        <section class="food-card">
            <img src="images/menu.jpeg" alt="Chocolate Brownie">
            <h2>Chocolate Brownie</h2>
            <p>Rich chocolate brownie served as a delightful dessert.</p>
            <h3>₹140</h3>
        </section>

        <section class="food-card">
            <img src="images/booking.jpeg" alt="Fresh Lemon Juice">
            <h2>Fresh Lemon Juice</h2>
            <p>A refreshing drink made with freshly squeezed lemons.</p>
            <h3>₹80</h3>
        </section>

        <section class="food-card">
            <img src="images/chef.jpeg" alt="Vanilla Ice Cream">
            <h2>Vanilla Ice Cream</h2>
            <p>Classic creamy vanilla ice cream.</p>
            <h3>₹90</h3>
        </section>

    </main>

    <!-- FOOTER -->
    <footer>
        <div class="footer-top">
            <img src="images/logo.jpeg" alt="Little Lemon Logo">
            <hr>
        </div>

        <p>
            Designed and Developed by
            <span>JAYATHANIKAIVEL</span>
        </p>
    </footer>

</body>
</html>
```

### administration.html
```

<!DOCTYPE html>
<html>
<head>
    <title>Little Lemon - Administration</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- HEADER -->
    <header>
        <img src="images/logo.jpeg" alt="Little Lemon Logo">
    </header>

    <!-- NAVIGATION -->
    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <!-- PAGE HEADING -->
    <h1 class="page-title">Our Administration Team</h1>

    <p class="page-description">
        Meet our dedicated team members who work together
        to provide you with an excellent dining experience.
    </p>

    <!-- ADMINISTRATION TEAM -->
    <main class="admin-container">

        <section class="admin-card">
            <img src="images/manager.png" alt="Restaurant Manager">
            <h2>Arun Kumar</h2>
            <h3>Restaurant Manager</h3>
            <p>Responsible for managing restaurant operations and ensuring customer satisfaction.</p>
        </section>

        <section class="admin-card">
            <img src="images/head-chef.png" alt="Head Chef">
            <h2>Priya Sharma</h2>
            <h3>Head Chef</h3>
            <p>Leads the kitchen team and prepares delicious dishes using fresh ingredients.</p>
        </section>

        <section class="admin-card">
            <img src="images/assistant-chef.png" alt="Assistant Chef">
            <h2>Rahul Verma</h2>
            <h3>Assistant Chef</h3>
            <p>Assists the head chef in food preparation and maintaining kitchen quality.</p>
        </section>

        <section class="admin-card">
            <img src="images/supervisor.png" alt="Restaurant Supervisor">
            <h2>Meena Devi</h2>
            <h3>Restaurant Supervisor</h3>
            <p>Supervises daily activities and coordinates restaurant staff.</p>
        </section>

        <section class="admin-card">
            <img src="images/marketing.png" alt="Marketing Manager">
            <h2>Karthik Raj</h2>
            <h3>Marketing Manager</h3>
            <p>Manages promotional activities and develops marketing strategies.</p>
        </section>

        <section class="admin-card">
            <img src="images/customer-relations.png" alt="Customer Relations Manager">
            <h2>Anjali Nair</h2>
            <h3>Customer Relations Manager</h3>
            <p>Handles customer feedback and ensures a pleasant dining experience.</p>
        </section>

    </main>

    <!-- FOOTER -->
    <footer>
        <div class="footer-top">
            <img src="images/logo.jpeg" alt="Little Lemon Logo">
            <hr>
        </div>

        <p>
            Designed and Developed by
            <span>JAYATHANIKAIVEL</span>
        </p>
    </footer>

</body>
</html>
```

### contact.html
```

<!DOCTYPE html>
<html>
<head>
    <title>Little Lemon - Contact Us</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- HEADER -->
    <header>
        <img src="images/logo.jpeg" alt="Little Lemon Logo">
    </header>

    <!-- NAVIGATION -->
    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <!-- PAGE HEADING -->
    <h1 class="page-title">Contact Us</h1>

    <p class="page-description">
        We would love to hear from you!
        Get in touch with us for reservations,
        enquiries and feedback.
    </p>

    <!-- CONTACT INFORMATION -->
    <main class="contact-container">

        <section class="contact-card">

            <h2>Visit Us</h2>

            <p>
                Little Lemon Restaurant<br>
                25 Anna Salai,<br>
                Chennai, Tamil Nadu,<br>
                India - 600002
            </p>

        </section>

        <section class="contact-card">

            <h2>Call Us</h2>

            <p>
                Phone: +91 98765 43210
            </p>

            <p>
                Our team is available to help
                you with reservations and enquiries.
            </p>

        </section>

        <section class="contact-card">

            <h2>Email Us</h2>

            <p>
                Email: littlelemon@example.com
            </p>

            <p>
                Send us your questions and
                feedback. We will be happy to assist you.
            </p>

        </section>

    </main>

    <!-- FOOTER -->
    <footer>

        <div class="footer-top">
            <img src="images/logo.jpeg" alt="Little Lemon Logo">
            <hr>
        </div>

        <p>
            Designed and Developed by
            <span>JAYATHANIKAIVEL</span>
        </p>

    </footer>

</body>
</html>
```

### style.css
```

/* GENERAL STYLING */

* {
    box-sizing: border-box;
}

body {
    background-color: #edefee;
    margin: 0;
    padding: 0 5.5%;
    font-family: Georgia, serif;
    color: black;
}


/* HEADER */

header {
    text-align: center;
    padding: 60px 0 35px;
}

header img {
    width: 650px;
    max-width: 90%;
    height: 180px;
    object-fit: contain;
}


/* NAVIGATION BAR */

nav {
    background-color: #333333;
    border-radius: 20px;
    display: flex;
    justify-content: space-around;
    align-items: center;
    padding: 15px 10px;
    margin-bottom: 44px;
}

nav a {
    color: white;
    text-decoration: none;
    font-family: Arial, sans-serif;
    font-size: 28px;
    font-weight: bold;
}

nav a:hover {
    color: #dddddd;
}


/* PROMOTIONAL BANNER */

.banner {
    background-image: linear-gradient(
        rgba(0, 0, 0, 0.25),
        rgba(0, 0, 0, 0.25)
    ), url("images/banner.png");

    background-size: cover;
    background-position: center;
    border-radius: 22px;
    padding: 20px;
    height: 246px;
    color: white;
    margin-bottom: 22px;
}

.banner h1 {
    font-size: 42px;
    margin-top: 22px;
    margin-bottom: 45px;
}

.banner p {
    font-size: 16px;
    line-height: 1.65;
    max-width: 900px;
}


/* THREE CONTENT CARDS */

main {
    display: flex;
    gap: 20px;
    margin-bottom: 22px;
}

.card {
    background-color: #f5e5d5;
    border-radius: 22px;
    padding: 22px;
    flex: 1;
    min-width: 0;
}

.card h2 {
    font-size: 30px;
    margin-top: 20px;
    margin-bottom: 24px;
}

.card img {
    width: 100%;
    height: 240px;
    object-fit: cover;
}

.card p {
    font-size: 16px;
    line-height: 1.7;
    margin-top: 28px;
    margin-bottom: 24px;
}

.card a {
    color: blue;
    font-size: 16px;
}

.timings {
    text-align: center;
    font-size: 16px;
    line-height: 1.7;
    margin-top: 22px;
}


/* FOOTER */

footer {
    padding: 0 20px 15px;
}

.footer-top {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-top: 20px;
    margin-bottom: 55px;
}

.footer-top img {
    width: 90px;
    height: 105px;
    object-fit: contain;
}

.footer-top hr {
    width: 48%;
    border: none;
    border-top: 2px solid #333333;
}

footer p {
    text-align: center;
    color: #536dfe;
    font-size: 16px;
    margin-top: 55px;
}

footer span {
    color: red;
}


/* RESPONSIVE DESIGN */

@media (max-width: 800px) {

    body {
        padding: 0 4%;
    }

    nav {
        flex-wrap: wrap;
        gap: 15px;
    }

    nav a {
        font-size: 18px;
    }

    main {
        flex-direction: column;
    }

    .banner {
        height: auto;
        min-height: 246px;
    }

    .banner h1 {
        font-size: 30px;
    }

}


/* MENU PAGE */

.page-title {
    text-align: center;
    font-size: 38px;
    margin-top: 35px;
}

.page-description {
    text-align: center;
    font-size: 18px;
    margin-bottom: 35px;
}

.menu-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    margin-bottom: 40px;
}

.food-card {
    background-color: #f5e5d5;
    border-radius: 22px;
    padding: 20px;
    text-align: center;
}

.food-card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
}

.food-card h2 {
    font-size: 22px;
}

.food-card p {
    font-size: 16px;
    line-height: 1.5;
}

.food-card h3 {
    color: #315b48;
    font-size: 22px;
}

@media (max-width: 800px) {
    .menu-container {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 500px) {
    .menu-container {
        grid-template-columns: 1fr;
    }
}


/* ADMINISTRATION PAGE */

.admin-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    margin-bottom: 40px;
}

.admin-card {
    background-color: #f5e5d5;
    border-radius: 22px;
    padding: 20px;
    text-align: center;
}

.admin-card img {
    width: 100%;
    height: 250px;
    object-fit: cover;
    border-radius: 10px;
}

.admin-card h2 {
    font-size: 24px;
    margin-bottom: 8px;
}

.admin-card h3 {
    color: #315b48;
    font-size: 18px;
    margin-top: 5px;
}

.admin-card p {
    font-size: 16px;
    line-height: 1.5;
}

@media (max-width: 800px) {
    .admin-container {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 500px) {
    .admin-container {
        grid-template-columns: 1fr;
    }
}


/* CONTACT US PAGE */

.contact-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    margin-top: 40px;
    margin-bottom: 60px;
}

.contact-card {
    background-color: #f5e5d5;
    border-radius: 22px;
    padding: 35px 25px;
    text-align: center;
    min-height: 230px;
}

.contact-card h2 {
    font-size: 28px;
    color: #315b48;
}

.contact-card p {
    font-size: 17px;
    line-height: 1.8;
}

@media (max-width: 800px) {
    .contact-container {
        grid-template-columns: 1fr;
    }
}
```

## OUTPUT:
<img width="1910" height="978" alt="Screenshot 2026-12-02 085457" src="https://github.com/user-attachments/assets/98aa4dbd-159b-4e6d-b54b-63ffc95e4ba0" />

<img width="1905" height="931" alt="Screenshot 2026-12-02 085507" src="https://github.com/user-attachments/assets/a44167f1-a4c6-41b4-8103-45f4ab7e3318" />


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
