# Ex.05 Complex Problem: Restaurant Website
## Date:1-12-2026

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
```
home.html

<html>
    <head>
        <title> Restaurant </title>
        <link href="home.css" rel="stylesheet">
    </head>
    <boby>
        <div class="header">
            <div class="res1">  
                <a href="home.html">Home</a>
            </div>
            <div class="res2">
                 <a href="Admin.html">Admin</a>
            </div>
            <div class="res3">
                <a href="menu.html">Menu</a>
            </div>
            <div class="res4">
                <a href="contact.html">Contact</a>
            </div> 
        </div>
    
    
        <h1>Indian Accent</h1>
        <h2> Where Every Meal Feels Like India! </h2>
        <h3 id="id1"> Sole of India in all bite </h3>
        <h3 id="id2"> We serve delicious traditional Indian dishes prepared with aromatic spices, fresh ingredients, and a touch of love</h3>
    
        <img src="restaurant2.jpg"  align="left" width="500px" height="300px">
        <img src="restaurant1.jpg" align="right"  width="500px" height="300px">
        
     <footer>
        <center>&copy;W.A.Asnin Libin (26004114)</center>
     </footer>
    </body>
    
</html>

home.css

.header
{
   display:flex;
   border:2px blueviolet;
   padding:10px;
   background:black;
   position:fixed;
   width:100%;
   top:0;
   left:0;
   justify-content: space-evenly;

}
body
{
    background-image:url('restaurant.jpg');
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
}
h1
{
    font-size: 100px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color: blueviolet;
}
h2
{
    font-size: 28px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color:blue;
}
#id1
{
    font-size: 50px;
    font-weight: bold;
    font-style: oblique;
    text-align: center;
    line-height: 2;
    color:blue;
}
#id2
{
    font-size: 28px;
    font-weight: bold;
    font-style: oblique;
    text-align: center;
    line-height: 2;
    color:blue;
}

footer
{
    position:fixed;
    bottom:0;
    background:yellowgreen;
    width: 100%;
    left:0;
    justify-content:space-evenly;
}

admin.html
<html>
    <head>
         <link href="Admin.css" rel="stylesheet">
    </head>
    <boby>
        <div class="header">
            <div class="res1">  
                <a href="home.html">Home</a>
            </div>
            <div class="res2">
                 <a href="Admin.html">Admin</a>
            </div>
            <div class="res3">
                <a href="menu.html">Menu</a>
            </div>
            <div class="res4">
                <a href="contact.html">Contact</a>
            </div> 
        </div>
    
    
        <h1>Administration Team</h1>
        <div class="persons">
            <div class="p1">
             <img src="asnin.webp">
             <h3> Asnin Libin W A </h3>
             <p>Founder</p>
             </div>
             <div class="p1"> 
             <img src="suriya.jpg">
             <h3> Suriya</h3>
             <p>CEO</p>
            </div>
             <div class="p1">
             <img src="Jadeja.jpg">
             <h3> Jadeja</h3>
             <p> Marketing Manager</p>
             </div>
             <div class="p1">
             <img src="ajith.jpg">
             <h3>Ajith</h3>
             <p> Operator</p>
             </div>
             <div class="p1">
             <img src="dhoni.jpg">
             <h3> M S Dhoni </h3>
             <p> HR Manager</p>
             </div>
             <div class="p1">
             <img src="vijay.jpg">
             <h3> Vijay </h3>
             <p> Executive manager</p>
             </div>
            
        </div>
     <footer>
        <center>&copy;Asnin Libin W A (26004114)</center>
     </footer>
    </body>
</html>

admin.css

.header
{
   display:flex;
   border:2px blueviolet;
   padding:10px;
   background:black;
   position:fixed;
   width:100%;
   top:0;
   left:0;
   justify-content: space-evenly;

}
body
{
    background-image:url('restaurant.jpg');
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
}

h1
{
    font-size: 160px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color: white;
}
.p1
{
    flex: 1;
    min-width: 140px;
    background:white;
    border-radius: 12px;
    padding: 12px;
    text-align: center;
}
.p1 img{
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 12px;
}
.p1 h3
{
    margin: 10px 0 4px;
    color: gold;
}
.p1 p
{
    margin: 0;
    font-size: 14px;
    color: gold;
}
.persons
{
    display: flex;
    flex-direction: row;
    flex-wrap: wrap;
    gap: 15px;
    justify-content: center;
    padding: 40px 20px;
}
footer
{
    position:fixed;
    bottom: 0;
    background:yellowgreen;
    width: 100%;
    left:0;;
    justify-content:space-evenly;
}

menu.html

<html>
    <head> 
        <link href="menu.css" rel="stylesheet">
    </head>
    <body>
       <div class="header">
            <div class="res1">  
                <a href="home.html">Home</a>
            </div>
            <div class="res2">
                 <a href="Admin.html">Admin</a>
            </div>
            <div class="res3">
                <a href="menu.html">Menu</a>
            </div>
            <div class="res4">
                <a href="contact.html">Contact</a>
            </div> 
        </div>
         
    
    
        <h1> Menu </h1>
    <div class="menu">
         <div class="card">
             <img src="pizza.jpg">
             <h3> Pizza</h3>
             <p>Rs.290</p>
         </div>
             <div class="card">
             <img src="chiken.jpg">
             <h3> Chicken 65 </h3>
             <p> Rs.180</p>
             </div>
             <div class="card">
             <img src="briyani.jpg">
             <h3> chicken Briyani </h3>
             <p> Rs.220</p>
             </div>
             <div class="card">
             <img src="burger.jpg">
             <h3> Burger </h3>
             <p> Rs.200 </p>
             </div>
             <div class="card">
             <img src="butterchiken.jpg">
             <h3> Butter Chicken </h3>
             <p> Rs.150 </p>
             </div>
             <div class="card">
             <img src="manthi.jpg">
             <h3> Manthi</h3>
             <p> Rs.300</p>
             </div>
             <div class="card">
             <img src="shawarma.jpg">
             <h3> Shawarma </h3>
             <p> Rs.170 </p>
             </div>
             <div class="card">
             <img src="meals.jpg">
             <h3> Meal </h3>
             <p> Rs.190 </p>
             </div>
         
    </div>
     <footer>
        <center>&copy;Asnin Libin (26004114)</center>
     </footer>
    </body>
    </body>
</html>

menu.css

.header
{
   display:flex;
   border:2px blueviolet;
   padding:10px;
   background:black;
   position:fixed;
   width:100%;
   top:0;
   left:0;
   justify-content: space-evenly;

}
body
{
    background-image:url('restaurant.jpg');
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
}
h1
{
    font-size: 100px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color: white;
}
.card
{
    flex: 1;
    min-width: 140px;
    background: white;
    border-radius: 12px;
    padding: 12px;
    text-align: center;
}
.card img{
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 12px;
}
.card h3
{
    margin: 10px 0 4px;
    color: gold;
}
.card p
{
    margin: 0;
    font-size: 14px;
    color: gold;
}
.menu
{
    display: flex;
    flex-direction: row;
    flex-wrap: wrap;
    gap: 15px;
    justify-content: center;
    padding: 40px 20px;
}

footer
{
    position:fixed;
    bottom:0;
    background:yellowgreen;
    width: 100%;
    left:0;
    justify-content:space-evenly;
}

contact.html

<html>
    <head>
        <link href="contact.css" rel="stylesheet">
    </head>
    <body>
        <div class="header">
            <div class="res1">  
                <a href="home.html">Home</a>
            </div>
            <div class="res2">
                 <a href="Admin.html">Admin</a>
            </div>
            <div class="res3">
                <a href="menu.html">Menu</a>
            </div>
            <div class="res4">
                <a href="contact.html">Contact</a>
            </div> 
        </div>
    
    
        <h1> Contact </h1>
        <h2 id="de1"> Visit us at: </h2>
        <h3 id="de2">
            Lodhi,<br></br>
            Lodhi road,<br></br>
            110003,
            New Delhi.
        </h3>
        <h2 id="de3"> Phone:</h2>
        <h3 id="de4">9384671808</h3>
        <h2 id="de5">Email ID:</h2>
        <h3 id="de6">asninlibin@gmail.com</h3>
      <footer>
        <p>&copy;Asnin Libin W A (26004114)</p>
     </footer>
    </body>
    
</html>

contact.css

.header
{
   display:flex;
   border:2px blueviolet;
   padding:10px;
   background:black;
   position:fixed;
   width:100%;
   top:0;
   left:0;
   justify-content: space-evenly;

}
body
{
    background-image:url('restaurant.jpg');
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
}

h1
{
    font-size: 160px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color: white;
}
#de1
{
    font-size: 60px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color:aqua;
}
#de2
{
    font-size: 40px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color:bisque;
}
#de3
{
     font-size: 60px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color:aqua;
}
#de4
{
     font-size: 40px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color:bisque
}
#de5
{
     font-size: 60px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color:aqua;
}
#de6
{
    font-size: 40px;
    font-weight: bold;
    font-style: oblique;
    text-align: left;
    line-height: 2;
    color:bisque;
}
footer
{
    position:fixed;
    bottom:0;
    background:yellowgreen;
    width: 100%;
    left:0;
    justify-content:space-evenly;
}
```

## OUTPUT:
![alt text](<../../../Screenshot (58).png>)
![alt text](<../../../Screenshot (59).png>)
![alt text](<../../../Screenshot (60).png>)
![alt text](<../../../Screenshot (61).png>)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
