## Requirements
 For simplicity, it is assumed that a leave request may concern only one day at a time given identified by an integer
between 1 and 100. It is also assumed that for a given day, only one employee may be granted a
leave. Employees are identified by registration numbers.

The application contains the Servlets, JSPs and classes:
* index.jsp is the home page. This page displays a form with two fields (login and password)
and a button. This page sends the given data for a validity check to the Servlet
AuthentificationServlet.java.
* AuthentificationServlet.java used uses the class Employes.java to check if the connection
information is valid (i.e., the employee exists in the list of registered employees). In this case,
the user is redirected to demandeConge.jsp page. If the information is invalid, the user is
redirected to the erreur.jsp page.
* erreur.jsp displays an error message and a link to return to the index.jsp page.
* demandeConge.jsp displays a form allowing the employee to fill leave request form and a
button to validate his choice. By pressing this button the servlet VerificationServlet.java is
executed for verification.
* VerificationServlet.java is a servlet that builds on Conge.java class (given to you) to verify if
the employee can take leave on the requested day. VerificationServlet.java updates the list
of taken leave (stored in Conges.java) and passes the control to the resultatDemande.jsp
page.
* resultatDemande.jsp displays the result of the leave request and a button to reapply
(chaining to demandeConge.jsp).

The list of Servlets, JSPs and classes described above is not necessarily exhaustive.
The website content is only accessible after successful identification or if the client sends his request
with a cookie with an authorized username and password. If the user tries to access to one of the
internal pages of the site, he is then directly redirected to the index.jsp page.
A session is invalidated in the following cases:
* unauthorized access,
* after 50 seconds of inactivity,
* after an explicit logout.

Assuming that cookies are authorized, the identification phase is requested only once every 4 days.
