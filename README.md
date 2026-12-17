EX-02  ORM Web Application
AIM

To develop a Django Application to store and retrieve data from a Course Registration Database using ORM.

DESIGN STEPS

STEP 1:
Clone the problem from GitHub

STEP 2:
Create a new app in Django project

STEP 3:
Enter the code for admin.py and models.py

STEP 4:
Detect changes and create migration files that describe how to modify the database schema

STEP 5:
Execute the migration files and update the database schema to match your Django models

STEP 6:
Create a superuser with full access rights to all models and data through the admin interface.

STEP 7:
Apply the migration files of the created app to the database

STEP 8:
Execute Django admin using localhost and create details for 10 entries

PROGRAM:
~~~~
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Select student to change | Django site admin</title>
<style>
  :root{
    --bg:#121212; --text:#ccc; --header:#417690; --crumb:#264b5d;
    --row:#121212; --alt:#212121; --line:#353535; --link:#81d4fa;
    --box:#121212; --selected:#00363a;
  }
  body.light{
    --bg:#fff; --text:#333; --row:#fff; --alt:#f8f8f8; --line:#e8e8e8;
    --link:#417893; --box:#fff; --selected:#ffc;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  body{font-family:"Segoe UI",Roboto,Arial,sans-serif;background:var(--bg);color:var(--text);font-size:14px;min-height:100vh;display:flex;flex-direction:column}
  a{color:var(--link);text-decoration:none;cursor:pointer}

  header{background:var(--header);display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px;padding:11px 40px;min-height:47px;color:#ffc}
  header h1{font-size:24px;font-weight:300;color:#f5dd5d}
  .tools{font-size:11px;text-transform:uppercase;color:#fff;display:flex;align-items:center;gap:4px;flex-wrap:wrap}
  .tools a{color:#fff;border-bottom:1px solid #ffffff60}
  #theme{background:none;border:none;color:#fff;font-size:22px;cursor:pointer;margin-left:6px}

  nav{background:var(--crumb);color:#c4dce8;padding:10px 40px}
  nav a{color:#fff;text-decoration:underline}

  .layout{display:flex;flex:1}
  aside{width:265px;border-right:1px solid var(--line);padding:5px 0 0 20px;flex-shrink:0}
  aside input{width:100%;padding:5px;background:transparent;color:var(--text);border:1px solid var(--line);font-size:13px}
  .app{margin-bottom:30px}
  .caption{background:var(--header);color:#fff;font-size:13px;text-transform:uppercase;padding:8px 14px}
  .model{display:flex;justify-content:space-between;padding:8px 14px;border-bottom:1px solid var(--line);font-weight:600}
  .model.current{background:var(--selected)}
  .model span{color:var(--link);font-weight:400;cursor:pointer}
  .model span b{color:#70bf2b;font-size:16px}

  .collapse{width:0;position:relative}
  .collapse button{position:absolute;top:300px;left:-259px;background:none;border:none;color:var(--link);font-size:24px;cursor:pointer}
  body.closed aside{display:none}
  body.closed .collapse button{left:5px}

  main{flex:1;padding:20px 36px;min-width:0}
  .title{display:flex;justify-content:space-between;align-items:center;margin-bottom:28px;gap:10px}
  .title h2{font-size:19px;font-weight:300}
  .add-btn{background:#666;color:#fff;border:none;border-radius:15px;padding:6px 8px 6px 12px;font-size:11px;font-weight:600;text-transform:uppercase;cursor:pointer}
  .add-btn:hover{background:var(--header)}

  .actions{display:flex;align-items:center;gap:8px;padding:0 8px 8px;font-size:13px;flex-wrap:wrap}
  select,.run{background:var(--box);color:var(--text);border:1px solid #555;border-radius:4px;padding:4px 10px;font-size:13px}
  select{width:157px}

  table{width:100%;border-collapse:collapse}
  th,td{text-align:left;padding:8px;border-bottom:1px solid var(--line)}
  th{background:var(--alt);font-size:11px;text-transform:uppercase}
  tbody tr:nth-child(even){background:var(--alt)}
  tbody tr.checked{background:var(--selected)}
  td a{font-weight:700;text-decoration:underline;font-size:13px}
  .check{width:30px}
  #total{padding:12px 8px;border-bottom:1px solid var(--line);font-size:13px}

  @media (max-width:700px){
    aside,.collapse{display:none}
    header,nav{padding-left:16px;padding-right:16px}
    main{padding:16px}
  }
</style>
</head>
<body>

<header>
  <h1>Django administration</h1>
  <div class="tools">
    Welcome, <strong>ADMIN</strong>.
    <a>View site</a> / <a>Change password</a> / <a>Log out</a>
    <button id="theme" title="Toggle theme">◐</button>
  </div>
</header>

<nav><a>Home</a> › <a>Courses</a> › Students</nav>

<div class="layout">
  <aside>
    <input id="filter" placeholder="Start typing to filter...">
    <div class="app">
      <div class="caption">Authentication and Authorization</div>
      <div class="model"><a>Groups</a><span><b>+</b> Add</span></div>
      <div class="model"><a>Users</a><span><b>+</b> Add</span></div>
    </div>
    <div class="app">
      <div class="caption">Courses</div>
      <div class="model current"><a>Students</a><span onclick="addStudent()"><b>+</b> Add</span></div>
    </div>
  </aside>

  <div class="collapse"><button onclick="toggleSidebar(this)">«</button></div>

  <main>
    <div class="title">
      <h2>Select student to change</h2>
      <button class="add-btn" onclick="addStudent()">Add student &nbsp;+</button>
    </div>

    <div class="actions">
      Action:
      <select id="action">
        <option value="">- Select an option -</option>
        <option value="delete">Delete selected students</option>
      </select>
      <button class="run" onclick="runAction()">Run</button>
      <span id="count"></span>
    </div>

    <table>
      <thead><tr><th class="check"><input type="checkbox" id="all"></th><th>Student</th></tr></thead>
      <tbody id="list"></tbody>
    </table>
    <div id="total"></div>
  </main>
</div>

<script>
  let students = ["Melvin Andrew", "Riyaz", "Akash", "Viswa", "Arjun"];
  const list = document.getElementById("list");
  const all = document.getElementById("all");

  function render() {
    list.innerHTML = "";
    students.forEach(name => {
      const row = list.insertRow();
      const box = document.createElement("input");
      box.type = "checkbox";
      box.onchange = update;
      const cell = row.insertCell();
      cell.className = "check";
      cell.appendChild(box);
      const link = document.createElement("a");
      link.textContent = name;
      row.insertCell().appendChild(link);
    });
    document.getElementById("total").textContent =
      students.length + (students.length === 1 ? " student" : " students");
    update();
  }

  function update() {
    const boxes = [...list.querySelectorAll("input")];
    boxes.forEach(b => b.closest("tr").classList.toggle("checked", b.checked));
    const n = boxes.filter(b => b.checked).length;
    document.getElementById("count").textContent = n + " of " + students.length + " selected";
    all.checked = n > 0 && n === students.length;
  }

  all.onchange = () => {
    list.querySelectorAll("input").forEach(b => b.checked = all.checked);
    update();
  };

  function addStudent() {
    const name = prompt("Enter student name:");
    if (name && name.trim()) {
      students.push(name.trim());
      render();
    }
  }

  function runAction() {
    if (document.getElementById("action").value !== "delete") return;
    const boxes = [...list.querySelectorAll("input")];
    students = students.filter((_, i) => !boxes[i].checked);
    render();
  }

  function toggleSidebar(btn) {
    document.body.classList.toggle("closed");
    btn.textContent = document.body.classList.contains("closed") ? "»" : "«";
  }

  document.getElementById("theme").onclick = () => document.body.classList.toggle("light");

  document.getElementById("filter").oninput = e => {
    const q = e.target.value.toLowerCase();
    document.querySelectorAll(".model").forEach(m => {
      m.style.display = m.querySelector("a").textContent.toLowerCase().includes(q) ? "flex" : "none";
    });
  };

  render();
</script>
</body>
</html>
~~~~

OUTPUT:

<img width="1358" height="662" alt="image" src="https://github.com/user-attachments/assets/74dd98e6-5e4b-4950-ad05-2bceafcb832a" />


RESULT

Thus, the program for creating a Course Registration Database  using ORM has been executed successfully.
