# Point of Sale (POS) System

A full-stack Point of Sale system built with **Angular frontend**, **.NET backend**, and **PostgreSQL database**.

---

## 🏗️ System Architecture

- **Frontend:** Angular 20+ (Port 4200)  
- **Backend:** .NET 8 Web API (Port 5000)  
- **Database:** PostgreSQL 16 (Port 5432)  
- **Admin:** pgAdmin 4 (Port 5050)  

---

## 📋 Prerequisites

Before running this application, ensure you have the following installed:

- Docker (version 20.10+)
- Docker Compose
- Git

---

## 🚀 Quick Start

### Method 1: Using Docker Compose (Recommended)

1. unzip the project directory.
2. Start all services:

```bash
docker-compose up --build
```

3. Access the applications:

- Frontend: [http://localhost:4200/pos](http://localhost:4200/pos)  
- Backend API: [http://localhost:5000](http://localhost:5000)  
- pgAdmin: [http://localhost:5050](http://localhost:5050)  
- PostgreSQL: localhost:5432  

### Method 2: Run in Detached Mode (Background)

```bash
docker-compose up -d --build
```

---

## 🔧 Services Overview

### 🖥️ Frontend (Angular)

- **Port:** 4200  
- **URL:** [http://localhost:4200/pos](http://localhost:4200/pos)  
- **Location:** `./POS.Frontend/`  

**Features:**

- Store management
- POS interface
- Responsive design
- Real-time updates

### ⚙️ Backend (.NET API)

- **Port:** 5000  
- **URL:** [http://localhost:5000](http://localhost:5000)  
- **Location:** Root directory  

**Features:**

- RESTful API
- Entity Framework Core
- Swagger documentation

### 🗄️ Database (PostgreSQL)

- **Port:** 5432  
- **Database:** POS-DB  
- **Username:** postgres  
- **Password:** postgres123  

**Features:**

- Persistent data storage
- Health monitoring

### 📊 Database Admin (pgAdmin)

- **Port:** 5050  
- **URL:** [http://localhost:5050](http://localhost:5050)  
- **Login:** admin@local.com / admin123  

**Features:**

- Web-based database management
- Query execution
- Database monitoring

---

## 🔌 API Endpoints

The backend API provides the following main endpoints:

- `GET /api/stores` - Get all stores  
- `GET /api/pos` - Get POS transactions  
- `POST /api/stores` - Create new store  
- `PUT /api/stores/{id}` - Update store  
- `DELETE /api/stores/{id}` - Delete store  

---

## 🛠️ Development

### Running Services Individually

Start only database:

```bash
docker-compose up postgres pgadmin
```

Start backend only:

```bash
docker-compose up backend
```

Start frontend only:

```bash
docker-compose up frontend
```

### Database Connection

**From application:**

```
Host=postgres;Database=POS-DB;Username=postgres;Password=postgres123
```

**From pgAdmin:**

- Host: postgres  
- Port: 5432  
- Database: POS-DB  
- Username: postgres  
- Password: postgres123  

---

## 📁 Project Structure

```
.
├── docker-compose.yml
├── Dockerfile
├── POS.Frontend/
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── package.json
│   └── src/
│    ├── app/
│    │     ├── environments/
│    │     ├── layout/
│    │     ├── pos/
│    │     ├── stores/
│    │     └── shared/
├── POS.API/
│    ├── Controllers/
│    ├── POS.API.csproj
│    ├── Middlewares/
│    └── Exceptions/
├── POS.Application/
│    ├── Common/
│    ├── DTOs/
│    ├── Interfaces/
│    ├── Mapping/
│    ├── Services/
│    ├── POS.Application.csproj
│    └── DependencyInjection.cs
├── POS.Domain/
│    ├── Common/
│    ├── POS.Domain.csproj
│    ├── Entities/
│    └── Interfaces/
├── POS.Infrastructure/
│    ├── Data/
│    ├── POS.Infrastructure.csproj
│    ├── Migrations/
│    ├── Repositories
│    └── DependencyInjection.cs
└── README.md
```

---

## 🔒 Environment Variables

**Backend Environment:**

```
ASPNETCORE_ENVIRONMENT=Development
ConnectionStrings__DefaultConnection=Host=postgres;Database=POS-DB;Username=postgres;Password=postgres123
```

**Database Environment:**

```
POSTGRES_DB=POS-DB
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres123
```

**pgAdmin Environment:**

```
PGADMIN_DEFAULT_EMAIL=admin@local.com
PGADMIN_DEFAULT_PASSWORD=admin123
```

---

## 🛑 Stopping the Application

Stop and remove containers:

```bash
docker-compose down
```

Stop and remove containers with volumes:

```bash
docker-compose down -v
```

---

## 🐛 Troubleshooting

**Common Issues**

- Port conflicts: Ensure ports 4200, 5000, 5432, and 5050 are available  
- Build failures: Run `docker-compose build --no-cache` to clear build cache  
- Database connection issues: Check if PostgreSQL container is healthy  
- Frontend not loading: Verify Angular build completed successfully  

**Logs and Monitoring**

View all logs:

```bash
docker-compose logs -f
```

View specific service logs:

```bash
docker-compose logs -f frontend
docker-compose logs -f backend
docker-compose logs -f postgres
```

Check container status:

```bash
docker-compose ps
```

---

## 📞 Support

- Check the troubleshooting section above  
- Verify all containers are running: `docker-compose ps`  
- Check service logs for errors  
- Ensure Docker has sufficient resources (CPU, memory)  

---

## 📄 License

This project is for **Test**.

Happy coding! 🎉

---

## 🔗 Quick Links

- Frontend Application: [http://localhost:4200/pos](http://localhost:4200/pos)  
- Backend API: [http://localhost:5000](http://localhost:5000)  
- pgAdmin: [http://localhost:5050](http://localhost:5050)  
- API Documentation: [http://localhost:5000/swagger](http://localhost:5000/swagger) 

