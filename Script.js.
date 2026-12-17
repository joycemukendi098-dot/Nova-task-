
const taskForm = document.getElementById("taskForm");
const taskInput = document.getElementById("taskInput");
const taskList = document.getElementById("taskList");

let tasks = JSON.parse(localStorage.getItem("novaTasks")) || [];

function saveTasks() {
  localStorage.setItem("novaTasks", JSON.stringify(tasks));
}

function updateStats() {
  document.getElementById("totalTasks").textContent = tasks.length;

  document.getElementById("completedTasks").textContent =
    tasks.filter(task => task.completed).length;

  document.getElementById("activeTasks").textContent =
    tasks.filter(task => !task.completed).length;
}

function renderTasks() {
  taskList.innerHTML = "";

  if (tasks.length === 0) {
    taskList.innerHTML = `
      <div class="empty-state">
        <span>✦</span>
        <h3>Your space is ready.</h3>
        <p>Add your first task and start being productive.</p>
      </div>
    `;
  }

  tasks.forEach(task => {
    const item = document.createElement("div");
    item.className = "stat-card task-item";

    item.innerHTML = `
      <div class="task-content">
        <span class="task-name"></span>
        <div class="task-actions">
          <button class="complete-btn">
            ${task.completed ? "Undo" : "Complete"}
          </button>
          <button class="delete-btn">Delete</button>
        </div>
      </div>
    `;

    const name = item.querySelector(".task-name");
    name.textContent = task.title;

    if (task.completed) {
      name.style.textDecoration = "line-through";
      name.style.opacity = "0.5";
    }

    item.querySelector(".complete-btn").addEventListener("click", () => {
      task.completed = !task.completed;
      saveTasks();
      renderTasks();
    });

    item.querySelector(".delete-btn").addEventListener("click", () => {
      tasks = tasks.filter(t => t.id !== task.id);
      saveTasks();
      renderTasks();
    });

    taskList.appendChild(item);
  });

  updateStats();
}

taskForm.addEventListener("submit", event => {
  event.preventDefault();

  const title = taskInput.value.trim();

  if (!title) return;

  tasks.push({
    id: Date.now(),
    title: title,
    completed: false
  });

  taskInput.value = "";
  saveTasks();
  renderTasks();
});

document.getElementById("addTaskBtn").addEventListener("click", () => {
  taskInput.focus();
});

renderTasks();
