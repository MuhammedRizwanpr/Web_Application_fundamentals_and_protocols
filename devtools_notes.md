# Browser Developer Tools Notes

This document summarizes the main **Developer Tools tabs** and why they
are used.\
Space is provided after each section for adding your own explanations
and observations during practice.

------------------------------------------------------------------------

# 1. Elements Tab

## Purpose

The **Elements tab** allows you to inspect and modify the HTML and CSS
structure of a webpage in real time.

## What You Can Do

-   Inspect HTML elements
-   Modify HTML structure
-   Change CSS styles live
-   Debug layout issues
-   View DOM structure

## Why It Is Used

Developers use it to: - debug page layout - inspect elements - test
style changes without editing the source files

Security testers sometimes use it to: - inspect hidden fields - modify
form attributes - analyze client‑side controls

------------------------------------------------------------------------

# 2. Console Tab

## Purpose

The **Console tab** is a JavaScript command line connected to the
webpage.

## What You Can Do

-   Run JavaScript manually
-   View logs and debug messages
-   Catch JavaScript errors
-   Inspect variables
-   Execute commands on the DOM

## Why It Is Used

Developers use it to: - debug scripts - print logs using
`console.log()` - test JavaScript functions

Security testers use it to: - modify page variables - test JavaScript
logic - analyze client‑side behavior

## Your Notes

![alt text](screenshot/console.png)
------------------------------------------------------------------------

# 3. Sources / Debugger Tab

## Purpose

The **Sources tab** shows all JavaScript files loaded by the webpage and
allows debugging.

## What You Can Do

-   View JavaScript files
-   Set breakpoints
-   Pause execution
-   Step through code
-   Inspect variables while code runs

## Why It Is Used

Developers use it to: - debug JavaScript errors - understand program
flow - inspect variable values during execution

Security testers may use it to: - analyze client‑side logic - observe
validation scripts

## Your Notes

![alt text](screenshot/debugger.png)
------------------------------------------------------------------------

# 4. Network Tab

## Purpose

The **Network tab** shows all HTTP requests and responses between the
browser and the server.

## What You Can Do

-   View requests made by the page
-   Inspect request headers
-   Inspect response headers
-   view request payload data
-   analyze API calls

## Why It Is Used

Developers use it to: - debug server communication - inspect API
responses - analyze loading performance

Security testers use it to: - inspect headers - view cookies - analyze
request parameters

## Your Notes

![alt text](screenshot/network.png)
------------------------------------------------------------------------

# 5. Performance Tab

## Purpose

The **Performance tab** measures how the webpage executes and renders.

## What You Can Do

-   record page activity
-   view CPU usage
-   inspect rendering timeline
-   analyze JavaScript execution time

## Why It Is Used

Developers use it to: - identify slow scripts - optimize performance -
analyze rendering bottlenecks

------------------------------------------------------------------------

# 6. Memory Tab

## Purpose

The **Memory tab** shows how much memory the webpage is using.

## What You Can Do

-   capture memory snapshots
-   detect memory leaks
-   inspect JavaScript objects in memory

## Why It Is Used

Developers use it to: - detect memory leaks - analyze object
allocations - optimize application memory usage

## Your Notes

![alt text](screenshot/memory.png)
------------------------------------------------------------------------

# 7. Application / Storage Tab

## Purpose

The **Application tab** shows data stored by the website inside the
browser.

## What You Can View

-   Cookies
-   Local Storage
-   Session Storage
-   IndexedDB
-   Cache Storage

## Why It Is Used

Developers use it to: - debug stored data - inspect session
information - verify application state

Security analysts may inspect stored data to understand: -
authentication sessions - client‑side storage behavior

------------------------------------------------------------------------

# 8. Accessibility Tab

## Purpose

The **Accessibility tab** helps analyze how accessible the webpage is
for users with disabilities.

## What You Can Inspect

-   element roles
-   accessible names
-   ARIA attributes
-   screen reader information

## Why It Is Used

Developers use it to: - improve accessibility - ensure screen reader
compatibility - verify semantic structure

------------------------------------------------------------------------

# End of Notes
