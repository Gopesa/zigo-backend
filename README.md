package.jason

{
  "name": "zigo-backend",
  "version": "1.0.0",
  "main": "src/index.js",
  "scripts": {
    "start": "node src/index.js",
    "dev": "nodemon src/index.js",
    "prisma:generate": "prisma generate",
    "prisma:migrate": "prisma migrate dev",
    "seed": "node prisma/seed.js"
  },
  "dependencies": {
    "@prisma/client": "^5.7.0",
    "axios": "^1.6.2",
    "bcryptjs": "^2.4.3",
    "cors": "^2.8.5",
    "dotenv": "^16.3.1",
    "express": "^4.18.2",
    "express-rate-limit": "^7.1.5",
    "express-validator": "^7.0.1",
    "helmet": "^7.1.0",
    "jsonwebtoken": "^9.0.2",
    "morgan": "^1.10.0",
    "multer": "^1.4.5-lts.1",
    "socket.io": "^4.6.2",
    "twilio": "^4.19.3",
    "uuid": "^9.0.0",
    "winston": "^3.11.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.2",
    "prisma": "^5.7.0"
  }
}
render.yaml
services:
  - type: web
    name: zigo-api
    runtime: node
    plan: free
    buildCommand: npm install && npx prisma generate
    startCommand: npx prisma migrate deploy && node src/index.js
    healthCheckPath: /health
    envVars:
      - key: NODE_ENV
        value: production
      - key: PORT
        value: 10000
      - key: DATABASE_URL
        fromDatabase:
          name: zigo-db
          property: connectionString

databases:
  - name: zigo-db
    databaseName: zigo_production
    user: zigo
    plan: free
 src
 require('dotenv').config();
const express = require('express');
const http = require('http');
const { Server } = require('socket.io');
const cors = require('cors');
const helmet = require('helmet');
const morgan = require('morgan');
const rateLimit = require('express-rate-limit');

const app = express();
const server = http.createServer(app);

const io = new Server(server, {
  cors: { origin: process.env.ALLOWED_ORIGINS?.split(',') || '*' }
});
app.set('io', io);

app.use(helmet());
app.use(cors({ origin: process.env.ALLOWED_ORIGINS?.split(',') || '*', credentials: true }));
app.use(express.json({ limit: '10mb' }));
app.use(morgan('combined'));
app.use(rateLimit({ windowMs: 15 * 60 * 1000, max: 100 }));
app.use('/uploads', express.static('uploads'));

// Routes
const API = '/api/v1';
app.use(`${API}/auth`,          require('./routes/auth'));
app.use(`${API}/users`,         require('./routes/users'));
app.use(`${API}/drivers`,       require('./routes/drivers'));
app.use(`${API}/trucks`,        require('./routes/trucks'));
app.use(`${API}/shipments`,     require('./routes/shipments'));
app.use(`${API}/payments`,      require('./routes/payments'));
app.use(`${API}/tracking`,      require('./routes/tracking'));
app.use(`${API}/ratings`,       require('./routes/ratings'));
app.use(`${API}/disputes`,      require('./routes/disputes'));
app.use(`${API}/admin`,         require('./routes/admin'));
app.use(`${API}/notifications`, require('./routes/notifications'));
app.use(`${API}/wallet`,        require('./routes/wallet'));

app.get('/health', (req, res) => res.json({
  status: 'OK', service: 'ZIGO Backend API',
  version: '1.0.0', timestamp: new Date().toISOString()
}));

app.use('*', (req, res) => res.status(404).json({ error: 'Route not found' }));

app.use((err, req, res, next) => {
  console.error(err.message);
  res.status(err.status || 500).json({ error: err.message || 'Internal server error' });
});

const PORT = process.env.PORT || 5000;
server.listen(PORT, () => console.log(`🚛 ZIGO API running on port ${PORT}`));

 prisma