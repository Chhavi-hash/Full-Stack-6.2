const express = require('express');
const jwt = require('jsonwebtoken');
const bodyParser = require('body-parser');

const app = express();
app.use(bodyParser.json());

// Secret key for signing JWTs (in production, use environment variable)
const JWT_SECRET = 'supersecretkey';

// Hardcoded user (for demo)
const user = {
  username: 'user123',
  password: 'pass123',
};

// Dummy account data
let account = {
  balance: 1000,
};

// Middleware to verify JWT
function verifyToken(req, res, next) {
  const authHeader = req.headers['authorization'];

  if (!authHeader) {
    return res.status(401).json({ message: 'Authorization header missing' });
  }

  const token = authHeader.split(' ')[1];
  if (!token) {
    return res.status(401).json({ message: 'Token missing' });
  }

  jwt.verify(token, JWT_SECRET, (err, decoded) => {
    if (err) {
      return res.status(403).json({ message: 'Invalid or expired token' });
    }

    req.user = decoded;
    next();
  });
}

// Login route — generate token
app.post('/login', (req, res) => {
  const { username, password } = req.body;

  if (username === user.username && password === user.password) {
    // Generate token
    const token = jwt.sign({ username }, JWT_SECRET, { expiresIn: '1h' });
    return res.json({ message: 'Login successful', token });
  }

  return res.status(401).json({ message: 'Invalid username or password' });
});

// Protected routes
app.get('/balance', verifyToken, (req, res) => {
  res.json({ balance: account.balance });
});

app.post('/deposit', verifyToken, (req, res) => {
  const { amount } = req.body;

  if (!amount || amount <= 0) {
    return res.status(400).json({ message: 'Invalid deposit amount' });
  }

  account.balance += amount;
  res.json({ message: `Deposited ₹${amount}`, newBalance: account.balance });
});

app.post('/withdraw', verifyToken, (req, res) => {
  const { amount } = req.body;

  if (!amount || amount <= 0) {
    return res.status(400).json({ message: 'Invalid withdrawal amount' });
  }

  if (amount > account.balance) {
    return res.status(400).json({ message: 'Insufficient balance' });
  }

  account.balance -= amount;
  res.json({ message: `Withdrawn ₹${amount}`, newBalance: account.balance });
});

// Start server
app.listen(3000, () => {
  console.log('✅ Banking API running on http://localhost:3000');
});
