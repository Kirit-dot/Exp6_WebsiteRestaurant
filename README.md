# Ex.06 Restaurant Website
## Date:24.12.25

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
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ocean's Catch - Fresh Seafood Restaurant</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            color: #333;
        }

        header {
            background-color: #0a4d68;
            color: white;
            padding: 20px 0;
            text-align: center;
        }

        header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
        }

        header p {
            font-size: 1.1em;
        }

        nav {
            background-color: #088395;
            padding: 15px 0;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            padding: 10px 20px;
            margin: 0 10px;
            font-size: 1.1em;
        }

        nav a:hover {
            background-color: #05bfdb;
            border-radius: 5px;
        }

        .hero {
            background: linear-gradient(rgba(0,0,0,0.3), rgba(0,0,0,0.3)), 
                        url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 600"><rect fill="%230a4d68" width="1200" height="600"/><path fill="%23088395" d="M0 300 Q300 250 600 300 T1200 300 V600 H0 Z"/></svg>');
            background-size: cover;
            background-position: center;
            height: 400px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            text-align: center;
        }

        .hero-content h2 {
            font-size: 3em;
            margin-bottom: 20px;
        }

        .hero-content p {
            font-size: 1.5em;
        }

        section {
            padding: 50px 20px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .menu {
            background-color: #f4f4f4;
        }

        .menu h2 {
            text-align: center;
            font-size: 2.5em;
            margin-bottom: 40px;
            color: #0a4d68;
        }

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .menu-item {
            background-color: white;
            padding: 25px;
            border-radius: 10px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        .menu-item img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            border-radius: 8px;
            margin-bottom: 15px;
        }

        .menu-item h3 {
            color: #088395;
            margin-bottom: 10px;
            font-size: 1.5em;
        }

        .menu-item p {
            color: #666;
            margin-bottom: 10px;
        }

        .price {
            color: #0a4d68;
            font-weight: bold;
            font-size: 1.2em;
        }

        .specials h2 {
            text-align: center;
            font-size: 2.5em;
            margin-bottom: 40px;
            color: #0a4d68;
        }

        .special-card {
            background-color: #e8f4f8;
            padding: 30px;
            border-radius: 10px;
            margin-bottom: 20px;
            border-left: 5px solid #088395;
        }

        .special-card h3 {
            color: #0a4d68;
            margin-bottom: 10px;
        }

        .contact {
            background-color: #0a4d68;
            color: white;
            text-align: center;
        }

        .contact h2 {
            font-size: 2.5em;
            margin-bottom: 30px;
        }

        .contact-info {
            font-size: 1.2em;
            line-height: 2;
        }

        .contact-info p {
            margin: 10px 0;
        }

        footer {
            background-color: #05353f;
            color: white;
            text-align: center;
            padding: 20px 0;
        }
    </style>
</head>
<body>
    <header>
        <h1>🦞 Ocean's Catch</h1>
        <p>Fresh Seafood Daily</p>
    </header>

    <nav>
        <a href="#home">Home</a>
        <a href="#menu">Menu</a>
        <a href="#specials">Specials</a>
        <a href="#contact">Contact</a>
    </nav>

    <div class="hero" id="home">
        <div class="hero-content">
            <h2>Welcome to Ocean's Catch</h2>
            <p>Experience the freshest seafood in town</p>
        </div>
    </div>

    <section class="menu" id="menu">
        <h2>Our Menu</h2>
        <div class="menu-grid">
            <div class="menu-item">
                <img src="205.jpg.jpeg" alt="Grilled Salmon">
                <h3>Grilled Salmon</h3>
                <p>Fresh Atlantic salmon grilled to perfection, served with vegetables and lemon butter sauce</p>
                <span class="price">$18.99</span>
            </div>

            <div class="menu-item">
                <img src="211.jpg.jpeg" alt="Lobster Roll">
                <h3>Lobster Roll</h3>
                <p>Maine lobster meat with mayo, celery, and herbs in a toasted bun</p>
                <span class="price">$22.99</span>
            </div>

            <div class="menu-item">
                <img src="218.jpg.jpeg" alt="Fish and Chips">
                <h3>Fish & Chips</h3>
                <p>Beer-battered cod with crispy fries and tartar sauce</p>
                <span class="price">$14.99</span>
            </div>

            <div class="menu-item">
                <img src="225.jpg.jpeg" alt="Shrimp Scampi">
                <h3>Shrimp Scampi</h3>
                <p>Jumbo shrimp sautéed in garlic, white wine, and butter over pasta</p>
                <span class="price">$16.99</span>
            </div>

            <div class="menu-item">
                <img src="232.jpg.jpeg" alt="Seafood Platter">
                <h3>Seafood Platter</h3>
                <p>A combination of lobster tail, shrimp, scallops, and fish</p>
                <span class="price">$28.99</span>
            </div>

            <div class="menu-item">
                <img src="239.jpg.jpeg" alt="Clam Chowder">
                <h3>Clam Chowder</h3>
                <p>Creamy New England style soup loaded with fresh clams</p>
                <span class="price">$8.99</span>
            </div>
        </div>
    </section>

    <section class="specials" id="specials">
        <h2>Today's Specials</h2>
        
        <div class="special-card">
            <h3>🐟 Catch of the Day</h3>
            <p>Ask your server about today's fresh catch, prepared your way - grilled, fried, or blackened</p>
            <span class="price">Market Price</span>
        </div>

        <div class="special-card">
            <h3>🦐 Tuesday Shrimp Night</h3>
            <p>All-you-can-eat shrimp every Tuesday! Choose from fried, grilled, or coconut shrimp</p>
            <span class="price">$19.99</span>
        </div>

        <div class="special-card">
            <h3>🦀 Weekend Crab Feast</h3>
            <p>Fresh steamed crabs every Saturday and Sunday served with corn and potatoes</p>
            <span class="price">$24.99</span>
        </div>
    </section>

    <section class="contact" id="contact">
        <h2>Visit Us</h2>
        <div class="contact-info">
            <p>📍 123 Harbor Street, Coastal City, CA 90210</p>
            <p>📞 Phone: (555) 123-4567</p>
            <p>📧 Email: info@oceanscatch.com</p>
            <p>🕒 Hours: Mon-Sun, 11:00 AM - 10:00 PM</p>
        </div>
    </section>

    <footer>
        <p>&copy; 2024 Ocean's Catch Restaurant. All rights reserved.</p>
    </footer>
</body>
</html>
```

## OUTPUT:
![alt text](image.png)![alt text](<Screenshot 2025-12-24 111258.png>)![alt text](<Screenshot 2025-12-24 111444.png>)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
