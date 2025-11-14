# AGENTS.md - Sistema Tributario Empresarial

## Project Overview

**Sistema Tributario Empresarial** is a comprehensive municipal tax and financial management system built with Spring Boot 3.5.5 and Java 21. The system provides complete functionality for managing taxpayers, declarations, payments, fines, rates, services, and municipal transactions.

## Technology Stack

### Backend
- **Framework**: Spring Boot 3.5.5
- **Java Version**: 21
- **Database**: MySQL 8.0+
- **ORM**: Spring Data JPA / Hibernate
- **Security**: Spring Security 6
- **Database Migration**: Flyway
- **AOP**: AspectJ for automated auditing
- **Validation**: Spring Boot Validation

### Frontend
- **Template Engine**: Thymeleaf
- **Security Integration**: Thymeleaf Extras Spring Security 6
- **Styling**: Custom CSS with theme system (light/dark mode)
- **JavaScript**: Vanilla JS for interactivity
- **Export Functionality**: Apache POI for Excel exports

### Build & Dependencies
- **Build Tool**: Gradle 8.x
- **Key Dependencies**:
  - Spring Boot Starter Web
  - Spring Boot Starter Data JPA
  - Spring Boot Starter Security
  - Spring Boot Starter AOP
  - Flyway Core & MySQL
  - Apache POI 5.2.5
  - Lombok
  - MySQL Connector 9.1.0

## Architecture

### Module Structure

The application follows a modular architecture with the following core modules:

#### 1. **Tributario (Tax Module)**
- **Contribuyentes (Taxpayers)**: Complete CRUD for taxpayer management with RIF/identification
- **Declaraciones (Tax Declarations)**: Declaration workflow with state management
- **Impuestos (Taxes)**: Tax type management and calculation
- **Comprobantes (Vouchers)**: Document and receipt management
- **Retenciones (Withholdings)**: Tax withholding control and tracking

#### 2. **Pagos (Payments Module)**
- Complete payment processing system
- Multiple payment methods (cash, transfer, card, check, mobile)
- Payment state management (pending, completed, cancelled, refunded)
- Integration with fines and rates
- REST API endpoints
- Detailed payment tracking with amounts, fees, and references

#### 3. **Multas (Fines Module)**
- Fine registration and management
- Fine types: traffic, construction, environmental, commercial, administrative
- State workflow: pending, notified, paid, cancelled, in_litigation
- Integration with payment system
- Fine amount calculation with discounts

#### 4. **Tasas (Municipal Rates Module)**
- Rate type management: property, commercial, garbage, cleaning, public lighting
- Billing period control: monthly, quarterly, semi-annual, annual
- State management: pending, paid, overdue, cancelled
- Integration with payment processing
- Rate calculation with base amount and surcharges

#### 5. **Servicios (Municipal Services Module)**
- Service type management: water, electricity, sewage, street repair, cleaning, garbage collection
- Service state workflow: requested, in_progress, completed, cancelled, on_hold
- Cost estimation and priority management
- Service scheduling and tracking
- Integration with municipal operations

#### 6. **Transacciones (Transactions Module)**
- Complete financial transaction tracking
- Transaction types: income, expense, transfer, refund, adjustment
- State management: pending, completed, cancelled, reversed
- Integration with all financial modules
- Detailed transaction logging with balances and references

#### 7. **Auditoría (Audit Module)**
- Automated event logging using AspectJ
- Authentication event tracking (login/logout)
- Complete audit trail with user actions
- IP address and timestamp recording
- Full-text details in JSON format
- Searchable audit logs by user, action, and date range

#### 8. **Personal (Personnel Module)**
- Employee management
- Department assignment
- Contact information tracking
- Status management (active/inactive)
- Integration with user system

#### 9. **Security & Access Control**
- **Usuarios (Users)**: User account management
- **Roles**: Role-based access control
- **Permisos (Permissions)**: Granular permission system
- Spring Security integration
- "Remember Me" functionality
- Password encryption

## Database Schema

### Migration History (33 Migrations)
The database uses Flyway for version control with 33 applied migrations:

**Key Migrations:**
- `sistema_tributario.sql`: Initial schema setup
- `V14`: Changed RUC to RIF (Venezuelan tax ID)
- `V16`: Added first and last name to taxpayers
- `V18-V19`: Audit logs table and permissions
- `V21`: Full name field in audit logs
- `V22-V24`: Payment system tables and permissions
- `V25-V28`: Fines system with payment integration
- `V29-V30`: Municipal rates tables and permissions
- `V31-V32`: Municipal services tables and permissions
- `V33`: Financial transactions table

### Entity Relationships
- Contribuyentes → Declaraciones, Comprobantes, Impuestos, Retenciones
- Pagos → Contribuyentes, Multas, Tasas
- Personal → Usuario
- Usuario → Rol → Permiso (many-to-many)
- Transacciones → Integration with all financial entities

## Key Features

### 1. **Complete CRUD Operations**
All modules implement full Create, Read, Update, Delete operations with:
- Input validation (frontend and backend)
- Error handling with custom exceptions
- DTOs for data transfer
- Repository pattern with custom queries

### 2. **REST API Endpoints**
All controllers expose REST endpoints:
- `/api/{module}` - Standard CRUD operations
- GET, POST, PUT, DELETE methods
- JSON response format
- Pagination and filtering support

### 3. **UI/UX Features**
- Professional SVG icons across all modules
- Light/Dark theme toggle with localStorage persistence
- Inverse theme for tax panel
- Responsive tables with search and filtering
- Modern modal dialogs
- Professional button styling with hover effects
- Form validation with instant feedback
- Export functionality (Excel/CSV/PDF)

### 4. **Security Features**
- Spring Security configuration
- Role-based access control (RBAC)
- Permission-level granularity
- CSRF protection
- Password encryption
- Session management
- "Remember Me" functionality
- Login/Logout audit logging

### 5. **Audit System**
- Aspect-oriented programming for automatic logging
- Authentication event listener
- Complete action tracking:
  - Entity: module being accessed
  - Action: operation performed (view, create, update, delete, login, logout)
  - User: authenticated user performing action
  - IP Address: request origin
  - Timestamp: exact time of action
  - Details: JSON with complete context
- Searchable audit interface

### 6. **Data Export**
- Export to Excel using Apache POI
- CSV export functionality
- PDF generation ready
- Customizable export templates

### 7. **State Management**
Comprehensive state workflows for:
- **Payments**: PENDIENTE → COMPLETADO → (CANCELADO/REEMBOLSADO)
- **Fines**: PENDIENTE → NOTIFICADA → PAGADA → (CANCELADA/EN_LITIGIO)
- **Rates**: PENDIENTE → PAGADA → (VENCIDA/CANCELADA)
- **Services**: SOLICITADO → EN_PROGRESO → COMPLETADO → (CANCELADO/EN_ESPERA)
- **Transactions**: PENDIENTE → COMPLETADO → (CANCELADO/REVERTIDO)

## Project Structure

```
src/main/
├── java/com/example/demo/
│   ├── auditoria/          # Audit module
│   │   ├── aspect/         # AspectJ aspects
│   │   ├── listener/       # Authentication events
│   │   ├── model/          # Audit entities
│   │   ├── repository/     # Data access
│   │   ├── service/        # Business logic
│   │   └── web/            # Controllers
│   ├── multas/             # Fines module
│   ├── pagos/              # Payments module
│   ├── personal/           # Personnel module
│   ├── security/           # Security configuration
│   ├── servicios/          # Municipal services
│   ├── tasas/              # Municipal rates
│   ├── transacciones/      # Transactions
│   ├── tributario/         # Tax module
│   ├── config/             # Application config
│   └── web/                # Auth & Dashboard
├── resources/
│   ├── db/migration/       # Flyway migrations
│   ├── static/             # CSS, JS, images
│   │   ├── css/            # Styling
│   │   └── js/             # Client scripts
│   ├── templates/          # Thymeleaf templates
│   └── application.properties
```

## Development Guidelines

### Code Standards
- Package structure by feature (modular monolith)
- DTOs for request/response separation
- Custom exceptions with proper handling
- Service layer for business logic
- Repository pattern with Spring Data JPA
- Controller for REST endpoints and view rendering

### Naming Conventions
- Controllers: `{Entity}Controller`
- Services: `{Entity}Service`
- Repositories: `{Entity}Repository`
- DTOs: `{Entity}Request`, `{Entity}Response`
- Exceptions: `{Entity}Exception`

### Database Conventions
- Flyway migrations: `V{number}__{description}.sql`
- Table names: lowercase with underscores
- Foreign keys: `{table}_id`
- Enums: stored as strings

## Configuration

### Application Properties
- Server Port: 8080
- Database: MySQL on localhost:3306
- Database Name: sistema_tributario
- JPA: Hibernate with DDL auto = none (Flyway manages schema)
- Flyway: Enabled with baseline-on-migrate
- Thymeleaf: Cache disabled for development
- Locale: Spanish (es)

### Database Setup
```sql
CREATE DATABASE sistema_tributario 
  CHARACTER SET utf8mb4 
  COLLATE utf8mb4_unicode_ci;
```

## Current State (October 2025)

### ✅ Production-Ready Modules
- Contribuyentes (Taxpayers)
- Declaraciones (Declarations)
- Impuestos (Taxes)
- Comprobantes (Vouchers)
- Retenciones (Withholdings)
- Pagos (Payments)
- Multas (Fines)
- Tasas (Municipal Rates)
- Servicios (Municipal Services)
- Transacciones (Transactions)
- Personal (Personnel)
- Roles & Permisos (Security)
- Auditoría (Audit System)

### 🎨 UI/UX Enhancements
- Professional SVG icon set
- Light/Dark theme system
- Inverse theme for specific panels
- Modern modal system
- Professional button library
- Responsive design
- Form validation feedback
- Export utilities

### 🔧 Technical Features
- 33 database migrations applied
- Complete REST API coverage
- Aspect-oriented auditing
- Spring Security integration
- Excel export capability
- Role-based permissions
- Session management
- Error handling framework

## Git History

### Last Commit
- **Commit**: b2f0bf1
- **Message**: "mi segunda parte"
- **Author**: loyoalfonso0-cloud
- **Date**: October 2, 2025
- **Changes**: Initial complete system implementation with all modules

## Future Roadmap

### Planned Enhancements
1. **Git Integration**: Version control workflows for document management
2. **Advanced Reporting**: Dashboard with real-time metrics and charts
3. **External API**: Public API for third-party integrations
4. **Electronic Invoicing**: Integration with tax authority systems
5. **Mobile App**: Responsive PWA or native mobile application
6. **Notification System**: Email and SMS notifications for events
7. **Payment Gateway**: Integration with payment processors
8. **Document Management**: File upload and storage for supporting documents

## Testing

### Test Coverage
- Unit tests: JUnit 5
- Integration tests: Spring Boot Test
- Test launcher: JUnit Platform

### Running Tests
```bash
./gradlew test
```

## Deployment

### Building the Application
```bash
./gradlew build
```

### Running the Application
```bash
./gradlew bootRun
```

Or after building:
```bash
java -jar build/libs/demo-0.0.1-SNAPSHOT.jar
```

### Access Points
- **Application**: http://localhost:8080
- **Login**: http://localhost:8080/auth/login
- **Dashboard**: http://localhost:8080/dashboard

## Maintenance Notes

### Database Migrations
- Always create new migration files for schema changes
- Never modify existing migrations
- Use descriptive names for migrations
- Test migrations on development database first

### Security Updates
- Keep Spring Boot dependencies updated
- Review security configurations regularly
- Audit permission assignments
- Monitor authentication logs

### Performance Optimization
- Database indexes on foreign keys and frequently queried columns
- Pagination implemented on large datasets
- Lazy loading configured where appropriate
- Query optimization with JPA projections

## Contributors

- **Developer**: Alfonso747 (loyoalfonso0@gmail.com)
- **Git Profile**: loyoalfonso0-cloud
- **Status**: Active Development

---

**Last Updated**: November 14, 2025  
**Version**: 0.0.1-SNAPSHOT  
**Status**: Production Ready  
**License**: Proprietary
