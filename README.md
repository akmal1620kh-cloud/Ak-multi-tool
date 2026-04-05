<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>OmniTool Multi-App</title>
    <style>
        :root {
            --primary: #2563eb;
            --bg: #f8fafc;
            --card: #ffffff;
            --text: #1e293b;
        }

        * { box-sizing: border-box; font-family: 'Segoe UI', sans-serif; }
        body { background: var(--bg); color: var(--text); margin: 0; padding: 20px; }
        
        .container { max-width: 800px; margin: 0 auto; }
        .nav-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-bottom: 20px; }
        
        button.nav-btn { 
            padding: 15px 5px; border: none; border-radius: 8px; 
            background: var(--card); cursor: pointer; font-weight: bold;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1); transition: 0.2s;
        }
        button.nav-btn.active { background: var(--primary); color: white; }

        .tool-card { 
            background: var(--card); padding: 20px; border-radius: 12px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05); display: none;
        }
        .tool-card.active { display: block; }

        /* Calculator Styles */
        .calc-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; }
        #calc-display { 
            grid-column: span 4; padding: 20px; text-align: right; 
            font-size: 1.5rem; background: #eee; border-radius: 5px; margin-bottom: 10px;
        }

        /* Common inputs */
        input, textarea { width: 100%; padding: 10px; margin: 10px 0; border: 1px solid #ddd; border-radius: 5px; }
        .btn-action { background: var(--primary); color: white; border: none; padding: 10px 20px; border-radius: 5px; cursor: pointer; }

        /* List Items */
        .list-item { display: flex; justify-content: space-between; padding: 10px; border-bottom: 1px solid #eee; }
    </style>
</head>
<body>

<div class="container">
    <h2 style="text-align:center">OmniTool Hub</h2>
    
    <div class="nav-grid">
        <button class="nav-btn active" onclick="showTool('calc')">Calc</button>
        <button class="nav-btn" onclick="showTool('stopwatch')">Timer</button>
        <button class="nav-btn" onclick="showTool('tasks')">Tasks</button>
        <button class="nav-btn" onclick="showTool('notes')">Notes</button>
        <button class="nav-btn" onclick="showTool('word')">Finder</button>
        <button class="nav-btn" onclick="showTool('about')">Info</button>
    </div>

    <div id="calc" class="tool-card active">
        <div id="calc-display">0</div>
        <div class="calc-grid">
            <button class="nav-btn" onclick="clearCalc()">C</button>
            <button class="nav-btn" onclick="press('/')">/</button>
            <button class="nav-btn" onclick="press('*')">×</button>
            <button class="nav-btn" onclick="press('-')">-</button>
            <button class="nav-btn" onclick="press('7')">7</button>
            <button class="nav-btn" onclick="press('8')">8</button>
            <button class="nav-btn" onclick="press('9')">9</button>
            <button class="nav-btn" onclick="press('+')">+</button>
            <button class="nav-btn" onclick="press('4')">4</button>
            <button class="nav-btn" onclick="press('5')">5</button>
            <button class="nav-btn" onclick="press('6')">6</button>
            <button class="nav-btn" onclick="calculate()">=</button>
            <button class="nav-btn" onclick="press('1')">1</button>
            <button class="nav-btn" onclick="press('2')">2</button>
            <button class="nav-btn" onclick="press('3')">3</button>
            <button class="nav-btn" onclick="press('0')">0</button>
        </div>
    </div>

    <div id="stopwatch" class="tool-card">
        <h3>Stopwatch</h3>
        <h1 id="sw-display" style="text-align:center; font-family: monospace;">00:00:00</h1>
        <div style="display:flex; gap:10px; justify-content:center">
            <button class="btn-action" onclick="startSW()">Start</button>
            <button class="btn-action" style="background:orange" onclick="stopSW()">Stop</button>
            <button class="btn-action" style="background:red" onclick="resetSW()">Reset</button>
        </div>
    </div>

    <div id="tasks" class="tool-card">
        <h3>Advanced Task Pad</h3>
        <input type="text" id="task-input" placeholder="New Task Name...">
        <select id="task-priority">
            <option value="Low">Low</option>
            <option value="High">High Priority</option>
        </select>
        <button class="btn-action" onclick="addTask()">Add Task</button>
        <div id="task-list"></div>
    </div>

    <div id="notes" class="tool-card">
        <h3>Quick Notepad</h3>
        <textarea id="note-area" rows="10" placeholder="Type notes here... autosaves to browser memory"></textarea>
        <p><small id="save-status">Saved!</small></p>
    </div>

    <div id="word" class="tool-card">
        <h3>Word Tool</h3>
        <textarea id="word-text" rows="5" oninput="analyzeText()" placeholder="Paste text here..."></textarea>
        <div style="display:flex; gap:10px">
            <div>Words: <b id="word-count">0</b></div>
            <div>Chars: <b id="char-count">0</b></div>
        </div>
        <hr>
        <input type="text" id="find-input" placeholder="Find word...">
        <input type="text" id="replace-input" placeholder="Replace with...">
        <button class="btn-action" onclick="replaceText()">Replace All</button>
    </div>

    <div id="about" class="tool-card">
        <h3>About This App</h3>
        <p>A 6-in-1 tool developed for efficiency.</p>
        <p>All data is stored locally on your device.</p>
    </div>
</div>

<script>
    // NAVIGATION LOGIC
    function showTool(toolId) {
        document.querySelectorAll('.tool-card').forEach(card => card.classList.remove('active'));
        document.querySelectorAll('.nav-btn').forEach(btn => btn.classList.remove('active'));
        document.getElementById(toolId).classList.add('active');
        event.target.classList.add('active');
    }

    // 1. CALCULATOR LOGIC
    let calcVal = "";
    function press(num) { calcVal += num; document.getElementById('calc-display').innerText = calcVal; }
    function clearCalc() { calcVal = ""; document.getElementById('calc-display').innerText = "0"; }
    function calculate() { 
        try { calcVal = eval(calcVal).toString(); document.getElementById('calc-display').innerText = calcVal; }
        catch { document.getElementById('calc-display').innerText = "Error"; calcVal = ""; }
    }

    // 2. STOPWATCH LOGIC
    let swTimer;
    let seconds = 0;
    function startSW() {
        if(swTimer) return;
        swTimer = setInterval(() => {
            seconds++;
            let hrs = Math.floor(seconds / 3600);
            let mins = Math.floor((seconds % 3600) / 60);
            let secs = seconds % 60;
            document.getElementById('sw-display').innerText = 
                `${hrs.toString().padStart(2,'0')}:${mins.toString().padStart(2,'0')}:${secs.toString().padStart(2,'0')}`;
        }, 1000);
    }
    function stopSW() { clearInterval(swTimer); swTimer = null; }
    function resetSW() { stopSW(); seconds = 0; document.getElementById('sw-display').innerText = "00:00:00"; }

    // 3. TASK PAD LOGIC
    function addTask() {
        const input = document.getElementById('task-input');
        const prio = document.getElementById('task-priority').value;
        if(!input.value) return;
        const div = document.createElement('div');
        div.className = 'list-item';
        div.innerHTML = `<span>[${prio}] ${input.value}</span> <button onclick="this.parentElement.remove()">Done</button>`;
        document.getElementById('task-list').appendChild(div);
        input.value = "";
    }

    // 4. NOTEPAD LOGIC (Auto-save)
    const noteArea = document.getElementById('note-area');
    noteArea.value = localStorage.getItem('user_note') || "";
    noteArea.addEventListener('input', () => {
        localStorage.setItem('user_note', noteArea.value);
        document.getElementById('save-status').innerText = "Saving...";
        setTimeout(() => document.getElementById('save-status').innerText = "Saved!", 500);
    });

    // 5. WORD FINDER LOGIC
    function analyzeText() {
        const text = document.getElementById('word-text').value.trim();
        document.getElementById('word-count').innerText = text ? text.split(/\s+/).length : 0;
        document.getElementById('char-count').innerText = text.length;
    }
    function replaceText() {
        const find = document.getElementById('find-input').value;
        const replace = document.getElementById('replace-input').value;
        const area = document.getElementById('word-text');
        area.value = area.value.split(find).join(replace);
        analyzeText();
    }
</script>

</body>
</html>
