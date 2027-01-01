What is Node.js?
Node.js is a JavaScript runtime environment that allows us to run JavaScript outside the browser.

Node.js kya kya kaam karta hai?
1. Backend development: Website ka server-side code likhne ke liye.
2. API banana: Frontend aur backend ke darmiyan communication ke liye.
3. Database connection: MySQL aur PostgreSQL se connect karne ke liye.
4. File handling: Files ko read, write aur delete karne ke liye.
5. Web server: Apna HTTP server create karne ke liye.
6. CLI Tools: Create command-line applications

1. Event-driven
Event-driven ka matlab hai ke Node.js events ke according kaam karta hai.

For example:

Imagine karo ek website hai aur 3 users hain:
- User 1 clicks Login.
- User 2 clicks Register.
- User 3 requests a profile.
Node.js in requests ko events ki tarah handle karta hai.

2. Non-blocking
Non-blocking ka matlab hai ke Node.js ek kaam ke complete hone ka wait karte hue doosre kaam ko rokta nahi hai.

Example:

Imagine karo:
1. User database se data mangta hai.
2. Database response prepare kar raha hai.
3. Is waiting time mein Node.js doosri requests handle kar sakta hai.
4. Jab database response deta hai, Node.js us result ko process karta hai.
Yani ek request wait kar rahi ho, toh doosri request ka kaam rukta nahi.

1. What are Built-in Modules?
Built-in modules woh tools hain jo Node.js ke andar pehle se available hote hain.

Yani tumhein inko separately download ya install karne ki zaroorat nahi hoti.

For example, Node.js mein already modules available hain jo:
- Files create aur read kar sakte hain.
- Server create kar sakte hain.
- File paths handle kar sakte hain.
- Operating system ki information de sakte hain.

2. What is require()?
require() Node.js ka function hai jo kisi module ko apne JavaScript file mein import karne ke liye use hota hai.

What is npm?
npm is the package manager for Node.js.

It helps you install and manage third-party packages (libraries) to add more features to your apps.  

3. Node.js uses asynchronous (non-blocking) programming.

This means it can keep working while waiting for tasks like reading files or talking to a database.

1. What is a Node.js File?
Node.js file ek normal JavaScript file hoti hai jisme hum JavaScript code likhte hain aur us code ko Node.js ke through run karte hain.

Usually iska extension .js hota hai.


Node.js vs Browser

Node.js is designed for server-side development, while browsers are for client-side applications.

APIs: Node.js provides APIs for file system, networking, and OS, which browsers do not.
Browsers provide DOM, fetch, and UI APIs not available in Node.js.
Global Objects: Node.js uses global; browsers use window or self.
Modules: Node.js uses CommonJS (require) and ES modules (import); browsers use ES modules or plain <script> tags.
Security: Browsers run in a sandbox with limited access; Node.js has full access to the file system and network.
Event Loop: Both environments use an event loop, but Node.js has additional APIs for timers, process, etc.
Environment Variables: Node.js can access environment variables (process.env); browsers cannot.
Package Management: Node.js uses npm/yarn; browsers use CDNs or bundlers.

1. What is REPL?
REPL stands for:
- R → Read
- E → Eval
- P → Print
- L → Loop
REPL Node.js ka interactive environment hai jahan tum JavaScript code directly terminal mein likh kar execute kar sakte ho.
2. How to Start REPL?
VS Code terminal open karo aur sirf ye command likho:
node
Example 1: Create a variable
const name = 'Node.js';


Yahan humne name variable create kiya aur usmein Node.js store kiya.

REPL mein enter press karo.
Example 2: Print a message
console.log(`Hello, ${name}!`);

V8 Engine is JavaScript code ko process aur execute karta hai.

 