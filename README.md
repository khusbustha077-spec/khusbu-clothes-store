<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Clothes Store</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 0; padding: 0; background-color: #f4f4f4; }
        header { background-color: #333; color: white; padding: 1rem; text-align: center; }
        nav { display: flex; justify-content: center; gap: 1rem; margin-top: 1rem; }
        nav a { color: white; text-decoration: none; }
        .container { max-width: 1200px; margin: 0 auto; padding: 2rem; }
        .products { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 1rem; }
        .product { background: white; padding: 1rem; border-radius: 8px; box-shadow: 0 0 10px rgba(0,0,0,0.1); text-align: center; }
        .product img { width: 100%; height: 200px; object-fit: cover; }
        button { background: #28a745; color: white; border: none; padding: 0.5rem; cursor: pointer; }
        footer { background: #333; color: white; text-align: center; padding: 1rem; margin-top: 2rem; }
    </style>
</head>
<body>
    <header>
        <h1>Welcome to My Clothes Store</h1>
        <nav>
            <a href="#home">Home</a>
            <a href="#products">Products</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>
    
    <section id="home" class="container">
        <h2>Discover the Latest Fashion</h2>
        <p>Shop our collection of trendy clothes for men, women, and kids.</p>
    </section>
    
    <section id="products" class="container">
        <h2>Our Products</h2>
        <div class="products">
            <div class="product">
                <img src="https://via.placeholder.com/250x200?text=T-Shirt" alt="T-Shirt">
                <h3>Cotton T-Shirt</h3>
                <p>$19.99</p>
                <button onclick="addToCart('T-Shirt')">Add to Cart</button>
            </div>
            <div class="product">
                <img src="https://via.placeholder.com/250x200?text=Jeans" alt="Jeans">
                <h3>Denim Jeans</h3>
                <p>$49.99</p>
                <button onclick="addToCart('Jeans')">Add to Cart</button>
            </div>
            <div class="product">
                <img src="https://via.placeholder.com/250x200?text=Dress" alt="Dress">
                <h3>Summer Dress</h3>
                <p>$39.99</p>
                <button onclick="addToCart('Dress')">Add to Cart</button>
            </div>
            <!-- Add more products as needed -->
        </div>
    </section>
    
    <section id="contact" class="container">
        <h2>Contact Us</h2>
        <form>
            <label for="name">Name:</label><br>
            <input type="text" id="name" name="name"><br>
            <label for="email">Email:</label><br>
            <input type="email" id="email" name="email"><br>
            <label for="message">Message:</label><br>
            <textarea id="message" name="message"></textarea><br>
            <button type="submit">Send</button>
        </form>
    </section>
    
    <footer>
        <p>&copy; 2023 My Clothes Store. All rights reserved.</p>
    </footer>
    
    <script>
        function addToCart(item) {
            alert(item + ' added to cart!'); // Simple alert; replace with real cart logic
        }
    </script>
</body>
</html>
