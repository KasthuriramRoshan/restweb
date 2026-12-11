# Ex.05 Complex Problem: Restaurant Website
## Date:04-12-2026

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
Publish the website in Localhost.

## PROGRAM:
home.html
```
<html>
<head>
  <title>Home - High Feast</title>
  <link rel="stylesheet" href="home.css">
</head>
<body>
  <header>
      <a href="home.html">HOME</a>
      <a href="menu.html">MENU</a>
      <a href="admin.html">ADMIN</a>
      <a href="contact.html">CONTACT</a>
  </header>
  <div class="content">
    <h1>High Feast</h1>
    <h2>The taste of Tamil Nadu!</h2>
    <p>"South Indian Heritage on Every Plate"</p>
  </div>
  <div class="photos">
    <img src="screen.png" alt="Dining Area">
  </div>

  <footer>
    <p>&copy; KASTHURIRAM ROSHAN G B - 26018672</p>
  </footer>

</body>
</html>
```

home.css
```
header{
    position: fixed;
    display: flex;
    background-color: cyan;
    top: 0;
    left: 0;
    width: 100%;
    padding: 10px ;
}

body{
    background-color: lightblue;
}

h1{
    text-align: center;
    color: purple;
}
header a{
    flex: 1;
    text-align: center;
    text-decoration: none;
    color: black;
}

.content{
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    padding-top: 20px;
}

.photos{
    display: flex;
    justify-content: center;
    margin-top: 20px;
}

.photos img{
    width: 500px;
    height: 250px;
}

footer{
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color: cyan;
    text-align: center;
    padding: 2px;
}
```

menu.html
```
<html>
<head>
  <title>Menu - High Feast</title>
  <link rel="stylesheet" href="menu.css">
</head>
<body>
  <header>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </header>
  <h1>Menu</h1>
  <div class="container">
    <div class="card">
      <img src="idli.jpeg" alt="Idli">
      <h3>Idli</h3>
      <p>Rs. 15</p>
    </div>
    <div class="card">
      <img src="vaadai.jpeg" alt="Vaadai">
      <h3>Vaadai</h3>
      <p>Rs. 10</p>
    </div>
    <div class="card">
      <img src="poori.jpeg" alt="Poori">
      <h3>Poori</h3>
      <p>Rs. 20</p>
    </div>
    <div class="card">
      <img src="Pongal.jpeg" alt="Pongal">
      <h3>Pongal</h3>
      <p>Rs. 30</p>
    </div>
  </div>

  <footer>&copy; KASTHURIRAM ROSHAN G B - 26018672 </footer>

</body>
</html>
```

menu.css
```
header{
    position: fixed;
    display: flex;
    background-color: cyan;
    top: 0;
    left: 0;
    width: 100%;
    padding: 10px ;
}

header a{
    flex: 1;
    text-align: center;
    text-decoration: none;
    color: black;
}
body{
    background-color: lightblue;
}

h1{
    text-align: center;
    margin-top: 70px;
    color: black;
}

.container{
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    align-items: center;
    width: 100%;
    margin-top: 100px;
    gap: 50px;
}

.card{
    width: 200px;
    text-align: center;
    padding: 20px;
    background-color: white;
}

.card img{
    width: 100%;
    height: 150px;
}

footer{
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color: cyan;
    text-align: center;
    padding: 2px;
}
```

admin.html
```
<html>
<head>
  <title>Administration - High Feast</title>
  <link rel="stylesheet" href="admin.css">
</head>
<body>

  <header>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </header>

  <h1>Administration Team</h1>
  <div class="container">
    <div class="card">
      <img src="roshan.jpeg" alt="KASTHURIRAM ROSHAN">
      <h3>Roshan</h3>
      <p>Manager</p>
    </div>
    <div class="card">
      <img src="manikandan.jpg" alt="Manikandan">
      <h3>Manikandan</h3>
      <p>Head Chef</p>
    </div>
    <div class="card">
      <img src="karthi.jpg" alt="Karthi">
      <h3>Karthi</h3>
      <p>Waiter</p>
    </div>
    <div class="card">
      <img src="vijay.jpg" alt="Vijay">
      <h3>Vijay</h3>
      <p>Cashier</p>
    </div>
  </div>

  <footer>
    <p>&copy; KASTHURIRAM ROSHAN G B - 26018672</p>
  </footer>

</body>
</html>
```

admin.css
```
header{
    position: fixed;
    display: flex;
    background-color: cyan;
    top: 0;
    left: 0;
    width: 100%;
    padding: 10px ;
}

header a{
    flex: 1;
    text-align: center;
    text-decoration: none;
    color: black;
}

body{
    background-color: lightblue;
}

h1{
    text-align: center;
    margin-top: 70px;
    color: black;
}

.container{
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    align-items: center;
    width: 100%;
    margin-top: 100px;
    gap: 50px;
}

.card{
    width: 200px;
    text-align: center;
    padding: 20px;
    background-color: white;
    padding: 10px;
}

.card img{
    width: 100%;
    height: 200px;
}


footer{
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color: cyan;
    text-align: center;
    padding: 2px;
}
```

contact.html
```
<html>
<head>
  <title>Contact - High Feast</title>
  <link rel="stylesheet" href="contact.css">
</head>
<body>
  <header>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </header>

  <h1>Contact</h1>

  <div class="content">
    <h2>Visit us at:</h2>
    <p>High Feast<br>
    15, High Street,<br>
    London, EC1A1BB<br>
    England</p>
  
    <h2>Phone:</h2>
    <p>+44 20 7946 1234</p>

    <h2>Email ID:</h2>
    <p><a href="mailto:highfeast@gmail.com">highfeast@gmail.com</a></p>
  </div>

  <footer>
    <p>&copy; KASTHURIRAM ROSHAN G B - 26018672</p>
  </footer>

</body>
</html>
```

contact.css
```
header{
    position: fixed;
    display: flex;
    background-color: cyan;
    top: 0;
    left: 0;
    width: 100%;
    padding: 10px ;
}

body{
    background-color: lightblue;
}

header a{
    flex: 1;
    text-align: center;
    text-decoration: none;
    color: black;
}

h1{
    text-align: center;
    margin-top: 70px;
    color: black;
}

.content{
    display: flex;
    flex-direction: column;
    align-items: left;
    text-align: left;
    padding: 20px;
    margin: 20px;
}

footer{
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color: cyan;
    text-align: center;
    padding: 2px;
}
```
## OUTPUT:
![alt text](<Screenshot (82).png>)
![alt text](<Screenshot (83).png>)
![alt text](<Screenshot (84).png>)
![alt text](<Screenshot (85).png>)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.