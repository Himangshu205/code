# code
package com.example;//defines the project package

import jakarta.servlet.*;//Used for servlet Functionality
import jakarta.servlet.http.*;//Used for servlet Functionality
import java.io.IOException;
import java.util.*;//This is used for list and the array list

public class CartServlet extends HttpServlet {//it handles https request (get and post)

 
    @Override
    protected void doPost(HttpServletRequest request, HttpServletResponse response)//used for when a user submit a form
            throws ServletException, IOException {

        String item = request.getParameter("item");//that reads the item name from the input

        HttpSession session = request.getSession();//this stores the data per user

      
        List<String> cart = (List<String>) session.getAttribute("cart");//helps in retrieving the cart and also type casting is required where the object is changed to the string

        if (cart == null) {//if there is a first-time user the cart does not exist
            cart = new ArrayList<>();//if there is a first-time user the cart does not exist
        }

       
        if (item != null && !item.trim().isEmpty()) {//helps you to prevent the null items
            cart.add(item);
        }

     
        session.setAttribute("cart", cart);//helps you to update the session data


        response.sendRedirect("cart");//will redirect to /Cart and also triggers the do get method
    }


    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)//It is called when the user visit
            throws ServletException, IOException {

        HttpSession session = request.getSession();

        List<String> cart = (List<String>) session.getAttribute("cart");

        request.setAttribute("cartItems", cart);//passes the cart data to the jsp page

        RequestDispatcher rd = request.getRequestDispatcher("/cart.jsp");//helps you send the request to the cart.jsp and the jsp will display the cart items
        rd.forward(request, response);
    }
}


cart.jsp

<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>

<html>
<head>
    <title>Your Cart</title>
</head>
<body>

<h2>Your Shopping Cart</h2>

<c:choose>

  
    <c:when test="${not empty cartItems}">
        <ul>
            <c:forEach var="item" items="${cartItems}">
                <li>${item}</li>
            </c:forEach>
        </ul>
    </c:when>


    <c:otherwise>
        <p>Your cart is empty.</p>
    </c:otherwise>

</c:choose>

<br>

<a href="index.jsp">Continue Shopping</a>

</body>
</html>

index.jsp

<html>
<head>
    <title>Shopping Cart Home</title>
</head>
<body>

<h2>Welcome to Shopping Cart</h2>

<form action="cart" method="post">
    <input type="text" name="item" placeholder="Enter item name" required>
    <button type="submit">Add to Cart</button>
</form>

<br>

<form action="cart" method="post">
    <input type="hidden" name="item" value="Laptop">
    <button type="submit">Add Laptop</button>
</form>

<form action="cart" method="post">
    <input type="hidden" name="item" value="Mobile">
    <button type="submit">Add Mobile</button>
</form>

<form action="cart" method="post">
    <input type="hidden" name="item" value="Headphones">
    <button type="submit">Add Headphones</button>
</form>

<br><br>

<a href="cart">View Cart</a>

</body>
</html>



Terminal installation
sudo apt update

sudo apt install openjdk-17-jdk -y

wget https://archive.apache.org/dist/tomcat/tomcat-10/v10.1.18/bin/apache-tomcat-10.1.18.tar.gz

tar -xvf apache-tomcat-10.1.18.tar.gz

cd apache-tomcat-10.1.18







jsp-shopping-cart/
│
├── pom.xml                    //////////here src----main -----webapp----web-inf
│
├── src/                       
│   └── main/
│       ├── java/
│       │   └── com/example/
│       │       └── CartServlet.java   
│       │
│       └── webapp/
│           ├── cart.jsp              
│           ├── index.jsp (optional)  
│           │
│           └── WEB-INF/
│               └── web.xml           

