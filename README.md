import os
import uuid
import base64
import io
from datetime import datetime, timedelta
from PIL import Image
from flask import Flask, request, render_template_string, session, redirect, url_for, jsonify, send_from_directory, abort
from pymongo import MongoClient
from werkzeug.utils import secure_filename
from slugify import slugify
import hashlib
import time
import json

app = Flask(__name__)
app.secret_key = os.environ.get('SECRET_KEY', 'change_me')
SITE_NAME = os.environ.get('SITE_NAME', 'TeeLux')
BASE_URL = os.environ.get('BASE_URL', 'http://localhost:5000')
UPLOAD_DIR = os.environ.get('ASSET_DIR', 'uploads')
ADMIN_USER = os.environ.get('ADMIN_USER', 'admin')
ADMIN_PASS = os.environ.get('ADMIN_PASS', 'admin123')
ALLOWED_EXTENSIONS = {'png', 'jpg', 'jpeg'}
MAX_IMAGE_SIZE = 5 * 1024 * 1024  # 5MB
os.makedirs(UPLOAD_DIR, exist_ok=True)

client = MongoClient(os.environ.get('MONGO_URI', 'mongodb://localhost:27017/teelux'))
db = client.teelux
db.products.create_index([('slug', 1)])
db.products.create_index([('status', 1)])
db.products.create_index([('tags', 1)])
db.orders.create_index([('order_id', 1)])
db.reviews.create_index([('product_id', 1)])

def format_money(amount, currency='BDT'):
    return f"{currency} {amount:,.2f}"

def generate_sku(product_name, color, size):
    return f"{product_name[:3].upper()}-{color[:3].upper()}-{size}-{str(uuid.uuid4())[:4]}"

def compress_image(file, max_size=800):
    img = Image.open(file)
    img.thumbnail((max_size, max_size))
    output = io.BytesIO()
    img.save(output, format='JPEG', quality=85)
    output.seek(0)
    return output

def allowed_file(filename):
    return '.' in filename and filename.rsplit('.', 1)[1].lower() in ALLOWED_EXTENSIONS

def rate_limit(ip, action, limit=5, window=60):
    key = f"ratelimit:{ip}:{action}"
    count = db.ratelimits.find_one({'_id': key})
    now = time.time()
    if not count:
        db.ratelimits.insert_one({'_id': key, 'count': 1, 'start': now})
        return True
    if now - count['start'] > window:
        db.ratelimits.update_one({'_id': key}, {'$set': {'count': 1, 'start': now}})
        return True
    if count['count'] >= limit:
        return False
    db.ratelimits.update_one({'_id': key}, {'$inc': {'count': 1}})
    return True

# HTML Templates
BASE_TEMPLATE = '''
<!DOCTYPE html>
<html lang="en" x-data="{ darkMode: localStorage.getItem('darkMode') === 'true' }" x-init="$watch('darkMode', val => localStorage.setItem('darkMode', val))">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{{ title }} - {{ site_name }}</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/htmx.org@1.9.6"></script>
    <script src="https://unpkg.com/alpinejs@3.10.5/dist/cdn.min.js" defer></script>
    <script src="https://unpkg.com/lucide@0.441.0/dist/umd/lucide.min.js"></script>
    <style>
        [x-cloak] { display: none !important; }
        body { transition: background-color 0.3s, color 0.3s; }
        .dark { background-color: #1a202c; color: #e2e8f0; }
    </style>
</head>
<body :class="{ 'dark': darkMode }" class="min-h-screen flex flex-col bg-gray-100 dark:bg-gray-900">
    <nav class="sticky top-0 bg-white dark:bg-gray-800 shadow-lg z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex justify-between items-center">
            <a href="/" class="text-2xl font-bold text-gray-900 dark:text-white">{{ site_name }}</a>
            <div class="flex items-center space-x-4">
                <div class="relative">
                    <input type="text" placeholder="Search..." hx-post="/search" hx-target="#content" hx-swap="innerHTML" class="border rounded-full px-4 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500 dark:bg-gray-700 dark:text-white">
                </div>
                <button @click="darkMode = !darkMode" class="p-2">
                    <i :class="darkMode ? 'i-lucide-sun' : 'i-lucide-moon'"></i>
                </button>
                <a href="/cart" class="relative">
                    <i class="i-lucide-shopping-cart"></i>
                    {% if cart_count > 0 %}
                    <span class="absolute -top-2 -right-2 bg-red-500 text-white rounded-full h-5 w-5 flex items-center justify-center text-xs">{{ cart_count }}</span>
                    {% endif %}
                </a>
            </div>
        </div>
    </nav>
    <main class="flex-grow max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8" id="content">
        {% block content %}{% endblock %}
    </main>
    <footer class="bg-gray-800 dark:bg-gray-900 text-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <p>Contact: {{ settings.support_email }} | {{ settings.support_phone }}</p>
            <p>&copy; {{ site_name }} {{ current_year }}. All rights reserved.</p>
        </div>
    </footer>
    <script>
        lucide.createIcons();
        function showToast(message, type = 'success') {
            const toast = document.createElement('div');
            toast.className = `fixed bottom-4 right-4 p-4 rounded-lg shadow-lg text-white ${type === 'success' ? 'bg-green-500' : 'bg-red-500'}`;
            toast.textContent = message;
            document.body.appendChild(toast);
            setTimeout(() => toast.remove(), 3000);
        }
    </script>
</body>
</html>
'''

HOME_TEMPLATE = '''
{% extends 'base.html' %}
{% block content %}
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
    {% for product in products %}
    <div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg hover:shadow-xl transition-shadow p-4">
        <img src="{{ product.images[0] if product.images else '/static/placeholder.jpg' }}" alt="{{ product.name }}" class="w-full h-48 object-cover rounded-lg">
        <h2 class="text-lg font-semibold mt-2">{{ product.name }}</h2>
        <p class="text-sm text-gray-600 dark:text-gray-400">{{ product.description | truncate(50) }}</p>
        <p class="text-lg font-bold text-blue-600 dark:text-blue-400">{{ format_money(product.price) }}</p>
        <button hx-post="/cart/add/{{ product._id }}" hx-swap="none" @click="showToast('Added to cart!')" class="mt-2 w-full bg-blue-500 text-white py-2 rounded-lg hover:bg-blue-600">Add to Cart</button>
    </div>
    {% endfor %}
</div>
<div class="mt-8 flex justify-center">
    <div class="space-x-2">
        {% if page > 1 %}
        <a href="?page={{ page - 1 }}" class="px-4 py-2 bg-gray-200 dark:bg-gray-700 rounded-lg">Previous</a>
        {% endif %}
        <a href="?page={{ page + 1 }}" class="px-4 py-2 bg-gray-200 dark:bg-gray-700 rounded-lg">Next</a>
    </div>
</div>
{% endblock %}
'''

PRODUCT_TEMPLATE = '''
{% extends 'base.html' %}
{% block content %}
<div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
    <div>
        <img src="{{ product.images[0] if product.images else '/static/placeholder.jpg' }}" alt="{{ product.name }}" class="w-full h-96 object-cover rounded-lg">
        <div class="flex space-x-2 mt-4">
            {% for img in product.images %}
            <img src="{{ img }}" alt="Thumbnail" class="w-20 h-20 object-cover rounded-lg cursor-pointer" @click="document.querySelector('img').src = '{{ img }}'">
            {% endfor %}
        </div>
    </div>
    <div>
        <h1 class="text-3xl font-bold">{{ product.name }}</h1>
        <p class="text-lg font-semibold text-blue-600 dark:text-blue-400">{{ format_money(product.price) }}</p>
        <form hx-post="/cart/add/{{ product._id }}" hx-swap="none" @submit="showToast('Added to cart!')">
            <div class="mt-4">
                <label class="block text-sm font-medium">Color</label>
                <select name="color" class="border rounded-lg p-2 w-full dark:bg-gray-700">
                    {% for variant in product.variants %}
                    <option value="{{ variant.color }}">{{ variant.color }}</option>
                    {% endfor %}
                </select>
            </div>
            <div class="mt-4">
                <label class="block text-sm font-medium">Size</label>
                <select name="size" class="border rounded-lg p-2 w-full dark:bg-gray-700">
                    {% for variant in product.variants %}
                    <option value="{{ variant.size }}">{{ variant.size }}</option>
                    {% endfor %}
                </select>
            </div>
            <div class="mt-4">
                <label class="block text-sm font-medium">Quantity</label>
                <input type="number" name="quantity" value="1" min="1" class="border rounded-lg p-2 w-full dark:bg-gray-700">
            </div>
            <button type="submit" class="mt-4 w-full bg-blue-500 text-white py-2 rounded-lg hover:bg-blue-600">Add to Cart</button>
        </form>
        <div class="mt-4" x-data="{ open: false }">
            <button @click="open = true" class="text-blue-500 hover:underline">Size Chart</button>
            <div x-show="open" x-cloak class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center">
                <div class="bg-white dark:bg-gray-800 p-6 rounded-lg">
                    <h2 class="text-xl font-bold">Size Chart</h2>
                    <p>XS: 34-36" | S: 36-38" | M: 38-40" | L: 40-42" | XL: 42-44" | XXL: 44-46"</p>
                    <button @click="open = false" class="mt-4 bg-blue-500 text-white py-2 px-4 rounded-lg">Close</button>
                </div>
            </div>
        </div>
    </div>
</div>
<div class="mt-8">
    <h2 class="text-2xl font-bold">Reviews</h2>
    {% for review in reviews %}
    <div class="border-b py-4">
        <p class="font-semibold">{{ review.name }}</p>
        <p>{{ review.rating }} ★</p>
        <p>{{ review.comment }}</p>
    </div>
    {% endfor %}
    <form hx-post="/review/{{ product._id }}" hx-swap="none" @submit="showToast('Review submitted!')">
        <div class="mt-4">
            <label class="block text-sm font-medium">Name</label>
            <input type="text" name="name" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <div class="mt-4">
            <label class="block text-sm font-medium">Rating</label>
            <select name="rating" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
                <option value="1">1 ★</option>
                <option value="2">2 ★</option>
                <option value="3">3 ★</option>
                <option value="4">4 ★</option>
                <option value="5">5 ★</option>
            </select>
        </div>
        <div class="mt-4">
            <label class="block text-sm font-medium">Comment</label>
            <textarea name="comment" required class="border rounded-lg p-2 w-full dark:bg-gray-700"></textarea>
        </div>
        <button type="submit" class="mt-4 bg-blue-500 text-white py-2 px-4 rounded-lg hover:bg-blue-600">Submit Review</button>
    </form>
</div>
{% endblock %}
'''

CART_TEMPLATE = '''
{% extends 'base.html' %}
{% block content %}
<h1 class="text-3xl font-bold mb-6">Cart</h1>
<div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6">
    {% for item in cart %}
    <div class="flex justify-between border-b py-4">
        <div>
            <p class="font-semibold">{{ item.product.name }}</p>
            <p class="text-sm text-gray-600 dark:text-gray-400">{{ item.variant.color }} / {{ item.variant.size }}</p>
        </div>
        <div class="flex items-center space-x-4">
            <input type="number" value="{{ item.quantity }}" min="1" hx-post="/cart/update/{{ item.product._id }}/{{ item.variant.color }}/{{ item.variant.size }}" hx-swap="none" class="w-16 border rounded-lg p-1 dark:bg-gray-700">
            <p>{{ format_money(item.product.price * item.quantity) }}</p>
            <button hx-post="/cart/remove/{{ item.product._id }}/{{ item.variant.color }}/{{ item.variant.size }}" hx-swap="none" @click="showToast('Removed from cart!')" class="text-red-500"><i class="i-lucide-trash"></i></button>
        </div>
    </div>
    {% endfor %}
    <div class="mt-4">
        <form hx-post="/cart/apply-coupon" hx-swap="none" @submit="showToast('Coupon applied!')">
            <input type="text" name="code" placeholder="Coupon Code" class="border rounded-lg p-2 dark:bg-gray-700">
            <button type="submit" class="ml-2 bg-blue-500 text-white py-2 px-4 rounded-lg hover:bg-blue-600">Apply</button>
        </form>
        <p class="mt-4 text-lg font-bold">Total: {{ format_money(total) }}</p>
        <a href="/checkout" class="mt-4 block bg-blue-500 text-white py-2 px-4 rounded-lg hover:bg-blue-600 text-center">Proceed to Checkout</a>
    </div>
</div>
{% endblock %}
'''

CHECKOUT_TEMPLATE = '''
{% extends 'base.html' %}
{% block content %}
<h1 class="text-3xl font-bold mb-6">Checkout</h1>
<div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
    <div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6">
        <h2 class="text-xl font-semibold mb-4">Shipping Information</h2>
        <form hx-post="/checkout" hx-swap="none" @submit="showToast('Order placed!')">
            <div class="mb-4">
                <label class="block text-sm font-medium">Name</label>
                <input type="text" name="name" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
            </div>
            <div class="mb-4">
                <label class="block text-sm font-medium">Phone</label>
                <input type="text" name="phone" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
            </div>
            <div class="mb-4">
                <label class="block text-sm font-medium">Email</label>
                <input type="email" name="email" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
            </div>
            <div class="mb-4">
                <label class="block text-sm font-medium">Address</label>
                <input type="text" name="address" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
            </div>
            <div class="mb-4">
                <label class="block text-sm font-medium">City</label>
                <input type="text" name="city" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
            </div>
            <div class="mb-4">
                <label class="block text-sm font-medium">Postal Code</label>
                <input type="text" name="postal_code" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
            </div>
            <div class="mb-4">
                <label class="block text-sm font-medium">Delivery Note</label>
                <textarea name="note" class="border rounded-lg p-2 w-full dark:bg-gray-700"></textarea>
            </div>
            <div class="mb-4">
                <label class="block text-sm font-medium">Shipping Method</label>
                <select name="shipping_method" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
                    {% for method in settings.shipping_methods %}
                    <option value="{{ method.name }}">{{ method.name }} ({{ format_money(method.fee) }})</option>
                    {% endfor %}
                </select>
            </div>
            <button type="submit" class="w-full bg-blue-500 text-white py-2 rounded-lg hover:bg-blue-600">Proceed to Payment</button>
        </form>
    </div>
    <div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6">
        <h2 class="text-xl font-semibold mb-4">Order Summary</h2>
        {% for item in cart %}
        <div class="flex justify-between border-b py-2">
            <p>{{ item.product.name }} ({{ item.variant.color }} / {{ item.variant.size }}) x {{ item.quantity }}</p>
            <p>{{ format_money(item.product.price * item.quantity) }}</p>
        </div>
        {% endfor %}
        <div class="mt-4">
            <p>Subtotal: {{ format_money(subtotal) }}</p>
            <p>Discount: {{ format_money(discount) }}</p>
            <p>Shipping: {{ format_money(shipping) }}</p>
            <p class="font-bold">Total: {{ format_money(total) }}</p>
        </div>
    </div>
</div>
{% endblock %}
'''

PAYMENT_TEMPLATE = '''
{% extends 'base.html' %}
{% block content %}
<h1 class="text-3xl font-bold mb-6">Payment</h1>
<div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6">
    <h2 class="text-xl font-semibold mb-4">Payment Instructions</h2>
    <p><strong>bKash:</strong> Send to {{ settings.bkash_number }}. Steps: Open bKash app, select Send Money, enter amount, confirm.</p>
    <p><strong>Nagad:</strong> Send to {{ settings.nagad_number }}. Steps: Open Nagad app, select Send Money, enter amount, confirm.</p>
    <form hx-post="/payment/{{ order_id }}" hx-swap="none" @submit="showToast('Payment submitted!')">
        <div class="mb-4">
            <label class="block text-sm font-medium">Payment Method</label>
            <select name="method" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
                <option value="bkash">bKash</option>
                <option value="nagad">Nagad</option>
            </select>
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Transaction ID</label>
            <input type="text" name="trx_id" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Payment Screenshot</label>
            <input type="file" name="screenshot" accept="image/*" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <button type="submit" class="w-full bg-blue-500 text-white py-2 rounded-lg hover:bg-blue-600">Submit Payment</button>
    </form>
</div>
{% endblock %}
'''

THANK_YOU_TEMPLATE = '''
{% extends 'base.html' %}
{% block content %}
<h1 class="text-3xl font-bold mb-6">Thank You!</h1>
<div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6">
    <p>Your order <strong>{{ order_id }}</strong> has been placed. We'll verify your payment within {{ settings.verification_sla }} hours.</p>
    <a href="/track" class="mt-4 block bg-blue-500 text-white py-2 px-4 rounded-lg hover:bg-blue-600 text-center">Track Order</a>
</div>
{% endblock %}
'''

TRACK_TEMPLATE = '''
{% extends 'base.html' %}
{% block content %}
<h1 class="text-3xl font-bold mb-6">Track Order</h1>
<div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6">
    <form hx-post="/track" hx-swap="innerHTML">
        <div class="mb-4">
            <label class="block text-sm font-medium">Order ID</label>
            <input type="text" name="order_id" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Phone or Email</label>
            <input type="text" name="identifier" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <button type="submit" class="w-full bg-blue-500 text-white py-2 px-4 rounded-lg hover:bg-blue-600">Track</button>
    </form>
    {% if order %}
    <div class="mt-8">
        <h2 class="text-xl font-semibold">Order #{{ order.order_id }}</h2>
        <p>Status: {{ order.status }}</p>
        <div class="mt-4">
            {% for item in order.items %}
            <p>{{ item.product.name }} ({{ item.variant.color }} / {{ item.variant.size }}) x {{ item.quantity }}</p>
            {% endfor %}
        </div>
        <p>Shipping: {{ order.shipping.address }}, {{ order.shipping.city }}, {{ order.shipping.postal_code }}</p>
        <p>Payment: {{ order.payment.method | capitalize }} (TRX: {{ order.payment.trx_id | slice(0, 4) }}****)</p>
    </div>
    {% endif %}
</div>
{% endblock %}
'''

ADMIN_LOGIN_TEMPLATE = '''
{% extends 'base.html' %}
{% block content %}
<h1 class="text-3xl font-bold mb-6">Admin Login</h1>
<div class="max-w-md mx-auto bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6">
    <form hx-post="/admin/login" hx-swap="none" @submit="showToast('Logged in!')">
        <div class="mb-4">
            <label class="block text-sm font-medium">Username</label>
            <input type="text" name="username" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Password</label>
            <input type="password" name="password" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <button type="submit" class="w-full bg-blue-500 text-white py-2 px-4 rounded-lg hover:bg-blue-600">Login</button>
    </form>
</div>
{% endblock %}
'''

ADMIN_DASHBOARD_TEMPLATE = '''
{% extends 'base.html' %}
{% block content %}
<h1 class="text-3xl font-bold mb-6">Admin Dashboard</h1>
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
    <div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6">
        <h2 class="text-lg font-semibold">Total Products</h2>
        <p class="text-3xl font-bold">{{ stats.total_products }}</p>
    </div>
    <div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6">
        <h2 class="text-lg font-semibold">Total Orders</h2>
        <p class="text-3xl font-bold">{{ stats.total_orders }}</p>
    </div>
    <div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6">
        <h2 class="text-lg font-semibold">Pending Verifications</h2>
        <p class="text-3xl font-bold">{{ stats.pending_verifications }}</p>
    </div>
    <div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6">
        <h2 class="text-lg font-semibold">Revenue (30d)</h2>
        <p class="text-3xl font-bold">{{ format_money(stats.revenue) }}</p>
    </div>
</div>
<div class="mt-8">
    <nav class="flex space-x-4">
        <a href="/admin/products" class="px-4 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600">Products</a>
        <a href="/admin/orders" class="px-4 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600">Orders</a>
        <a href="/admin/payments" class="px-4 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600">Payments</a>
        <a href="/admin/coupons" class="px-4 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600">Coupons</a>
        <a href="/admin/shipping" class="px-4 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600">Shipping</a>
        <a href="/admin/settings" class="px-4 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600">Settings</a>
        <a href="/admin/seed" class="px-4 py-2 bg-red-500 text-white rounded-lg hover:bg-red-600">Seed Data</a>
    </nav>
</div>
{% endblock %}
'''

ADMIN_PRODUCTS_TEMPLATE = '''
{% extends 'base.html' %}
{% block content %}
<h1 class="text-3xl font-bold mb-6">Products</h1>
<a href="/admin/products/new" class="mb-4 inline-block bg-blue-500 text-white py-2 px-4 rounded-lg hover:bg-blue-600">Add Product</a>
<div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6">
    <table class="w-full">
        <thead>
            <tr class="border-b">
                <th class="py-2 text-left">Name</th>
                <th class="py-2 text-left">Price</th>
                <th class="py-2 text-left">Status</th>
                <th class="py-2 text-left">Actions</th>
            </tr>
        </thead>
        <tbody>
            {% for product in products %}
            <tr class="border-b">
                <td class="py-2">{{ product.name }}</td>
                <td class="py-2">{{ format_money(product.price) }}</td>
                <td class="py-2">{{ product.status }}</td>
                <td class="py-2">
                    <a href="/admin/products/edit/{{ product._id }}" class="text-blue-500 hover:underline">Edit</a>
                    <button hx-post="/admin/products/delete/{{ product._id }}" hx-swap="none" @click="showToast('Product deleted!')" class="text-red-500 hover:underline ml-2">Delete</button>
                </td>
            </tr>
            {% endfor %}
        </tbody>
    </table>
</div>
{% endblock %}
'''

ADMIN_PRODUCT_FORM_TEMPLATE = '''
{% extends 'base.html' %}
{% block content %}
<h1 class="text-3xl font-bold mb-6">{{ 'Add' if not product else 'Edit' }} Product</h1>
<div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6">
    <form hx-post="/admin/products/{{ 'new' if not product else 'edit/' + product._id }}" hx-swap="none" @submit="showToast('Product saved!')">
        <div class="mb-4">
            <label class="block text-sm font-medium">Name</label>
            <input type="text" name="name" value="{{ product.name if product else '' }}" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Category</label>
            <input type="text" name="category" value="{{ product.category if product else '' }}" class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Description</label>
            <textarea name="description" class="border rounded-lg p-2 w-full dark:bg-gray-700">{{ product.description if product else '' }}</textarea>
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Price</label>
            <input type="number" name="price" step="0.01" value="{{ product.price if product else '' }}" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Compare At Price</label>
            <input type="number" name="compare_at_price" step="0.01" value="{{ product.compare_at_price if product else '' }}" class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Images (URLs, one per line)</label>
            <textarea name="images" class="border rounded-lg p-2 w-full dark:bg-gray-700">{{ '\n'.join(product.images) if product and product.images else '' }}</textarea>
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Upload Image</label>
            <input type="file" name="image_upload" accept="image/*" class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Variants (JSON)</label>
            <textarea name="variants" class="border rounded-lg p-2 w-full dark:bg-gray-700">{{ product.variants | tojson if product else '[]' }}</textarea>
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Status</label>
            <select name="status" class="border rounded-lg p-2 w-full dark:bg-gray-700">
                <option value="active" {{ 'selected' if product and product.status == 'active' else '' }}>Active</option>
                <option value="draft" {{ 'selected' if product and product.status == 'draft' else '' }}>Draft</option>
            </select>
        </div>
        <button type="submit" class="w-full bg-blue-500 text-white py-2 px-4 rounded-lg hover:bg-blue-600">Save Product</button>
    </form>
</div>
{% endblock %}
'''

ADMIN_ORDERS_TEMPLATE = '''
{% extends 'base.html' %}
{% block content %}
<h1 class="text-3xl font-bold mb-6">Orders</h1>
<div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6">
    <table class="w-full">
        <thead>
            <tr class="border-b">
                <th class="py-2 text-left">Order ID</th>
                <th class="py-2 text-left">Customer</th>
                <th class="py-2 text-left">Total</th>
                <th class="py-2 text-left">Status</th>
                <th class="py-2 text-left">Actions</th>
            </tr>
        </thead>
        <tbody>
            {% for order in orders %}
            <tr class="border-b">
                <td class="py-2">{{ order.order_id }}</td>
                <td class="py-2">{{ order.customer.name }}</td>
                <td class="py-2">{{ format_money(order.amounts.total) }}</td>
                <td class="py-2">{{ order.status }}</td>
                <td class="py-2">
                    <a href="/admin/orders/{{ order.order_id }}" class="text-blue-500 hover:underline">View</a>
                    <select hx-post="/admin/orders/status/{{ order.order_id }}" hx-swap="none" @change="showToast('Status updated!')">
                        <option value="pending_verification" {{ 'selected' if order.status == 'pending_verification' else '' }}>Pending Verification</option>
                        <option value="verified" {{ 'selected' if order.status == 'verified' else '' }}>Verified</option>
                        <option value="processing" {{ 'selected' if order.status == 'processing' else '' }}>Processing</option>
                        <option value="shipped" {{ 'selected' if order.status == 'shipped' else '' }}>Shipped</option>
                        <option value="delivered" {{ 'selected' if order.status == 'delivered' else '' }}>Delivered</option>
                        <option value="canceled" {{ 'selected' if order.status == 'canceled' else '' }}>Canceled</option>
                        <option value="refunded" {{ 'selected' if order.status == 'refunded' else '' }}>Refunded</option>
                    </select>
                </td>
            </tr>
            {% endfor %}
        </tbody>
    </table>
</div>
{% endblock %}
'''

ADMIN_ORDER_DETAIL_TEMPLATE = '''
{% extends 'base.html' %}
{% block content %}
<h1 class="text-3xl font-bold mb-6">Order #{{ order.order_id }}</h1>
<div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6">
    <p><strong>Customer:</strong> {{ order.customer.name }} ({{ order.customer.phone }})</p>
    <p><strong>Shipping:</strong> {{ order.shipping.address }}, {{ order.shipping.city }}, {{ order.shipping.postal_code }}</p>
    <p><strong>Payment:</strong> {{ order.payment.method | capitalize }} (TRX: {{ order.payment.trx_id | slice(0, 4) }}****)</p>
    <div class="mt-4">
        <h2 class="text-lg font-semibold">Items</h2>
        {% for item in order.items %}
        <p>{{ item.product.name }} ({{ item.variant.color }} / {{ item.variant.size }}) x {{ item.quantity }} - {{ format_money(item.price * item.quantity) }}</p>
        {% endfor %}
    </div>
    <div class="mt-4">
        <p>Subtotal: {{ format_money(order.amounts.subtotal) }}</p>
        <p>Discount: {{ format_money(order.amounts.discount) }}</p>
        <p>Shipping: {{ format_money(order.amounts.shipping) }}</p>
        <p class="font-bold">Total: {{ format_money(order.amounts.total) }}</p>
    </div>
</div>
{% endblock %}
'''

ADMIN_PAYMENTS_TEMPLATE = '''
{% extends 'base.html' %}
{% block content %}
<h1 class="text-3xl font-bold mb-6">Payment Verifications</h1>
<div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6">
    <table class="w-full">
        <thead>
            <tr class="border-b">
                <th class="py-2 text-left">Order ID</th>
                <th class="py-2 text-left">Customer</th>
                <th class="py-2 text-left">Method</th>
                <th class="py-2 text-left">TRX ID</th>
                <th class="py-2 text-left">Screenshot</th>
                <th class="py-2 text-left">Actions</th>
            </tr>
        </thead>
        <tbody>
            {% for order in orders %}
            <tr class="border-b">
                <td class="py-2">{{ order.order_id }}</td>
                <td class="py-2">{{ order.customer.name }}</td>
                <td class="py-2">{{ order.payment.method }}</td>
                <td class="py-2">{{ order.payment.trx_id | slice(0, 4) }}****</td>
                <td class="py-2"><img src="{{ order.payment.screenshot_path }}" alt="Screenshot" class="w-20 h-20 object-cover rounded-lg"></td>
                <td class="py-2">
                    <button hx-post="/admin/payments/verify/{{ order.order_id }}" hx-swap="none" @click="showToast('Payment verified!')" class="text-green-500 hover:underline">Verify</button>
                    <button hx-post="/admin/payments/reject/{{ order.order_id }}" hx-swap="none" @click="showToast('Payment rejected!')" class="text-red-500 hover:underline ml-2">Reject</button>
                </td>
            </tr>
            {% endfor %}
        </tbody>
    </table>
</div>
{% endblock %}
'''

ADMIN_COUPONS_TEMPLATE = '''
{% extends 'base.html' %}
{% block content %}
<h1 class="text-3xl font-bold mb-6">Coupons</h1>
<a href="/admin/coupons/new" class="mb-4 inline-block bg-blue-500 text-white py-2 px-4 rounded-lg hover:bg-blue-600">Add Coupon</a>
<div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6">
    <table class="w-full">
        <thead>
            <tr class="border-b">
                <th class="py-2 text-left">Code</th>
                <th class="py-2 text-left">Type</th>
                <th class="py-2 text-left">Value</th>
                <th class="py-2 text-left">Status</th>
                <th class="py-2 text-left">Actions</th>
            </tr>
        </thead>
        <tbody>
            {% for coupon in coupons %}
            <tr class="border-b">
                <td class="py-2">{{ coupon.code }}</td>
                <td class="py-2">{{ coupon.type }}</td>
                <td class="py-2">{{ coupon.value }}</td>
                <td class="py-2">{{ 'Active' if coupon.active else 'Inactive' }}</td>
                <td class="py-2">
                    <a href="/admin/coupons/edit/{{ coupon._id }}" class="text-blue-500 hover:underline">Edit</a>
                    <button hx-post="/admin/coupons/delete/{{ coupon._id }}" hx-swap="none" @click="showToast('Coupon deleted!')" class="text-red-500 hover:underline ml-2">Delete</button>
                </td>
            </tr>
            {% endfor %}
        </tbody>
    </table>
</div>
{% endblock %}
'''

ADMIN_COUPON_FORM_TEMPLATE = '''
{% extends 'base.html' %}
{% block content %}
<h1 class="text-3xl font-bold mb-6">{{ 'Add' if not coupon else 'Edit' }} Coupon</h1>
<div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6">
    <form hx-post="/admin/coupons/{{ 'new' if not coupon else 'edit/' + coupon._id }}" hx-swap="none" @submit="showToast('Coupon saved!')">
        <div class="mb-4">
            <label class="block text-sm font-medium">Code</label>
            <input type="text" name="code" value="{{ coupon.code if coupon else '' }}" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Type</label>
            <select name="type" class="border rounded-lg p-2 w-full dark:bg-gray-700">
                <option value="percentage" {{ 'selected' if coupon and coupon.type == 'percentage' else '' }}>Percentage</option>
                <option value="fixed" {{ 'selected' if coupon and coupon.type == 'fixed' else '' }}>Fixed</option>
            </select>
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Value</label>
            <input type="number" name="value" step="0.01" value="{{ coupon.value if coupon else '' }}" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Minimum Order</label>
            <input type="number" name="min_order" step="0.01" value="{{ coupon.min_order if coupon else '' }}" class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Usage Limit</label>
            <input type="number" name="usage_limit" value="{{ coupon.usage_limit if coupon else '' }}" class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Expires At</label>
            <input type="datetime-local" name="expires_at" value="{{ coupon.expires_at | datetimeformat if coupon else '' }}" class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Active</label>
            <input type="checkbox" name="active" {{ 'checked' if coupon and coupon.active else '' }} class="border rounded-lg p-2 dark:bg-gray-700">
        </div>
        <button type="submit" class="w-full bg-blue-500 text-white py-2 px-4 rounded-lg hover:bg-blue-600">Save Coupon</button>
    </form>
</div>
{% endblock %}
'''

ADMIN_SHIPPING_TEMPLATE = '''
{% extends 'base.html' %}
{% block content %}
<h1 class="text-3xl font-bold mb-6">Shipping Methods</h1>
<a href="/admin/shipping/new" class="mb-4 inline-block bg-blue-500 text-white py-2 px-4 rounded-lg hover:bg-blue-600">Add Method</a>
<div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6">
    <table class="w-full">
        <thead>
            <tr class="border-b">
                <th class="py-2 text-left">Name</th>
                <th class="py-2 text-left">Fee</th>
                <th class="py-2 text-left">Actions</th>
            </tr>
        </thead>
        <tbody>
            {% for method in settings.shipping_methods %}
            <tr class="border-b">
                <td class="py-2">{{ method.name }}</td>
                <td class="py-2">{{ format_money(method.fee) }}</td>
                <td class="py-2">
                    <a href="/admin/shipping/edit/{{ loop.index0 }}" class="text-blue-500 hover:underline">Edit</a>
                    <button hx-post="/admin/shipping/delete/{{ loop.index0 }}" hx-swap="none" @click="showToast('Method deleted!')" class="text-red-500 hover:underline ml-2">Delete</button>
                </td>
            </tr>
            {% endfor %}
        </tbody>
    </table>
</div>
{% endblock %}
'''

ADMIN_SHIPPING_FORM_TEMPLATE = '''
{% extends 'base.html' %}
{% block content %}
<h1 class="text-3xl font-bold mb-6">{{ 'Add' if not method else 'Edit' }} Shipping Method</h1>
<div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6">
    <form hx-post="/admin/shipping/{{ 'new' if not method else 'edit/' + index|string }}" hx-swap="none" @submit="showToast('Method saved!')">
        <div class="mb-4">
            <label class="block text-sm font-medium">Name</label>
            <input type="text" name="name" value="{{ method.name if method else '' }}" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Fee</label>
            <input type="number" name="fee" step="0.01" value="{{ method.fee if method else '' }}" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <button type="submit" class="w-full bg-blue-500 text-white py-2 px-4 rounded-lg hover:bg-blue-600">Save Method</button>
    </form>
</div>
{% endblock %}
'''

ADMIN_SETTINGS_TEMPLATE = '''
{% extends 'base.html' %}
{% block content %}
<h1 class="text-3xl font-bold mb-6">Settings</h1>
<div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6">
    <form hx-post="/admin/settings" hx-swap="none" @submit="showToast('Settings saved!')">
        <div class="mb-4">
            <label class="block text-sm font-medium">Brand Name</label>
            <input type="text" name="brand_name" value="{{ settings.brand_name }}" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Support Email</label>
            <input type="email" name="support_email" value="{{ settings.support_email }}" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Support Phone</label>
            <input type="text" name="support_phone" value="{{ settings.support_phone }}" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">bKash Number</label>
            <input type="text" name="bkash_number" value="{{ settings.bkash_number }}" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Nagad Number</label>
            <input type="text" name="nagad_number" value="{{ settings.nagad_number }}" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Verification SLA (hours)</label>
            <input type="number" name="verification_sla" value="{{ settings.verification_sla }}" required class="border rounded-lg p-2 w-full dark:bg-gray-700">
        </div>
        <div class="mb-4">
            <label class="block text-sm font-medium">Maintenance Mode</label>
            <input type="checkbox" name="maintenance" {{ 'checked' if settings.maintenance else '' }} class="border rounded-lg p-2 dark:bg-gray-700">
        </div>
        <button type="submit" class="w-full bg-blue-500 text-white py-2 px-4 rounded-lg hover:bg-blue-600">Save Settings</button>
    </form>
</div>
{% endblock %}
'''

MAINTENANCE_TEMPLATE = '''
{% extends 'base.html' %}
{% block content %}
<h1 class="text-3xl font-bold mb-6">Maintenance Mode</h1>
<div class="bg-white dark:bg-gray-800 rounded-2xl shadow-lg p-6 text-center">
    <p>We're currently undergoing maintenance. Please check back later!</p>
    <p>Contact: {{ settings.support_email }} | {{ settings.support_phone }}</p>
</div>
{% endblock %}
'''

# Routes
@app.before_request
def check_maintenance():
    if request.path.startswith('/admin') or request.path == '/health' or request.path.startswith('/uploads'):
        return
    settings = db.settings.find_one() or {}
    if settings.get('maintenance', False):
        return render_template_string(MAINTENANCE_TEMPLATE, settings=settings, site_name=SITE_NAME, title="Maintenance")

@app.route('/health')
def health():
    return jsonify({"status": "ok"})

@app.route('/uploads/<filename>')
def serve_upload(filename):
    return send_from_directory(UPLOAD_DIR, filename)

@app.route('/')
def home():
    page = int(request.args.get('page', 1))
    per_page = 12
    products = list(db.products.find({'status': 'active'}).skip((page - 1) * per_page).limit(per_page))
    cart_count = len(session.get('cart', []))
    return render_template_string(HOME_TEMPLATE, products=products, page=page, cart_count=cart_count, site_name=SITE_NAME, title="Home", format_money=format_money)

@app.route('/search', methods=['POST'])
def search():
    query = request.form.get('query', '')
    products = list(db.products.find({'$or': [{'name': {'$regex': query, '$options': 'i'}}, {'description': {'$regex': query, '$options': 'i'}}], 'status': 'active'}))
    cart_count = len(session.get('cart', []))
    return render_template_string(HOME_TEMPLATE, products=products, page=1, cart_count=cart_count, site_name=SITE_NAME, title="Search Results", format_money=format_money)

@app.route('/p/<slug>')
def product(slug):
    product = db.products.find_one({'slug': slug})
    if not product:
        abort(404)
    reviews = list(db.reviews.find({'product_id': str(product['_id']), 'approved': True}))
    cart_count = len(session.get('cart', []))
    return render_template_string(PRODUCT_TEMPLATE, product=product, reviews=reviews, cart_count=cart_count, site_name=SITE_NAME, title=product['name'])

@app.route('/cart')
def cart():
    cart = session.get('cart', [])
    items = []
    subtotal = 0
    for item in cart:
        product = db.products.find_one({'_id': item['product_id']})
        if product:
            items.append({'product': product, 'variant': item['variant'], 'quantity': item['quantity']})
            subtotal += product['price'] * item['quantity']
    coupon = session.get('coupon')
    discount = 0
    if coupon:
        coupon_data = db.coupons.find_one({'code': coupon})
        if coupon_data and coupon_data['active'] and (not coupon_data.get('expires_at') or coupon_data['expires_at'] > datetime.utcnow()):
            if coupon_data['type'] == 'percentage':
                discount = subtotal * coupon_data['value'] / 100
            else:
                discount = coupon_data['value']
    settings = db.settings.find_one() or {'shipping_methods': []}
    shipping = settings.get('shipping_methods', [{}])[0].get('fee', 0)
    total = subtotal - discount + shipping
    return render_template_string(CART_TEMPLATE, cart=items, subtotal=subtotal, discount=discount, shipping=shipping, total=total, site_name=SITE_NAME, title="Cart", format_money=format_money)

@app.route('/cart/add/<product_id>', methods=['POST'])
def cart_add(product_id):
    cart = session.get('cart', [])
    color = request.form.get('color')
    size = request.form.get('size')
    quantity = int(request.form.get('quantity', 1))
    product = db.products.find_one({'_id': product_id})
    if product:
        variant = next((v for v in product['variants'] if v['color'] == color and v['size'] == size), None)
        if variant and variant['stock'] >= quantity:
            cart.append({'product_id': product_id, 'variant': {'color': color, 'size': size}, 'quantity': quantity})
            session['cart'] = cart
    return '', 200

@app.route('/cart/update/<product_id>/<color>/<size>', methods=['POST'])
def cart_update(product_id, color, size):
    cart = session.get('cart', [])
    quantity = int(request.form.get('quantity', 1))
    for item in cart:
        if item['product_id'] == product_id and item['variant']['color'] == color and item['variant']['size'] == size:
            item['quantity'] = quantity
    session['cart'] = cart
    return '', 200

@app.route('/cart/remove/<product_id>/<color>/<size>', methods=['POST'])
def cart_remove(product_id, color, size):
    cart = session.get('cart', [])
    session['cart'] = [item for item in cart if not (item['product_id'] == product_id and item['variant']['color'] == color and item['variant']['size'] == size)]
    return '', 200

@app.route('/cart/apply-coupon', methods=['POST'])
def apply_coupon():
    code = request.form.get('code')
    coupon = db.coupons.find_one({'code': code, 'active': True})
    if coupon and (not coupon.get('expires_at') or coupon['expires_at'] > datetime.utcnow()):
        session['coupon'] = code
    return '', 200

@app.route('/checkout', methods=['GET', 'POST'])
def checkout():
    if request.method == 'GET':
        cart = session.get('cart', [])
        items = []
        subtotal = 0
        for item in cart:
            product = db.products.find_one({'_id': item['product_id']})
            if product:
                items.append({'product': product, 'variant': item['variant'], 'quantity': item['quantity']})
                subtotal += product['price'] * item['quantity']
        coupon = session.get('coupon')
        discount = 0
        if coupon:
            coupon_data = db.coupons.find_one({'code': coupon})
            if coupon_data and coupon_data['active']:
                if coupon_data['type'] == 'percentage':
                    discount = subtotal * coupon_data['value'] / 100
                else:
                    discount = coupon_data['value']
        settings = db.settings.find_one() or {'shipping_methods': []}
        shipping = settings.get('shipping_methods', [{}])[0].get('fee', 0)
        total = subtotal - discount + shipping
        return render_template_string(CHECKOUT_TEMPLATE, cart=items, subtotal=subtotal, discount=discount, shipping=shipping, total=total, settings=settings, site_name=SITE_NAME, title="Checkout", format_money=format_money)
    else:
        cart = session.get('cart', [])
        if not cart:
            return redirect(url_for('cart'))
        items = []
        subtotal = 0
        for item in cart:
            product = db.products.find_one({'_id': item['product_id']})
            if product:
                items.append({
                    'product': {'name': product['name'], '_id': product['_id']},
                    'variant': item['variant'],
                    'quantity': item['quantity'],
                    'price': product['price']
                })
                subtotal += product['price'] * item['quantity']
        coupon = session.get('coupon')
        discount = 0
        if coupon:
            coupon_data = db.coupons.find_one({'code': coupon})
            if coupon_data and coupon_data['active']:
                if coupon_data['type'] == 'percentage':
                    discount = subtotal * coupon_data['value'] / 100
                else:
                    discount = coupon_data['value']
                db.coupons.update_one({'code': coupon}, {'$inc': {'used_count': 1}})
        settings = db.settings.find_one() or {'shipping_methods': []}
        shipping_method = request.form.get('shipping_method')
        shipping_fee = next((m['fee'] for m in settings.get('shipping_methods', []) if m['name'] == shipping_method), 0)
        order = {
            'order_id': str(uuid.uuid4())[:8],
            'items': items,
            'amounts': {
                'subtotal': subtotal,
                'discount': discount,
                'shipping': shipping_fee,
                'total': subtotal - discount + shipping_fee,
                'currency': 'BDT'
            },
            'customer': {
                'name': request.form.get('name'),
                'phone': request.form.get('phone'),
                'email': request.form.get('email')
            },
            'shipping': {
                'address': request.form.get('address'),
                'city': request.form.get('city'),
                'postal_code': request.form.get('postal_code'),
                'method': shipping_method,
                'note': request.form.get('note')
            },
            'payment': {'method': None, 'trx_id': None, 'screenshot_path': None, 'verified': False},
            'status': 'pending_verification',
            'created_at': datetime.utcnow(),
            'updated_at': datetime.utcnow()
        }
        db.orders.insert_one(order)
        session['order_id'] = order['order_id']
        session['cart'] = []
        session.pop('coupon', None)
        return redirect(url_for('payment', order_id=order['order_id']))

@app.route('/payment/<order_id>', methods=['GET', 'POST'])
def payment(order_id):
    order = db.orders.find_one({'order_id': order_id})
    if not order:
        abort(404)
    settings = db.settings.find_one() or {}
    if request.method == 'GET':
        return render_template_string(PAYMENT_TEMPLATE, order_id=order_id, settings=settings, site_name=SITE_NAME, title="Payment")
    else:
        method = request.form.get('method')
        trx_id = request.form.get('trx_id')
        file = request.files.get('screenshot')
        if not method or not trx_id or not file or not allowed_file(file.filename):
            return '', 400
        filename = secure_filename(f"{uuid.uuid4()}.{file.filename.rsplit('.', 1)[1].lower()}")
        compressed = compress_image(file)
        compressed.save(os.path.join(UPLOAD_DIR, filename))
        db.orders.update_one(
            {'order_id': order_id},
            {'$set': {
                'payment.method': method,
                'payment.trx_id': trx_id,
                'payment.screenshot_path': f"{BASE_URL}/uploads/{filename}",
                'updated_at': datetime.utcnow()
            }}
        )
        # Placeholder for email/Telegram notification
        # send_notification(order, settings)
        return redirect(url_for('thank_you', order_id=order_id))

@app.route('/thank-you')
def thank_you():
    order_id = request.args.get('order_id')
    settings = db.settings.find_one() or {'verification_sla': 24}
    return render_template_string(THANK_YOU_TEMPLATE, order_id=order_id, settings=settings, site_name=SITE_NAME, title="Thank You")

@app.route('/track', methods=['GET', 'POST'])
def track():
    if request.method == 'GET':
        return render_template_string(TRACK_TEMPLATE, site_name=SITE_NAME, title="Track Order")
    else:
        if not rate_limit(request.remote_addr, 'track', 5, 60):
            return '<p class="text-red-500">Rate limit exceeded. Try again later.</p>', 429
        order_id = request.form.get('order_id')
        identifier = request.form.get('identifier')
        order = db.orders.find_one({
            'order_id': order_id,
            '$or': [{'customer.phone': identifier}, {'customer.email': identifier}]
        })
        if not order:
            return '<p class="text-red-500">Order not found.</p>'
        return render_template_string(TRACK_TEMPLATE, order=order, site_name=SITE_NAME, title="Track Order")

@app.route('/review/<product_id>', methods=['POST'])
def review(product_id):
    if not rate_limit(request.remote_addr, 'review', 3, 60):
        return '', 429
    db.reviews.insert_one({
        'product_id': product_id,
        'name': request.form.get('name'),
        'rating': int(request.form.get('rating')),
        'comment': request.form.get('comment')[:500],
        'created_at': datetime.utcnow(),
        'approved': False
    })
    return '', 200

@app.route('/admin/login', methods=['GET', 'POST'])
def admin_login():
    if request.method == 'GET':
        return render_template_string(ADMIN_LOGIN_TEMPLATE, site_name=SITE_NAME, title="Admin Login")
    else:
        username = request.form.get('username')
        password = request.form.get('password')
        if username == ADMIN_USER and password == ADMIN_PASS:
            session['admin'] = True
            return redirect(url_for('admin_dashboard'))
        return render_template_string(ADMIN_LOGIN_TEMPLATE, site_name=SITE_NAME, title="Admin Login", error="Invalid credentials")

@app.route('/admin/logout')
def admin_logout():
    session.pop('admin', None)
    return redirect(url_for('admin_login'))

@app.route('/admin')
def admin_dashboard():
    if not session.get('admin'):
        return redirect(url_for('admin_login'))
    stats = {
        'total_products': db.products.count_documents({}),
        'total_orders': db.orders.count_documents({}),
        'pending_verifications': db.orders.count_documents({'status': 'pending_verification'}),
        'revenue': sum(o['amounts']['total'] for o in db.orders.find({'created_at': {'$gte': datetime.utcnow() - timedelta(days=30)}}))
    }
    return render_template_string(ADMIN_DASHBOARD_TEMPLATE, stats=stats, site_name=SITE_NAME, title="Admin Dashboard", format_money=format_money)

@app.route('/admin/products')
def admin_products():
    if not session.get('admin'):
        return redirect(url_for('admin_login'))
    products = list(db.products.find())
    return render_template_string(ADMIN_PRODUCTS_TEMPLATE, products=products, site_name=SITE_NAME, title="Products", format_money=format_money)

@app.route('/admin/products/new', methods=['GET'])
@app.route('/admin/products/edit/<product_id>', methods=['GET'])
def admin_product_form(product_id=None):
    if not session.get('admin'):
        return redirect(url_for('admin_login'))
    product = db.products.find_one({'_id': product_id}) if product_id else None
    return render_template_string(ADMIN_PRODUCT_FORM_TEMPLATE, product=product, site_name=SITE_NAME, title="Add Product" if not product else "Edit Product")

@app.route('/admin/products/new', methods=['POST'])
@app.route('/admin/products/edit/<product_id>', methods=['POST'])
def admin_product_save(product_id=None):
    if not session.get('admin'):
        return redirect(url_for('admin_login'))
    data = {
        'name': request.form.get('name'),
        'slug': slugify(request.form.get('name')),
        'category': request.form.get('category'),
        'description': request.form.get('description')[:1000],
        'price': float(request.form.get('price')),
        'compare_at_price': float(request.form.get('compare_at_price') or 0),
        'currency': 'BDT',
        'images': [img.strip() for img in request.form.get('images', '').split('\n') if img.strip()],
        'variants': json.loads(request.form.get('variants') or '[]'),
        'status': request.form.get('status', 'draft')
    }
    file = request.files.get('image_upload')
    if file and allowed_file(file.filename):
        filename = secure_filename(f"{uuid.uuid4()}.{file.filename.rsplit('.', 1)[1].lower()}")
        compressed = compress_image(file)
        compressed.save(os.path.join(UPLOAD_DIR, filename))
        data['images'].append(f"{BASE_URL}/uploads/{filename}")
    for variant in data['variants']:
        variant['sku'] = generate_sku(data['name'], variant['color'], variant['size'])
    if product_id:
        db.products.update_one({'_id': product_id}, {'$set': data})
    else:
        db.products.insert_one(data)
    return '', 200

@app.route('/admin/products/delete/<product_id>', methods=['POST'])
def admin_product_delete(product_id):
    if not session.get('admin'):
        return redirect(url_for('admin_login'))
    db.products.delete_one({'_id': product_id})
    return '', 200

@app.route('/admin/orders')
def admin_orders():
    if not session.get('admin'):
        return redirect(url_for('admin_login'))
    orders = list(db.orders.find())
    return render_template_string(ADMIN_ORDERS_TEMPLATE, orders=orders, site_name=SITE_NAME, title="Orders", format_money=format_money)

@app.route('/admin/orders/<order_id>')
def admin_order_detail(order_id):
    if not session.get('admin'):
        return redirect(url_for('admin_login'))
    order = db.orders.find_one({'order_id': order_id})
    if not order:
        abort(404)
    return render_template_string(ADMIN_ORDER_DETAIL_TEMPLATE, order=order, site_name=SITE_NAME, title=f"Order #{order_id}", format_money=format_money)

@app.route('/admin/orders/status/<order_id>', methods=['POST'])
def admin_order_status(order_id):
    if not session.get('admin'):
        return redirect(url_for('admin_login'))
    status = request.form.get('value')
    db.orders.update_one({'order_id': order_id}, {'$set': {'status': status, 'updated_at': datetime.utcnow()}})
    return '', 200

@app.route('/admin/payments')
def admin_payments():
    if not session.get('admin'):
        return redirect(url_for('admin_login'))
    orders = list(db.orders.find({'status': 'pending_verification'}))
    return render_template_string(ADMIN_PAYMENTS_TEMPLATE, orders=orders, site_name=SITE_NAME, title="Payments")

@app.route('/admin/payments/verify/<order_id>', methods=['POST'])
def admin_payment_verify(order_id):
    if not session.get('admin'):
        return redirect(url_for('admin_login'))
    db.orders.update_one(
        {'order_id': order_id},
        {'$set': {
            'status': 'verified',
            'payment.verified': True,
            'payment.verified_at': datetime.utcnow(),
            'payment.verified_by': ADMIN_USER,
            'updated_at': datetime.utcnow()
        }}
    )
    return '', 200

@app.route('/admin/payments/reject/<order_id>', methods=['POST'])
def admin_payment_reject(order_id):
    if not session.get('admin'):
        return redirect(url_for('admin_login'))
    db.orders.update_one(
        {'order_id': order_id},
        {'$set': {'status': 'canceled', 'updated_at': datetime.utcnow()}}
    )
    # Placeholder for rejection notification
    # send_rejection_notification(order)
    return '', 200

@app.route('/admin/coupons')
def admin_coupons():
    if not session.get('admin'):
        return redirect(url_for('admin_login'))
    coupons = list(db.coupons.find())
    return render_template_string(ADMIN_COUPONS_TEMPLATE, coupons=coupons, site_name=SITE_NAME, title="Coupons")

@app.route('/admin/coupons/new', methods=['GET'])
@app.route('/admin/coupons/edit/<coupon_id>', methods=['GET'])
def admin_coupon_form(coupon_id=None):
    if not session.get('admin'):
        return redirect(url_for('admin_login'))
    coupon = db.coupons.find_one({'_id': coupon_id}) if coupon_id else None
    return render_template_string(ADMIN_COUPON_FORM_TEMPLATE, coupon=coupon, site_name=SITE_NAME, title="Add Coupon" if not coupon else "Edit Coupon")

@app.route('/admin/coupons/new', methods=['POST'])
@app.route('/admin/coupons/edit/<coupon_id>', methods=['POST'])
def admin_coupon_save(coupon_id=None):
    if not session.get('admin'):
        return redirect(url_for('admin_login'))
    data = {
        'code': request.form.get('code'),
        'type': request.form.get('type'),
        'value': float(request.form.get('value')),
        'min_order': float(request.form.get('min_order') or 0),
        'usage_limit': int(request.form.get('usage_limit') or 0),
        'used_count': 0,
        'expires_at': datetime.fromisoformat(request.form.get('expires_at')) if request.form.get('expires_at') else None,
        'active': request.form.get('active') == 'on'
    }
    if coupon_id:
        db.coupons.update_one({'_id': coupon_id}, {'$set': data})
    else:
        db.coupons.insert_one(data)
    return '', 200

@app.route('/admin/coupons/delete/<coupon_id>', methods=['POST'])
def admin_coupon_delete(coupon_id):
    if not session.get('admin'):
        return redirect(url_for('admin_login'))
    db.coupons.delete_one({'_id': coupon_id})
    return '', 200

@app.route('/admin/shipping')
def admin_shipping():
    if not session.get('admin'):
        return redirect(url_for('admin_login'))
    settings = db.settings.find_one() or {'shipping_methods': []}
    return render_template_string(ADMIN_SHIPPING_TEMPLATE, settings=settings, site_name=SITE_NAME, title="Shipping", format_money=format_money)

@app.route('/admin/shipping/new', methods=['GET'])
@app.route('/admin/shipping/edit/<index>', methods=['GET'])
def admin_shipping_form(index=None):
    if not session.get('admin'):
        return redirect(url_for('admin_login'))
    settings = db.settings.find_one() or {'shipping_methods': []}
    method = settings['shipping_methods'][int(index)] if index is not None else None
    return render_template_string(ADMIN_SHIPPING_FORM_TEMPLATE, method=method, index=index, site_name=SITE_NAME, title="Add Shipping Method" if not method else "Edit Shipping Method")

@app.route('/admin/shipping/new', methods=['POST'])
@app.route('/admin/shipping/edit/<index>', methods=['POST'])
def admin_shipping_save(index=None):
    if not session.get('admin'):
        return redirect(url_for('admin_login'))
    settings = db.settings.find_one() or {'shipping_methods': []}
    method = {'name': request.form.get('name'), 'fee': float(request.form.get('fee'))}
    if index is not None:
        settings['shipping_methods'][int(index)] = method
    else:
        settings['shipping_methods'].append(method)
    db.settings.update_one({}, {'$set': {'shipping_methods': settings['shipping_methods']}}, upsert=True)
    return '', 200

@app.route('/admin/shipping/delete/<index>', methods=['POST'])
def admin_shipping_delete(index):
    if not session.get('admin'):
        return redirect(url_for('admin_login'))
    settings = db.settings.find_one() or {'shipping_methods': []}
    settings['shipping_methods'].pop(int(index))
    db.settings.update_one({}, {'$set': {'shipping_methods': settings['shipping_methods']}}, upsert=True)
    return '', 200

@app.route('/admin/settings', methods=['GET', 'POST'])
def admin_settings():
    if not session.get('admin'):
        return redirect(url_for('admin_login'))
    if request.method == 'GET':
        settings = db.settings.find_one() or {
            'brand_name': SITE_NAME,
            'support_email': 'support@teelux.com',
            'support_phone': '+880123456789',
            'bkash_number': '01234567890',
            'nagad_number': '01234567890',
            'verification_sla': 24,
            'maintenance': False
        }
        return render_template_string(ADMIN_SETTINGS_TEMPLATE, settings=settings, site_name=SITE_NAME, title="Settings")
    else:
        settings = {
            'brand_name': request.form.get('brand_name'),
            'support_email': request.form.get('support_email'),
            'support_phone': request.form.get('support_phone'),
            'bkash_number': request.form.get('bkash_number'),
            'nagad_number': request.form.get('nagad_number'),
            'verification_sla': int(request.form.get('verification_sla')),
            'maintenance': request.form.get('maintenance') == 'on'
        }
        db.settings.update_one({}, {'$set': settings}, upsert=True)
        return '', 200

@app.route('/admin/seed')
def seed_data():
    if not session.get('admin'):
        return redirect(url_for('admin_login'))
    db.products.delete_many({})
    db.coupons.delete_many({})
    db.settings.delete_many({})
    demo_products = [
        {
            'name': f'T-Shirt {i}',
            'slug': slugify(f'T-Shirt {i}'),
            'category': 'Casual',
            'description': f'Comfortable T-Shirt {i} made of 100% cotton.',
            'price': 1000.0 + i * 100,
            'compare_at_price': 1200.0 + i * 100,
            'currency': 'BDT',
            'images': [f'https://via.placeholder.com/300x300?text=T-Shirt+{i}'],
            'variants': [
                {'color': 'Red', 'size': 'M', 'sku': generate_sku(f'T-Shirt {i}', 'Red', 'M'), 'stock': 10},
                {'color': 'Blue', 'size': 'L', 'sku': generate_sku(f'T-Shirt {i}', 'Blue', 'L'), 'stock': 8}
            ],
            'status
