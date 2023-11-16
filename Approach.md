We make this possible using the following technologies:
   1. [Trismegistos TexRelations MatcherAPI](https://www.trismegistos.org/dataservices/texrelations/documentation/)
   1. HTML/CSS for front-end (GUI)
   1. JavaScript for backend

## 1. HTML/CSS for front-end (GUI)
To design the web interface, we used the following technology.

**Bootstrap** 

Bootstrap is a popular front-end framework for creating responsive, mobile-first websites and web applications. It provides a set of pre-built HTML, CSS, and JavaScript components, enabling developers to quickly design sleek and consistent user interfaces without starting from scratch. Here's a simple explanation with an example: Let's say you want to create a webpage with a navigation bar, a section for content, and a footer. Using Bootstrap, you can achieve this by leveraging its predefined components without writing extensive CSS or HTML code. Here's a basic example:

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Bootstrap Example</title>
  <!-- Link Bootstrap CSS -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>

  <!-- Navigation Bar -->
  <nav class="navbar navbar-expand-lg navbar-light bg-light">
    <div class="container-fluid">
      <a class="navbar-brand" href="#">My Website</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarNav">
        <ul class="navbar-nav">
          <li class="nav-item">
            <a class="nav-link active" aria-current="page" href="#">Home</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="#">About</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="#">Services</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="#">Contact</a>
          </li>
        </ul>
      </div>
    </div>
  </nav>
<!-- Content Section -->
  <div class="container mt-4">
    <h1>Welcome to my website</h1>
    <p>This is some content for demonstration purposes.</p>
  </div>

  <!-- Footer -->
  <footer class="footer mt-auto py-3 bg-light">
    <div class="container">
      <span class="text-muted">© 2023 My Website</span>
    </div>
  </footer>

  <!-- Bootstrap JavaScript -->
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

In this example, The <nav> element represents the navigation bar with a collapsible menu for smaller screens. The <div class="container"> creates a layout for the content section, keeping it centred and responsive. The <footer> element defines the footer section with copyright information. Bootstrap simplifies the process by allowing developers to use predefined classes, components, and JavaScript plugins to create professional-looking websites that are responsive and adaptable to various devices and screen sizes, even for users who may not be deeply familiar with web development.

Here is our final GUI.

<img width="400" alt="image" src="https://github.com/FAIR-epigraphy/Inscriptiones_Identifier_Resolver/assets/56230659/789237ad-6b27-4f76-80c8-0bdfa09086c3">

## 2. JavaScript for backend
JavaScript is a programming language used to add interactivity and functionality to websites. It's like the handyman of the internet, helping web pages do cool things like animations, form validation, and dynamic updates.
With JavaScript, you can create pop-up messages, change how things look or behave on the page, and fetch new information from the internet without reloading the whole page (called AJAX).

In our web application, we used JavaScript as the main language to perform all our functions, such as getting input from the user, uploading the CSV file as input and performing tasks on these inputs.

### 2.1 Accessing Trismegistos TexRelations MatcherAPI

The TM TexRelations Matcher API delivers responses in JSON format when provided with the data source ID as input within the API URL. For instance, the default API URL looks like this: **https://www.trismegistos.org/dataservices/texrelations/9**

In this URL, the number at the end represents the TM ID number, fetching all the data sources with their corresponding IDs. Below is a partial response (Note: This is not complete).

```
[
    {
        "TM_ID": [
            "9"
        ]
    },
    {
        "EDB": null
    },
    {
        "EDH": null
    },
    {
        "EDCS": null
    },
    {
        "EDR": null
    },
    {
        "HE": null
    },
    {
        "UOXF": null
    },
    {
        "RIB": null
    },
    {
        "PHI": null
    },
    {
        "LUPA": null
    },
    {
        "ISic": null
    },
…
 …

```

We can retrieve data source IDs by incorporating another data source ID in the API URL. For example:

https://www.trismegistos.org/dataservices/texrelations/ISic000003?source=isic

In this URL, the "source=isic" part denotes the source name, which, in this case, is ISicily, linked to the provided data source ID "ISic000003."

To obtain this response, we utilize the following JavaScript script:

```
async function getRelations(Id, source) {
    if (source !== null)
        API_URL = 
    `https://www.trismegistos.org/dataservices/texrelations/${Id}?source=${source}`
    else
        API_URL = `https://www.trismegistos.org/dataservices/texrelations/${Id}`

    let myObject = await fetch(API_URL);
    let jsonData = await myObject.json();

    return jsonData;
}
```
This script utilizes the JavaScript **fetch** method to retrieve the response from the API by providing the URL as a parameter. Upon receiving the JSON response, the code filters out null or empty data sources and displays the retrieved information on the page.
