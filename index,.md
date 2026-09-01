<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>タスク管理アプリ</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      max-width: 500px;
      margin: 40px auto;
      padding: 0 20px;
      background-color: #f4f4f9;
    }
    h1 {
      text-align: center;
      color: #333;
    }
    .input-container {
      display: flex;
      gap: 10px;
      margin-bottom: 20px;
    }
    input[type="text"] {
      flex: 1;
      padding: 10px;
      font-size: 16px;
      border: 1px solid #ccc;
      border-radius: 4px;
    }
    button {
      padding: 10px 15px;
      font-size: 16px;
      background-color: #007bff;
      color: white;
      border: none;
      border-radius: 4px;
      cursor: pointer;
    }
    button:hover {
      background-color: #0056b3;
    }
    ul {
      list-style: none;
      padding: 0;
    }
    li {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: white;
      padding: 10px 15px;
      margin-bottom: 8px;
      border-radius: 4px;
      box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    }
    li.completed span {
      text-decoration: line-through;
      color: #888;
    }
    .delete-btn {
      background-color: #dc3545;
      padding: 5px 10px;
      font-size: 12px;
    }
    .delete-btn:hover {
      background-color: #a71d2a;
    }
    .task-content {
      display: flex;
      align-items: center;
      gap: 10px;
      cursor: pointer;
    }
  </style>
</head>
<body>

  <h1>タスク管理</h1>

  <div class="input-container">
    <input type="text" id="taskInput" placeholder="新しいタスクを入力...">
    <button id="addBtn">追加</button>
  </div>

  <ul id="taskList"></ul>

  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-app.js";
    import { 
      getFirestore, 
      collection, 
      addDoc, 
      onSnapshot, 
      doc, 
      updateDoc, 
      deleteDoc, 
      query, 
      orderBy, 
      serverTimestamp 
    } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-firestore.js";

    // ご提供いただいたFirebase設定
    const firebaseConfig = {
      apiKey: "AIzaSyB8bORYT4NJ3oJAFI99TnpTlMXl0HT-J-8",
      authDomain: "task-12f8e.firebaseapp.com",
      projectId: "task-12f8e",
      storageBucket: "task-12f8e.firebasestorage.app",
      messagingSenderId: "434942940187",
      appId: "1:434942940187:web:d0a62464c159f2212e94be"
    };

    // Firebaseの初期化
    const app = initializeApp(firebaseConfig);
    const db = getFirestore(app);
    const tasksCollection = collection(db, "tasks");

    // UI要素の取得
    const taskInput = document.getElementById("taskInput");
    const addBtn = document.getElementById("addBtn");
    const taskList = document.getElementById("taskList");

    // 1. タスクの追加機能
    async function addTask() {
      const text = taskInput.value.trim();
      if (!text) return;

      try {
        await addDoc(tasksCollection, {
          title: text,
          completed: false,
          createdAt: serverTimestamp()
        });
        taskInput.value = "";
      } catch (error) {
        console.error("タスク追加エラー:", error);
      }
    }

    addBtn.addEventListener("click", addTask);
    taskInput.addEventListener("keypress", (e) => {
      if (e.key === "Enter") addTask();
    });

    // 2. データのリアルタイム取得と表示
    const q = query(tasksCollection, orderBy("createdAt", "desc"));
    onSnapshot(q, (snapshot) => {
      taskList.innerHTML = "";
      snapshot.forEach((docSnapshot) => {
        const data = docSnapshot.data();
        const id = docSnapshot.id;

        const li = document.createElement("li");
        if (data.completed) li.classList.add("completed");

        const contentDiv = document.createElement("div");
        contentDiv.className = "task-content";

        const checkbox = document.createElement("input");
        checkbox.type = "checkbox";
        checkbox.checked = data.completed;
        checkbox.addEventListener("change", () => toggleStatus(id, data.completed));

        const span = document.createElement("span");
        span.textContent = data.title;

        contentDiv.appendChild(checkbox);
        contentDiv.appendChild(span);

        const deleteBtn = document.createElement("button");
        deleteBtn.textContent = "削除";
        deleteBtn.className = "delete-btn";
        deleteBtn.addEventListener("click", () => deleteTask(id));

        li.appendChild(contentDiv);
        li.appendChild(deleteBtn);
        taskList.appendChild(li);
      });
    });

    // 3. 完了状態のトグル更新
    async function toggleStatus(id, currentStatus) {
      const taskRef = doc(db, "tasks", id);
      await updateDoc(taskRef, {
        completed: !currentStatus
      });
    }

    // 4. タスクの削除
    async function deleteTask(id) {
      const taskRef = doc(db, "tasks", id);
      await deleteDoc(taskRef);
    }
  </script>
</body>
</html>