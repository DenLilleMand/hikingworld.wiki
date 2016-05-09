At first I used the CSURF middleware in node, but I have discarded that and are now using a handwritten solution. 

Cross Site Request Forgery is basically people tampering with our website from another source. An example could be that Matti receives an e-mail containing a link. This link goes to a php file containing executable code. The source can be trusted, but in other situations it cannot. However, the browser cannot distinguish between trusted and not trusted sources itself. This php code sends a http POST to our website (Hiking World) and submits data to for example the Facebook Wall where you need to be logged in. If Matti is still running a valid session in the browser the data can actually be submitted.
To prevent this we use CSRF tokens. When rendering the html pages we insert hidden CSRF fields containing a hashed value. This value is also stored in the session on the server side. When submitting the form the value inside the form is compared to the value inside the session. If it evaluates to true the request is coming from a trusted source. This method is quite similar to captchas, but are not identical. Captchas uses user interaction, while CSRF tokens is hidden from the user and depends on the browser.

To generate a CSRF token in this project you have to use the request function called csrfToken. This is called the following way: req.csrfToken(). This token will have to be rendered as a hidden input field inside a form with the name csrf. Like:
**<input type="hidden" name="csrf" value=<%- JSON.stringify(csrfToken) %>>**

When validating on the server side you have to use the function called validateCSRFToken inside the authentication.js file. 

    