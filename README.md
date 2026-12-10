# Node.js Interview Questions & Answers

A practical, easy-to-remember guide to Node.js interview questions. Every answer follows the same pattern:

- **Simple Definition** – the one-paragraph answer you can say out loud
- **Real-Time Analogy** – an everyday comparison that makes the idea stick
- **Real-World Production Example** – where you actually see it in real systems
- **Under the Hood** – the deeper details that impress senior interviewers
- **Code Example** – short, runnable snippets
- **Interview Tips** – common traps and follow-up questions

## Table of Contents

1. [What is Node.js and why is it used?](#1-what-is-nodejs-and-why-is-it-used)
2. [What is "npm" and what is it used for?](#2-what-is-npm-and-what-is-it-used-for)
3. [How do you manage packages in a Node.js project?](#3-how-do-you-manage-packages-in-a-nodejs-project)
4. [What is a package.json file?](#4-what-is-a-packagejson-file)
5. [How do you update Node.js to the latest version?](#5-how-do-you-update-nodejs-to-the-latest-version)
6. [What is the difference between Node.js and traditional web server technologies?](#6-what-is-the-difference-between-nodejs-and-traditional-web-server-technologies)
7. [Explain what "non-blocking" means in Node.js.](#7-explain-what-non-blocking-means-in-nodejs)
8. [Describe the event-driven programming in Node.js.](#8-describe-the-event-driven-programming-in-nodejs)
9. [What is the event loop in Node.js?](#9-what-is-the-event-loop-in-nodejs)
10. [How does Node.js handle child threads?](#10-how-does-nodejs-handle-child-threads)
11. [Describe some of the core modules of Node.js.](#11-describe-some-of-the-core-modules-of-nodejs)
12. [How do you create a simple server in Node.js using the HTTP module?](#12-how-do-you-create-a-simple-server-in-nodejs-using-the-http-module)
13. [Explain the purpose of the File System (fs) module.](#13-explain-the-purpose-of-the-file-system-fs-module)
14. [What is the Buffer class in Node.js?](#14-what-is-the-buffer-class-in-nodejs)
15. [What are streams in Node.js and what types are available?](#15-what-are-streams-in-nodejs-and-what-types-are-available)
16. [What is an error-first callback function?](#16-what-is-an-error-first-callback-function)
17. [What is the event loop and what is its workflow?](#17-what-is-the-event-loop-and-what-is-its-workflow)

---

## 1. What is Node.js and why is it used?

**Node.js** is an open-source, cross-platform runtime environment that lets developers run JavaScript outside a web browser—most commonly on backend servers. Built on Google Chrome's **V8 engine**, it uses an **event-driven, non-blocking I/O model** that allows a single server to handle thousands of simultaneous requests efficiently without slowing down.

### Real-Time Analogy: The Smart Waiter

- **Traditional Servers (Blocking / Multi-Threaded):** Imagine a restaurant where a waiter takes Table 1's order, walks into the kitchen, and stands idle until the food is cooked before serving anyone else. If 100 customers arrive, you need 100 waiters—consuming massive memory and resources.
- **Node.js (Non-Blocking / Event-Driven):** Node.js acts like one smart waiter. The waiter takes Table 1's order, hands it to the kitchen, and immediately moves on to serve Table 2 and Table 3. When the kitchen finishes a dish and rings a bell (an **event**), the waiter delivers it.

### Real-World Production Example

Think of **Uber** or a live food-delivery tracker. Hundreds of thousands of drivers and riders send GPS updates every few seconds while requesting live ETAs. Instead of creating a heavy thread for every user, Node.js processes these continuous, lightweight network events concurrently on a single main thread.

### Under the Hood (Advanced Architecture)

To achieve high throughput, Node.js connects JavaScript to low-level operating system operations through three core layers:

1. **V8 Engine:** Compiles JavaScript directly into fast native machine code rather than interpreting it line by line.
2. **Node.js Bindings (Node API):** Acts as the bridge connecting high-level JavaScript functions to low-level C/C++ system libraries.
3. **libuv & The Event Loop:** A C library that powers asynchronous operations. Network requests are handed directly to the OS kernel via I/O polling (`epoll` on Linux, `kqueue` on macOS, IOCP on Windows), while blocking tasks (file system reads, DNS lookups, cryptography) are offloaded to a background **worker thread pool**. Once completed, their callbacks are queued for the **event loop** to execute.

```text
 Your JavaScript
       │
   V8 Engine  ──►  Node.js Bindings (C/C++)
                          │
                        libuv
                  ┌───────┴────────┐
            OS async I/O      Thread Pool
          (network sockets)  (fs, dns, crypto, zlib)
                  └───────┬────────┘
                    Event Loop ──► your callback runs
```

### Why Developers Use Node.js (Key Advantages)

- **High Concurrency with Low Overhead:** Handles tens of thousands of simultaneous connections using minimal RAM compared to thread-per-request servers.
- **Unified Full-Stack Language:** Teams share validation logic, types, and utilities between frontend and backend, speeding up development and debugging.
- **Modern Built-In Capabilities:** Recent LTS releases (Node.js 22 and later) include native `fetch()`, a built-in WebSocket client, a native test runner (`node:test`), and built-in TypeScript type-stripping—reducing external dependencies.
- **Massive Ecosystem (npm):** Access to millions of open-source packages for rapid prototyping and enterprise integrations.

### Best Use Cases vs. When to Avoid

| Ideal For (I/O-Bound Workloads) | Avoid For (CPU-Bound Workloads) |
| --- | --- |
| **Real-Time Apps:** chat systems, live notifications, multiplayer games, collaborative whiteboards | **Heavy Computation:** video encoding, 3D rendering, large-scale image manipulation |
| **API Gateways & BFFs:** aggregating data from multiple microservices for web and mobile clients | **Machine Learning Training:** heavy matrix math that blocks the single main thread |
| **Data Streaming:** audio/video streaming and real-time log pipelines using Node Streams | **Workaround:** offload CPU-heavy tasks to `worker_threads` or a separate microservice |

---

## 2. What is "npm" and what is it used for?

**npm (Node Package Manager)** is the default package manager that comes with Node.js. It lets you **install, update, share, and run** reusable code packages. npm is made up of three parts:

1. **The CLI** – the `npm` command you run in your terminal.
2. **The registry** – a huge public database of open-source packages.
3. **The website** (npmjs.com) – where you search packages and read their docs.

### Real-Time Analogy: The App Store

npm is like the **Play Store / App Store** for code. Instead of building a date formatter or HTTP client from scratch, you "download the app" (`npm install`) that someone else built and maintains. `package.json` is your list of installed apps, and the lock file remembers the **exact versions** so every device gets the same thing.

### Real-World Production Example

A team building an API needs a web framework, a database driver, and input validation. Instead of writing these from scratch, they run:

```shell
npm install express pg zod
```

In the CI/CD pipeline, they run `npm ci` to install **exactly** the versions recorded in `package-lock.json`, so the production build matches what developers tested.

### Most Used Commands

| Command | What It Does |
| --- | --- |
| `npm init -y` | Create a new `package.json` |
| `npm install <pkg>` | Add a runtime dependency |
| `npm install -D <pkg>` | Add a development-only dependency |
| `npm install` | Install everything listed in `package.json` |
| `npm ci` | Clean, exact install from the lock file (for CI) |
| `npm uninstall <pkg>` | Remove a package |
| `npm outdated` / `npm update` | Check for / apply newer allowed versions |
| `npm run <script>` | Run a script from `package.json` |
| `npm audit` / `npm audit fix` | Find and fix known security vulnerabilities |
| `npx <tool>` | Run a package's CLI without installing it globally |
| `npm publish` | Publish your own package to the registry |

### npm Scripts

Scripts automate common tasks:

```json
{
  "scripts": {
    "dev": "node --watch server.js",
    "start": "node server.js",
    "test": "node --test"
  }
}
```

Run them with `npm run dev`, or the shortcuts `npm start` and `npm test`.

### Interview Tips

- **npm vs npx:** `npm` installs packages; `npx` *executes* them.
- **npm vs yarn vs pnpm:** all use the same registry. Yarn and pnpm were created for faster, more deterministic installs; pnpm also saves disk space using a shared content store.

---

## 3. How do you manage packages in a Node.js project?

Package management in Node.js means **adding, updating, removing, and locking** the third-party libraries your project depends on. It's done with a package manager (**npm**, **yarn**, or **pnpm**) using two key files:

- **`package.json`** – lists which packages you need and the allowed version ranges.
- **Lock file** (`package-lock.json`, `yarn.lock`, or `pnpm-lock.yaml`) – records the **exact** installed versions of every package and sub-package.

### Real-Time Analogy: A Recipe and a Shopping Receipt

`package.json` is the **recipe**: "2 eggs, some flour (any brand)". The lock file is the **receipt**: "2 eggs from Farm X, 500 g Brand Y flour". Anyone cooking from the receipt gets exactly the same dish.

### Real-World Production Example

A developer's app works locally but fails in production because a sub-dependency released a new version overnight. The fix: **commit the lock file** and use `npm ci` in the build pipeline, so production installs the exact same dependency tree the developer tested.

### Dependency Types

| Type | Command | Used For | Example |
| --- | --- | --- | --- |
| `dependencies` | `npm install express` | Needed at runtime | express, mongoose |
| `devDependencies` | `npm install -D jest` | Only for development/testing | jest, eslint, typescript |
| `peerDependencies` | (set manually) | Plugins that expect the host to provide a package | a React component library expecting `react` |
| `optionalDependencies` | `npm install -O <pkg>` | Nice-to-have; install failure is ignored | platform-specific binaries |

### Semantic Versioning (SemVer)

Versions follow `MAJOR.MINOR.PATCH` (e.g., `4.18.2`):

| Range | Meaning | Allows |
| --- | --- | --- |
| `4.18.2` | Exact | only 4.18.2 |
| `~4.18.2` | Patch updates | 4.18.x |
| `^4.18.2` | Minor + patch updates (npm default) | 4.x.x |
| `*` | Anything | ⚠️ risky |

### Everyday Workflow

```shell
npm install lodash            # add a dependency
npm install -D eslint         # add a dev dependency
npm outdated                  # see what's behind
npm update                    # update within allowed ranges
npm uninstall lodash          # remove a dependency
npm audit                     # check for security issues
npm ci                        # exact install in CI/production
npm install --omit=dev        # skip devDependencies in production
```

### npm vs. Yarn vs. pnpm

| Feature | npm | Yarn | pnpm |
| --- | --- | --- | --- |
| Lock file | `package-lock.json` | `yarn.lock` | `pnpm-lock.yaml` |
| Add package | `npm install x` | `yarn add x` | `pnpm add x` |
| Disk usage | Copies per project | Copies per project (or Plug'n'Play) | Shared store, hard links |
| Workspaces (monorepo) | ✅ | ✅ | ✅ |

### Interview Tips

- **Always commit the lock file**; never commit `node_modules`.
- Keep dependencies few and well-maintained—each one is a potential security risk.

---

## 4. What is a package.json file?

**`package.json`** is the **identity card and control center** of a Node.js project. It's a JSON file in the project root that describes the project (name, version), lists its **dependencies**, defines **scripts**, and configures how Node.js and tools should treat the code.

### Real-Time Analogy: A Passport + Instruction Manual

Like a **passport**, it identifies the project (name, version, author). Like an **instruction manual**, it tells anyone who picks it up what parts are needed (`dependencies`) and how to run it (`scripts`).

### Real-World Production Example

A new developer joins the team, clones the repo, and runs just two commands:

```shell
npm install
npm run dev
```

Everything they need—packages, the right Node version, and the startup command—comes from `package.json`. The CI pipeline uses the same file to run `npm test` and `npm run build`.

### Example `package.json`

```json
{
  "name": "order-service",
  "version": "1.4.0",
  "description": "Handles orders for the online store",
  "type": "module",
  "main": "src/index.js",
  "private": true,
  "engines": {
    "node": ">=22"
  },
  "scripts": {
    "dev": "node --watch src/index.js",
    "start": "node src/index.js",
    "test": "node --test",
    "lint": "eslint ."
  },
  "dependencies": {
    "express": "^4.19.2"
  },
  "devDependencies": {
    "eslint": "^9.0.0"
  }
}
```

### Important Fields Explained

| Field | Purpose |
| --- | --- |
| `name`, `version` | Unique identity (required for publishing) |
| `description`, `author`, `license`, `repository` | Project metadata |
| `main` / `exports` | Entry point(s) when others import your package |
| `type` | `"module"` → `.js` files use ES Modules (`import`); `"commonjs"` (default) → `require` |
| `scripts` | Command shortcuts run via `npm run <name>` |
| `dependencies` | Packages needed in production |
| `devDependencies` | Packages needed only for development/testing |
| `peerDependencies` | Packages the host project must provide |
| `engines` | Supported Node.js/npm versions |
| `private: true` | Prevents accidentally publishing to npm |

### How to Create One

```shell
npm init        # interactive questions
npm init -y     # accept all defaults
```

### Interview Tips

- `package.json` = **allowed version ranges**; `package-lock.json` = **exact installed versions**.
- Mark internal apps as `"private": true` to avoid accidental publishing.
- `^` allows minor + patch updates; `~` allows only patch updates.

---

## 5. How do you update Node.js to the latest version?

You update Node.js by installing a newer release—usually the latest **LTS (Long-Term Support)** version—using either a **version manager** (recommended), your **OS package manager**, or the **official installer** from nodejs.org.

### Real-Time Analogy: Switching Phone OS Versions

A version manager is like having multiple phones with different OS versions in your drawer. You can pick up whichever one an app needs, instead of upgrading your only phone and hoping every app still works.

### Real-World Production Example

A company has an old service running on Node 18 and a new service on Node 22. Developers use **nvm** with an `.nvmrc` file in each repository, so running `nvm use` automatically switches to the correct version. In production, the version is pinned in the **Docker image** (`FROM node:22-alpine`), and upgrading means changing one line and redeploying.

### Option 1: Version Managers (Recommended)

**nvm (macOS / Linux):**

```shell
nvm install --lts          # install latest LTS
nvm use --lts              # switch to it
nvm alias default lts/*    # make it the default
```

**nvm-windows:**

```shell
nvm install lts
nvm use lts
```

Other popular managers: **fnm** (fast, cross-platform), **Volta** (pins versions per project), and **n** (macOS/Linux only: `npx n lts`).

### Option 2: OS Package Managers

```shell
# macOS (Homebrew)
brew upgrade node

# Windows (winget)
winget upgrade OpenJS.NodeJS.LTS

# Windows (Scoop)
scoop update nodejs-lts
```

### Option 3: Official Installer

Download the LTS installer from **nodejs.org** and run it—it replaces the existing version.

### Verify the Update

```shell
node -v
npm -v
```

### Interview Tips / Best Practices

- Use **even-numbered LTS releases** in production; odd-numbered "Current" releases are short-lived.
- Pin the version in `package.json` using the `engines` field and in an `.nvmrc` file.
- After upgrading, run `npm rebuild` (or delete `node_modules` and reinstall) so native add-ons are recompiled.
- Always run your test suite before rolling out a new Node version.

---

## 6. What is the difference between Node.js and traditional web server technologies?

Traditional servers (like Apache with PHP or classic Java servlet containers) usually create **one thread per request** and **wait (block)** while that request talks to a database or file. Node.js uses **one main thread with an event loop** and **non-blocking I/O**, so it never sits idle waiting—it serves other requests in the meantime.

### Real-Time Analogy: The Bank

- **Traditional server:** Every customer gets a personal clerk who sits with them the whole time—even while waiting 10 minutes for a manager's signature. More customers = more clerks = more salary (memory).
- **Node.js:** A token system. One clerk takes your request, sends the paperwork for signature, and calls the next token. When your signature is ready, your number is called again.

### Real-World Production Example

**PayPal** and **Netflix** publicly shared that moving parts of their web layer to Node.js reduced response times and let smaller teams build faster, because their workloads were mostly waiting on other services (I/O-heavy), which is exactly where Node.js shines.

### Side-by-Side Comparison

| Feature | Traditional (Thread-per-Request) | Node.js (Event Loop) |
| --- | --- | --- |
| **Concurrency model** | New thread for each request | Single main thread + event loop |
| **I/O style** | Mostly blocking | Non-blocking, asynchronous |
| **Memory per connection** | High (each thread ~1 MB stack) | Very low |
| **Idle connections** (WebSockets, long polling) | Expensive | Cheap |
| **CPU-heavy work** | Handled well across threads | Blocks the loop unless offloaded |
| **Language** | Java, C#, PHP, Python, etc. | JavaScript / TypeScript everywhere |
| **Package manager** | Maven, NuGet, Composer, pip | npm / yarn / pnpm |
| **Typical strengths** | Heavy computation, mature enterprise stacks | Real-time apps, APIs, microservices, streaming |

### Under the Hood

- Thread-per-request servers spend time on **context switching** between thousands of threads, and each thread reserves stack memory.
- Node.js delegates the waiting to the **operating system** (epoll/kqueue/IOCP) and only wakes up when data is ready.
- Modern platforms have narrowed the gap (e.g., Java virtual threads, async frameworks in Python and .NET), so the honest interview answer is: *"Node.js made the async, event-driven model the default, rather than an add-on."*

### Interview Tips

- Don't say "Node.js is always faster." Say: **"Node.js is more efficient for I/O-bound, high-concurrency workloads; traditional multi-threaded servers can be better for CPU-bound work."**

---

## 7. Explain what "non-blocking" means in Node.js.

**Non-blocking** means that when Node.js starts a slow operation (reading a file, calling a database, making an HTTP request), it **does not wait** for the result. It registers a callback (or Promise), **continues running other code**, and handles the result later when it is ready.

**Blocking** code, on the other hand, stops everything until the operation finishes.

### Real-Time Analogy: The Coffee Shop Buzzer

- **Blocking:** You order a coffee and stand at the counter until it's made. Nobody behind you can order.
- **Non-blocking:** You order, get a **buzzer**, and step aside. The next person orders immediately. When your coffee is ready, the buzzer vibrates (callback) and you pick it up.

### Real-World Production Example

A dashboard API needs data from three services: user profile, orders, and recommendations. With non-blocking calls, all three requests are sent **at the same time** using `Promise.all`. The response takes as long as the *slowest* call (e.g., 300 ms), not the *sum* of all three (e.g., 900 ms).

### Code Example: Blocking vs. Non-Blocking

```javascript
const fs = require('node:fs');
const fsPromises = require('node:fs/promises');

// ❌ Blocking – nothing else can run until the file is fully read
const config = fs.readFileSync('config.json', 'utf8');
console.log('Config loaded (blocking)');

// ✅ Non-blocking – the read happens in the background
async function loadReport() {
  const report = await fsPromises.readFile('report.csv', 'utf8');
  console.log('Report loaded, size:', report.length);
}
loadReport();

console.log('I run before the report is loaded!');
```

```javascript
// ✅ Run independent async tasks in parallel
const [user, orders, recs] = await Promise.all([
  fetch('https://api.example.com/user/1').then((r) => r.json()),
  fetch('https://api.example.com/orders?user=1').then((r) => r.json()),
  fetch('https://api.example.com/recommendations?user=1').then((r) => r.json()),
]);
```

### Under the Hood

- Non-blocking ≠ parallel JavaScript. Only **one piece of your JavaScript runs at a time**. The *waiting* happens in the OS or libuv thread pool, not in your code.
- A long `for` loop or `JSON.parse` on a huge string **still blocks** the event loop, even inside an `async` function.
- `async`/`await` is just a cleaner way to write non-blocking code—it doesn't make CPU work non-blocking.

### Interview Tips

- Use `*Sync` methods only at startup (e.g., loading config), never inside request handlers.
- Concurrency (handling many tasks by switching between them) vs. parallelism (running tasks at the same time on multiple cores) is a common follow-up question.

---

## 8. Describe the event-driven programming in Node.js.

**Event-driven programming** means the flow of the program is controlled by **events**—things that happen, like "a request arrived", "a file finished loading", or "a user signed up". Instead of constantly checking whether something happened, you **register a listener** (a callback function), and Node.js calls it when the event occurs.

In Node.js this pattern is built on the **`EventEmitter`** class, which many core modules (`http`, `fs` streams, `net`, `process`) extend.

### Real-Time Analogy: The YouTube Subscribe Button

You **subscribe** to a channel once (register a listener). You don't refresh the channel page every minute. When the creator **uploads a video** (emits an event), every subscriber gets a **notification** (listener runs). The creator doesn't need to know who the subscribers are.

### Real-World Production Example

In an online store, when an order is placed, many independent things must happen: send a confirmation email, reduce inventory, notify the warehouse, and update analytics. Instead of one giant function calling all of them, the order service simply emits `order:placed`, and each module listens for it. Adding a new feature (e.g., SMS alerts) means just adding a new listener—no change to the order code.

### Core Building Blocks

| Part | Role | Method |
| --- | --- | --- |
| **Emitter** | The object that announces events | `emitter.emit('name', data)` |
| **Event** | A named signal | `'order:placed'`, `'data'`, `'error'` |
| **Listener** | The function that reacts | `emitter.on('name', fn)` / `emitter.once('name', fn)` |

### Code Example: Order Events

```javascript
const { EventEmitter } = require('node:events');

class OrderService extends EventEmitter {
  placeOrder(order) {
    console.log(`Order ${order.id} saved`);
    this.emit('order:placed', order);
  }
}

const orders = new OrderService();

orders.on('order:placed', (order) => console.log(`Email sent to ${order.email}`));
orders.on('order:placed', (order) => console.log(`Inventory reduced for ${order.item}`));
orders.once('order:placed', () => console.log('First order of the day! 🎉'));

// Always handle 'error' – an unhandled 'error' event crashes the process
orders.on('error', (err) => console.error('Order failed:', err.message));

orders.placeOrder({ id: 101, email: 'a@shop.com', item: 'Shoes' });
```

### Under the Hood

- `emit()` calls listeners **synchronously**, in the order they were registered. The asynchronous part of Node.js comes from the **event loop** delivering I/O events, not from `EventEmitter` itself.
- If an `'error'` event is emitted with no listener attached, Node.js **throws** and the process crashes.
- By default, Node warns if more than **10 listeners** are added for one event (a hint at a memory leak). Change it with `setMaxListeners()`.

### Interview Tips

- Know the difference between `on()` (every time) and `once()` (only the first time).
- Remember to remove listeners (`off()` / `removeListener()`) for long-lived objects to avoid memory leaks.

---

## 9. What is the event loop in Node.js?

The **event loop** is the heart of Node.js. It is a continuous loop that **waits for tasks, picks up completed async operations, and runs their callbacks** one at a time on the main thread. It is what lets a single thread handle thousands of connections without blocking.

### Real-Time Analogy: The Hospital Receptionist

A receptionist works through a fixed checklist in rounds:

1. Call patients whose **appointment time** has arrived (timers).
2. Handle **test reports** that just came back from the lab (I/O results).
3. Deal with **"right after this"** requests (setImmediate).
4. Process **discharges** (close events).

Between every single patient, the receptionist first handles any **urgent notes** on the desk (microtasks). Then the next round starts.

### Real-World Production Example

A Node.js API receives 5,000 requests per second, each needing a database query. The event loop sends each query to the database and moves on immediately. As query results arrive, the event loop picks them up in its **poll phase** and runs the code that sends the HTTP response—all on one thread.

### The Six Phases of the Event Loop

```text
   ┌───────────────────────────┐
┌─►│          timers           │  setTimeout / setInterval callbacks
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │     pending callbacks     │  some system-level I/O errors (e.g. TCP)
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │       idle, prepare       │  internal use only
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           poll            │  get new I/O events, run I/O callbacks
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           check           │  setImmediate callbacks
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
└──┤      close callbacks      │  socket.on('close', ...)
   └───────────────────────────┘
```

### Microtasks: The VIP Queue

Microtasks run **after every single callback**, before the loop moves on:

1. **`process.nextTick` queue** – highest priority
2. **Promise queue** – `.then()`, `.catch()`, `await` continuations

> ⚠️ Recursively calling `process.nextTick` can **starve** the event loop, because Node will keep draining that queue and never reach I/O.

### Code Example: Guess the Output

```javascript
const fs = require('node:fs');

console.log('1. Script start');

setTimeout(() => console.log('Timeout'), 0);
setImmediate(() => console.log('Immediate'));

Promise.resolve().then(() => console.log('3. Promise'));
process.nextTick(() => console.log('2b. nextTick'));

fs.readFile(__filename, () => {
  console.log('File read done');
  setTimeout(() => console.log('Timeout inside I/O'), 0);
  setImmediate(() => console.log('Immediate inside I/O')); // always runs first here
});

console.log('2a. Script end');
```

**Output (in order):**

```text
1. Script start
2a. Script end
2b. nextTick
3. Promise
Timeout / Immediate      ← order between these two is NOT guaranteed in the main script
File read done
Immediate inside I/O     ← guaranteed before the timeout, because 'check' comes right after 'poll'
Timeout inside I/O
```

### Interview Tips

- Synchronous code → `process.nextTick` → Promises → event loop phases.
- `setTimeout(fn, 0)` vs `setImmediate(fn)`: unpredictable at the top level, but **inside an I/O callback `setImmediate` always wins**.
- The event loop is provided by **libuv**, not by V8.

---

## 10. How does Node.js handle child threads?

Your JavaScript code in Node.js runs on **one main thread**, but Node.js is not truly "single-threaded" behind the scenes. It uses **extra threads and processes** in three ways:

1. **libuv thread pool** – automatically used by Node for slow system tasks (file reads, DNS lookups, crypto, compression).
2. **`worker_threads`** – threads *you* create to run CPU-heavy JavaScript in parallel.
3. **`child_process` / `cluster`** – completely separate processes for running other programs or using all CPU cores.

### Real-Time Analogy: The Head Chef and Kitchen Helpers

The **head chef** (main thread) talks to customers and decides what to cook. Chopping 50 kg of onions would freeze the whole restaurant, so the chef hands that job to a **kitchen helper** (worker thread). The chef keeps taking orders, and the helper shouts "Done!" (a message) when the onions are ready.

### Real-World Production Example

An e-commerce site lets sellers upload product photos. Resizing each image into 5 thumbnail sizes is CPU-heavy. If done on the main thread, every other shopper's request would freeze. Instead, the API hands the image to a **worker thread pool**, immediately responds with "Upload received", and the worker generates the thumbnails in the background.

### Under the Hood

- The **libuv thread pool** has **4 threads by default**, adjustable with the `UV_THREADPOOL_SIZE` environment variable (max 1024). It is used for `fs`, `dns.lookup`, `crypto.pbkdf2`, `zlib`, etc. Network sockets do **not** use this pool—they use the OS's async I/O.
- **Worker threads** each get their own V8 instance, event loop, and memory heap. They communicate with the main thread via **message passing** (`postMessage`) and can share memory using `SharedArrayBuffer`.
- **Child processes** have completely separate memory and are heavier to start, but a crash in one doesn't take down the parent.

### Code Example: Offloading CPU Work to a Worker Thread

```javascript
// fib-worker.js
const { Worker, isMainThread, parentPort, workerData } = require('node:worker_threads');

function fibonacci(n) {
  return n < 2 ? n : fibonacci(n - 1) + fibonacci(n - 2);
}

if (isMainThread) {
  // Main thread: start a worker and keep doing other work
  const worker = new Worker(__filename, { workerData: 40 });

  worker.on('message', (result) => console.log('Fibonacci result:', result));
  worker.on('error', (err) => console.error('Worker failed:', err));

  console.log('Main thread is still free to handle requests...');
} else {
  // Worker thread: do the heavy calculation and send the result back
  parentPort.postMessage(fibonacci(workerData));
}
```

### Which One Should You Use?

| Tool | Runs | Best For | Memory |
| --- | --- | --- | --- |
| libuv thread pool | Automatically | fs, crypto, zlib, DNS | Shared with Node |
| `worker_threads` | JS in a new thread | CPU-heavy JS (hashing, parsing, image work) | Separate heap, can share buffers |
| `child_process` | Any program | Running scripts/CLIs (ffmpeg, Python) | Fully separate |
| `cluster` | Copies of your app | Using all CPU cores for an HTTP server | Fully separate |

### Interview Tips

- "Is Node.js single-threaded?" → *The JavaScript execution is single-threaded; Node.js itself is multi-threaded.*
- Worker threads are **not** for I/O work—async I/O is already non-blocking. Use them only for CPU-bound tasks.

---

## 11. Describe some of the core modules of Node.js.

**Core modules** are built-in modules that ship with Node.js itself. You don't need to install them with npm—just import them. They provide essential features like file handling, networking, paths, encryption, and OS information. The modern way to import them is with the **`node:` prefix** (e.g., `require('node:fs')`), which makes it clear they are built-in.

### Real-Time Analogy: A Smartphone's Pre-Installed Apps

Your phone comes with a camera, calculator, and clock already installed—you don't download them. Core modules are Node.js's **pre-installed apps**. npm packages are the extra apps you download from the store.

### Real-World Production Example

A log-processing service uses only core modules: `fs` to read log files, `readline` to go through them line by line, `zlib` to compress old logs, `crypto` to hash user IDs for privacy, `path` to build file paths safely, and `os` to report memory usage to a monitoring system—zero external dependencies.

### Most Important Core Modules

| Module | Purpose | Common Usage |
| --- | --- | --- |
| `fs` / `fs/promises` | Read/write files and folders | `readFile`, `writeFile`, `mkdir` |
| `path` | Build and parse file paths safely across OSes | `path.join`, `path.extname` |
| `http` / `https` | Create web servers and make requests | `http.createServer()` |
| `events` | Event-driven programming | `EventEmitter` |
| `stream` | Process data piece by piece | `pipeline`, `Transform` |
| `os` | System information | `os.cpus()`, `os.freemem()` |
| `crypto` | Hashing, encryption, random values | `createHash`, `randomUUID` |
| `zlib` | Compression (gzip, brotli) | `createGzip()` |
| `url` | Parse and build URLs | `new URL()` |
| `util` | Helpers | `util.promisify`, `util.inspect` |
| `child_process` | Run other programs | `exec`, `spawn` |
| `worker_threads` | Run JS in parallel threads | `new Worker()` |
| `net` / `dgram` | Low-level TCP / UDP | `net.createServer()` |
| `test` | Built-in test runner | `node --test` |

### Code Example: Using Several Core Modules Together

```javascript
const os = require('node:os');
const path = require('node:path');
const crypto = require('node:crypto');
const fs = require('node:fs/promises');

async function main() {
  // os – system info
  console.log('CPU cores:', os.cpus().length);
  console.log('Free memory (MB):', Math.round(os.freemem() / 1024 / 1024));

  // path – safe cross-platform paths
  const reportPath = path.join(__dirname, 'reports', 'summary.txt');
  console.log('Extension:', path.extname(reportPath)); // .txt

  // crypto – hashing and IDs
  const hash = crypto.createHash('sha256').update('user@example.com').digest('hex');
  console.log('Hashed email:', hash.slice(0, 16) + '...');
  console.log('Request ID:', crypto.randomUUID());

  // url – parse a URL
  const link = new URL('https://shop.com/products?category=shoes&page=2');
  console.log('Category:', link.searchParams.get('category'));

  // fs – write a file
  await fs.mkdir(path.dirname(reportPath), { recursive: true });
  await fs.writeFile(reportPath, 'Report generated at ' + new Date().toISOString());
}

main();
```

### Interview Tips

- Use `new URL()` instead of the legacy `url.parse()`.
- Mention the **`node:` prefix**—it avoids confusion with npm packages that have the same name.

---

## 12. How do you create a simple server in Node.js using the HTTP module?

You create a server with the built-in **`http`** module by calling `http.createServer()` and passing a **request handler** function. This function receives two objects:

- **`req`** (request) – what the client sent: URL, method, headers, body.
- **`res`** (response) – what you send back: status code, headers, body.

Finally, you call `server.listen(port)` to start accepting connections.

### Real-Time Analogy: The Reception Desk

The server is a **reception desk** at a building (port 3000 is the door number). Each visitor (request) says where they want to go (URL) and what they want to do (method). The receptionist (handler) checks the request and hands back the right answer (response)—or says "That room doesn't exist" (404).

### Real-World Production Example

Kubernetes and load balancers regularly call a **`/health`** endpoint to check if a service is alive. Many teams implement this tiny endpoint with the raw `http` module because it needs no framework. For full APIs, frameworks like **Express**, **Fastify**, or **NestJS** are built on top of this same `http` module.

### Code Example: A Small JSON API

```javascript
const http = require('node:http');

const PORT = process.env.PORT || 3000;
const users = [{ id: 1, name: 'Asha' }, { id: 2, name: 'Ravi' }];

function sendJson(res, statusCode, data) {
  res.writeHead(statusCode, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify(data));
}

const server = http.createServer((req, res) => {
  const { method, url } = req;

  if (method === 'GET' && url === '/health') {
    return sendJson(res, 200, { status: 'ok' });
  }

  if (method === 'GET' && url === '/users') {
    return sendJson(res, 200, users);
  }

  if (method === 'POST' && url === '/users') {
    let body = '';
    req.on('data', (chunk) => (body += chunk));
    req.on('end', () => {
      try {
        const user = { id: users.length + 1, ...JSON.parse(body) };
        users.push(user);
        sendJson(res, 201, user);
      } catch {
        sendJson(res, 400, { error: 'Invalid JSON' });
      }
    });
    return;
  }

  sendJson(res, 404, { error: 'Route not found' });
});

server.listen(PORT, () => console.log(`Server running at http://localhost:${PORT}`));
```

Test it:

```shell
curl http://localhost:3000/users
curl -X POST http://localhost:3000/users -H "Content-Type: application/json" -d "{\"name\":\"Meera\"}"
```

### Under the Hood

- `req` is a **readable stream** and `res` is a **writable stream**—that's why the request body arrives in `data` chunks.
- Each request does not create a new thread; all requests are handled by the event loop.
- Always call `res.end()`, otherwise the client keeps waiting until it times out.

### Interview Tips

- Know why frameworks exist: routing, body parsing, middleware, and error handling are repetitive with raw `http`.
- Mention **graceful shutdown**: on `SIGTERM`, call `server.close()` so in-flight requests finish before exiting.

---

## 13. Explain the purpose of the File System (fs) module.

The **`fs` (File System)** module is a built-in module that lets Node.js **work with files and folders**: read, write, append, copy, rename, delete, check if something exists, read folder contents, and watch for changes.

It offers **three API styles** for almost every operation:

| Style | Example | Blocks the event loop? |
| --- | --- | --- |
| **Promise** (recommended) | `await fs.promises.readFile()` | ❌ No |
| **Callback** | `fs.readFile(path, cb)` | ❌ No |
| **Synchronous** | `fs.readFileSync(path)` | ✅ Yes |

> Synchronous methods are easy to spot—their names **end with `Sync`**.

### Real-Time Analogy: The Office Filing Cabinet

The `fs` module is the **office assistant** who manages the filing cabinet. You can ask them to fetch a file and wait at their desk (sync), or ask them to bring it to you when it's ready while you keep working (async).

### Real-World Production Example

A web app lets users upload invoices. The server uses `fs` to save the uploaded file to an `uploads/` folder, creates a dated sub-folder if it doesn't exist, writes an entry to an audit log file, and later deletes temporary files with a scheduled clean-up job.

### Code Example: Common File Operations (Promise API)

```javascript
const fs = require('node:fs/promises');
const path = require('node:path');

async function demo() {
  const dir = path.join(__dirname, 'data');
  const file = path.join(dir, 'notes.txt');

  await fs.mkdir(dir, { recursive: true });              // create folder
  await fs.writeFile(file, 'First line\n');              // create/overwrite
  await fs.appendFile(file, 'Second line\n');            // add to end

  const content = await fs.readFile(file, 'utf8');       // read
  console.log(content);

  const stats = await fs.stat(file);                     // metadata
  console.log('Size:', stats.size, 'bytes | Is file?', stats.isFile());

  console.log('Folder contents:', await fs.readdir(dir)); // list folder

  await fs.rename(file, path.join(dir, 'archive.txt'));  // rename/move
  await fs.rm(dir, { recursive: true, force: true });    // delete folder
}

demo().catch(console.error);
```

### Large Files: Use Streams

`readFile` loads the **entire file into memory**. For a 5 GB log file, use streams instead:

```javascript
const fs = require('node:fs');

fs.createReadStream('huge.log')
  .on('data', (chunk) => console.log('Got', chunk.length, 'bytes'))
  .on('end', () => console.log('Finished reading'));
```

### Interview Tips

- Use **sync methods only at startup** (e.g., loading config), never inside a request handler.
- Avoid the "check then act" pattern (`exists` then `open`); just try the operation and handle the error—otherwise you risk race conditions.
- Always build paths with `path.join()` and validate user-supplied file names to prevent **path traversal** attacks (`../../etc/passwd`).

---

## 14. What is the Buffer class in Node.js?

A **`Buffer`** is a fixed-size chunk of memory that holds **raw binary data** (bytes). JavaScript strings are great for text, but files, images, network packets, and encrypted data are just bytes—`Buffer` is how Node.js handles them. It is available **globally** (no import needed) and is a subclass of `Uint8Array`.

### Real-Time Analogy: A Shipping Container

A Buffer is like a **shipping container** of a fixed size. It doesn't care what's inside—clothes, electronics, or food (text, images, video). It just holds the raw goods while they're moved from one place to another (file → network). Once built, you can't make the container bigger; you need a new one.

### Real-World Production Example

When a user uploads a profile picture, the image arrives over the network as **chunks of Buffers**. The server combines them with `Buffer.concat()`, checks the first few bytes to confirm it's really a PNG/JPEG (the "magic number"), and then passes the Buffer to an image-processing library or saves it to cloud storage.

### Code Example: Creating and Using Buffers

```javascript
// From a string
const greeting = Buffer.from('Hello');
console.log(greeting);                     // <Buffer 48 65 6c 6c 6f>
console.log(greeting.toString());          // Hello
console.log(greeting.length);              // 5 (bytes, not characters)

// Encoding conversions
console.log(greeting.toString('base64'));  // SGVsbG8=
console.log(greeting.toString('hex'));     // 48656c6c6f
console.log(Buffer.from('SGVsbG8=', 'base64').toString()); // Hello

// Allocate a zero-filled buffer and write to it
const buf = Buffer.alloc(10);
buf.write('Node');
console.log(buf);                          // <Buffer 4e 6f 64 65 00 00 00 00 00 00>

// Byte length vs string length
console.log('₹'.length, Buffer.byteLength('₹')); // 1 3

// Combine chunks (e.g. from a network stream)
const full = Buffer.concat([Buffer.from('Hi '), Buffer.from('there')]);
console.log(full.toString());              // Hi there

// subarray shares the same memory – changing it changes the original
const part = full.subarray(0, 2);
part[0] = 0x68; // 'h'
console.log(full.toString());              // hi there
```

### Under the Hood

- Buffer memory is mostly allocated **outside the V8 heap**, so large binary data doesn't put pressure on the JavaScript garbage collector in the same way.
- **`Buffer.alloc(n)`** – safe, filled with zeros.
- **`Buffer.allocUnsafe(n)`** – faster but may contain **old data from memory**; only use it if you will overwrite every byte immediately.
- `new Buffer()` is **deprecated** because of these security risks.
- `buf.slice()` is deprecated in favor of `buf.subarray()`; both return a **view**, not a copy.

### Common Use Cases

- Reading/writing binary files (images, PDFs, ZIPs)
- Network protocols (TCP packets, WebSocket frames)
- Encoding/decoding (Base64 for email attachments or JWT parts, hex for hashes)
- Cryptography (keys, hashes, encrypted payloads)

---

## 15. What are streams in Node.js and what types are available?

A **stream** is a way to process data **piece by piece (in chunks)** instead of loading all of it into memory at once. This makes it possible to handle huge files or continuous data (video, logs, network traffic) using very little memory, and to start working on the data before it has fully arrived.

### Real-Time Analogy: Water Pipe vs. Water Tanker

- **Without streams:** You wait for an entire water tanker to fill up before you can drink anything (load a 4 GB file into RAM).
- **With streams:** You connect a **pipe** and drink as the water flows. You can even add a **filter** in the middle (a transform stream) to clean the water as it passes through.

### Real-World Production Example

**Netflix/YouTube-style video playback:** the server doesn't send a 2 GB movie at once—it streams small chunks so playback starts in seconds. Similarly, a **CSV export** of 1 million database rows is streamed straight to the user's download, so the server's memory stays flat no matter how big the file is.

### The Four Types of Streams

| Type | Direction | Examples |
| --- | --- | --- |
| **Readable** | Data comes **out** of it | `fs.createReadStream()`, HTTP request (`req`), `process.stdin` |
| **Writable** | Data goes **into** it | `fs.createWriteStream()`, HTTP response (`res`), `process.stdout` |
| **Duplex** | Both read and write (independent) | TCP socket (`net.Socket`), WebSocket |
| **Transform** | Duplex that **modifies** data passing through | `zlib.createGzip()`, `crypto.createCipheriv()` |

### Code Example: Compress a Large File with `pipeline`

```javascript
const fs = require('node:fs');
const zlib = require('node:zlib');
const { pipeline } = require('node:stream/promises');

async function compress() {
  await pipeline(
    fs.createReadStream('server.log'),        // Readable
    zlib.createGzip(),                        // Transform
    fs.createWriteStream('server.log.gz')     // Writable
  );
  console.log('Compression complete');
}

compress().catch(console.error);
```

### Code Example: A Custom Transform Stream

```javascript
const { Transform, pipeline } = require('node:stream');

const upperCase = new Transform({
  transform(chunk, encoding, callback) {
    callback(null, chunk.toString().toUpperCase());
  },
});

// Type something and press Enter – it comes back in uppercase
pipeline(process.stdin, upperCase, process.stdout, (err) => {
  if (err) console.error('Pipeline failed:', err);
});
```

### Under the Hood

- **Backpressure:** if the writable side is slower than the readable side (e.g., slow network vs. fast disk), `write()` returns `false` and the stream pauses reading until the `'drain'` event. `pipe()` and `pipeline()` handle this automatically.
- **`highWaterMark`** controls the internal buffer size (64 KB by default for file streams, 16 objects in object mode).
- **Object mode** lets streams pass JavaScript objects instead of Buffers—useful for processing database rows or parsed JSON records.
- Prefer **`pipeline()`** over chained `.pipe()` calls: it forwards errors and cleans up all streams if any one fails.

### Interview Tips

- "Why use streams?" → **memory efficiency** and **time efficiency** (start processing immediately).
- Many core objects are streams already: `req`, `res`, `process.stdin`, `process.stdout`, sockets.
- Readable streams are also **async iterable**: `for await (const chunk of stream) { ... }`.

---

## 16. What is an error-first callback function?

An **error-first callback** is a Node.js convention where the **first parameter of a callback is reserved for an error object**, and the actual result comes after it: `callback(err, data)`.

- If the operation **succeeds**, `err` is `null` (or `undefined`) and the result is in the following arguments.
- If the operation **fails**, `err` holds an `Error` object describing what went wrong, and the result arguments should be ignored.

Because every async API follows the same shape, error handling is **consistent and predictable** across the whole ecosystem.

### Real-Time Analogy: The Courier Delivery Slip

When a courier comes back, the **first line on the slip** is always "Delivery problem?" If it says *"No"*, you read the rest of the slip for your package. If it says *"Yes – address not found"*, you deal with that problem first and don't look for a package that isn't there.

### Real-World Production Example

An API endpoint reads a user's uploaded config file with `fs.readFile`. If the file is missing (`ENOENT`) or unreadable (`EACCES`), the callback receives `err`, and the handler returns a proper `404`/`500` response instead of crashing the server with `undefined` data.

### Code Example: Using an Error-First Callback

```javascript
const fs = require('node:fs');

fs.readFile('config.json', 'utf8', (err, data) => {
  if (err) {
    // Always check the error first – and return so the success code doesn't run
    console.error('Could not read file:', err.code); // e.g. ENOENT
    return;
  }
  console.log('File contents:', data);
});
```

### Code Example: Writing Your Own

```javascript
function divide(a, b, callback) {
  // Keep it async so callers always get consistent behavior
  process.nextTick(() => {
    if (b === 0) {
      return callback(new Error('Cannot divide by zero'));
    }
    callback(null, a / b);
  });
}

divide(10, 2, (err, result) => {
  if (err) return console.error(err.message);
  console.log(result); // 5
});
```

### Converting to Promises

```javascript
const { promisify } = require('node:util');
const fs = require('node:fs');

const readFileAsync = promisify(fs.readFile); // works because fs.readFile is error-first

async function main() {
  try {
    const data = await readFileAsync('config.json', 'utf8');
    console.log(data);
  } catch (err) {
    console.error(err.code);
  }
}
main();
```

### Interview Tips

- **Why error first?** It forces developers to think about failure, and it's position-based so it never clashes with however many result values follow.
- `try/catch` **cannot** catch errors from async callbacks—that's exactly why the error is passed as an argument instead of thrown.
- Always `return` after handling the error; otherwise the success logic runs too.
- Pass real `Error` objects (not strings) so you keep the stack trace.
- Too many nested callbacks lead to **"callback hell"**—modern code uses `util.promisify`, `fs/promises`, and `async/await` instead.

---

## 17. What is the event loop and what is its workflow?

The **event loop** is the concurrency mechanism that lets a **single-threaded** JavaScript runtime handle asynchronous I/O. It repeatedly takes tasks from queues and runs them **whenever the call stack is empty**. (For the Node.js-specific phases in depth, see [Question 9](#9-what-is-the-event-loop-in-nodejs).)

### Core Components

| Component | What it holds |
| --- | --- |
| **Call stack** | The function currently being executed (synchronous code) |
| **Macrotask queue** | `setTimeout`, `setInterval`, I/O callbacks, `setImmediate` (Node), UI events (browser) |
| **Microtask queue** | Promise callbacks (`.then`, `await`), `queueMicrotask`; in Node, `process.nextTick` runs even before these |
| **Render step** (browser only) | Style, layout, and paint between tasks |

### Real-Time Analogy: The Chef with Order Tickets

A single chef (the call stack) cooks one dish at a time. New orders are pinned on a **ticket rail** (macrotask queue). After finishing each dish, the chef first handles every **quick follow-up note** stuck to the counter—"add extra sauce", "plate the dessert" (microtasks)—before pulling the next ticket off the rail. If one dish takes an hour (a long synchronous task), every other order waits.

### Real-World Production Example

A Node.js API server receives a request, starts a database query, and returns to the loop immediately. While the query runs, the loop handles other requests. When the result arrives, its callback is queued, and the loop runs it as soon as the stack is free. If someone adds a heavy synchronous JSON parse or image resize in a handler, **all** requests stall—which is why CPU work is moved to worker threads.

### The Workflow (Step by Step)

```text
1. Run all synchronous code until the call stack is empty
2. Pick the next macrotask and run it to completion
3. Drain the ENTIRE microtask queue (including microtasks added while draining)
4. (Browser) Render/update the screen if needed
5. Go back to step 2
```

**Node.js specifics:** Node uses **libuv phases** — timers → pending callbacks → idle/prepare → poll → check → close callbacks. `setTimeout` runs in the **timers** phase, `setImmediate` in the **check** phase, and `process.nextTick` runs **before** Promise microtasks.

### Code Example: Macrotasks vs. Microtasks

```javascript
console.log('1. sync start');

setTimeout(() => console.log('5. macrotask: setTimeout'), 0);

Promise.resolve()
  .then(() => console.log('3. microtask: promise 1'))
  .then(() => console.log('4. microtask: promise 2'));

process.nextTick(() => console.log('2b. nextTick'));

console.log('2a. sync end');
```

**Output:**

```text
1. sync start
2a. sync end
2b. nextTick
3. microtask: promise 1
4. microtask: promise 2
5. macrotask: setTimeout
```

The whole microtask queue (both promise steps) drains before the timer gets a turn.

### Important Guarantees

- Microtasks run **immediately after the current task** and **before the next macrotask**.
- Because the microtask queue is drained completely, an endless chain of Promises (or recursive `process.nextTick`) can **starve** I/O and, in browsers, rendering.
- A **long-running task blocks the loop** and freezes the application—no requests are served, no UI updates happen.

### Practical Implications

- Keep each task **short**; split large loops into chunks (e.g., with `setImmediate`).
- Prefer **async I/O** APIs over sync ones (`fs.promises.readFile` over `fs.readFileSync`).
- Use microtasks for small, ordered follow-ups—not for heavy work.
- Offload CPU-heavy work to **worker threads** (Node) or **Web Workers** (browser).

### Interview Tips

- Order to remember: **sync code → `process.nextTick` → Promises → timers/I/O/`setImmediate`**.
- `setTimeout(fn, 0)` does **not** run immediately; it waits for the stack to clear and all microtasks to drain.
- The event loop is provided by **libuv** in Node and by the **browser engine** in the browser—not by V8.

---
