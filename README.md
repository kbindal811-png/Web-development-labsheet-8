# Web-development-labsheet-8
1.Online book store website 
index.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Khushi's Library</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>Khushi's Library</h1>
    <p>Your Online Home for Books</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#books">Books</a>
    <a href="#cart">Cart</a>
    <a href="#contact">Contact</a>
</nav>

<section id="home" class="hero">
    <h2>Welcome to Khushi's Library</h2>
    <p>Buy your favourite books online at affordable prices.</p>
    <button onclick="scrollToBooks()">Explore Books</button>
</section>

<section id="books">
    <h2>Our Book Collection</h2>

    <div class="book-container">

        <div class="book">
            <h3>The Silent River</h3>
            <p>Author: A. Sharma</p>
            <p>Category: Fiction</p>
            <p>Price: ₹299</p>
            <button onclick="addToCart('The Silent River', 299)">Add to Cart</button>
        </div>

        <div class="book">
            <h3>Learn PHP Easily</h3>
            <p>Author: R. Verma</p>
            <p>Category: Programming</p>
            <p>Price: ₹449</p>
            <button onclick="addToCart('Learn PHP Easily', 449)">Add to Cart</button>
        </div>

        <div class="book">
            <h3>Mastering HTML & CSS</h3>
            <p>Author: K. Mehta</p>
            <p>Category: Programming</p>
            <p>Price: ₹399</p>
            <button onclick="addToCart('Mastering HTML & CSS', 399)">Add to Cart</button>
        </div>

        <div class="book">
            <h3>Data Structures Made Simple</h3>
            <p>Author: P. Singh</p>
            <p>Category: Academic</p>
            <p>Price: ₹550</p>
            <button onclick="addToCart('Data Structures Made Simple', 550)">Add to Cart</button>
        </div>

        <div class="book">
            <h3>The Power of Habits</h3>
            <p>Author: N. Kapoor</p>
            <p>Category: Self-Help</p>
            <p>Price: ₹350</p>
            <button onclick="addToCart('The Power of Habits', 350)">Add to Cart</button>
        </div>

        <div class="book">
            <h3>MCA Entrance Guide</h3>
            <p>Author: S. Gupta</p>
            <p>Category: Competitive Exams</p>
            <p>Price: ₹599</p>
            <button onclick="addToCart('MCA Entrance Guide', 599)">Add to Cart</button>
        </div>

        <div class="book">
            <h3>Python Programming Basics</h3>
            <p>Author: M. Khan</p>
            <p>Category: Programming</p>
            <p>Price: ₹499</p>
            <button onclick="addToCart('Python Programming Basics', 499)">Add to Cart</button>
        </div>

        <div class="book">
            <h3>Stories for Kids</h3>
            <p>Author: R. Das</p>
            <p>Category: Children Books</p>
            <p>Price: ₹199</p>
            <button onclick="addToCart('Stories for Kids', 199)">Add to Cart</button>
        </div>

    </div>
</section>

<section id="cart">
    <h2>Your Cart</h2>
    <ul id="cartList"></ul>
    <h3>Total: ₹<span id="totalAmount">0</span></h3>
</section>

<section id="contact">
    <h2>Checkout Form</h2>

    <form action="process.php" method="POST" onsubmit="return validateOrder()">
        <input type="text" name="name" placeholder="Enter your name" required>

        <input type="email" name="email" placeholder="Enter your email" required>

        <input type="text" name="phone" placeholder="Enter phone number" required>

        <textarea name="address" placeholder="Enter delivery address" required></textarea>

        <input type="hidden" name="cartData" id="cartData">
        <input type="hidden" name="totalData" id="totalData">

        <button type="submit">Place Order</button>
    </form>
</section>

<footer>
    <h3>Khushi's Library</h3>
    <p>Owner: Khushi Bindal</p>
    <p>Email: support@klibrary.com</p>
    <p>Phone: 7505160000</p>
    <p>Address: Haridwar</p>
    <p>© 2026 Khushi's Library. All Rights Reserved.</p>
</footer>

<script src="script.js"></script>
</body>
</html>

styel.css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f4f7fb;
    color: #222;
}

header {
    background: navy;
    color: white;
    text-align: center;
    padding: 25px;
}

header h1 {
    font-size: 38px;
    margin-bottom: 8px;
}

header p {
    font-size: 18px;
    color: gold;
}

nav {
    background: #111;
    text-align: center;
    padding: 12px;
    position: sticky;
    top: 0;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 15px;
    font-weight: bold;
}

nav a:hover {
    color: gold;
}

.hero {
    background: linear-gradient(rgba(0,0,80,0.8), rgba(0,0,80,0.8));
    color: white;
    text-align: center;
    padding: 80px 20px;
}

.hero h2 {
    font-size: 35px;
    margin-bottom: 15px;
}

.hero p {
    font-size: 18px;
    margin-bottom: 20px;
}

section {
    padding: 40px 25px;
}

section h2 {
    text-align: center;
    color: navy;
    margin-bottom: 30px;
    font-size: 30px;
}

.book-container {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 22px;
}

.book {
    background: white;
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.12);
    text-align: center;
}

.book h3 {
    color: navy;
    margin-bottom: 10px;
}

.book p {
    margin: 8px 0;
}

button {
    background: gold;
    color: navy;
    border: none;
    padding: 11px 18px;
    border-radius: 6px;
    font-weight: bold;
    cursor: pointer;
    margin-top: 10px;
}

button:hover {
    background: #e0b800;
}

#cart {
    background: white;
    max-width: 900px;
    margin: 30px auto;
    border-radius: 10px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.12);
}

#cartList {
    list-style: none;
    margin-bottom: 20px;
}

#cartList li {
    background: #f1f1f1;
    margin: 10px 0;
    padding: 12px;
    border-radius: 6px;
}

form {
    max-width: 550px;
    margin: auto;
    background: white;
    padding: 25px;
    border-radius: 10px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.12);
}

input,
textarea {
    width: 100%;
    padding: 13px;
    margin: 10px 0;
    border: 1px solid #bbb;
    border-radius: 6px;
    font-size: 15px;
}

textarea {
    height: 110px;
    resize: none;
}

footer {
    background: navy;
    color: white;
    text-align: center;
    padding: 25px;
    margin-top: 30px;
}

footer h3 {
    color: gold;
    margin-bottom: 10px;
}

footer p {
    margin: 5px 0;
}

@media screen and (max-width: 900px) {
    .book-container {
        grid-template-columns: repeat(2, 1fr);
    }

    header h1 {
        font-size: 30px;
    }
}

@media screen and (max-width: 600px) {
    .book-container {
        grid-template-columns: 1fr;
    }

    nav a {
        display: block;
        margin: 10px;
    }

    .hero h2 {
        font-size: 26px;
    }
}

script.js
let cart = [];
let total = 0;

function addToCart(bookName, price) {
    cart.push({
        name: bookName,
        price: price
    });

    total = total + price;

    displayCart();
}

function displayCart() {
    let cartList = document.getElementById("cartList");
    let totalAmount = document.getElementById("totalAmount");
    let cartData = document.getElementById("cartData");
    let totalData = document.getElementById("totalData");

    cartList.innerHTML = "";

    cart.forEach(function(item, index) {
        let li = document.createElement("li");
        li.innerHTML = item.name + " - ₹" + item.price +
            " <button onclick='removeItem(" + index + ")'>Remove</button>";
        cartList.appendChild(li);
    });

    totalAmount.innerText = total;

    let cartText = cart.map(function(item) {
        return item.name + " - ₹" + item.price;
    }).join(", ");

    cartData.value = cartText;
    totalData.value = total;
}

function removeItem(index) {
    total = total - cart[index].price;
    cart.splice(index, 1);
    displayCart();
}

function validateOrder() {
    if (cart.length === 0) {
        alert("Please add at least one book to cart before placing order.");
        return false;
    }

    alert("Your order is being placed.");
    return true;
}

function scrollToBooks() {
    document.getElementById("books").scrollIntoView({
        behavior: "smooth"
    });
}

process.php
<?php
if ($_SERVER["REQUEST_METHOD"] == "POST") {

    $name = $_POST['name'];
    $email = $_POST['email'];
    $phone = $_POST['phone'];
    $address = $_POST['address'];
    $cart = $_POST['cartData'];
    $total = $_POST['totalData'];

} else {
    header("Location: index.html");
    exit();
}
?>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Order Confirmation - Khushi's Library</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f4f7fb;
            padding: 30px;
        }

        .box {
            max-width: 650px;
            margin: auto;
            background: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        }

        h1 {
            color: navy;
            text-align: center;
        }

        p {
            font-size: 17px;
            margin: 12px 0;
        }

        strong {
            color: navy;
        }

        .success {
            background: #e2f8e2;
            color: green;
            padding: 15px;
            border-radius: 6px;
            text-align: center;
            margin-bottom: 20px;
            font-weight: bold;
        }

        a {
            display: inline-block;
            background: gold;
            color: navy;
            padding: 12px 18px;
            text-decoration: none;
            border-radius: 6px;
            font-weight: bold;
            margin-top: 20px;
        }
    </style>
</head>
<body>

<div class="box">
    <h1>Khushi's Library</h1>

    <div class="success">
        Order Placed Successfully!
    </div>

    <p><strong>Customer Name:</strong> <?php echo $name; ?></p>
    <p><strong>Email:</strong> <?php echo $email; ?></p>
    <p><strong>Phone:</strong> <?php echo $phone; ?></p>
    <p><strong>Address:</strong> <?php echo $address; ?></p>
    <p><strong>Books Ordered:</strong> <?php echo $cart; ?></p>
    <p><strong>Total Amount:</strong> ₹<?php echo $total; ?></p>

    <p>Thank you for shopping with Khushi's Library.</p>

    <a href="index.html">Back to Home</a>
</div>

</body>
</html>




2.Design and develop a responsive website for a fictional client, incorporating modern web 
design principles, accessibility standards, and interactive elements. 

Project Title

Responsive Online Book Store Website for Khushi’s Library

Project Description

This project is a responsive and dynamic website designed for a fictional client named Khushi’s Library. The website allows users to browse books, add books to a cart, calculate the total amount, and place an order using a PHP form.
The website uses modern web design principles such as a clean layout, proper spacing, attractive colors, card-based book sections, sticky navigation, and responsive design for mobile, tablet, and desktop screens.

Accessibility Features

The website includes:

Proper heading structure
Clear navigation links
Readable font size
Good color contrast
Form placeholders and required fields
Responsive layout for all screen sizes

Interactive Elements

The website includes:

Add to Cart button
Remove from Cart button
Auto total calculation
Smooth scroll button
Form validation using JavaScript
PHP order confirmation page
Technologies Used
HTML
CSS
JavaScript
PHP

Fictional Client Details

Client Name: Khushi Bindal
Website Name: Khushi’s Library
Email: support@klibrary.com

Phone: 7505160000
Address: Haridwar

Objective

To design and develop a responsive website for a fictional client, incorporating modern web design principles, accessibility standards, and interactive elements.



