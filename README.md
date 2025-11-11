<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JPEG Invoice Generator</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* Custom styles for a professional look */
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f4f7f9;
        }
        .invoice-input {
            transition: all 0.2s;
        }
        .invoice-input:focus {
            border-color: #2563eb;
            box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.4);
        }
        /* Hide the canvas used for generation until we need to see it */
        #invoiceCanvas {
            display: none;
        }
    </style>
</head>
<body class="p-4 sm:p-8">

    <div class="max-w-4xl mx-auto bg-white p-6 sm:p-10 rounded-xl shadow-2xl">
        <header class="mb-8">
            <h1 class="text-4xl font-extrabold text-blue-800 mb-2">Invoice Image Generator</h1>
            <p class="text-gray-600">Enter the details below and click 'Generate JPEG' to download your invoice image.</p>
        </header>

        <!-- Main Form -->
        <form id="invoiceForm" class="grid grid-cols-1 md:grid-cols-2 gap-6">

            <!-- Sender Info -->
            <div class="md:col-span-2 bg-gray-50 p-5 rounded-lg border border-gray-200">
                <h2 class="text-xl font-semibold text-gray-700 mb-4 border-b pb-2">Your Business Details</h2>
                <div class="space-y-4">
                    <!-- Updated with "Under Construction Handyman Services, LLC" -->
                    <input type="text" id="senderName" class="invoice-input w-full p-3 border rounded-lg focus:outline-none" placeholder="Your Company Name" value="Under Construction Handyman Services, LLC" required>
                    <!-- Updated with Burleson, Texas address -->
                    <input type="text" id="senderAddress" class="invoice-input w-full p-3 border rounded-lg focus:outline-none" placeholder="Your Address Line 1" value="925 Walnut Street, Burleson, Texas 76028" required>
                    <!-- Placeholder email, update if you have one -->
                    <input type="text" id="senderEmail" class="invoice-input w-full p-3 border rounded-lg focus:outline-none" placeholder="Your Email/Phone" value="contact@handymanservices.com" required>
                </div>
            </div>

            <!-- Client Info -->
            <div class="bg-gray-50 p-5 rounded-lg border border-gray-200">
                <h2 class="text-xl font-semibold text-gray-700 mb-4 border-b pb-2">Client Details (Billed To)</h2>
                <div class="space-y-4">
                    <input type="text" id="clientName" class="invoice-input w-full p-3 border rounded-lg focus:outline-none" placeholder="Client Name" value="Acme Corp." required>
                    <input type="text" id="clientAddress" class="invoice-input w-full p-3 border rounded-lg focus:outline-none" placeholder="Client Address" value="456 Market St, San Jose, CA" required>
                </div>
            </div>

            <!-- Invoice Details -->
            <div class="bg-gray-50 p-5 rounded-lg border border-gray-200">
                <h2 class="text-xl font-semibold text-gray-700 mb-4 border-b pb-2">Invoice Specifics</h2>
                <div class="space-y-4">
                    <input type="text" id="invoiceNumber" class="invoice-input w-full p-3 border rounded-lg focus:outline-none" placeholder="Invoice Number" value="INV-2025-001" required>
                    <input type="date" id="invoiceDate" class="invoice-input w-full p-3 border rounded-lg focus:outline-none" required>
                    <input type="text" id="dueDate" class="invoice-input w-full p-3 border rounded-lg focus:outline-none" placeholder="Payment Terms (e.g., Net 30)" value="Due upon receipt" required>
                </div>
            </div>

            <!-- Items List -->
            <div class="md:col-span-2 mt-4">
                <h2 class="text-xl font-semibold text-gray-700 mb-4 border-b pb-2">Items/Services</h2>
                <div id="itemsContainer" class="space-y-4">
                    <!-- Item Row Template -->
                    <div class="flex flex-col sm:flex-row gap-2 item-row">
                        <input type="text" class="item-description invoice-input p-3 border rounded-lg focus:outline-none flex-grow" placeholder="Description (e.g., Web Development)" value="General Home Repair" required>
                        <input type="number" step="1" min="1" class="item-quantity invoice-input p-3 border rounded-lg focus:outline-none w-20 text-center" placeholder="Qty" value="4" required>
                        <input type="number" step="0.01" min="0" class="item-price invoice-input p-3 border rounded-lg focus:outline-none w-28 text-right" placeholder="Price" value="50.00" required>
                        <button type="button" class="remove-item-btn text-red-500 hover:text-red-700 p-3" aria-label="Remove Item">
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.86 12.34A2 2 0 0116.14 21H7.86a2 2 0 01-1.99-1.66L5 7m4 0V5a2 2 0 012-2h2a2 2 0 012 2v2m-3 0h-2"></path></svg>
                        </button>
                    </div>
                </div>
                <button type="button" id="addItemBtn" class="mt-4 text-blue-600 hover:text-blue-800 font-medium flex items-center p-2 rounded-lg transition duration-150">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 mr-1" viewBox="0 0 20 20" fill="currentColor"><path fill-rule="evenodd" d="M10 5a1 1 0 011 1v3h3a1 1 0 110 2h-3v3a1 1 0 11-2 0v-3H6a1 1 0 110-2h3V6a1 1 0 011-1z" clip-rule="evenodd" /></svg>
                    Add Item
                </button>
            </div>

            <!-- Notes -->
            <div class="md:col-span-2">
                <label for="notes" class="block text-gray-700 font-medium mb-2">Notes/Payment Instructions (Appears at the bottom of the invoice)</label>
                <textarea id="notes" class="invoice-input w-full p-3 border rounded-lg focus:outline-none h-24" placeholder="e.g., Please make payment via bank transfer to account 123456789. Thank you for your business.">Please make payment via bank transfer (Account #1234). Thank you for your business!</textarea>
            </div>

            <!-- Submit Button -->
            <div class="md:col-span-2 flex justify-center mt-6">
                <button type="submit" id="generateBtn" class="bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-8 rounded-xl shadow-lg transition duration-200 flex items-center justify-center w-full md:w-auto">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4" /></svg>
                    Generate JPEG Invoice
                </button>
            </div>
        </form>

        <!-- Notification Box -->
        <div id="messageBox" class="mt-6 p-4 rounded-lg bg-green-100 text-green-800 border border-green-300 hidden"></div>

        <!-- Hidden Canvas for Image Generation -->
        <canvas id="invoiceCanvas" width="800" height="1130"></canvas> <!-- A4 aspect ratio: 800x1130 (approx 800px width) -->
    </div>

    <script>
        // --- Base64 Logo Data ---
        // This is the Base64 representation of the user's
