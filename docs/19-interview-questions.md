# Node.js Interview Questions

A comprehensive list of Node.js interview questions covering all core concepts.

## Table of Contents

1. [Core Fundamentals](#core-fundamentals)
2. [Modules and Package Management](#modules-and-package-management)
3. [File System Operations](#file-system-operations)
4. [Asynchronous Programming](#asynchronous-programming)
5. [Event Loop](#event-loop)
6. [Streams](#streams)
7. [Events and Event Emitter](#events-and-event-emitter)
8. [HTTP and Web Servers](#http-and-web-servers)
9. [Buffers](#buffers)
10. [Process and OS](#process-and-os)
11. [Error Handling](#error-handling)
12. [Child Processes and Clusters](#child-processes-and-clusters)
13. [Express.js](#expressjs)
14. [Best Practices](#best-practices)

---

## Core Fundamentals

### Q1. What is Node.js?
**Answer:** Node.js is a JavaScript runtime built on Chrome's V8 JavaScript engine. It allows JavaScript to run on the server-side, outside of a browser. It uses an event-driven, non-blocking I/O model that makes it lightweight and efficient.

### Q2. What are the key features of Node.js?
**Answer:**
- Event-driven and asynchronous
- Single-threaded with event loop
- Non-blocking I/O
- Fast execution (V8 engine)
- Large ecosystem (npm)
- Cross-platform

### Q3. What is the difference between Node.js and JavaScript?
**Answer:**
- **JavaScript**: Client-side scripting language, runs in browsers
- **Node.js**: Server-side runtime, runs JavaScript outside browsers
- Node.js has access to file system, network, OS APIs
- Node.js uses CommonJS/ES modules instead of script tags
- Node.js uses `global` instead of `window`

### Q4. Explain Node.js architecture.
**Answer:** Node.js consists of:
- **V8 Engine**: Compiles and executes JavaScript
- **libuv**: C++ library providing event loop and thread pool
- **Node.js Bindings**: JavaScript bindings to C++ libraries
- **Event Loop**: Single-threaded event loop for async operations
- **Thread Pool**: Worker threads for CPU-intensive tasks

### Q5. What are global objects in Node.js?
**Answer:** Global objects available in all modules:
- `global` / `globalThis` - Global scope
- `process` - Current Node.js process
- `console` - Console output
- `Buffer` - Binary data handling
- `__dirname`, `__filename` - Module paths (CommonJS)
- `module`, `exports`, `require` - Module system

---

## Modules and Package Management

### Q6. What is the difference between CommonJS and ES6 modules?
**Answer:**
- **CommonJS**: Uses `require()` and `module.exports`, synchronous loading
- **ES6 Modules**: Uses `import`/`export`, asynchronous loading, static analysis
- CommonJS is Node.js default, ES6 modules need `.mjs` or `"type": "module"`

### Q7. How does module caching work in Node.js?
**Answer:** Modules are cached after the first `require()`. Subsequent `require()` calls return the cached version, ensuring singleton behavior and performance optimization.

### Q8. What is npm and what is package.json?
**Answer:**
- **npm**: Node Package Manager, largest JavaScript package registry
- **package.json**: Manifest file containing project metadata, dependencies, scripts, and configuration

### Q9. Explain semantic versioning.
**Answer:** Version format: `MAJOR.MINOR.PATCH`
- `^4.18.0` - Compatible with 4.x.x (caret)
- `~4.18.0` - Compatible with 4.18.x (tilde)
- `4.18.0` - Exact version
- `*` - Latest version

### Q10. What is the difference between dependencies and devDependencies?
**Answer:**
- **dependencies**: Required for production
- **devDependencies**: Only needed for development (testing, building, etc.)

---

## File System Operations

### Q11. What is the difference between synchronous and asynchronous file operations?
**Answer:**
- **Synchronous**: Blocking, waits for operation to complete (`readFileSync`)
- **Asynchronous**: Non-blocking, uses callbacks/promises (`readFile`)
- Async operations don't block the event loop

### Q12. How do you handle file operations with promises?
**Answer:** Use `fs.promises` or `util.promisify()`:
```javascript
const fs = require('fs').promises;
const data = await fs.readFile('file.txt', 'utf8');
```

### Q13. What is the purpose of fs.watch()?
**Answer:** Watches for changes in files or directories, useful for file monitoring, hot reloading, and build tools.

---

## Asynchronous Programming

### Q14. What is a callback?
**Answer:** A function passed as an argument to another function, executed later when an operation completes. Node.js uses error-first callbacks: `(err, data) => {}`

### Q15. What is callback hell?
**Answer:** Deeply nested callbacks that make code hard to read and maintain. Solved by using promises or async/await.

### Q16. What is a Promise?
**Answer:** An object representing the eventual completion or failure of an asynchronous operation. Has states: pending, fulfilled, rejected.

### Q17. Explain Promise.all(), Promise.race(), and Promise.allSettled().
**Answer:**
- **Promise.all()**: Waits for all promises, rejects if any reject
- **Promise.race()**: Resolves/rejects with first promise to complete
- **Promise.allSettled()**: Waits for all, returns all results regardless of outcome

### Q18. What is async/await?
**Answer:** Syntactic sugar for promises, making asynchronous code look synchronous. `async` functions return promises, `await` pauses execution until promise resolves.

### Q19. How do you handle errors in async/await?
**Answer:** Use try/catch blocks:
```javascript
try {
  const data = await asyncOperation();
} catch (error) {
  console.error(error);
}
```

---

## Event Loop

### Q20. What is the Event Loop?
**Answer:** The mechanism that allows Node.js to perform non-blocking I/O operations. It continuously checks for and executes callbacks in a specific order.

### Q21. Explain the Event Loop phases.
**Answer:**
1. **Timers**: Executes `setTimeout()` and `setInterval()` callbacks
2. **Pending Callbacks**: Executes deferred I/O callbacks
3. **Idle, Prepare**: Internal use
4. **Poll**: Fetches new I/O events, executes I/O callbacks
5. **Check**: Executes `setImmediate()` callbacks
6. **Close**: Executes close callbacks

### Q22. What is the execution order of process.nextTick(), Promise.then(), setTimeout(), and setImmediate()?
**Answer:**
1. Synchronous code
2. `process.nextTick()` (highest priority)
3. Promise callbacks (microtasks)
4. `setTimeout()` (timers phase)
5. `setImmediate()` (check phase)

### Q23. What is the difference between setImmediate() and setTimeout(fn, 0)?
**Answer:**
- `setImmediate()`: Executes in the check phase
- `setTimeout(fn, 0)`: Executes in the timers phase
- In I/O callbacks, `setImmediate()` runs first
- In main module, `setTimeout(fn, 0)` typically runs first

### Q24. What is process.nextTick() and when should you use it?
**Answer:** Executes callback before the next event loop phase. Highest priority. Use for: ensuring code runs before other async operations, avoiding recursion issues, but be careful not to starve the event loop.

---

## Streams

### Q25. What are Streams in Node.js?
**Answer:** Objects that let you read/write data continuously. Types: Readable, Writable, Duplex, Transform. Benefits: memory efficient, time efficient, composable.

### Q26. What is the difference between flowing and paused mode?
**Answer:**
- **Flowing**: Data automatically flows, uses `data` event
- **Paused**: Must manually read data, uses `readable` event

### Q27. What is piping in streams?
**Answer:** Connecting readable and writable streams. `readable.pipe(writable)` automatically handles data flow and backpressure.

### Q28. What is backpressure in streams?
**Answer:** When writable stream can't keep up with readable stream. Handled by pausing readable stream until writable is ready (drain event).

---

## Events and Event Emitter

### Q29. What is EventEmitter?
**Answer:** A class that provides event-driven architecture. Objects can emit named events and register listeners. Many Node.js modules extend EventEmitter.

### Q30. What is the difference between on() and once()?
**Answer:**
- `on()`: Registers listener that fires every time event is emitted
- `once()`: Registers listener that fires only once

### Q31. How do you remove event listeners?
**Answer:** Use `removeListener()` or `off()`:
```javascript
emitter.removeListener('event', handler);
emitter.off('event', handler);
```

### Q32. What happens if an error event is not handled?
**Answer:** Unhandled error events will crash the Node.js process. Always handle error events:
```javascript
emitter.on('error', (err) => {
  console.error('Error:', err);
});
```

---

## HTTP and Web Servers

### Q33. How do you create an HTTP server in Node.js?
**Answer:**
```javascript
const http = require('http');
const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end('Hello World');
});
server.listen(3000);
```

### Q34. How do you handle different HTTP methods?
**Answer:** Check `req.method`:
```javascript
if (req.method === 'GET') { /* handle GET */ }
if (req.method === 'POST') { /* handle POST */ }
```

### Q35. How do you parse query parameters?
**Answer:** Use the `url` module:
```javascript
const url = require('url');
const parsedUrl = url.parse(req.url, true);
const query = parsedUrl.query;
```

### Q36. How do you read request body?
**Answer:** Collect data chunks:
```javascript
let body = '';
req.on('data', chunk => { body += chunk; });
req.on('end', () => {
  const data = JSON.parse(body);
});
```

---

## Buffers

### Q37. What is a Buffer in Node.js?
**Answer:** A fixed-size chunk of memory for handling binary data. Similar to arrays but works with raw binary data. Essential for file operations, network communication, image processing.

### Q38. How do you create a Buffer?
**Answer:**
```javascript
Buffer.alloc(10);           // Safe, filled with zeros
Buffer.from('Hello', 'utf8'); // From string
Buffer.allocUnsafe(10);     // Faster but may contain old data
```

### Q39. What is the difference between Buffer.alloc() and Buffer.allocUnsafe()?
**Answer:**
- `Buffer.alloc()`: Safe, initializes memory to zeros
- `Buffer.allocUnsafe()`: Faster but may contain old data, must use `fill()` to clear

---

## Process and OS

### Q40. What is the process object?
**Answer:** Global object providing information and control over the current Node.js process. Properties: `argv`, `env`, `pid`, `version`, methods: `exit()`, `cwd()`, `on()`.

### Q41. How do you access environment variables?
**Answer:** Through `process.env`:
```javascript
const port = process.env.PORT || 3000;
const nodeEnv = process.env.NODE_ENV;
```

### Q42. What is process.nextTick()?
**Answer:** Schedules callback to execute before the next event loop phase. Highest priority, runs before any other async operation.

### Q43. How do you handle uncaught exceptions?
**Answer:**
```javascript
process.on('uncaughtException', (err) => {
  console.error('Uncaught exception:', err);
  process.exit(1);
});
```

### Q44. What is the os module used for?
**Answer:** Provides operating system-related utility methods: `os.platform()`, `os.cpus()`, `os.totalmem()`, `os.freemem()`, `os.hostname()`, etc.

---

## Error Handling

### Q45. What are the different error types in Node.js?
**Answer:**
- `Error` - Standard error
- `TypeError` - Wrong type
- `ReferenceError` - Variable doesn't exist
- `RangeError` - Value out of range
- `SyntaxError` - Syntax error
- Custom errors extending Error

### Q46. How do you handle errors in callbacks?
**Answer:** Error-first callback pattern:
```javascript
fs.readFile('file.txt', (err, data) => {
  if (err) {
    console.error('Error:', err);
    return;
  }
  // Handle data
});
```

### Q47. How do you handle unhandled promise rejections?
**Answer:**
```javascript
process.on('unhandledRejection', (reason, promise) => {
  console.error('Unhandled rejection:', reason);
});
```

### Q48. What is error propagation?
**Answer:** Errors can be thrown, caught, re-thrown, or wrapped with additional context as they move through the call stack.

---

## Child Processes and Clusters

### Q49. What is the difference between spawn(), exec(), execFile(), and fork()?
**Answer:**
- **spawn()**: Spawns new process, returns ChildProcess, streams data
- **exec()**: Executes command in shell, buffers output
- **execFile()**: Executes file directly, no shell
- **fork()**: Special spawn for Node.js, creates IPC channel

### Q50. What is a detached process?
**Answer:** A child process that continues running after parent exits. Created with `detached: true`, must call `unref()`, useful for daemons.

### Q51. What is the cluster module?
**Answer:** Allows creating child processes that share server ports, enabling load balancing and better multi-core utilization.

### Q52. How does load balancing work in clusters?
**Answer:** Master process listens on port, distributes incoming connections to workers using round-robin scheduling. All workers share the same port.

### Q53. What are cluster events?
**Answer:** Events for monitoring workers: `fork`, `online`, `listening`, `disconnect`, `exit`, `message`. Master and workers can communicate via IPC.

### Q54. When should you use clusters?
**Answer:**
- Multi-core utilization
- High availability (auto-restart workers)
- Performance scaling (handle more requests)
- CPU-intensive applications

---

## Express.js

### Q55. What is Express.js?
**Answer:** Minimal, flexible Node.js web application framework. Provides routing, middleware, template engines, static file serving.

### Q56. What is middleware in Express?
**Answer:** Functions that have access to request, response, and next middleware. Can execute code, modify request/response, end request-response cycle, call next middleware.

### Q57. What is the difference between app.use() and app.get()?
**Answer:**
- `app.use()`: Matches all HTTP methods and paths (or specified path)
- `app.get()`: Matches only GET requests to specified path

### Q58. How do you handle errors in Express?
**Answer:** Error-handling middleware (4 parameters):
```javascript
app.use((err, req, res, next) => {
  res.status(500).json({ error: err.message });
});
```

### Q59. What is route parameter vs query parameter?
**Answer:**
- **Route parameter**: Part of URL path (`/users/:id` → `req.params.id`)
- **Query parameter**: After `?` in URL (`/search?q=node` → `req.query.q`)

### Q60. How do you serve static files in Express?
**Answer:**
```javascript
app.use(express.static('public'));
// Files in public/ accessible at root
```

---

## Best Practices

### Q61. How do you avoid blocking the event loop?
**Answer:**
- Use async operations instead of sync
- Break up CPU-intensive tasks
- Use worker threads for heavy computation
- Keep callbacks fast
- Use streams for large data

### Q62. What are some security best practices in Node.js?
**Answer:**
- Validate and sanitize input
- Use HTTPS
- Keep dependencies updated (`npm audit`)
- Use environment variables for secrets
- Avoid `eval()`
- Use Helmet.js for security headers
- Implement rate limiting

### Q63. How do you handle memory leaks?
**Answer:**
- Remove event listeners when done
- Clear intervals/timeouts
- Close database connections
- Avoid global variables
- Use weak references where appropriate
- Monitor memory usage

### Q64. What is the difference between development and production in Node.js?
**Answer:**
- **Development**: Detailed error messages, hot reloading, verbose logging
- **Production**: Optimized code, error handling, logging, monitoring, process managers (PM2)

### Q65. How do you deploy a Node.js application?
**Answer:**
- Use process managers (PM2, forever)
- Set NODE_ENV=production
- Use reverse proxy (nginx)
- Enable HTTPS
- Set up monitoring and logging
- Use containerization (Docker)
- Implement health checks

---

## Advanced Questions

### Q66. How does Node.js handle concurrency if it's single-threaded?
**Answer:** Node.js is single-threaded for JavaScript execution but uses:
- Event loop for I/O operations (non-blocking)
- Thread pool (libuv) for CPU-intensive tasks
- Worker threads for parallel JavaScript execution
- Clusters for multi-core utilization

### Q67. What is the difference between worker_threads and cluster?
**Answer:**
- **worker_threads**: Share memory, same process, for CPU-intensive tasks
- **cluster**: Separate processes, share ports, for scaling HTTP servers

### Q68. How do you debug Node.js applications?
**Answer:**
- `console.log()` / `console.error()`
- Node.js debugger (`node --inspect`)
- Chrome DevTools
- VS Code debugger
- `util.inspect()` for objects
- Logging libraries (Winston, Pino)

### Q69. What is the purpose of package-lock.json?
**Answer:** Locks exact versions of all dependencies and their dependencies, ensuring consistent installs across environments, faster installs, and security.

### Q70. Explain the difference between require() and import.
**Answer:**
- **require()**: CommonJS, synchronous, dynamic, can be anywhere in code
- **import**: ES6, asynchronous, static (top-level), hoisted, tree-shakeable

---

## Scenario-Based Questions

### Q71. How would you handle a high-traffic Node.js application?
**Answer:**
- Use clusters for multi-core utilization
- Implement caching (Redis, in-memory)
- Use load balancer
- Optimize database queries
- Use CDN for static assets
- Implement rate limiting
- Monitor performance
- Use connection pooling

### Q72. How would you implement a file upload feature?
**Answer:**
- Use middleware like Multer
- Validate file type and size
- Store files securely
- Generate unique filenames
- Handle errors gracefully
- Consider streaming for large files
- Implement progress tracking

### Q73. How do you implement authentication in Node.js?
**Answer:**
- Use JWT tokens
- Hash passwords (bcrypt)
- Use sessions (express-session)
- Implement OAuth
- Use Passport.js
- Secure cookies
- Implement refresh tokens

### Q74. How would you optimize a slow Node.js application?
**Answer:**
- Profile the application
- Identify bottlenecks
- Use async operations
- Implement caching
- Optimize database queries
- Use streams for large data
- Minimize dependencies
- Use clusters/worker threads
- Monitor and measure

### Q75. How do you handle database connections in Node.js?
**Answer:**
- Use connection pooling
- Handle connection errors
- Implement retry logic
- Use ORMs (Sequelize, Mongoose)
- Close connections properly
- Use transactions for data integrity
- Monitor connection health

---

## Tips for Interview Preparation

1. **Understand the fundamentals**: Event loop, asynchronous programming, streams
2. **Practice coding**: Write examples for each concept
3. **Know the differences**: CommonJS vs ES modules, callbacks vs promises
4. **Understand performance**: When to use clusters, worker threads, streams
5. **Security awareness**: Common vulnerabilities and best practices
6. **Real-world scenarios**: How to solve common problems
7. **Debugging skills**: How to troubleshoot issues
8. **Best practices**: Code organization, error handling, testing

---

## Resources

- [Node.js Official Documentation](https://nodejs.org/docs/)
- [Node.js API Reference](https://nodejs.org/api/)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)
- [You Don't Know Node.js](https://github.com/azat-co/you-dont-know-node)

