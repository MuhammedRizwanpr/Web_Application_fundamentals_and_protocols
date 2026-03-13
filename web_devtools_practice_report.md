# Web Security Practice Lab Report

## Project Title

Static Web Page for HTTP Headers and Developer Tools Practice

------------------------------------------------------------------------

# 1. Introduction

This document records practical exercises performed on a locally hosted
website used for learning browser Developer Tools and HTTP behavior. The
site was hosted on Apache and contains simple HTML, CSS, and JavaScript
to allow testing of browser debugging tools, client-side validation, and
network requests.

The goal of this lab is to understand how a browser interacts with a web
server and how Developer Tools can be used to analyze and debug web
applications.

### Screenshot -- Website Home Page

![alt text](screenshot/websit.png)

------------------------------------------------------------------------

# 2. Website Structure

The test website contains the following components:

-   Header
-   Navigation bar
-   Main content section
-   Login/Signup form
-   Footer section

Technologies used:

-   HTML
-   CSS
-   JavaScript
-   Apache local server

### Screenshot -- Website Layout

![](screenshot/webpage_code.png)

------------------------------------------------------------------------

# 3. Hosting the Website

The website was hosted locally using the Apache web server.

Steps performed:

1.  Apache installed on Linux
2.  Website files placed inside:

```{=html}
<!-- -->
```
    /var/www/html/

3.  Accessed via:

```{=html}
<!-- -->
```
    http://localhost

### Screenshot -- Apache Running

![alt text](screenshot/apache2.png)

------------------------------------------------------------------------

# 4. Developer Tools Exploration

The browser Developer Tools were used to inspect and analyze the
webpage.

Main tabs explored:

-   Elements
-   Console
-   Sources / Debugger
-   Network
-   Application (Storage)
-   Performance
-   Memory
-   Accessibility
------------------------------------------------------------------------

# 5. Console Testing

The Console tab was used to:

-   run JavaScript commands
-   inspect variables
-   log messages
-   debug errors

Example command used:

    document.getElementById("password").value

### Screenshot -- Console Output

![alt text](screenshot/console.png)

------------------------------------------------------------------------

# 6. Debugger / Breakpoint Practice

Breakpoints were used to pause JavaScript execution and inspect
variables.

Example:

    if(regex.test(password))

The debugger allows:

-   stepping through code
-   inspecting variable values
-   understanding execution flow

### Screenshot -- Breakpoint Example

![alt text](screenshot/debugger.png)

------------------------------------------------------------------------

# 7. Network Analysis

The Network tab was used to inspect HTTP requests and responses.

Information observed:

-   Request headers
-   Response headers
-   Status codes
-   Request methods (GET / POST)
-   Response content

### Screenshot -- Network Tab Request

![alt text](screenshot/network.png)

------------------------------------------------------------------------

# 8. Browser Storage Analysis

The Application tab was used to inspect browser storage mechanisms.

Storage types observed:

-   Cookies
-   Local Storage
-   Session Storage
-   IndexedDB
-   Cache Storage

### Screenshot -- Local Storage Example

![alt text](screenshot/storage.png)

------------------------------------------------------------------------

# 9. Learning Outcomes

From this practice lab, the following concepts were learned:

-   How browsers interact with web servers
-   How to inspect HTTP headers
-   How to debug JavaScript using breakpoints
-   How browser storage mechanisms work
-   How Developer Tools help analyze web applications

------------------------------------------------------------------------

# End of Report
