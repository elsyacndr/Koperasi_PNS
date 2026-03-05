# TODO - Laravel Government Cooperative (Koperasi PNS) Application

## Phase 1: Database Setup
- [ ] Create migrations for all tables (users, anggota, simpanan, pinjaman, angsuran)
- [ ] Update User model with role field
- [ ] Create all models with relationships
- [ ] Configure database connection

## Phase 2: Authentication & Authorization
- [ ] Create role middleware
- [ ] Modify User model for role-based auth
- [ ] Create login controllers for each role
- [ ] Create login blade templates

## Phase 3: Controllers
- [ ] AdminController
- [ ] AnggotaController
- [ ] SimpananController
- [ ] PinjamanController
- [ ] AngsuranController
- [ ] DashboardController

## Phase 4: Routes
- [ ] Admin routes with prefix
- [ ] Ketua routes with prefix
- [ ] Member routes with prefix
- [ ] Role-based middleware

## Phase 5: Views & UI
- [ ] Master layout with sidebar
- [ ] Dashboard layouts for each role
- [ ] CRUD views for all modules
- [ ] CSS styling with Bootstrap 5

## Phase 6: Business Logic
- [ ] Loan calculation logic
- [ ] Auto-update loan status
- [ ] Member data isolation

## Phase 7: Final Setup
- [ ] Generate application key
- [ ] Run migrations
- [ ] Test application
