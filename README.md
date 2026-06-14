// Ember & Oak - Website Script

// Dark Mode Toggle
const themeButton = document.getElementById("theme-toggle");

if (themeButton) {
    themeButton.addEventListener("click", () => {
        document.body.classList.toggle("dark-mode");

        const currentTheme = document.body.classList.contains("dark-mode")
            ? "dark"
            : "light";

        localStorage.setItem("theme", currentTheme);
    });

    // Load saved theme
    if (localStorage.getItem("theme") === "dark") {
        document.body.classList.add("dark-mode");
    }
}

// Shopping Cart
let cart = [];

const addButtons = document.querySelectorAll(".add-to-cart");
const cartCount = document.getElementById("cart-count");

function updateCartCount() {
    if (cartCount) {
        cartCount.textContent = cart.length;
    }
}

addButtons.forEach(button => {
    button.addEventListener("click", () => {
        const productName = button.dataset.product;

        cart.push(productName);
        updateCartCount();

        alert(`${productName} added to cart!`);
    });
});

// Checkout
const checkoutButton = document.getElementById("checkout-btn");

if (checkoutButton) {
    checkoutButton.addEventListener("click", () => {
        if (cart.length === 0) {
            alert("Your cart is empty.");
            return;
        }

        alert(
            `Thank you for shopping with Ember & Oak!\n\nItems: ${cart.length}\n\nDemo checkout completed.`
        );

        cart = [];
        updateCartCount();
    });
}
<button id="theme-toggle">🌙 Toggle Theme</button>

<h3>Vanilla Glow Candle</h3>
<button class="add-to-cart" data-product="Vanilla Glow Candle">
    Add to Cart
</button>

<h3>Autumn Spice Candle</h3>
<button class="add-to-cart" data-product="Autumn Spice Candle">
    Add to Cart
</button>

<p>Cart: <span id="cart-count">0</span></p>

<button id="checkout-btn">Checkout</button>

<script src="script.js"></script>
.dark-mode {
    background-color: #1a1a1a;
    color: white;
}
