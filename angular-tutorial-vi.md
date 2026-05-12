# Hướng Dẫn Angular Toàn Diện

Document này giải thích chi tiết các khái niệm Angular kèm theo code ví dụ có giải thích từng dòng, phù hợp cho người mới bắt đầu và muốn hiểu sâu để áp dụng vào thực tế.

---

## Mục lục

1. [Components - Trái Tim Của Angular](#1-components---trái-tim-của-angular)
2. [Modules - Cách Tổ Chức Ứng Dụng](#2-modules---cách-tổ-chức-ứng-dụng)
3. [Services & Dependency Injection](#3-services--dependency-injection)
4. [Routing - Điều Hướng](#4-routing---điều-hướng)
5. [Forms - Xử Lý Biểu Mẫu](#5-forms---xử-lý-biểu-mẫu)
6. [Directives - Mở Rộng HTML](#6-directives---mở-rộng-html)
7. [Pipes - Biến Đổi Dữ Liệu Hiển Thị](#7-pipes---biến-ổi-dữ-liệu-hiển-thị)
8. [State Management - RxJS & Observables](#8-state-management---rxjs--observables)
9. [HTTP Client & Interceptors](#9-http-client--interceptors)
10. [Angular CLI & Cấu Trúc Dự Án](#10-angular-cli--cấu-trúc-dự-án)
11. [Performance Optimization](#11-performance-optimization)
12. [Testing](#12-testing)
13. [Security](#13-security)
14. [Modern Angular Features](#14-modern-angular-features)
15. [Production Readiness Checklist](#15-production-readiness-checklist)

---

## 1. Components - Trái Tim Của Angular

### 1.1 Component là gì?

**Component** là thành phần cơ bản nhất trong Angular. Mỗi component bao gồm:
- **Template**: HTML hiển thị giao diện
- **Class**: TypeScript code xử lý logic
- **Styles**: CSS cho giao diện

Hãy tưởng tượng component như một **khối Lego** - mỗi khối có thể tái sử dụng ở nhiều nơi.

### 1.2 Ví dụ đầu tiên

```typescript
// ============================================
// COMPONENT CƠ BẢN - Giải thích từng phần
// ============================================

import { 
  Component,           // Decorator để định nghĩa component
  Input,              // Để nhận data từ component cha
  Output,             // Để gửi event ra ngoài
  EventEmitter,        // Tạo event có thể emit
  OnInit,             // Lifecycle hook - chạy khi component được tạo
  OnDestroy           // Lifecycle hook - chạy khi component bị hủy
} from '@angular/core';

import { CommonModule } from '@angular/common';  // Module chứa directives như *ngFor, *ngIf

// ============================================
// DECORATOR @Component - Cấu hình component
// ============================================
@Component({
  // selector: Tên tag HTML để sử dụng component trong template
  // Khi viết <app-user-card> trong HTML, Angular sẽ render component này
  selector: 'app-user-card',

  // standalone: true = Component không cần khai báo trong NgModule (Angular 14+)
  // Đây là cách tiếp cận hiện đại, khuyên dùng từ Angular 14 trở lên
  standalone: true,

  // imports: Các module/directives mà component cần sử dụng trong template
  // Ví dụ: *ngFor, *ngIf từ CommonModule, [(ngModel)] từ FormsModule
  imports: [CommonModule],

  // template: HTML hiển thị component
  // Dùng backticks (`) để viết multi-line string
  template: `
    <!-- [class.active]="isActive": Thêm class 'active' khi isActive = true -->
    <div class="card" [class.active]="isActive">
      
      <!-- {{ userName | titlecase }}: 
           - {{ }} là interpolation - hiển thị biến trong HTML
           - | titlecase là pipe - viết hoa chữ cái đầu tiên
      -->
      <h3>{{ userName | titlecase }}</h3>
      <p>Status: {{ status }}</p>
      
      <!-- (click)="onSelect.emit(user)":
           - (click) là event binding - bắt sự kiện click
           - onSelect.emit(user) gọi hàm emit event, gửi user ra component cha
      -->
      <button (click)="onSelect.emit(user)">Select</button>
    </div>
  `,

  // styles: CSS cho component, chỉ áp dụng trong component này (scoped)
  styles: [`
    .card { 
      padding: 16px;           /* Padding 16px all sides */
      border-radius: 8px;      /* Bo góc 8px */
    }
    .active { 
      border: 2px solid green; /* Viền xanh khi active */
    }
  `]
})
export class UserCardComponent implements OnInit, OnDestroy {
  // ============================================
  // PROPERTIES (Thuộc tính của component)
  // ============================================

  // @Input() là decorator cho phép component CHA truyền data vào
  // user! có nghĩa là user CHẮC CHẮN có giá trị (không null)
  // Component cha sẽ truyền: <app-user-card [user]="userObject"></app-user-card>
  @Input() user!: { id: number; name: string };

  // @Input() với giá trị mặc định
  // Nếu component cha không truyền isActive, mặc định là false
  @Input() isActive = false;

  // @Output() là decorator cho phép component CON gửi event ra ngoài
  // EventEmitter<User> nghĩa là khi emit sẽ gửi kèm object User
  @Output() onSelect = new EventEmitter<any>();

  // Property thông thường (internal state)
  status = 'online';

  // ============================================
  // LIFECYCLE HOOKS (Vòng đời của component)
  // ============================================

  // ngOnInit: Chạy MỘT LẦN khi component được khởi tạo
  // Dùng để: gọi API, khởi tạo data ban đầu
  ngOnInit() {
    console.log('Component initialized - nên gọi API ở đây');
  }

  // ngOnDestroy: Chạy MỘT LẦN khi component bị hủy
  // Dùng để: cleanup memory, unsubcribe observables
  ngOnDestroy() {
    console.log('Component destroyed - nên cleanup ở đây');
  }
}
```

### 1.3 Smart vs Presentational Components

Trong thực tế, người ta chia component thành 2 loại:

```typescript
// ============================================
// SMART COMPONENT (Container Component)
// ============================================
// Đặc điểm:
// - Chứa logic nghiệp vụ (business logic)
// - Gọi API, xử lý data
// - Quản lý state
// - Thường đặt ở folder features/

@Component({
  selector: 'app-user-list',
  template: `
    <!-- Truyền data xuống presentational component qua @Input() -->
    <!-- Nhận event từ presentational component qua @Output() -->
    <app-user-card 
      *ngFor="let user of users" 
      [user]="user" 
      (onSelect)="handleSelect($event)">
    </app-user-card>
  `
})
export class UserListComponent {
  // Inject service để lấy data
  constructor(private userService: UserService) {}

  // Logic nghiệp vụ: xử lý khi user được select
  handleSelect(user: any) {
    console.log('User selected:', user);
    // Gọi API, update state, navigate, etc.
  }
}


// ============================================
// PRESENTATIONAL COMPONENT (Dumb Component)  
// ============================================
// Đặc điểm:
// - Chỉ hiển thị data được truyền vào
// - Không có logic nghiệp vụ
// - Có thể tái sử dụng ở nhiều nơi
// - Thường đặt ở folder shared/

@Component({
  selector: 'app-user-card',
  template: `
    <div>
      <!-- Chỉ hiển thị data, không xử lý logic ở đây -->
      <h3>{{ user.name }}</h3>
      <button (click)="onSelect.emit(user)">Click me</button>
    </div>
  `
})
export class UserCardComponent {
  @Input() user: any;       // Nhận data từ cha
  @Output() onSelect = new EventEmitter();  // Gửi event lên cha
}
```

---

## 2. Modules - Cách Tổ Chức Ứng Dụng

### 2.1 Module là gì?

**Module** là một container nhóm các component, directive, pipe, và service liên quan lại với nhau. Nó giống như một **chi nhánh** (namespace) trong lập trình.

### 2.2 Cấu trúc NgModule

```typescript
// ============================================
// APP.MODULE.TS - Root Module
// ============================================

// Import các Angular modules cần thiết
import { NgModule } from '@angular/core';           // Core Angular module
import { BrowserModule } from '@angular/platform-browser';  // Dùng cho web app
import { HttpClientModule } from '@angular/common/http';    // Dùng cho HTTP requests
import { BrowserAnimationsModule } from '@angular/platform-browser/animations'; // Animation

// Import các component đã tạo
import { AppComponent } from './app.component';
import { UserListComponent } from './user-list/user-list.component';
import { UserCardComponent } from './user-card/user-card.component';

// Import SharedModule (module dùng chung)
import { SharedModule } from './shared/shared.module';

@NgModule({
  // declarations: Khai báo tất cả component, directive, pipe THUỘC module này
  // Component muốn sử dụng được phải được khai báo ở đây
  declarations: [
    AppComponent,        // Root component
    UserListComponent,  // Component con
    UserCardComponent   // Component con
  ],

  // imports: Khai báo các module MÀ MODULE NÀY CẦN SỬ DỤNG
  // Ví dụ: Dùng *ngFor, *ngIf thì phải import CommonModule
  imports: [
    BrowserModule,           // BẮT BUỘC cho Angular web app
    HttpClientModule,        // Cần để gọi API
    BrowserAnimationsModule, // Cần để dùng animations
    SharedModule             // Module dùng chung
  ],

  // providers: Khai báo các service (singleton) cho toàn app
  // Service được inject ở đây sẽ có thể dùng ở mọi nơi trong app
  providers: [
    UserService,
    // Dùng InjectionToken để inject configuration
    { provide: API_BASE_URL, useValue: 'https://api.example.com' }
  ],

  // bootstrap: Chỉ có root module mới cần
  // Đây là component đầu tiên được load khi app khởi động
  bootstrap: [AppComponent],

  // exports: Xuất các component/service để module KHÁC có thể sử dụng
  // Nếu module A import module B, thì chỉ những gì B export mới dùng được ở A
  exports: [UserListComponent]
})
export class AppModule {}

// ============================================
// SHARED MODULE - Module dùng chung
// ============================================
// SharedModule chứa các component, directive, pipe DÙNG CHUNG
// Những module khác import SharedModule sẽ có quyền truy cập các thành phần này

@NgModule({
  declarations: [CommonComponentsModule],
  
  imports: [
    CommonModule,           // Cung cấp *ngIf, *ngFor, v.v.
    FormsModule,           // Cung cấp ngModel cho template-driven forms
    ReactiveFormsModule    // Cung cấp FormBuilder cho reactive forms
  ],
  
  exports: [
    // QUAN TRỌNG: Export để module khác có thể dùng
    CommonModule,           // Re-export CommonModule
    FormsModule,            // Re-export FormsModule  
    ReactiveFormsModule,    // Re-export ReactiveFormsModule
    CommonComponentsModule  // Export các shared components
  ]
})
export class SharedModule {}
```

### 2.3 Tại sao cần Module?

```
┌─────────────────────────────────────────────────────────┐
│                        APP                              │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │  CoreModule │  │ SharedModule │  │ FeatureModule│     │
│  │  (1 lần)    │  │  (dùng chung) │  │ (lazy load)  │     │
│  ├─────────────┤  ├─────────────┤  ├─────────────┤     │
│  │ AuthService │  │ ButtonComp   │  │ UserList     │     │
│  │ UserService │  │ ModalComp    │  │ UserDetail   │     │
│  │ JwtInterceptor│ │ CurrencyPipe │  │ UserEdit     │     │
│  │ AuthGuard   │  │ HighlightDir │  │ ...          │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
└─────────────────────────────────────────────────────────┘

- CoreModule: Chứa singleton services, guards, interceptors - CHỈ LOAD MỘT LẦN
- SharedModule: Chứa reusable components - IMPORT Ở NHIỀU NƠI
- FeatureModule: Chứa feature-specific code - LAZY LOAD KHI CẦN
```

---

## 3. Services & Dependency Injection

### 3.1 Service là gì?

**Service** là một class TypeScript chứa logic nghiệp vụ, có thể chia sẻ giữa các component. Service giống như một **người quản gia** - quản lý data và cung cấp cho các component cần dùng.

### 3.2 Dependency Injection (DI) là gì?

**DI** là một pattern mà Angular tự động "tiêm" (inject) các dependency (service) vào nơi cần sử dụng. Thay vì component tự tạo service bằng `new`, Angular sẽ tự tạo và cung cấp.

```typescript
// ============================================
// USER SERVICE - Ví dụ Service cơ bản
// ============================================

import { Injectable } from '@angular/core';  // Decorator để đánh dấu class là service
import { HttpClient } from '@angular/common/http';  // HTTP client để gọi API
import { Observable } from 'rxjs';           // Reactive extensions - async data stream

@Injectable({
  // providedIn: 'root' nghĩa là service này là SINGLETON toàn app
  // Chỉ có 1 instance duy nhất, dùng chung mọi nơi
  providedIn: 'root'
})
export class UserService {
  // ============================================
  // INJECT SERVICE - 2 cách
  // ============================================

  // Cách 1: Constructor injection (cách truyền thống)
  constructor(private http: HttpClient) {
    // Angular sẽ tự động inject HttpClient vào đây
  }

  // Cách 2: inject() function (Angular 14+) - hiện đại hơn
  // private http = inject(HttpClient);

  private apiUrl = '/api/users';

  // ============================================
  // HTTP METHODS - Các phương thức gọi API
  // ============================================

  // GET: Lấy danh sách users
  // Observable<User[]> nghĩa là hàm trả về 1 stream of users (async)
  // Để nhận data, component phải .subscribe()
  getUsers(): Observable<User[]> {
    return this.http.get<User[]>(this.apiUrl);
  }

  // POST: Tạo user mới
  // Partial<User> nghĩa là object có thể có 1 số field của User
  createUser(user: Partial<User>): Observable<User> {
    return this.http.post<User>(this.apiUrl, user);
  }

  // PUT: Cập nhật user
  updateUser(id: number, user: Partial<User>): Observable<User> {
    return this.http.put<User>(`${this.apiUrl}/${id}`, user);
  }

  // DELETE: Xóa user
  deleteUser(id: number): Observable<void> {
    return this.http.delete<void>(`${this.apiUrl}/${id}`);
  }
}
```

### 3.3 Injection Token

Khi cần inject một giá trị config (không phải service), dùng `InjectionToken`:

```typescript
// ============================================
// CONFIG.TOKEN.TS - Ví dụ InjectionToken
// ============================================

import { InjectionToken } from '@angular/core';

// Tạo một token mới
// Generic <IConfig> là type của config
export const CONFIG_TOKEN = new InjectionToken<IConfig>('app.config', {
  // providedIn: 'root' - singleton toàn app
  // factory: Hàm trả về giá trị mặc định
  providedIn: 'root',
  factory: () => ({
    apiUrl: 'https://api.example.com',
    maxRetries: 3,      // Số lần retry khi gọi API thất bại
    timeout: 5000        // Timeout 5 giây
  })
});

// Cách sử dụng trong service:
@Injectable({ providedIn: 'root' })
export class ConfigService {
  // Inject bằng @Inject decorator
  constructor(@Inject(CONFIG_TOKEN) private config: IConfig) {}
  
  // Hoặc dùng inject() function
  // private config = inject(CONFIG_TOKEN);
}
```

---

## 4. Routing - Điều Hướng

### 4.1 Router là gì?

**Router** trong Angular giống như **bản đồ** của ứng dụng. Nó quyết định:
- URL nào hiển thị component nào
- User có được phép truy cập route không (guards)
- Dữ liệu nào cần load trước khi hiển thị (resolvers)

### 4.2 Định nghĩa Routes

```typescript
// ============================================
// APP.ROUTES.TS - Định nghĩa tất cả routes
// ============================================

import { Routes } from '@angular/router';
import { authGuard } from './guards/auth.guard';
import { adminGuard } from './guards/admin.guard';

export const routes: Routes = [
  // Route mặc định - chuyển hướng sang /home
  {
    path: '',
    redirectTo: 'home',
    pathMatch: 'full'  // Phải khớp CHÍNH XÁC path rỗng
  },

  // Route đơn giản - load component trực tiếp
  {
    path: 'home',
    loadComponent: () => import('./pages/home/home.component')
      .then(m => m.HomeComponent)
    // loadComponent() = Lazy loading - chỉ load khi user truy cập /home
    // Không load ngay từ đầu -> app nhanh hơn
  },

  // Route có children - nested routes
  {
    path: 'users',
    // canActivate: Array of guards - kiểm tra quyền trước khi vào
    canActivate: [authGuard],
    // loadChildren: Lazy load entire module (cách cũ)
    loadChildren: () => import('./features/users/users.routes')
      .then(m => m.USER_ROUTES)
  },

  // Route yêu cầu 2 guards: auth VÀ admin
  {
    path: 'admin',
    loadComponent: () => import('./pages/admin/admin.component')
      .then(m => m.AdminComponent),
    canActivate: [authGuard, adminGuard]
    // User phải login (authGuard) VÀ có role admin (adminGuard)
  },

  // Wildcard route - xử lý khi không tìm thấy route
  // ** phải luôn là route CUỐI CÙNG
  {
    path: '**',
    loadComponent: () => import('./pages/not-found/not-found.component')
      .then(m => m.NotFoundComponent)
  }
];
```

### 4.3 Child Routes (Nested Routes)

```typescript
// users.routes.ts - Routes con của /users

export const USER_ROUTES: Routes = [
  // /users - Hiển thị danh sách user
  { 
    path: '', 
    component: UserListComponent 
  },
  
  // /users/:id - Hiển thị chi tiết user
  // :id là dynamic segment - có thể là bất kỳ giá trị nào
  { 
    path: ':id', 
    component: UserDetailComponent 
  }
];

// Trong UserDetailComponent, lấy id từ URL:
// const route = inject(ActivatedRoute);
// route.snapshot.params['id'] - lấy id ngay lần đầu
// route.paramMap - Observable, theo dõi thay đổi params
```

### 4.4 Route Guards - Bảo vệ route

```typescript
// ============================================
// AUTH.GUARD.TS - Kiểm tra đăng nhập
// ============================================

import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthService } from '../services/auth.service';

// CanActivateFn: Function signature cho guard (Angular 15+)
// Guard phải return true (cho phép) hoặc false (từ chối)
export const authGuard: CanActivateFn = () => {
  const auth = inject(AuthService);
  const router = inject(Router);

  // Kiểm tra đã login chưa
  if (auth.isAuthenticated()) {
    return true;  // Cho phép truy cập
  }
  
  // Chưa login -> chuyển hướng sang trang login
  router.navigate(['/login']);
  return false;  // Từ chối truy cập
};

// ============================================
// ADMIN.GUARD.TS - Kiểm tra quyền admin
// ============================================

export const adminGuard: CanActivateFn = (route: ActivatedRouteSnapshot) => {
  const auth = inject(AuthService);
  const router = inject(Router);

  // Lấy required role từ route data
  const requiredRole = route.data['role'];

  // Kiểm tra user có role cần thiết không
  if (auth.hasRole(requiredRole)) {
    return true;
  }
  
  router.navigate(['/unauthorized']);
  return false;
};

// Cách sử dụng trong route:
// { path: 'admin', canActivate: [authGuard, adminGuard], data: { role: 'admin' } }
```

### 4.5 Router Events - Theo dõi navigation

```typescript
// ============================================
// THEO DÕI NAVIGATION EVENTS
// ============================================

import { Router, NavigationStart, NavigationEnd, NavigationError } from '@angular/router';

// Trong component
export class AppComponent {
  private router = inject(Router);

  constructor() {
    // subscribe() lắng nghe tất cả navigation events
    this.router.events.subscribe(event => {
      
      // NavigationStart: Bắt đầu chuyển trang
      if (event instanceof NavigationStart) {
        console.log('Bắt đầu chuyển sang:', event.url);
      }
      
      // NavigationEnd: Chuyển trang hoàn tất
      if (event instanceof NavigationEnd) {
        console.log('Đã chuyển xong:', event.url);
      }
      
      // NavigationError: Có lỗi khi chuyển trang
      if (event instanceof NavigationError) {
        console.error('Lỗi chuyển trang:', event.error);
      }
    });
  }
}
```

---

## 5. Forms - Xử Lý Biểu Mẫu

### 5.1 Hai loại Forms trong Angular

```
┌─────────────────────────────────────────────────────────┐
│                    TEMPLATE-DRIVEN                       │
│  - Form được tạo trong HTML template                    │
│  - Angular tự động tạo FormGroup bên trong             │
│  - Dùng [(ngModel)] two-way binding                     │
│  - Thích hợp cho form đơn giản                           │
│  - Validation viết trong HTML                           │
├─────────────────────────────────────────────────────────┤
│                      REACTIVE                            │
│  - Form được tạo trong TypeScript (programmatic)        │
│  - Developer kiểm soát hoàn toàn form                   │
│  - Dùng [formGroup], formControlName                    │
│  - Thích hợp cho form phức tạp                          │
│  - Validation viết trong TypeScript                     │
│  - Dễ test hơn                                          │
└─────────────────────────────────────────────────────────┘
```

### 5.2 Template-driven Forms

```typescript
// ============================================
// LOGIN.COMPONENT.TS - Template-driven Form
// ============================================

import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';  // Cần import FormsModule
import { NgForm } from '@angular/forms';       // Type cho form reference

@Component({
  selector: 'app-login',
  template: `
    <!-- 
      #loginForm="ngForm": Tạo reference đến form
      (ngSubmit): Event khi form được submit
    -->
    <form #loginForm="ngForm" (ngSubmit)="onSubmit(loginForm)">
      
      <!-- 
        [(ngModel)]="email": Two-way binding
        - Model -> View: Khi email thay đổi, input hiển thị giá trị mới
        - View -> Model: Khi user gõ, email variable được update
        
        required, email: Validation rules
        #emailCtrl="ngModel": Tạo reference để check validation state
      -->
      <input 
        name="email"                           // BẮT BUỘC cho ngModel
        [(ngModel)]="email"                    // Two-way binding
        required                               // Validation: không được rỗng
        email                                  // Validation: phải là email hợp lệ
        #emailCtrl="ngModel">                  // Reference đến control
        
      <!-- 
        *ngIf: Hiển thị error message khi:
        - emailCtrl.invalid: Validation failed
        - emailCtrl.touched: User đã focus rồi blur
      -->
      <div *ngIf="emailCtrl.invalid && emailCtrl.touched">
        Email không hợp lệ
      </div>

      <!-- Password field với minlength validation -->
      <input 
        name="password"
        [(ngModel)]="password"
        required
        minlength="6"                          // Tối thiểu 6 ký tự
        #passCtrl="ngModel"
        type="password">
        
      <div *ngIf="passCtrl.errors?.['minlength']">
        Password phải ít nhất 6 ký tự
      </div>

      <!-- 
        [disabled]="loginForm.invalid": 
        Disable button nếu form không hợp lệ
      -->
      <button [disabled]="loginForm.invalid" type="submit">
        Login
      </button>
    </form>
  `,
  imports: [FormsModule]  // PHẢI import FormsModule
})
export class LoginComponent {
  email = '';
  password = '';

  // NgForm chứa tất cả form data và validation state
  onSubmit(form: NgForm) {
    // form.value: { email: '...', password: '...' }
    console.log('Form submitted:', form.value);
    console.log('Valid?:', form.valid);
  }
}
```

### 5.3 Reactive Forms

```typescript
// ============================================
// SIGNUP.COMPONENT.TS - Reactive Form
// ============================================

import { Component } from '@angular/core';
import { 
  FormBuilder,       // Tạo form programmatically
  FormGroup,         // Nhóm các form controls
  Validators,        // Các validation rules có sẵn
  AbstractControl,   // Base class cho form controls
  ValidationErrors   // Type cho validation errors
} from '@angular/forms';

@Component({
  selector: 'app-signup',
  template: `
    <!-- [formGroup]="signupForm": Bind form group vào HTML -->
    <form [formGroup]="signupForm" (ngSubmit)="onSubmit()">
      
      <!-- formControlName: Bind từng control với HTML -->
      <input formControlName="email" type="email">
      
      <!-- Hiển thị error khi touched và invalid -->
      <div *ngIf="signupForm.get('email')?.invalid && 
                  signupForm.get('email')?.touched">
        Email không hợp lệ
      </div>

      <!-- formGroupName: Nested form group -->
      <div formGroupName="passwordGroup">
        <input formControlName="password" type="password" placeholder="Password">
        <input formControlName="confirmPassword" type="password" placeholder="Confirm">
        
        <!-- Hiển thị custom validator error -->
        <div *ngIf="signupForm.get('passwordGroup')?.hasError('mismatch')">
          Password không khớp
        </div>
      </div>

      <button type="submit" [disabled]="signupForm.invalid">
        Signup
      </button>
    </form>
  `
})
export class SignupComponent {
  // FormGroup quản lý toàn bộ form
  signupForm: FormGroup;

  constructor(private fb: FormBuilder) {
    // fb.group() tạo form với cấu trúc:
    // {
    //   email: '',
    //   passwordGroup: {
    //     password: '',
    //     confirmPassword: ''
    //   }
    // }
    this.signupForm = this.fb.group({
      // ['', [validators]]: value rỗng, array of validators
      email: ['', [Validators.required, Validators.email]],
      
      // Nested group với custom validator
      passwordGroup: this.fb.group({
        password: ['', [Validators.required, Validators.minLength(6)]],
        confirmPassword: ['', Validators.required]
      }, { 
        // Validator ở level group (so sánh 2 fields)
        validators: this.passwordMatchValidator 
      })
    });
  }

  // Custom validator: So sánh password và confirmPassword
  passwordMatchValidator(control: AbstractControl): ValidationErrors | null {
    const password = control.get('password');
    const confirmPassword = control.get('confirmPassword');
    
    // Nếu chưa có giá trị -> hợp lệ (required validator sẽ handle)
    if (!password?.value || !confirmPassword?.value) {
      return null;
    }
    
    // So sánh giá trị
    // Return null = hợp lệ, return object = không hợp lệ
    return password.value === confirmPassword.value 
      ? null 
      : { mismatch: true };
  }

  onSubmit() {
    if (this.signupForm.valid) {
      // this.signupForm.value chứa:
      // { email: '...', passwordGroup: { password: '...', confirmPassword: '...' } }
      console.log('Signup data:', this.signupForm.value);
    }
  }
}
```

---

## 6. Directives - Mở Rộng HTML

### 6.1 Directive là gì?

**Directive** là một class thêm behavior vào HTML element. Có 3 loại:

```
┌─────────────────────────────────────────────────────────┐
│                    ATTRIBUTE DIRECTIVES                  │
│  Thay đổi appearance hoặc behavior của element          │
│  Ví dụ: [ngClass], [ngStyle], [appHighlight]            │
├─────────────────────────────────────────────────────────┤
│                   STRUCTURAL DIRECTIVES                  │
│  Thay đổi DOM structure (thêm/xóa elements)             │
│  Ví dụ: *ngIf, *ngFor, *ngSwitch                       │
│  Dấu * là shorthand cho <ng-template>                   │
├─────────────────────────────────────────────────────────┤
│                      COMPONENTS                         │
│  Cũng là directive có template                          │
│  Ví dụ: <app-user-card>, <app-button>                  │
└─────────────────────────────────────────────────────────┘
```

### 6.2 Custom Attribute Directive

```typescript
// ============================================
// HIGHLIGHT.DIRECTIVE.TS - Tô sáng khi hover
// ============================================

import { 
  Directive,        // Decorator cho directive
  ElementRef,      // Reference đến DOM element
  HostListener,    // Lắng nghe events trên element
  Input,           // Nhận giá trị từ template
  Renderer2        // Thay đổi DOM an toàn (ưu tiên hơn direct DOM manipulation)
} from '@angular/core';

@Directive({
  selector: '[appHighlight]',  // [appHighlight] = dùng như attribute: <div appHighlight>
  standalone: true
})
export class HighlightDirective {
  // @Input() với default value
  // Có thể dùng: <div appHighlight> hoặc <div appHighlight="red">
  @Input() appHighlight = 'yellow';

  constructor(
    // ElementRef: Truy cập trực tiếp DOM element (nativeElement)
    private el: ElementRef,
    // Renderer2: Thay đổi DOM an toàn, hoạt động tốt với SSR
    private renderer: Renderer2
  ) {
    // Initial style - set background color
    this.renderer.setStyle(
      this.el.nativeElement,  // DOM element
      'backgroundColor',      // CSS property (camelCase)
      this.appHighlight       // Giá trị
    );
  }

  // @HostListener: Lắng nghe event trên element directive được attach
  // Khi mouse enter element -> gọi onMouseEnter
  @HostListener('mouseenter') onMouseEnter() {
    this.renderer.setStyle(
      this.el.nativeElement, 
      'backgroundColor', 
      this.appHighlight
    );
  }

  @HostListener('mouseleave') onMouseLeave() {
    // Xóa style (set về null)
    this.renderer.removeStyle(this.el.nativeElement, 'backgroundColor');
  }

  // Nhiều events có thể listen:
  // @HostListener('click', ['$event'])
  // @HostListener('keydown', ['$event'])
  // @HostListener('window:resize', ['$event'])
}
```

### 6.3 Cách sử dụng Directives trong template

```typescript
// Trong template component:
template: `
  <!-- appHighlight với default color (yellow) -->
  <div appHighlight>Hover me</div>
  
  <!-- appHighlight với custom color (red) -->
  <div appHighlight="red">Hover me (red)</div>
  
  <!-- Built-in directives -->
  <div *ngIf="isVisible">Visible when isVisible = true</div>
  
  <div *ngFor="let user of users; let i = index; trackBy: trackById">
    {{ i + 1 }}. {{ user.name }}
  </div>
  
  <div [ngSwitch]="status">
    <p *ngSwitchCase="'active'">Active</p>
    <p *ngSwitchCase="'inactive'">Inactive</p>
    <p *ngSwitchDefault>Unknown</p>
  </div>
  
  <!-- ngClass và ngStyle - built-in attribute directives -->
  <div [ngClass]="{'active': isActive, 'disabled': isDisabled}">
  <div [ngStyle]="{'color': color, 'font-size': size + 'px'}">
`
```

---

## 7. Pipes - Biến Đổi Dữ Liệu Hiển Thị

### 7.1 Pipe là gì?

**Pipe** nhận data và transform (biến đổi) để hiển thị. Dùng pipe `|`.

```
{{ value | pipeName }}
{{ value | pipeName:arg1:arg2 }}

Ví dụ:
{{ 'hello world' | titlecase }}  → "Hello World"
{{ 1234 | currency:'VND':'vi-VN' }}  → "1.234 ₫"
{{ '2024-01-15' | date:'fullDate' }}  → "Monday, January 15, 2024"
```

### 7.2 Custom Pipe

```typescript
// ============================================
// CURRENCY-FORMAT.PIPE.TS
// ============================================

import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
  name: 'currencyFormat',  // Tên dùng trong template: {{ value | currencyFormat }}
  standalone: true,        // Standalone pipe (Angular 14+)
  
  // pure: false = Impure pipe
  // - Pure pipe (default): Chỉ chạy khi input thay đổi (reference change)
  // - Impure pipe: Chạy mỗi change detection cycle (có thể chậm)
  pure: false
})
export class CurrencyFormatPipe implements PipeTransform {
  // transform() được gọi mỗi khi pipe được sử dụng
  // value: Giá trị đầu vào
  // ...args: Các arguments truyền vào sau dấu :
  transform(
    value: number,                    // Giá trị cần format
    currency: string = 'VND',         // Argument 1: loại tiền tệ (default VND)
    locale: string = 'vi-VN'          // Argument 2: locale (default vi-VN)
  ): string {
    // Intl.NumberFormat: API format số theo locale
    return new Intl.NumberFormat(locale, {
      style: 'currency',  // Format thành tiền tệ
      currency: currency  // Loại tiền tệ
    }).format(value);
  }
}

// Cách sử dụng:
// {{ 1000000 | currencyFormat:'USD':'en-US' }}  → "$1,000,000.00"
// {{ 1000000 | currencyFormat }}                → "1.000.000 ₫"
```

### 7.3 Built-in Pipes

```typescript
// AsyncPipe: Subscribe Observable/Subscription tự động
// Khi data đến, tự động hiển thị
// Khi component destroy, tự động unsubscribe
@Component({
  template: `
    <!-- Không cần .subscribe() - async pipe tự xử lý -->
    <div>{{ user$ | async }}</div>
    
    <!-- Với null safety -->
    <div>{{ (user$ | async)?.name }}</div>
  `
})

// DatePipe: Format date
{{ date | date:'fullDate' }}  // "Monday, January 15, 2024"
{{ date | date:'shortTime' }}  // "9:30 AM"

// UpperCasePipe, LowerCasePipe, TitleCasePipe
{{ 'hello' | uppercase }}     // "HELLO"
{{ 'HELLO' | lowercase }}     // "hello"
{{ 'hello world' | titlecase }} // "Hello World"

// DecimalPipe, PercentPipe, CurrencyPipe
{{ 0.25 | percent }}          // "25%"
{{ 3.14159 | number:'1.0-2' }} // "3.14"

// SlicePipe: Cắt array/string
{{ 'hello' | slice:1:3 }}     // "el"
{{ items | slice:0:10 }}      // Lấy 10 phần tử đầu
```

---

## 8. State Management - RxJS & Observables

### 8.1 RxJS là gì?

**RxJS** (Reactive Extensions for JavaScript) là thư viện xử lý **async data streams**.

```
TRADITIONAL: Gọi function -> Nhận kết quả ngay
─────────────────────────────────────────────
getUser() → "John"


REACTIVE: Observable stream - Data đến theo thời gian
─────────────────────────────────────────────────────
getUser() → Observable stream → Data đến khi nào đó
     ↓
  user: "John" (sau 500ms)
     ↓
  user: "Jane" (sau 1000ms)
     ↓
  complete (hoặc error)
```

### 8.2 Observables và Subscriptions

```typescript
// ============================================
// OBSERVABLE CREATION
// ============================================

import { Observable, of, from, interval } from 'rxjs';

// of(): Tạo observable từ values - emit tất cả ngay lập tức
const source$ = of(1, 2, 3);
source$.subscribe(val => console.log(val));
// Output: 1, 2, 3 (lần lượt, synchronous)

// from(): Tạo observable từ array/promise/iterable
const arraySource$ = from([1, 2, 3]);
const promiseSource$ = from(fetch('/api/users'));

// interval(): Tạo observable emit giá trị theo interval
const timer$ = interval(1000); // Emit 0, 1, 2, ... mỗi giây

// ============================================
// SUBSCRIPTION
// ============================================

// Subscribe để nhận data
const subscription = source$.subscribe({
  next: (value) => console.log('Data:', value),   // Khi có data mới
  error: (error) => console.error('Error:', error), // Khi có lỗi
  complete: () => console.log('Complete!')          // Khi stream kết thúc
});

// QUAN TRỌNG: Phải unsubscribe khi không cần để tránh memory leak
subscription.unsubscribe();

// Hoặc dùng AsyncPipe trong template (tự unsubscribe)
// {{ data$ | async }}


// ============================================
// COMMON OPERATORS
// ============================================

import { map, filter, tap, catchError, retry, debounceTime, switchMap } from 'rxjs/operators';
import { of, throwError } from 'rxjs';

// map: Transform data
of(1, 2, 3).pipe(
  map(x => x * 2)
).subscribe(x => console.log(x));
// Output: 2, 4, 6

// filter: Lọc data
of(1, 2, 3, 4, 5).pipe(
  filter(x => x % 2 === 0)
).subscribe(x => console.log(x));
// Output: 2, 4

// tap: Side effects (không thay đổi data)
of(1, 2, 3).pipe(
  tap(x => console.log('Before map:', x)),
  map(x => x * 2),
  tap(x => console.log('After map:', x))
).subscribe();

// catchError: Xử lý lỗi
this.http.get('/api/users').pipe(
  catchError(err => {
    console.error('Error:', err);
    return of([]);  // Return fallback value
  })
).subscribe();

// retry: Retry khi có lỗi
this.http.get('/api/users').pipe(
  retry(3)  // Retry 3 lần trước khi báo lỗi
).subscribe();
```

### 8.3 Subjects

**Subject** là một loại Observable đặc biệt - có thể emit values từ bên ngoài.

```typescript
// ============================================
// SUBJECT - Basic Pub/Sub
// ============================================
import { Subject } from 'rxjs';

// Subject giống như EventEmitter - có thể manually emit
const subject = new Subject<string>();

// Subscriber 1
subject.subscribe(val => console.log('A nhận:', val));

// Subscriber 2
subject.subscribe(val => console.log('B nhận:', val));

// Emit values - cả 2 subscribers đều nhận được
subject.next('hello');
subject.next('world');
// Output:
// A nhận: hello
// B nhận: hello
// A nhận: world
// B nhận: world


// ============================================
// BEHAVIORSUBJECT - Emit last value cho new subscribers
// ============================================
import { BehaviorSubject } from 'rxjs';

// BehaviorSubject yêu cầu initial value
// New subscriber ngay lập tức nhận được giá trị hiện tại
const behaviorSubject = new BehaviorSubject<string>('initial value');

behaviorSubject.subscribe(val => console.log('Subscriber:', val));
// Output: Subscriber: initial value (ngay lập tức)

behaviorSubject.next('updated');
// Output: Subscriber: updated

// New subscriber cũng nhận 'updated' (giá trị cuối)
behaviorSubject.subscribe(val => console.log('New subscriber:', val));
// Output: New subscriber: updated


// ============================================
// REPLAYSUBJECT - Replay N values cho new subscribers
// ============================================
import { ReplaySubject } from 'rxjs';

// ReplaySubject(2): Lưu 2 giá trị cuối để replay
const replaySubject = new ReplaySubject<string>(2);

replaySubject.next('a');
replaySubject.next('b');
replaySubject.next('c');

// New subscriber nhận được 'b' và 'c' (2 giá trị cuối)
replaySubject.subscribe(val => console.log('Replay:', val));
// Output: 
// Replay: b
// Replay: c


// ============================================
// ASYNCSUBJECT - Chỉ emit GIÁ TRỊ CUỐI khi COMPLETE
// ============================================
import { AsyncSubject } from 'rxjs';

const asyncSubject = new AsyncSubject<string>();

asyncSubject.subscribe(val => console.log('Async:', val));
// Không output gì

asyncSubject.next('a');
asyncSubject.next('b');
asyncSubject.complete();  // Phải complete mới emit

// Chỉ emit giá trị cuối
// Output: Async: b
```

### 8.4 State Management Pattern

```typescript
// ============================================
// USER STATE SERVICE - State Management with BehaviorSubject
// ============================================

@Injectable({ providedIn: 'root' })
export class UserStateService {
  // BehaviorSubject lưu trữ state hiện tại
  // Initial state là empty array
  private usersSubject = new BehaviorSubject<User[]>([]);
  private loadingSubject = new BehaviorSubject<boolean>(false);
  private errorSubject = new BehaviorSubject<string | null>(null);

  // Observables để component subscribe (chỉ đọc từ bên ngoài)
  // asObservable() ẩn next() method, chỉ cho phép subscribe
  users$ = this.usersSubject.asObservable();
  loading$ = this.loadingSubject.asObservable();
  error$ = this.errorSubject.asObservable();

  // Computed state - derived từ users$
  activeUsers$ = this.users$.pipe(
    map(users => users.filter(u => u.isActive))
  );

  // ============================================
  // ACTIONS - Thay đổi state
  // ============================================

  loadUsers() {
    // Set loading state
    this.loadingSubject.next(true);
    this.errorSubject.next(null);

    // Gọi API
    this.http.get<User[]>('/api/users').pipe(
      // Update users$ khi API thành công
      tap(users => this.usersSubject.next(users)),
      // Xử lý lỗi
      catchError(err => {
        this.errorSubject.next(err.message);
        return throwError(() => err);
      }),
      // Final state (dù thành công hay lỗi)
      finalize(() => this.loadingSubject.next(false))
    ).subscribe();
  }

  addUser(user: User) {
    // Immutable update - tạo array mới
    const current = this.usersSubject.getValue();
    this.usersSubject.next([...current, user]);
  }

  // Selector - lấy state hiện tại (sync)
  getCurrentUsers(): User[] {
    return this.usersSubject.getValue();
  }
}

// ============================================
// SỬ DỤNG TRONG COMPONENT
// ============================================
@Component({
  selector: 'app-user-list',
  template: `
    <!-- Loading state -->
    <div *ngIf="loading$ | async">Loading...</div>
    
    <!-- Error state -->
    <div *ngIf="error$ | async as error">{{ error }}</div>
    
    <!-- Users list -->
    <div *ngFor="let user of users$ | async">
      {{ user.name }}
    </div>
    
    <!-- Active users count -->
    <p>Active users: {{ (activeUsers$ | async)?.length }}</p>
  `
})
export class UserListComponent {
  // Inject service
  users$ = inject(UserStateService).users$;
  activeUsers$ = inject(UserStateService).activeUsers$;
  loading$ = inject(UserStateService).loading$;
  error$ = inject(UserStateService).error$;

  constructor() {
    // Load data khi component init
    inject(UserStateService).loadUsers();
  }
}
```

---

## 9. HTTP Client & Interceptors

### 9.1 HttpClient

```typescript
// ============================================
// API.SERVICE.TS - Centralized HTTP Service
// ============================================

@Injectable({ providedIn: 'root' })
export class ApiService {
  private http = inject(HttpClient);
  private baseUrl = environment.apiUrl;

  // ============================================
  // HTTP METHODS CƠ BẢN
  // ============================================

  // GET: Lấy data
  get<T>(endpoint: string, params?: HttpParams): Observable<T> {
    return this.http.get<T>(
      `${this.baseUrl}${endpoint}`, 
      { params }
    ).pipe(
      catchError(this.handleError)
    );
  }

  // POST: Tạo mới
  post<T>(endpoint: string, body: any): Observable<T> {
    return this.http.post<T>(
      `${this.baseUrl}${endpoint}`, 
      body
    ).pipe(
      catchError(this.handleError)
    );
  }

  // PUT: Cập nhật toàn phần
  put<T>(endpoint: string, body: any): Observable<T> {
    return this.http.put<T>(
      `${this.baseUrl}${endpoint}`, 
      body
    ).pipe(
      catchError(this.handleError)
    );
  }

  // PATCH: Cập nhật một phần
  patch<T>(endpoint: string, body: Partial<any>): Observable<T> {
    return this.http.patch<T>(
      `${this.baseUrl}${endpoint}`, 
      body
    ).pipe(
      catchError(this.handleError)
    );
  }

  // DELETE: Xóa
  delete<T>(endpoint: string): Observable<T> {
    return this.http.delete<T>(
      `${this.baseUrl}${endpoint}`
    ).pipe(
      catchError(this.handleError)
    );
  }

  // ============================================
  // ERROR HANDLING
  // ============================================

  private handleError(error: HttpErrorResponse) {
    let message = 'Unknown error occurred';
    
    if (error.error instanceof ErrorEvent) {
      // Client-side error (network issue, etc.)
      message = `Client Error: ${error.error.message}`;
    } else {
      // Server-side error
      message = `Server Error: ${error.status} - ${error.message}`;
    }
    
    console.error('API Error:', message);
    return throwError(() => new Error(message));
  }
}


// ============================================
// CÁCH SỬ DỤNG
// ============================================
@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(private api: ApiService) {}

  getUsers(): Observable<User[]> {
    return this.api.get<User[]>('/users');
  }

  createUser(user: Partial<User>): Observable<User> {
    return this.api.post<User>('/users', user);
  }

  // Với query params
  searchUsers(query: string): Observable<User[]> {
    const params = new HttpParams().set('q', query);
    return this.api.get<User[]>('/users/search', params);
  }

  // Upload file
  uploadAvatar(file: File): Observable<UploadResult> {
    const formData = new FormData();
    formData.append('avatar', file);
    return this.http.post<UploadResult>('/upload', formData);
  }
}
```

### 9.2 HTTP Interceptors

**Interceptor** là middleware cho HTTP requests/responses.

```typescript
// ============================================
// JWT INTERCEPTOR - Thêm Authorization header
// ============================================

@Injectable()
export class JwtInterceptor implements HttpInterceptor {
  constructor(private auth: AuthService) {}

  intercept(
    req: HttpRequest<any>,   // Request gốc
    next: HttpHandler        // Handler để gọi tiếp (next middleware)
  ): Observable<HttpEvent<any>> {
    
    // Lấy token từ auth service
    const token = this.auth.getToken();

    // Nếu có token, clone request và thêm header
    if (token) {
      const cloned = req.clone({
        // setHeaders: Thêm headers mới (không thay đổi headers khác)
        headers: req.headers.set(
          'Authorization', 
          `Bearer ${token}`
        )
      });
      
      // Tiếp tục với request đã clone
      return next.handle(cloned);
    }

    // Không có token -> request tiếp với original request
    return next.handle(req);
  }
}


// ============================================
// ERROR INTERCEPTOR - Xử lý HTTP errors
// ============================================

@Injectable()
export class ErrorInterceptor implements HttpInterceptor {
  constructor(
    private auth: AuthService,
    private router: Router
  ) {}

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    // next.handle(req) trả về Observable của response
    return next.handle(req).pipe(
      // catchError: Bắt lỗi từ observable
      catchError((error: HttpErrorResponse) => {
        
        // 401 Unauthorized -> User chưa login hoặc token hết hạn
        if (error.status === 401) {
          this.auth.logout();       // Clear token
          this.router.navigate(['/login']);
        }
        
        // 403 Forbidden -> User không có quyền
        if (error.status === 403) {
          this.router.navigate(['/unauthorized']);
        }
        
        // 500 Server Error
        if (error.status >= 500) {
          console.error('Server error:', error);
        }
        
        // Re-throw error để các subscribes khác có thể handle
        return throwError(() => error);
      })
    );
  }
}
```

---

## 10. Angular CLI & Cấu Trúc Dự Án

### 10.1 Essential CLI Commands

```bash
# TẠO PROJECT MỚI
ng new my-app --routing --style=scss --standalone

# GENERATE
ng generate component features/users
ng generate service services/user --skip-tests
ng generate guard guards/auth
ng generate interceptor interceptors/jwt
ng generate directive directives/highlight
ng generate pipe pipes/currency-format

# DEVELOPMENT
ng serve                  # Chạy dev server
ng serve --proxy-config proxy.conf.json  # Với proxy (tránh CORS)

# BUILD
ng build --configuration=development
ng build --configuration=production

# Bundle analysis
ng build --configuration=production --stats-json
npx webpack-bundle-analyzer dist/my-app/stats.json

# TESTING
ng test                    # Unit tests
ng test --watch=false --browsers=ChromeHeadless  # CI mode
ng e2e                     # E2E tests
```

### 10.2 Project Structure

```
src/
├── app/
│   ├── core/                          # CHỈ LOAD MỘT LẦN
│   │   ├── services/                    # Singleton services
│   │   ├── guards/                     # Route guards
│   │   ├── interceptors/               # HTTP interceptors
│   │   └── models/                     # TypeScript interfaces
│   │
│   ├── shared/                        # DÙNG CHUNG
│   │   ├── components/                 # Reusable components
│   │   ├── pipes/                      # Reusable pipes
│   │   └── directives/                 # Reusable directives
│   │
│   ├── features/                       # FEATURE MODULES - LAZY LOAD
│   │   ├── dashboard/
│   │   ├── users/
│   │   └── products/
│   │
│   ├── app.component.ts
│   ├── app.config.ts
│   └── app.routes.ts
│
├── assets/
├── environments/
└── styles/
```

---

## 11. Performance Optimization

### 11.1 Change Detection Strategy

```typescript
// OnPush: Chỉ check component KHI:
// 1. @Input() reference thay đổi
// 2. Event từ component hoặc children
// 3. Observable từ async pipe emit
changeDetection: ChangeDetectionStrategy.OnPush,
```

**QUAN TRỌNG:** OnPush yêu cầu **IMMUTABLE data**.

```typescript
// ❌ SAI - Mutate array
this.users.push(newUser);

// ✅ ĐÚNG - Create new array
this.users = [...this.users, newUser];
```

### 11.2 trackBy for ngFor

```typescript
// Không trackBy: Angular destroy và recreate ALL items khi data thay đổi
// Có trackBy: Angular chỉ update items CÓ THAY ĐỔI
<div *ngFor="let user of users; trackBy: trackById">{{ user.name }}</div>

trackById(index: number, user: User): number {
  return user.id;
}
```

### 11.3 Lazy Loading

```typescript
// Chỉ load khi user truy cập /dashboard
{
  path: 'dashboard',
  loadComponent: () => import('./features/dashboard/dashboard.component')
    .then(m => m.DashboardComponent)
}
```

### 11.4 Unsubscribe Properly

```typescript
// Cách 1: takeUntilDestroyed (Angular 16+)
data$ = this.service.getData().pipe(
  takeUntilDestroyed(this.destroyRef)
);

// Cách 2: takeUntil pattern
private destroy$ = new Subject<void>();

ngOnInit() {
  this.service.getData().pipe(
    takeUntil(this.destroy$)
  ).subscribe();
}

ngOnDestroy() {
  this.destroy$.next();
  this.destroy$.complete();
}

// Cách 3: Subscription management
private subscriptions = new Subscription();

ngOnInit() {
  this.subscriptions.add(
    this.service.getData().subscribe(data => this.data = data)
  );
}

ngOnDestroy() {
  this.subscriptions.unsubscribe();
}
```

---

## 12. Testing

### 12.1 Unit Testing với Jasmine/Karma

```typescript
describe('UserService', () => {
  let service: UserService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [UserService]
    });
    service = TestBed.inject(UserService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  it('should fetch users successfully', () => {
    const mockUsers = [{ id: 1, name: 'John' }, { id: 2, name: 'Jane' }];

    service.getUsers().subscribe(users => {
      expect(users.length).toBe(2);
      expect(users[0].name).toBe('John');
    });

    // Expect ONE request to /api/users
    const req = httpMock.expectOne('/api/users');
    expect(req.request.method).toBe('GET');
    
    // Flush response (mock server returns data)
    req.flush(mockUsers);
  });

  it('should handle error', () => {
    service.getUsers().subscribe({
      error: (err) => expect(err.message).toBe('Server Error')
    });

    const req = httpMock.expectOne('/api/users');
    req.error(new ProgressEvent('error'), { status: 500, statusText: 'Server Error' });
  });

  afterEach(() => httpMock.verify());
});
```

### 12.2 Component Testing

```typescript
describe('UserCardComponent', () => {
  let component: UserCardComponent;
  let fixture: ComponentFixture<UserCardComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [UserCardComponent, CommonModule]
    }).compileComponents();

    fixture = TestBed.createComponent(UserCardComponent);
    component = fixture.componentInstance;
    component.user = { id: 1, name: 'John' };
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should display user name', () => {
    const compiled = fixture.nativeElement;
    expect(compiled.querySelector('h3').textContent).toContain('John');
  });

  it('should emit select event on button click', () => {
    spyOn(component.onSelect, 'emit');
    const button = fixture.nativeElement.querySelector('button');
    button.click();
    expect(component.onSelect.emit).toHaveBeenCalledWith(component.user);
  });
});
```

---

## 13. Security

### 13.1 XSS Protection

Angular tự động sanitize HTML. Nhưng cần cẩn thận:

```typescript
// ❌ NGUY HIỂM - Bypass sanitization
constructor(private sanitizer: DomSanitizer) {}
getSafeHtml(html: string) {
  return this.sanitizer.bypassSecurityTrustHtml(html);
}

// ✅ AN TOÀN - Sử dụng interpolation
<div>{{ userProvidedHtml }}</div>
```

### 13.2 Authentication & Authorization

```typescript
@Injectable({ providedIn: 'root' })
export class AuthService {
  private tokenKey = 'auth_token';

  setToken(token: string) {
    localStorage.setItem(this.tokenKey, token);
  }

  getToken(): string | null {
    return localStorage.getItem(this.tokenKey);
  }

  isAuthenticated(): boolean {
    const token = this.getToken();
    if (!token) return false;
    return !this.isTokenExpired(token);
  }

  logout() {
    localStorage.removeItem(this.tokenKey);
  }

  hasRole(role: string): boolean {
    const payload = this.getTokenPayload();
    return payload?.roles?.includes(role) ?? false;
  }
}
```

---

## 14. Modern Angular Features

### 14.1 Standalone Components (Angular 14+)

```typescript
// Không cần NgModule - tự đóng gói dependencies
@Component({
  selector: 'app-simple',
  standalone: true,
  imports: [CommonModule, FormsModule],
  template: `<div>{{ name }}</div>`
})
export class SimpleComponent {
  @Input() name = '';
}
```

### 14.2 Signals (Angular 16+)

```typescript
import { Component, signal, computed, effect } from '@angular/core';

@Component({
  template: `
    <p>Count: {{ count() }}</p>
    <p>Doubled: {{ doubled() }}</p>
    <button (click)="increment()">Increment</button>
  `
})
export class CounterComponent {
  count = signal(0);
  doubled = computed(() => this.count() * 2);

  constructor() {
    effect(() => {
      console.log('Count changed:', this.count());
    });
  }

  increment() {
    this.count.update(c => c + 1);
  }
}
```

### 14.3 New Control Flow (Angular 17+)

```typescript
@Component({
  template: `
    @if (user) {
      <p>{{ user.name }}</p>
    } @else if (loading) {
      <p>Loading...</p>
    } @else {
      <p>No user</p>
    }

    @for (user of users; track user.id) {
      <p>{{ user.name }}</p>
    } @empty {
      <p>No users found</p>
    }
  `
})
```

### 14.4 Defer Blocks (Angular 17+)

```typescript
@Component({
  template: `
    @defer (on interaction; on timer(5s)) {
      <heavy-component />
    } @placeholder {
      <img src="placeholder.svg">
    } @loading {
      <loading-spinner />
    } @error {
      <p>Failed to load</p>
    }
  `
})
```

---

## 15. Production Readiness Checklist

### 15.1 Code Quality

```
□ TypeScript strict mode enabled
□ No any types (use unknown)
□ Proper error handling
□ No console.log in production
□ Consistent naming conventions
□ Constants for magic numbers
□ Environment-specific configurations
□ API endpoints externalized
□ Sensitive data not in code
```

### 15.2 Performance

```
□ Bundle size < 500KB (initial)
□ Lazy loading configured
□ OnPush change detection strategy
□ trackBy functions for ngFor
□ Images lazy-loaded
□ Virtual scrolling for lists > 100 items
□ Bundle analysis performed
□ No unnecessary dependencies
```

### 15.3 Testing

```
□ Unit test coverage > 70%
□ All critical paths tested
□ Integration tests for key flows
□ E2E tests for happy paths
□ No failing tests
□ Test coverage report generated
```

### 15.4 Security

```
□ HTTPS enforced
□ JWT stored securely (HttpOnly cookies preferred)
□ XSS protection enabled
□ CSRF tokens implemented
□ CORS properly configured
□ Input validation
□ Dependencies audited (npm audit)
```

### 15.5 Success Criteria

```
Performance Metrics:
- FCP < 1.8s
- LCP < 2.5s
- TTI < 3.8s
- CLS < 0.1
- Bundle size < 500KB

Code Quality:
- TypeScript strict: PASSED
- Test coverage: > 70%
- All tests passing: 100%

Security:
- npm audit: 0 critical vulnerabilities
- HTTPS: ENFORCED
- CSP: CONFIGURED
```

---

*Document này được viết bằng tiếng Việt với giải thích chi tiết từng dòng code, phù hợp cho người học Angular muốn hiểu sâu và áp dụng thực tế. Cập nhật theo Angular 17+.*
