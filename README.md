1)
1. The browser reads the URL- protocol (https), domain (example.com), path (/polls/)
2. It then asks DNS to turn the domain into an IP address
3. It opens a connection to that IP (TCP)
4. It then sends an HTTP request: "GET /polls/"
5. The server runs its code and sends back an HTTP response (mostly HTML)
6. The browser reads the HTML, fetches extra files the HTML mentions (CSS, JS, images) and gives the output page.

2)
The client is whoever asks (your browser). The server is the computer that runs the app and gives output. They talk by the client sending a request and the server sending back a response. HTTP is stateless so every request must carry everything the server needs, because the server does not remember earlier requests.

3)
HTTP is the set of rules/language both sides follow so they understand each other.
Requests can be a method (GET/POST), a path, headers (extra info like cookies, browser type), and sometimes a body (e.g. form data).
Responses are in form of a status code, headers like content type and a body (HTML, JSON).

4)
GET asks for output and changes nothing. Output data goes in the URL. Use it for viewing pages or searching.
POST sends output to be processed and might change something on the server. Output data goes in the body, not the URL.
In the polls app, viewing a question is GET, and submitting a vote is POST.

5)
- 200 OK: it worked.
- 302 Found: redirected, go to another URL. (After voting, Django redirects to the results page.)
- 404 Not Found: nothing exists at that URL (e.g. a question id that doesn't exist).
- 2xx success, 3xx redirect, 4xx client's fault, 5xx server's fault.
- 500 Internal Server Error: the server's code crashed.

6)
HTML is used for the content and structure of the content (headings, lists, forms).
CSS is used for the looks (colours, layout, fonts).
JavaScript is used for the behavior (reacting to clicks, updates the page without reloading).

7)
HTTP forgets everything after each request. To remember someone, the server gives the browser a cookie (e.g. a session ID or a token). The browser sends it back with every request. The server uses that ID to find the session data that is stored on the server. This is how a login works. Django does this stuff using `django.contrib.sessions`.

8)
This step is routing : the method and path decide which code runs.
1. The request reaches `mysite/urls.py`, which sends `polls/...` to `polls/urls.py`
2. `polls/urls.py` matches the path and chooses a view
3. The view (in `views.py`) runs the logic. If it needs data, it asks the model
4. The model (`models.py`) reads or writes the database and returns the data
5. The view hands the data to a template (HTML file)
6. The rendered HTML is returned as the HTTP response

URL -> view -> model (database) -> template -> response

9)
CSRF (Cross-Site Request Forgery) is when another foreign site tricks your browser into sending a POST request to our site, using your logged-in cookies, without you knowing. The token is a secret random value Django puts in the form. Django rejects any POST that doesn't carry the right token, because a foreign site shouldn't know it.
