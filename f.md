# 22CDL71 Full Stack Lab: all 12 programs (final versions)

Source: "Full Stack Lab - Short Programs final" PDF.

- Every server uses port 3000. Angular runs on 4200 and Vite on 5173.
- Start MongoDB first (`mongod` or MongoDB Compass) before running programs 5, 6, 11 and 12.

---

## 01 Student Admission Form

JavaScript DOM manipulation and validation.

**index.html**

```html
<!DOCTYPE html>
<html>
<body>
  <h2>Student Admission Form</h2>
  <form id="form">
    <input id="name" placeholder="Full Name"><br>
    <input id="email" placeholder="Email"><br>
    <select id="course">
      <option value="">-- Select Course --</option>
      <option>CSE</option>
      <option>ECE</option>
      <option>MECH</option>
    </select><br>
    <label><input type="checkbox" id="terms"> I agree to the terms</label><br>
    <button>Submit</button>
  </form>
  <p id="msg"></p>

  <script>
    const $ = id => document.getElementById(id);

    $("form").addEventListener("submit", e => {
      e.preventDefault();
      let error = "";
      if (!$("name").value.trim()) error = "Name is required";
      else if (!/^\S+@\S+\.\S+$/.test($("email").value)) error = "Enter a valid email";
      else if (!$("course").value) error = "Please select a course";
      else if (!$("terms").checked) error = "You must accept the terms";

      $("msg").style.color = error ? "red" : "green";
      $("msg").textContent = error || "Admission form submitted successfully!";
    });
  </script>
</body>
</html>
```

---

## 02 Weather Info Viewer

Fetch API and Promises. Open it with VS Code Live Server, because `fetch` on a local file needs a server.

**index.html**

```html
<!DOCTYPE html>
<html>
<head><meta charset="UTF-8"></head>
<body>
  <h2>Weather Viewer</h2>
  <input id="city" placeholder="Enter city">
  <button onclick="getWeather()">Get Weather</button>
  <p id="result"></p>

  <script>
    function getWeather() {
      const city = document.getElementById("city").value.toLowerCase();
      const result = document.getElementById("result");

      fetch("weather.json")
        .then(res => res.json())
        .then(data => {
          const w = data.find(d => d.city.toLowerCase() === city);
          result.innerHTML = w
            ? `${w.city}<br>Temp: ${w.temp}°C<br>Humidity: ${w.humidity}%<br>${w.condition}`
            : "City not found";
        })
        .catch(() => result.innerHTML = "Error loading weather");
    }
  </script>
</body>
</html>
```

**weather.json**

```json
[
  { "city": "Bangalore", "temp": 28, "humidity": 70, "condition": "Cloudy" },
  { "city": "Delhi", "temp": 34, "humidity": 50, "condition": "Sunny" },
  { "city": "Mumbai", "temp": 30, "humidity": 80, "condition": "Rainy" }
]
```

For the real OpenWeatherMap API, swap the URL to
`` fetch(`https://api.openweathermap.org/data/2.5/weather?q=${city}&units=metric&appid=KEY`) ``
and read `data.main.temp`, `data.main.humidity`, `data.weather[0].main`.

---

## 03 Portfolio Website

Responsive personal portfolio.

**index.html**

```html
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>My Portfolio</title>
  <style>
    body { font-family: Arial; margin: 0; background: #f4f4f4; }
    header { background: #2c3e50; color: white; text-align: center; padding: 20px; }
    nav a { color: white; margin: 0 10px; }
    section { max-width: 800px; margin: 15px auto; background: white; padding: 15px; }
    input, textarea { width: 100%; margin: 5px 0; }
  </style>
</head>
<body>
  <header>
    <h1>Ram</h1>
    <p>B.E. CSE (Data Science) Student</p>
    <nav>
      <a href="#about">About</a> <a href="#skills">Skills</a>
      <a href="#projects">Projects</a> <a href="#contact">Contact</a>
    </nav>
  </header>

  <section id="about">
    <h2>About Me</h2>
    <p>Final-year student at New Horizon College of Engineering,
      interested in AI/ML and web development.</p>
  </section>

  <section id="skills">
    <h2>Skills</h2>
    <ul>
      <li>HTML, CSS, JavaScript</li>
      <li>Python, Machine Learning</li>
      <li>Node.js, MongoDB, React, Angular</li>
    </ul>
  </section>

  <section id="projects">
    <h2>Projects</h2>
    <ul>
      <li>SmartLawAI</li>
      <li>CyberGAT-RT</li>
      <li>Weather Viewer</li>
    </ul>
  </section>

  <section id="contact">
    <h2>Contact Me</h2>
    <input id="name" placeholder="Name">
    <input id="email" placeholder="Email">
    <textarea id="message" placeholder="Message"></textarea>
    <button onclick="send()">Send</button>
    <ul id="list"></ul>
  </section>

  <script>
    const $ = id => document.getElementById(id);
    const load = () => JSON.parse(localStorage.getItem("msgs") || "[]");

    function show() {
      $("list").innerHTML = load()
        .map(m => `<li>${m.name} (${m.email}): ${m.message}</li>`).join("");
    }

    function send() {
      const m = { name: $("name").value, email: $("email").value, message: $("message").value };
      if (!m.name || !m.email || !m.message) return alert("Fill all fields");
      localStorage.setItem("msgs", JSON.stringify([...load(), m]));
      show();
    }

    show();
  </script>
</body>
</html>
```

---

## 04 Node http Server

JSON response with the http module. Test in Postman: GET `localhost:3000/products`.

**server.js**

```js
const http = require("http");

const products = [
  { id: 1, name: "Laptop", price: 50000 },
  { id: 2, name: "Mouse", price: 500 }
];

http.createServer((req, res) => {
  res.setHeader("Content-Type", "application/json");
  if (req.url === "/products") {
    res.end(JSON.stringify(products));
  } else {
    res.statusCode = 404;
    res.end(JSON.stringify({ message: "Not found" }));
  }
}).listen(3000, () => console.log("http server on port 3000"));
```

**Run**

```bash
node server.js      # (stop with Ctrl+C)
```

---

## 05 Contact Manager Backend + JWT

Node.js, Express.js, MongoDB, JWT authentication.

**app.js**

```js
const express = require("express");
const mongoose = require("mongoose");
const jwt = require("jsonwebtoken");

const app = express();
app.use(express.json());
const SECRET = "mysecret";

mongoose.connect("mongodb://127.0.0.1:27017/contactdb")
  .then(() => console.log("MongoDB connected"));

const Contact = mongoose.model("Contact", {
  name: { type: String, required: true },
  email: { type: String, required: true },
  phone: { type: String, required: true }
});

// 1. Login -> get a JWT token
app.post("/login", (req, res) => {
  const { username, password } = req.body;
  if (username !== "admin" || password !== "1234")
    return res.status(401).json({ message: "Invalid credentials" });
  res.json({ token: jwt.sign({ username }, SECRET, { expiresIn: "1h" }) });
});

// 2. Auth middleware: protects every /contacts route
app.use("/contacts", (req, res, next) => {
  try {
    jwt.verify(req.headers.authorization?.split(" ")[1], SECRET);
    next();
  } catch {
    res.status(401).json({ message: "Unauthorized" });
  }
});

// 3. CRUD
app.get("/contacts", async (req, res) => res.json(await Contact.find()));
app.get("/contacts/:id", async (req, res) => res.json(await Contact.findById(req.params.id)));
app.post("/contacts", async (req, res) => res.status(201).json(await Contact.create(req.body)));
app.put("/contacts/:id", async (req, res) =>
  res.json(await Contact.findByIdAndUpdate(req.params.id, req.body, { returnDocument: "after" })));
app.delete("/contacts/:id", async (req, res) =>
  res.json(await Contact.findByIdAndDelete(req.params.id)));

// Errors (bad id, missing fields) -> 400
app.use((err, req, res, next) => res.status(400).json({ message: err.message }));

app.listen(3000, () => console.log("Server on port 3000"));
```

**Run**

```bash
npm i express mongoose jsonwebtoken
node app.js          # MongoDB must be running (mongod / MongoDB Compass)
```

**Postman**

| Method | URL | Body (raw JSON) |
|---|---|---|
| POST | /login | `{"username":"admin","password":"1234"}` → copy the token |
| POST | /contacts | `{"name":"Ravi","email":"r@x.com","phone":"999"}` |
| GET | /contacts | – |
| PUT | /contacts/&lt;id&gt; | `{"phone":"111"}` |
| DELETE | /contacts/&lt;id&gt; | – |

For every /contacts request: Authorization tab → Bearer Token → paste the token. Without it you get 401 Unauthorized.

---

## 06 Project Management Task API

CRUD tasks with status (Pending / In Progress / Completed) using MongoDB + Express.

**app.js**

```js
const express = require("express");
const mongoose = require("mongoose");

const app = express();
app.use(express.json());

mongoose.connect("mongodb://127.0.0.1:27017/projectdb")
  .then(() => console.log("MongoDB connected"));

const Task = mongoose.model("Task", {
  title: { type: String, required: true },
  description: String,
  status: { type: String, enum: ["Pending", "In Progress", "Completed"], default: "Pending" }
});

app.get("/tasks", async (req, res) => res.json(await Task.find()));
app.post("/tasks", async (req, res) => res.status(201).json(await Task.create(req.body)));
const opts = { returnDocument: "after", runValidators: true };
app.put("/tasks/:id", async (req, res) =>
  res.json(await Task.findByIdAndUpdate(req.params.id, req.body, opts)));
app.delete("/tasks/:id", async (req, res) =>
  res.json(await Task.findByIdAndDelete(req.params.id)));

app.use((err, req, res, next) => res.status(400).json({ message: err.message }));

app.listen(3000, () => console.log("Server on port 3000"));
```

**Run**

```bash
npm i express mongoose
node app.js
```

Update status in Postman: PUT `/tasks/<id>` with `{"status":"Completed"}`.

---

## 07 Student Registration Form (Angular)

Validation with both template-driven and reactive forms.

**Setup**

```bash
npx @angular/cli@20 new exp7 --defaults --skip-git
cd exp7
# replace src/main.ts with the code below
npm start          # http://localhost:4200
```

**src/main.ts**

```ts
import { Component } from '@angular/core';
import { FormsModule, ReactiveFormsModule, FormGroup, FormControl, Validators }
  from '@angular/forms';
import { bootstrapApplication } from '@angular/platform-browser';

@Component({
  selector: 'app-root',
  imports: [FormsModule, ReactiveFormsModule],
  styles: ['input.ng-invalid.ng-touched { border: 2px solid red }'],
  template: `
    <h2>Template-driven Form</h2>
    <form #tf="ngForm" (ngSubmit)="add(tf.value); tf.reset()">
      <input name="name" ngModel required minlength="3" placeholder="Name">
      <input name="email" ngModel required email placeholder="Email">
      <button [disabled]="tf.invalid">Register</button>
    </form>

    <h2>Reactive Form</h2>
    <form [formGroup]="rf" (ngSubmit)="add(rf.value); rf.reset()">
      <input formControlName="name" placeholder="Name">
      <input formControlName="email" placeholder="Email">
      <button [disabled]="rf.invalid">Register</button>
    </form>

    <h3>Registered Students: {{ students.length }}</h3>
    <ul>
      @for (s of students; track $index) { <li>{{ s.name }} - {{ s.email }}</li> }
    </ul>
  `
})
class App {
  students: any[] = [];
  rf = new FormGroup({
    name: new FormControl('', [Validators.required, Validators.minLength(3)]),
    email: new FormControl('', [Validators.required, Validators.email])
  });
  add(student: any) { this.students.push(student); }
}

bootstrapApplication(App);
```

---

## 08 Movie Review System (Angular)

Login → home page: routing, two-way binding, service, validation, component communication.

**Setup**

```bash
npx @angular/cli@20 new exp8 --defaults --skip-git
# replace src/main.ts, then npm start
```

**src/main.ts**

```ts
import { Component, Injectable, Input, inject } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { bootstrapApplication } from '@angular/platform-browser';
import { Router, RouterOutlet, provideRouter } from '@angular/router';

// Service: shared data
@Injectable({ providedIn: 'root' })
class ReviewService { reviews: any[] = []; }

// Child component: receives data from parent via @Input
@Component({
  selector: 'review-card',
  template: `<p><b>{{ review.name }}</b> ({{ review.rating }}/5) - {{ review.text }}</p>`
})
class Card { @Input() review: any; }

// Login page
@Component({
  imports: [FormsModule],
  template: `
    <h2>Login</h2>
    <form #f="ngForm" (ngSubmit)="router.navigate(['/home'])">
      <input name="user" ngModel required placeholder="Username">
      <input name="pass" ngModel required type="password" placeholder="Password">
      <button [disabled]="f.invalid">Login</button>
    </form>
  `
})
class Login { router = inject(Router); }

// Home page
@Component({
  imports: [FormsModule, Card],
  template: `
    <h2>Movie Review System</h2>
    <form #f="ngForm" (ngSubmit)="add()">
      <input name="name" [(ngModel)]="form.name" required placeholder="Movie name">
      <input name="rating" [(ngModel)]="form.rating" type="number" min="1" max="5" required
             placeholder="Rating 1-5">
      <textarea name="text" [(ngModel)]="form.text" required placeholder="Review"></textarea>
      <button [disabled]="f.invalid">Add Review</button>
    </form>
    @for (r of service.reviews; track $index) { <review-card [review]="r" /> }
  `
})
class Home {
  service = inject(ReviewService);
  form: any = {};
  add() { this.service.reviews.push(this.form); this.form = {}; }
}

@Component({ selector: 'app-root', imports: [RouterOutlet], template: '<router-outlet />' })
class App {}

bootstrapApplication(App, {
  providers: [provideRouter([
    { path: '', component: Login },
    { path: 'home', component: Home }
  ])]
});
```

---

## 09 To-Do List (React)

State and props.

**Setup**

```bash
npm create vite@latest exp9 -- --template react
cd exp9 && npm install
# replace src/App.jsx, empty src/index.css
npm run dev
```

**src/App.jsx**

```jsx
import { useState } from 'react';

// Child component: gets data + functions through props
function TodoItem({ task, onToggle, onDelete }) {
  return (
    <li>
      <input type="checkbox" checked={task.done} onChange={onToggle} />
      {task.done ? <s>{task.text}</s> : task.text}{' '}
      <button onClick={onDelete}>Delete</button>
    </li>
  );
}

export default function App() {
  const [tasks, setTasks] = useState([]);

  const add = e => {
    e.preventDefault();
    const text = e.target.task.value.trim();
    if (!text) return;
    setTasks([...tasks, { id: Date.now(), text, done: false }]);
    e.target.reset();
  };
  const toggle = id => setTasks(tasks.map(t => t.id === id ? { ...t, done: !t.done } : t));
  const remove = id => setTasks(tasks.filter(t => t.id !== id));

  return (
    <>
      <h2>My To-Do List</h2>
      <form onSubmit={add}>
        <input name="task" placeholder="New task" />
        <button>Add</button>
      </form>
      {tasks.length === 0 && <p>No tasks yet.</p>}
      <ul>
        {tasks.map(t => (
          <TodoItem key={t.id} task={t}
            onToggle={() => toggle(t.id)} onDelete={() => remove(t.id)} />
        ))}
      </ul>
    </>
  );
}
```

---

## 10 Login and Sign Up Form (React)

One component that switches between login and sign-up.

**Setup**

```bash
npm create vite@latest exp10 -- --template react
cd exp10 && npm install
# replace src/App.jsx, empty src/index.css
npm run dev
```

**src/App.jsx**

```jsx
import { useState } from 'react';

export default function App() {
  const [isLogin, setIsLogin] = useState(true);

  const submit = e => {
    e.preventDefault();
    const data = Object.fromEntries(new FormData(e.target));
    alert(isLogin ? `Logged in as ${data.email}` : `Account created for ${data.fullname}`);
  };

  return (
    <>
      <h2>{isLogin ? 'Login' : 'Sign Up'}</h2>
      <form onSubmit={submit}>
        {!isLogin && <input name="fullname" placeholder="Full name" required />}
        <input name="email" type="email" placeholder="Email" required />
        <input name="password" type="password" placeholder="Password" minLength={6} required />
        <button>{isLogin ? 'Login' : 'Sign Up'}</button>
      </form>
      <button onClick={() => setIsLogin(!isLogin)}>
        {isLogin ? "New user? Sign Up" : "Have an account? Login"}
      </button>
    </>
  );
}
```

---

## 11 Task Manager (MEAN)

MongoDB + Express + Angular + Node.

**Server setup**

```bash
mkdir server && cd server
npm init -y && npm i express mongoose cors
node app.js
```

**server/app.js**

```js
const express = require("express");
const mongoose = require("mongoose");
const cors = require("cors");

const app = express();
app.use(cors(), express.json());

mongoose.connect("mongodb://127.0.0.1:27017/taskdb")
  .then(() => console.log("MongoDB connected"));

const Task = mongoose.model("Task", {
  title: { type: String, required: true },
  description: String
});

app.get("/tasks", async (req, res) => res.json(await Task.find()));
app.post("/tasks", async (req, res) => res.status(201).json(await Task.create(req.body)));
app.delete("/tasks/:id", async (req, res) =>
  res.json(await Task.findByIdAndDelete(req.params.id)));

app.listen(3000, () => console.log("Server on port 3000"));
```

**Client setup**

```bash
npx @angular/cli@20 new client --defaults --skip-git
# replace src/main.ts, then npm start
```

**client/src/main.ts**

```ts
import { Component, inject } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { HttpClient, provideHttpClient } from '@angular/common/http';
import { bootstrapApplication } from '@angular/platform-browser';

const API = 'http://localhost:3000/tasks';

@Component({
  selector: 'app-root',
  imports: [FormsModule],
  template: `
    <h2>Task Manager</h2>
    <input [(ngModel)]="form.title" placeholder="Title">
    <input [(ngModel)]="form.description" placeholder="Description">
    <button (click)="add()">Add Task</button>
    <ul>
      @for (t of tasks; track t._id) {
        <li>
          <b>{{ t.title }}</b> - {{ t.description }}
          <button (click)="remove(t._id)">Delete</button>
        </li>
      } @empty { <li>No tasks yet!</li> }
    </ul>
  `
})
class App {
  http = inject(HttpClient);
  tasks: any[] = [];
  form: any = {};

  constructor() { this.http.get<any[]>(API).subscribe(data => this.tasks = data); }

  add() {
    if (!this.form.title) return;
    this.http.post(API, this.form).subscribe(task => this.tasks.push(task));
    this.form = {};
  }

  remove(id: string) {
    this.http.delete(`${API}/${id}`)
      .subscribe(() => this.tasks = this.tasks.filter(t => t._id !== id));
  }
}

bootstrapApplication(App, { providers: [provideHttpClient()] });
```

---

## 12 Online Book Store (MERN)

MongoDB + Express + React + Node.

**Server setup**

```bash
mkdir server && cd server
npm init -y && npm i express mongoose cors
node app.js
```

**server/app.js**

```js
const express = require("express");
const mongoose = require("mongoose");
const cors = require("cors");

const app = express();
app.use(cors(), express.json());

mongoose.connect("mongodb://127.0.0.1:27017/bookstore")
  .then(() => console.log("MongoDB connected"));

const Book = mongoose.model("Book", {
  title: { type: String, required: true },
  author: { type: String, required: true },
  price: { type: Number, required: true }
});

app.get("/books", async (req, res) => res.json(await Book.find()));
app.post("/books", async (req, res) => res.status(201).json(await Book.create(req.body)));
app.delete("/books/:id", async (req, res) =>
  res.json(await Book.findByIdAndDelete(req.params.id)));

app.listen(3000, () => console.log("Server on port 3000"));
```

**Client setup**

```bash
npm create vite@latest client -- --template react
cd client && npm install
# replace src/App.jsx, empty src/index.css, npm run dev
```

**client/src/App.jsx**

```jsx
import { useEffect, useState } from 'react';

const API = 'http://localhost:3000/books';

export default function App() {
  const [books, setBooks] = useState([]);

  useEffect(() => {
    fetch(API).then(res => res.json()).then(setBooks);
  }, []);

  const add = async e => {
    e.preventDefault();
    const res = await fetch(API, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(Object.fromEntries(new FormData(e.target)))
    });
    setBooks([...books, await res.json()]);
    e.target.reset();
  };

  const remove = async id => {
    await fetch(`${API}/${id}`, { method: 'DELETE' });
    setBooks(books.filter(b => b._id !== id));
  };

  return (
    <>
      <h2>Book Store</h2>
      <form onSubmit={add}>
        <input name="title" placeholder="Title" required />
        <input name="author" placeholder="Author" required />
        <input name="price" type="number" placeholder="Price" required />
        <button>Add Book</button>
      </form>
      <ul>
        {books.map(b => (
          <li key={b._id}>
            {b.title} by {b.author} - ₹{b.price}{' '}
            <button onClick={() => remove(b._id)}>Delete</button>
          </li>
        ))}
      </ul>
    </>
  );
}
```
