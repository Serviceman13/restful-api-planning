Project: Packaged Food Checker

1. API Selection

For this assignment, I chose the Open Food Facts API. It's a simple application where a person can enter a barcode from a food package and view information about that product. I chose this because it could be useful when grocery shopping and would allow me to practice retrieving information from an outside source.

Open Food Facts provides product names, brands, and nutritional information. Public product lookups do not require an API key. The API allows 15 product lookup requests per minute per IP address. My application would only retrieve one product at a time.

2. Endpoint Mapping

GET /api/product?barcode=3017620422003 - Retrieves information based on the barcode entered by the user.
GET https://world.openfoodfacts.org/api/v3/product/3017620422003 - Retrieves product information from the external API in JSON format.
POST /api/saved-products - Sends selected product information to my planned Python backend.
Each product is identified by its barcode. GET is used to retrieve information, while POST is used to create a record. The requests would be stateless because each request contains the information needed to process it.

3. Data Flow Diagram

Enter barcode = Loading message = Fetch GET request = Flask = Open Food Facts API = JSON response = Display product information.

I would use asynchronous Fetch to retrieve information without freezing the webpage. Flask would handle the external request to avoid potential CORS issues and include the requested User-Agent header.

The information returned would be displayed in a small table showing the product name, brand, and nutrition grade, when available.

I would use CSS to highlight nutrition grades of A or B in green. If information is missing, it would display as Not Available.

If the barcode cannot be found or the connection fails, an error message would appear. The loading message would disappear once the request finishes.

4. Form Handling

The application would have the following form controls:

Barcode: Required and must contain only numbers.
Product category: Required dropdown with the options Buy Again, Compare Later, and Skip.
Personal note: Optional text with a maximum of 100 characters.
Submit button.
JavaScript would check the information before submission. The barcode, product name, selected category, and note would be converted into JSON using JSON.stringify().

The information would be submitted to POST /api/saved-products using the application/json content type. The planned backend would return a confirmation for a successful submission or an error for invalid information.

5. Technology Stack

Python and Flask: Manage API requests.
Requests: Retrieve information from Open Food Facts.
HTML and CSS: Create and format the webpage.
JavaScript Fetch: Retrieve and submit information.
VS Code and GitHub: Development and storing project files.
Browser Developer Tools and curl: Testing API requests and errors.
I would test valid and invalid barcodes, missing information, connection errors, and form validation.

6. Implementation Steps

Create the project folder and Python environment.
Establish a connection to the external API.
Implement Fetch GET with loading and error messages.
Display the product information in a table.
Add form controls and validation.
Apply conditional styling.
Test the application and review documentation.
Once completed and tested, deploy the application using a hosting service that supports Flask and HTTPS.
