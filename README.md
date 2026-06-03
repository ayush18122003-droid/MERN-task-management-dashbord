const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');

const app = express();
app.use(cors());
app.use(express.json());

const SECRET = 'jwt_secret_key_123';
mongoose.connect(process.env.MONGO_URI || 'mongodb://localhost:27017/task_dashboard')
  .then(() => console.log('MongoDB Connected'));

// Schemas & Models
const User = mongoose.model('User', new mongoose.Schema({
  email: { type: String, required: true, unique: true },
  password: { type: String, required: true }
}));

const Task = mongoose.model('Task', new mongoose.Schema({
  userId: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  title: { type: String, required: true },
  description: String,
  status: { type: String, enum: ['Todo', 'In Progress', 'Done'], default: 'Todo' }
}));

// Auth Middleware
const auth = (req, res, next) => {
  try {
    const token = req.headers.authorization?.split(' ')[1];
    req.user = jwt.verify(token, SECRET);
    next();
  } catch { res.status(401).json({ error: 'Auth failed' }); }
};

// API Routes
app.post('/api/auth/signup', async (req, res) => {
  try {
    const hashed = await bcrypt.hash(req.body.password, 10);
    const user = await new User({ email: req.body.email, password: hashed }).save();
    res.status(201).json({ token: jwt.sign({ id: user._id }, SECRET) });
  } catch { res.status(400).json({ error: 'User exists' }); }
});

app.post('/api/auth/login', async (req, res) => {
  const user = await User.findOne({ email: req.body.email });
  if (user && await bcrypt.compare(req.body.password, user.password)) {
    return res.json({ token: jwt.sign({ id: user._id }, SECRET) });
  }
  res.status(400).json({ error: 'Invalid credentials' });
});

app.get('/api/tasks', auth, async (req, res) => res.json(await Task.find({ userId: req.user.id })));
app.post('/api/tasks', auth, async (req, res) => res.status(201).json(await new Task({ ...req.body, userId: req.user.id }).save()));
app.put('/api/tasks/:id', auth, async (req, res) => res.json(await Task.findOneAndUpdate({ _id: req.params.id, userId: req.user.id }, req.body, { new: true })));
app.delete('/api/tasks/:id', auth, async (req, res) => { await Task.findOneAndDelete({ _id: req.params.id, userId: req.user.id }); res.json({ s: true }); });

// Unified UI Layout
app.get('/', (req, res) => res.send(`
<!DOCTYPE html><html><head><title>MERN App</title>
<script src="https://unpkg.com"></script>
<script src="https://unpkg.com"></script>
<script src="https://unpkg.com"></script>
<link href="https://jsdelivr.net" rel="stylesheet">
</head><body class="bg-gray-100 font-sans p-6"><div id="root"></div>
<script type="text/babel">
  function App() {
    const [token, setToken] = React.useState(localStorage.getItem('t') || '');
    const [tasks, setTasks] = React.useState([]);
    const [email, setEmail] = React.useState('');
    const [password, setPassword] = React.useState('');
    const [title, setTitle] = React.useState('');
    const [desc, setDesc] = React.useState('');
    const [isLogin, setIsLogin] = React.useState(true);

    React.useEffect(() => { if(token) fetchTasks(); }, [token]);

    const req = async (url, method, body) => {
      const res = await fetch(url, {
        method, headers: { 'Content-Type': 'application/json', 'Authorization': 'Bearer ' + token },
        body: body ? JSON.stringify(body) : null
      });
      return res.ok ? res.json() : null;
    };

    const fetchTasks = async () => { const d = await req('/api/tasks', 'GET'); if(d) setTasks(d); };
    
    const handleAuth = async (e) => {
      e.preventDefault();
      const d = await req('/api/auth/' + (isLogin ? 'login' : 'signup'), 'POST', { email, password });
      if(d?.token) { localStorage.setItem('t', d.token); setToken(d.token); } else alert('Failed');
    };

    const addTask = async (e) => {
      e.preventDefault(); if(!title.trim()) return;
      await req('/api/tasks', 'POST', { title, description: desc });
      setTitle(''); setDesc(''); fetchTasks();
    };

    const moveTask = async (id, cur) => {
      const next = cur === 'Todo' ? 'In Progress' : cur === 'In Progress' ? 'Done' : 'Todo';
      await req('/api/tasks/' + id, 'PUT', { status: next }); fetchTasks();
    };

    if (!token) return (
      <div class="max-w-md mx-auto mt-20 bg-white p-8 rounded shadow">
        <h2 class="text-xl font-bold mb-4">{isLogin ? 'Login' : 'Signup'}</h2>
        <form onSubmit={handleAuth} class="space-y-4">
          <input type="email" placeholder="Email" value={email} onChange={e=>setEmail(e.target.value)} class="w-full p-2 border rounded" required />
          <input type="password" placeholder="Password" value={password} onChange={e=>setPassword(e.target.value)} class="w-full p-2 border rounded" required />
          <button type="submit" class="w-full bg-blue-600 text-white py-2 rounded">{isLogin ? 'Login' : 'Sign Up'}</button>
        </form>
        <button onClick={()=>setIsLogin(!isLogin)} class="text-sm text-blue-600 mt-4 block mx-auto">{isLogin ? 'Need account? Register' : 'Have account? Login'}</button>
      </div>
    );

    return (
      <div class="max-w-6xl mx-auto">
        <div class="flex justify-between items-center mb-6 bg-white p-4 rounded shadow">
          <h1 class="text-2xl font-bold">Dashboard</h1>
          <button onClick={()=>{localStorage.clear(); setToken('');}} class="bg-red-500 text-white px-4 py-1.5 rounded">Logout</button>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-4 gap-6">
          <form onSubmit={addTask} class="bg-white p-4 rounded shadow space-y-3">
            <h3 class="font-bold text-lg">Add Task</h3>
            <input placeholder="Title" value={title} onChange={e=>setTitle(e.target.value)} class="w-full p-2 border rounded" required />
            <textarea placeholder="Description" value={desc} onChange={e=>setDesc(e.target.value)} class="w-full p-2 border rounded" rows="2"></textarea>
            <button class="w-full bg-black text-white py-2 rounded">Create</button>
          </form>
          <div class="md:col-span-3 grid grid-cols-1 md:grid-cols-3 gap-4">
            {['Todo', 'In Progress', 'Done'].map(col => (
              <div key={col} class="bg-gray-200/50 p-4 rounded min-h-[400px]">
                <h4 class="font-bold text-gray-700 mb-4">{col} ({tasks.filter(t=>t.status===col).length})</h4>
                <div class="space-y-3">
                  {tasks.filter(t=>t.status===col).map(t => (
                    <div key={t._id} class="bg-white p-3 rounded shadow flex flex-col justify-between">
                      <div>
                        <h5 class={"font-semibold text-sm " + (t.status==='Done'?'line-through text-gray-400':'')}>{t.title}</h5>
                        <p class="text-xs text-gray-500 mt-1 mb-3">{t.description || 'No description'}</p>
                      </div>
                      <div class="flex justify-between items-center pt-2 border-t">
                        <button onClick={()=>moveTask(t._id, t.status)} class="text-xs text-blue-600 hover:underline">Advance →</button>
                        <button onClick={async()=>{await req('/api/tasks/'+t._id, 'DELETE'); fetchTasks();}} class="text-xs text-red-500">Delete</button>
                      </div>
                    </div>
                  ))}
                </div>
              </div>
            ))}
          </div>
        </div>
      </div>
    );
  }
  ReactDOM.createRoot(document.getElementById('root')).render(<App />);
</script></body></html>
  `);
});
