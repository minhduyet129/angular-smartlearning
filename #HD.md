# Hướng Dẫn Toàn Diện Angular Cho Môi Trường Production

Đây là bản tổng hợp kiến thức Angular toàn diện được tổ chức theo cấu trúc rõ ràng, giúp bạn áp dụng ngay vào thực tế sản xuất.

---

## Mục Lục

1. [Các Khái Niệm Cốt Lõi](#1-các-khái-niệm-cốt-lõi)
2. [Angular CLI & Cấu Trúc Dự Án](#2-angular-cli--cấu-trúc-dự-án)
3. [State Management Với RxJS](#3-state-management-với-rxjs)
4. [Best Practices & Performance](#4-best-practices--performance)
5. [Testing](#5-testing)
6. [Security](#6-security)
7. [Tính Năng Hiện Đại](#7-tính-năng-hiện-đại)
8. [Tích Hợp Thực Tế](#8-tích-hợp-thực-tế)
9. [Common Pitfalls & Debugging](#9-common-pitfalls--debugging)
10. [Production Readiness Checklist](#10-production-readiness-checklist)

---

## 1. Các Khái Niệm Cốt Lõi

### 1.1 Components

Components là khối xây dựng cơ bản nhất của Angular, đại diện cho một phần UI độc lập và có thể tái sử dụng.

**Cấu trúc cơ bản của một Component:**

```typescript
import { Component, OnInit, OnDestroy, ChangeDetectionStrategy } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-user-profile',
  standalone: true,
  imports: [CommonModule],
  templateUrl: './user-profile.component.html',
  styleUrls: ['./user-profile.component.css'],
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class UserProfileComponent implements OnInit, OnDestroy {
  userName: string = '';
  isLoading: boolean = false;
  
  private destroy$ = new Subject<void>();

  ngOnInit(): void {
    // Khởi tạo dữ liệu
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }

  updateUser(name: string): void {
    this.userName = name;
  }
}
```

**Các decorator quan trọng:**
- `@Component`: Định nghĩa metadata cho component
- `@Input()`: Nhận dữ liệu từ parent
- `@Output()`: Gửi events ra ngoài
- `@ViewChild()`: Truy cập DOM element hoặc child component
- `@HostBinding()`: Bind property lên host element
- `@HostListener()`: Lắng nghe events từ host element

**Change Detection Strategy:**
- `Default`: Kiểm tra tất cả khi bất kỳ event nào xảy ra
- `OnPush`: Chỉ kiểm tra khi input reference thay đổi hoặc được gọi thủ công

### 1.2 Modules

Modules là container nhóm các components, directives, pipes và services liên quan.

```typescript
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { RouterModule, Routes } from '@angular/router';
import { UserProfileComponent } from './user-profile.component';
import { SharedModule } from '../shared/shared.module';

const routes: Routes = [
  { path: '', component: UserProfileComponent }
];

@NgModule({
  declarations: [
    UserProfileComponent
  ],
  imports: [
    CommonModule,
    SharedModule,
    RouterModule.forChild(routes)
  ],
  exports: [
    UserProfileComponent // Có thể export để module khác sử dụng
  ]
})
export class UserModule { }
```

**Các loại Module phổ biến:**
- `Root Module`: AppModule (bootstrap application)
- `Core Module`: Chứa singleton services, guards, interceptors
- `Shared Module`: Chứa components, directives, pipes dùng chung
- `Feature Module`: Chứa business logic theo feature

### 1.3 Services & Dependency Injection

Services giúp tách biệt logic nghiệp vụ và chia sẻ dữ liệu giữa các components.

```typescript
import { Injectable, Optional, SkipSelf } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable, catchError, throwError } from 'rxjs';

@Injectable({
  providedIn: 'root' // Singleton toàn cục
})
export class UserService {
  private apiUrl = '/api/users';

  constructor(
    private http: HttpClient,
    @Optional() private logger: LoggerService // Optional dependency
  ) {}

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>(this.apiUrl).pipe(
      catchError(this.handleError)
    );
  }

  private handleError(error: HttpErrorResponse): Observable<never> {
    this.logger?.error('UserService Error:', error);
    return throwError(() => new Error('Đã xảy ra lỗi khi lấy danh sách users'));
  }
}
```

**Dependency Injection Token:**

```typescript
import { InjectionToken } from '@angular/core';

export const API_CONFIG = new InjectionToken<IApiConfig>('API_CONFIG', {
  providedIn: 'root',
  factory: () => ({
    baseUrl: 'https://api.example.com',
    timeout: 30000
  })
});

// Sử dụng
constructor(@Inject(API_CONFIG) private config: IApiConfig) {}
```

### 1.4 Routing

```typescript
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';
import { AuthGuard } from './guards/auth.guard';
import { AdminGuard } from './guards/admin.guard';

const routes: Routes = [
  {
    path: '',
    redirectTo: 'home',
    pathMatch: 'full'
  },
  {
    path: 'home',
    loadComponent: () => import('./pages/home/home.component')
      .then(m => m.HomeComponent),
    title: 'Trang chủ'
  },
  {
    path: 'users',
    loadChildren: () => import('./features/users/users.routes')
      .then(m => m.USER_ROUTES),
    canActivate: [AuthGuard],
    data: { role: 'user' }
  },
  {
    path: 'admin',
    loadChildren: () => import('./features/admin/admin.routes')
      .then(m => m.ADMIN_ROUTES),
    canActivate: [AuthGuard, AdminGuard]
  },
  {
    path: '**',
    loadComponent: () => import('./pages/not-found/not-found.component')
      .then(m => m.NotFoundComponent),
    title: 'Không tìm thấy trang'
  }
];

@NgModule({
  imports: [RouterModule.forRoot(routes, {
    scrollPositionRestoration: 'enabled',
    preloadingStrategy: PreloadAllModules,
    anchorScrolling: 'enabled'
  })],
  exports: [RouterModule]
})
export class AppRoutingModule {}
```

### 1.5 Forms

**Template-driven Forms:**

```typescript
import { Component, ViewChild } from '@angular/core';
import { FormsModule, NgForm } from '@angular/forms';

@Component({
  selector: 'app-login',
  standalone: true,
  imports: [FormsModule],
  template: `
    <form #loginForm="ngForm" (ngSubmit)="onSubmit(loginForm)">
      <input name="email" ngModel required email #email="ngModel" />
      <div *ngIf="email.invalid && email.touched">Email không hợp lệ</div>
      
      <input name="password" ngModel required minlength="6" #password="ngModel" />
      <div *ngIf="password.errors?.['minlength']">Mật khẩu phải có ít nhất 6 ký tự</div>
      
      <button type="submit" [disabled]="loginForm.invalid">Đăng nhập</button>
    </form>
  `
})
export class LoginComponent {
  @ViewChild('loginForm') form!: NgForm;

  onSubmit(form: NgForm): void {
    if (form.valid) {
      console.log('Form submitted:', form.value);
    }
  }
}
```

**Reactive Forms:**

```typescript
import { Component, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators, AbstractControl, ValidationErrors } from '@angular/forms';

function passwordMatcher(control: AbstractControl): ValidationErrors | null {
  const password = control.get('password');
  const confirm = control.get('confirmPassword');
  return password && confirm && password.value !== confirm.value 
    ? { passwordMismatch: true } 
    : null;
}

@Component({
  selector: 'app-register',
  standalone: true,
  template: `
    <form [formGroup]="registerForm" (ngSubmit)="onSubmit()">
      <input formControlName="email" />
      <div *ngIf="registerForm.get('email')?.errors?.['required']">Bắt buộc</div>
      <div *ngIf="registerForm.get('email')?.errors?.['email']">Email không hợp lệ</div>
      
      <div formGroupName="passwordGroup">
        <input formControlName="password" type="password" />
        <input formControlName="confirmPassword" type="password" />
        <div *ngIf="registerForm.errors?.['passwordMismatch']">Mật khẩu không khớp</div>
      </div>
      
      <button type="submit" [disabled]="registerForm.invalid">Đăng ký</button>
    </form>
  `
})
export class RegisterComponent implements OnInit {
  registerForm!: FormGroup;

  constructor(private fb: FormBuilder) {}

  ngOnInit(): void {
    this.registerForm = this.fb.group({
      email: ['', [Validators.required, Validators.email]],
      passwordGroup: this.fb.group({
        password: ['', [Validators.required, Validators.minLength(6)]],
        confirmPassword: ['', Validators.required]
      }, { validators: passwordMatcher })
    });
  }

  onSubmit(): void {
    if (this.registerForm.valid) {
      const { email, passwordGroup } = this.registerForm.value;
      console.log('Register:', { email, password: passwordGroup.password });
    }
  }
}
```

### 1.6 Directives

**Attribute Directives:**

```typescript
import { Directive, ElementRef, Input, HostListener, Renderer2 } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
  standalone: true
})
export class HighlightDirective {
  @Input() appHighlight: string = 'yellow';
  @Input() highlightTimeout: number = 2000;

  constructor(private el: ElementRef, private renderer: Renderer2) {}

  @HostListener('mouseenter') onMouseEnter(): void {
    this.highlight(this.appHighlight);
  }

  @HostListener('mouseleave') onMouseLeave(): void {
    this.highlight('transparent');
  }

  private highlight(color: string): void {
    this.renderer.setStyle(this.el.nativeElement, 'backgroundColor', color);
  }
}
```

**Structural Directives:**

```typescript
import { Directive, Input, TemplateRef, ViewContainerRef } from '@angular/core';

@Directive({
  selector: '[appUnless]',
  standalone: true
})
export class UnlessDirective {
  private hasView = false;

  @Input() set appUnless(condition: boolean): void {
    if (!condition && !this.hasView) {
      this.viewContainer.createEmbeddedView(this.templateRef);
      this.hasView = true;
    } else if (condition && this.hasView) {
      this.viewContainer.clear();
      this.hasView = false;
    }
  }

  constructor(
    private templateRef: TemplateRef<any>,
    private viewContainer: ViewContainerRef
  ) {}
}
```

### 1.7 Pipes

```typescript
import { Pipe, PipeTransform } from '@angular/core';
import { DecimalPipe, CurrencyPipe, DatePipe } from '@angular/common';

@Pipe({
  name: 'customCurrency',
  standalone: true,
  pure: true // Chỉ re-evaluate khi input thay đổi
})
export class CustomCurrencyPipe implements PipeTransform {
  private currencyPipe = new CurrencyPipe('vi-VN');

  transform(value: number | string, currencyCode: string = 'VND'): string {
    if (value === null || value === undefined || value === '') {
      return 'N/A';
    }
    const num = typeof value === 'string' ? parseFloat(value) : value;
    if (isNaN(num)) return 'N/A';
    
    const formatted = this.currencyPipe.transform(num, currencyCode, 'symbol', '1.0-0');
    return formatted || 'N/A';
  }
}

// Các pipes có sẵn
// {{ value | date:'fullDate' }}
// {{ value | currency:'VND':'symbol':'1.0-0' }}
// {{ value | number:'1.2-2' }}
// {{ value | async }} // Chỉ dùng cho Observable/Promise
// {{ value | json }}
```

---

## 2. Angular CLI & Cấu Trúc Dự Án

### 2.1 Các Commands Quan Trọng

```bash
# Tạo project mới
ng new my-app --routing --style=scss --ssr=false --skip-git

# Tạo component
ng generate component features/users/user-list --standalone

# Tạo service với interface
ng generate service core/services/user --skip-tests

# Tạo guard
ng generate guard core/guards/auth --skip-tests

# Tạo interceptor
ng generate interceptor core/interceptors/loading --skip-tests

# Tạo module kèm routing
ng generate module features/products --routing

# Tạo library (cho monorepo)
ng generate library shared/ui-components

# Build production
ng build --configuration=production

# Chạy với configuration cụ thể
ng serve --configuration=development

# Run tests
ng test --code-coverage --watch=false

# Update Angular version
ng update @angular/core @angular/cli

# Generate spec file cho file đã có
ng generate component path/to/component --skip-tests --generate-spec=false
```

### 2.2 Cấu Trúc Dự Án Khuyến Nghị

```
src/
├── app/
│   ├── core/                      # Singleton services, guards, interceptors
│   │   ├── guards/
│   │   │   ├── auth.guard.ts
│   │   │   ├── admin.guard.ts
│   │   │   └── index.ts
│   │   ├── interceptors/
│   │   │   ├── auth.interceptor.ts
│   │   │   ├── error.interceptor.ts
│   │   │   └── index.ts
│   │   ├── services/
│   │   │   ├── auth.service.ts
│   │   │   ├── api.service.ts
│   │   │   └── index.ts
│   │   └── core.module.ts
│   ├── shared/                    # Reusable components, directives, pipes
│   │   ├── components/
│   │   │   ├── loading/
│   │   │   ├── pagination/
│   │   │   └── confirm-dialog/
│   │   ├── directives/
│   │   │   └── scroll.directive.ts
│   │   ├── pipes/
│   │   │   ├── format-date.pipe.ts
│   │   │   └── truncate.pipe.ts
│   │   └── shared.module.ts
│   ├── features/                  # Feature modules
│   │   ├── dashboard/
│   │   ├── users/
│   │   ├── products/
│   │   └── settings/
│   ├── layouts/                  # Layout components
│   │   ├── main-layout/
│   │   └── auth-layout/
│   ├── app.component.ts          # Root component
│   ├── app.config.ts             # Application config (Standalone)
│   ├── app.routes.ts             # Root routes
│   └── app.module.ts             # Root module (Module-based)
├── assets/
│   ├── images/
│   ├── i18n/
│   └── icons/
├── environments/
│   ├── environment.ts
│   ├── environment.development.ts
│   └── environment.production.ts
├── styles/
│   ├── _variables.scss
│   ├── _mixins.scss
│   ├── _typography.scss
│   └── styles.scss
└── index.html
```

### 2.3 Build Configuration

**angular.json:**

```json
{
  "$schema": "./node_modules/@angular/cli/lib/config/schema.json",
  "projects": {
    "my-app": {
      "architect": {
        "build": {
          "options": {
            "outputPath": "dist/my-app",
            "index": "src/index.html",
            "main": "src/main.ts",
            "polyfills": ["zone.js"],
            "tsConfig": "tsconfig.app.json",
            "inlineStyleLanguage": "scss",
            "assets": [
              "src/favicon.ico",
              "src/assets"
            ],
            "styles": [
              "src/styles.scss"
            ],
            "scripts": []
          },
          "configurations": {
            "production": {
              "budgets": [
                {
                  "type": "initial",
                  "maximumWarning": "500kb",
                  "maximumError": "1mb"
                },
                {
                  "type": "anyComponentStyle",
                  "maximumWarning": "2kb",
                  "maximumError": "4kb"
                }
              ],
              "outputHashing": "all",
              "optimization": true,
              "sourceMap": false,
              "namedChunks": false
            },
            "development": {
              "optimization": false,
              "sourceMap": true,
              "namedChunks": true
            }
          }
        }
      }
    }
  }
}
```

### 2.4 Deployment

**Static Hosting (Firebase Hosting, Vercel, Netlify):**

```bash
# Build
ng build --configuration=production

# Output: dist/my-app/
# Deploy thư mục này lên hosting
```

**Docker Deployment:**

```dockerfile
# multi-stage build
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build -- --configuration=production

FROM nginx:alpine
COPY --from=builder /app/dist/my-app /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

**nginx.conf:**

```nginx
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api {
        proxy_pass http://backend:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

---

## 3. State Management Với RxJS

### 3.1 Observables & Subscriptions

```typescript
import { Component, OnInit, OnDestroy } from '@angular/core';
import { Observable, Subject, Subscription, interval, fromEvent } from 'rxjs';
import { takeUntil, filter, map, debounceTime, distinctUntilChanged } from 'rxjs/operators';

@Component({
  selector: 'app-data-list',
  template: `<div>{{ data | async }}</div>`
})
export class DataListComponent implements OnInit, OnDestroy {
  private destroy$ = new Subject<void>();
  data$!: Observable<string>;
  subscription?: Subscription;

  ngOnInit(): void {
    // Observable cơ bản
    this.data$ = interval(1000).pipe(
      map(i => `Data ${i}`),
      takeUntil(this.destroy$)
    );

    // Manual subscription với cleanup
    this.subscription = fromEvent(document.getElementById('btn')!, 'click')
      .pipe(
        debounceTime(300),
        distinctUntilChanged(),
        filter(() => confirm('Xác nhận click?'))
      )
      .subscribe(() => console.log('Clicked!'));
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
    this.subscription?.unsubscribe();
  }
}
```

### 3.2 Subjects

```typescript
import { Subject, BehaviorSubject, ReplaySubject, AsyncSubject } from 'rxjs';

// Subject: Không có giá trị ban đầu, chỉ emit giá trị sau khi subscribe
const subject = new Subject<string>();
subject.subscribe(v => console.log('Observer 1:', v));
subject.next('Hello');
subject.subscribe(v => console.log('Observer 2:', v)); // Không nhận được 'Hello'

// BehaviorSubject: Có giá trị ban đầu, emit giá trị cuối cùng cho subscriber mới
const behaviorSubject = new BehaviorSubject<string>('Initial');
behaviorSubject.subscribe(v => console.log('Observer 1:', v)); // Nhận 'Initial'
behaviorSubject.next('Updated');
behaviorSubject.subscribe(v => console.log('Observer 2:', v)); // Nhận 'Updated'

// ReplaySubject: Replay N giá trị cuối cho subscriber mới
const replaySubject = new ReplaySubject<string>(3);
replaySubject.next('1'); replaySubject.next('2'); replaySubject.next('3');
replaySubject.subscribe(v => console.log(v)); // Nhận '1', '2', '3'

// AsyncSubject: Chỉ emit giá trị cuối cùng khi complete
const asyncSubject = new AsyncSubject<string>();
asyncSubject.next('1'); asyncSubject.next('2');
asyncSubject.complete();
asyncSubject.subscribe(v => console.log(v)); // Chỉ nhận '2'
```

### 3.3 State Management Service Pattern

```typescript
import { Injectable } from '@angular/core';
import { BehaviorSubject, Observable } from 'rxjs';
import { distinctUntilChanged, map } from 'rxjs/operators';

export interface AppState {
  users: User[];
  loading: boolean;
  error: string | null;
  selectedUserId: number | null;
}

const initialState: AppState = {
  users: [],
  loading: false,
  error: null,
  selectedUserId: null
};

@Injectable({ providedIn: 'root' })
export class StoreService {
  private state$ = new BehaviorSubject<AppState>(initialState);

  // Selectors
  select<K extends keyof AppState>(key: K): Observable<AppState[K]> {
    return this.state$.pipe(
      map(state => state[key]),
      distinctUntilChanged()
    );
  }

  users$ = this.select('users');
  loading$ = this.select('loading');
  error$ = this.select('error');

  selectedUser$ = this.select('selectedUserId').pipe(
    map(id => id ? this.getCurrentState().users.find(u => u.id === id) : null)
  );

  // Actions
  setUsers(users: User[]): void {
    this.updateState({ users });
  }

  setLoading(loading: boolean): void {
    this.updateState({ loading });
  }

  setError(error: string | null): void {
    this.updateState({ error });
  }

  selectUser(id: number | null): void {
    this.updateState({ selectedUserId: id });
  }

  // Private helpers
  private getCurrentState(): AppState {
    return this.state$.getValue();
  }

  private updateState(partial: Partial<AppState>): void {
    this.state$.next({ ...this.getCurrentState(), ...partial });
  }
}
```

### 3.4 HTTP Client Implementation

```typescript
import { Injectable } from '@angular/core';
import { HttpClient, HttpParams, HttpHeaders } from '@angular/common/http';
import { Observable, throwError } from 'rxjs';
import { catchError, retry, tap, map } from 'rxjs/operators';

export interface ApiResponse<T> {
  data: T;
  message: string;
  status: number;
}

export interface PaginationParams {
  page: number;
  limit: number;
  sortBy?: string;
  order?: 'asc' | 'desc';
}

@Injectable({ providedIn: 'root' })
export class ApiService {
  private baseUrl = environment.apiUrl;

  constructor(private http: HttpClient) {}

  get<T>(endpoint: string, params?: Record<string, any>): Observable<T> {
    const httpParams = new HttpParams({ fromObject: params });
    return this.http.get<T>(`${this.baseUrl}${endpoint}`, {
      params: httpParams,
      headers: new HttpHeaders({ 'X-Custom-Header': 'value' })
    }).pipe(
      retry(2), // Retry 2 lần nếu fail
      catchError(this.handleError)
    );
  }

  post<T, R = T>(endpoint: string, body: T): Observable<R> {
    return this.http.post<R>(`${this.baseUrl}${endpoint}`, body)
      .pipe(catchError(this.handleError));
  }

  put<T, R = T>(endpoint: string, body: T): Observable<R> {
    return this.http.put<R>(`${this.baseUrl}${endpoint}`, body)
      .pipe(catchError(this.handleError));
  }

  patch<T, R = T>(endpoint: string, body: Partial<T>): Observable<R> {
    return this.http.patch<R>(`${this.baseUrl}${endpoint}`, body)
      .pipe(catchError(this.handleError));
  }

  delete<T>(endpoint: string): Observable<T> {
    return this.http.delete<T>(`${this.baseUrl}${endpoint}`)
      .pipe(catchError(this.handleError));
  }

  uploadFile(endpoint: string, file: File, extraData?: Record<string, string>): Observable<any> {
    const formData = new FormData();
    formData.append('file', file);
    if (extraData) {
      Object.entries(extraData).forEach(([key, value]) => {
        formData.append(key, value);
      });
    }
    return this.http.post(`${this.baseUrl}${endpoint}`, formData).pipe(
      catchError(this.handleError)
    );
  }

  private handleError(error: HttpErrorResponse): Observable<never> {
    let errorMessage = 'Đã xảy ra lỗi không xác định';
    
    if (error.error instanceof ErrorEvent) {
      // Client-side error
      errorMessage = `Lỗi: ${error.error.message}`;
    } else {
      // Server-side error
      switch (error.status) {
        case 400: errorMessage = 'Yêu cầu không hợp lệ'; break;
        case 401: errorMessage = 'Vui lòng đăng nhập lại'; break;
        case 403: errorMessage = 'Bạn không có quyền truy cập'; break;
        case 404: errorMessage = 'Không tìm thấy tài nguyên'; break;
        case 500: errorMessage = 'Lỗi máy chủ nội bộ'; break;
        default: errorMessage = `Lỗi: ${error.status} - ${error.statusText}`;
      }
    }
    
    return throwError(() => new Error(errorMessage));
  }
}
```

---

## 4. Best Practices & Performance

### 4.1 Component Architecture

```typescript
// Smart/Dumb Component Pattern

// Smart Component (Container)
@Component({
  selector: 'app-user-list-container',
  standalone: true,
  imports: [UserListComponent, LoadingComponent]
})
export class UserListContainerComponent implements OnInit {
  users$ = this.store.users$;
  loading$ = this.store.loading$;

  constructor(private userService: UserService, private store: StoreService) {}

  ngOnInit(): void {
    this.store.setLoading(true);
    this.userService.getUsers().subscribe({
      next: (users) => this.store.setUsers(users),
      error: (err) => this.store.setError(err.message),
      complete: () => this.store.setLoading(false)
    });
  }
}

// Dumb Component (Presentational)
@Component({
  selector: 'app-user-list',
  standalone: true,
  imports: [CommonModule, UserCardComponent],
  template: `
    <div class="user-list">
      <app-user-card 
        *ngFor="let user of users; trackBy: trackById"
        [user]="user"
        (userClicked)="onUserClick($event)">
      </app-user-card>
    </div>
  `
})
export class UserListComponent {
  @Input() users: User[] = [];
  @Output() userClicked = new EventEmitter<User>();

  trackById(index: number, user: User): number {
    return user.id; // Quan trọng cho performance
  }

  onUserClick(user: User): void {
    this.userClicked.emit(user);
  }
}
```

### 4.2 Lazy Loading

```typescript
// app.routes.ts - Standalone
export const routes: Routes = [
  {
    path: 'dashboard',
    loadComponent: () => import('./features/dashboard/dashboard.component')
      .then(m => m.DashboardComponent),
    canLoad: [AuthGuard] // Pre-check trước khi load module
  },
  {
    path: 'products',
    loadChildren: () => import('./features/products/products.routes')
      .then(m => m.PRODUCT_ROUTES)
  }
];

// products.routes.ts - Feature routes
export const PRODUCT_ROUTES: Routes = [
  {
    path: '',
    loadComponent: () => import('./product-list/product-list.component')
      .then(m => m.ProductListComponent)
  },
  {
    path: ':id',
    loadComponent: () => import('./product-detail/product-detail.component')
      .then(m => m.ProductDetailComponent)
  }
];
```

### 4.3 Guards

```typescript
// Auth Guard
@Injectable({ providedIn: 'root' })
export class AuthGuard implements CanActivate, CanLoad {
  constructor(
    private authService: AuthService,
    private router: Router
  ) {}

  canActivate(route: ActivatedRouteSnapshot, state: RouterStateSnapshot): boolean {
    return this.checkAuth(route, state);
  }

  canLoad(route: Route): boolean {
    return this.checkAuth(null, null);
  }

  private checkAuth(route: ActivatedRouteSnapshot | null, state: RouterStateSnapshot | null): boolean {
    if (this.authService.isAuthenticated()) {
      const requiredRole = route?.data?.['role'];
      if (requiredRole && !this.authService.hasRole(requiredRole)) {
        this.router.navigate(['/unauthorized']);
        return false;
      }
      return true;
    }
    
    this.router.navigate(['/login'], {
      queryParams: { returnUrl: state?.url }
    });
    return false;
  }
}

// Deactivate Guard (ngăn navigate away khi form chưa save)
@Injectable({ providedIn: 'root' })
export class UnsavedChangesGuard implements CanDeactivate<CanComponentDeactivate> {
  canDeactivate(component: CanComponentDeactivate): boolean {
    return component.canDeactivate ? component.canDeactivate() : true;
  }
}
```

### 4.4 Interceptors

```typescript
// Auth Interceptor
@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  constructor(private authService: AuthService) {}

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const token = this.authService.getToken();
    
    if (token) {
      req = req.clone({
        setHeaders: { Authorization: `Bearer ${token}` }
      });
    }

    return next.handle(req);
  }
}

// Loading Interceptor
@Injectable()
export class LoadingInterceptor implements HttpInterceptor {
  private totalRequests = 0;

  constructor(private loadingService: LoadingService) {}

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    if (req.url.includes('/api/')) {
      this.totalRequests++;
      this.loadingService.show();

      return next.handle(req).pipe(
        finalize(() => {
          this.totalRequests--;
          if (this.totalRequests === 0) {
            this.loadingService.hide();
          }
        })
      );
    }

    return next.handle(req);
  }
}

// Error Interceptor
@Injectable()
export class ErrorInterceptor implements HttpInterceptor {
  constructor(private toastService: ToastService, private router: Router) {}

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    return next.handle(req).pipe(
      catchError((error: HttpErrorResponse) => {
        if (error.status === 401) {
          this.authService.logout();
          this.router.navigate(['/login']);
        } else if (error.status === 403) {
          this.toastService.error('Bạn không có quyền thực hiện hành động này');
        } else if (error.status >= 500) {
          this.toastService.error('Lỗi hệ thống, vui lòng thử lại sau');
        }
        
        return throwError(() => error);
      })
    );
  }
}

// Register in app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(
      withInterceptors([authInterceptor, loadingInterceptor, errorInterceptor])
    )
  ]
};
```

### 4.5 Performance Optimization

```typescript
// 1. OnPush Change Detection
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush
})

// 2. TrackBy function
*ngFor="let item of items; trackBy: trackByFn"

// 3. Virtual Scrolling
import { ScrollingModule } from '@angular/cdk/scrolling';

@Component({
  imports: [ScrollingModule],
  template: `
    <cdk-virtual-scroll-viewport itemSize="50" class="viewport">
      <div *cdkVirtualFor="let item of items; trackBy: trackById" class="item">
        {{ item.name }}
      </div>
    </cdk-virtual-scroll-viewport>
  `
})

// 4. Lazy load images
import { NgOptimizedImage } from '@angular/common';

@Component({
  imports: [NgOptimizedImage],
  template: `<img ngSrc="/assets/image.jpg" width="400" height="300" priority alt="Description">`
})

// 5. Memoized pipes
@Pipe({ name: 'filter', pure: true }) // Default là pure

// 6. Unsubscribe patterns
export class MyComponent implements OnInit, OnDestroy {
  private destroy$ = new Subject<void>();
  
  ngOnInit(): void {
    this.data$.pipe(takeUntil(this.destroy$)).subscribe();
  }
  
  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}

// 7. Preloading strategy
provideRouter(routes, withPreloading(PreloadAllModules))
```

---

## 5. Testing

### 5.1 Unit Testing với Jasmine/Karma

```typescript
// user.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { UserService } from './user.service';
import { environment } from '../../environments/environment';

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

  afterEach(() => {
    httpMock.verify();
  });

  it('should be created', () => {
    expect(service).toBeTruthy();
  });

  describe('getUsers', () => {
    it('should return a list of users', (done) => {
      const mockUsers = [
        { id: 1, name: 'John', email: 'john@test.com' },
        { id: 2, name: 'Jane', email: 'jane@test.com' }
      ];

      service.getUsers().subscribe({
        next: (users) => {
          expect(users).toEqual(mockUsers);
          expect(users.length).toBe(2);
          done();
        },
        error: done.fail
      });

      const req = httpMock.expectOne(`${environment.apiUrl}/users`);
      expect(req.request.method).toBe('GET');
      req.flush(mockUsers);
    });

    it('should handle error gracefully', (done) => {
      service.getUsers().subscribe({
        next: () => done.fail('Should have failed'),
        error: (error) => {
          expect(error.message).toBeDefined();
          done();
        }
      });

      const req = httpMock.expectOne(`${environment.apiUrl}/users`);
      req.error(new ProgressEvent('error'), { status: 500, statusText: 'Server Error' });
    });
  });

  describe('createUser', () => {
    it('should create a new user', (done) => {
      const newUser = { name: 'Bob', email: 'bob@test.com' };
      const createdUser = { id: 3, ...newUser };

      service.createUser(newUser).subscribe({
        next: (user) => {
          expect(user).toEqual(createdUser);
          done();
        },
        error: done.fail
      });

      const req = httpMock.expectOne(`${environment.apiUrl}/users`);
      expect(req.request.method).toBe('POST');
      expect(req.request.body).toEqual(newUser);
      req.flush(createdUser);
    });
  });
});
```
# Bản Tổng Hợp Kiến Thức Angular Toàn Diện - Production Ready

---

## 1. Core Concepts - Nền Tảng Angular

### 1.1 Components

```typescript
// src/app/user/user.component.ts
import { Component, Input, Output, EventEmitter, OnInit, OnDestroy, ChangeDetectionStrategy, ChangeDetectorRef } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-user',
  standalone: true,
  imports: [CommonModule],
  templateUrl: './user.component.html',
  styleUrls: ['./user.component.scss'],
  changeDetection: ChangeDetectionStrategy.OnPush, // Performance optimization
})
export class UserComponent implements OnInit, OnDestroy {
  @Input() userId!: string;
  @Input() userData!: User;
  
  @Output() userSelected = new EventEmitter<User>();
  @Output() userDeleted = new EventEmitter<string>();

  private destroy$ = new Subject<void>();

  constructor(
    private cdr: ChangeDetectorRef,
    private userService: UserService
  ) {}

  ngOnInit(): void {
    this.loadUserData();
    
    // Subscribe với takeUntil pattern để tránh memory leaks
    this.userService.getUser(this.userId)
      .pipe(takeUntil(this.destroy$))
      .subscribe(user => {
        this.userData = user;
        this.cdr.markForCheck(); // Với OnPush strategy
      });
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }

  selectUser(user: User): void {
    this.userSelected.emit(user);
  }

  deleteUser(id: string): void {
    this.userDeleted.emit(id);
  }
}
```

### 1.2 Modules

```typescript
// src/app/features/dashboard/dashboard.module.ts
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { RouterModule, Routes } from '@angular/router';

import { DashboardComponent } from './dashboard.component';
import { SharedModule } from '../../shared/shared.module';

const routes: Routes = [
  { path: '', component: DashboardComponent }
];

@NgModule({
  declarations: [
    DashboardComponent,
    // Các component thuộc module này
  ],
  imports: [
    CommonModule,
    SharedModule,
    RouterModule.forChild(routes)
  ],
  exports: [
    DashboardComponent // Export để module khác có thể sử dụng
  ]
})
export class DashboardModule {}
```

### 1.3 Services & Dependency Injection

```typescript
// src/app/core/services/api.service.ts
import { Injectable, Inject, Optional } from '@angular/core';
import { HttpClient, HttpHeaders, HttpParams, HttpErrorResponse } from '@angular/common/http';
import { Observable, throwError } from 'rxjs';
import { retry, catchError, map, timeout } from 'rxjs/operators';
import { APP_CONFIG, AppConfig } from '../../config/app.config';

@Injectable({
  providedIn: 'root' // Singleton toàn app hoặc 'any' | module
})
export class ApiService {
  private baseUrl: string;

  constructor(
    private http: HttpClient,
    @Inject(APP_CONFIG) private config: AppConfig,
    @Optional() private logger: LoggerService // Optional dependency
  ) {
    this.baseUrl = this.config.apiUrl;
  }

  get<T>(endpoint: string, params?: Record<string, string>): Observable<T> {
    let httpParams = new HttpParams();
    if (params) {
      Object.keys(params).forEach(key => {
        httpParams = httpParams.set(key, params[key]);
      });
    }

    return this.http.get<T>(`${this.baseUrl}${endpoint}`, {
      params: httpParams,
      headers: new HttpHeaders({
        'Content-Type': 'application/json'
      })
    }).pipe(
      retry(1), // Retry 1 lần nếu fail
      timeout(30000), // 30s timeout
      catchError(this.handleError.bind(this))
    );
  }

  post<T>(endpoint: string, body: any): Observable<T> {
    return this.http.post<T>(`${this.baseUrl}${endpoint}`, body)
      .pipe(catchError(this.handleError.bind(this)));
  }

  private handleError(error: HttpErrorResponse): Observable<never> {
    let errorMessage = '';
    
    if (error.error instanceof ErrorEvent) {
      // Client-side error
      errorMessage = `Client Error: ${error.error.message}`;
    } else {
      // Server-side error
      errorMessage = `Server Error Code: ${error.status}\nMessage: ${error.message}`;
      
      if (error.status === 401) {
        // Handle unauthorized - redirect to login
        this.handleUnauthorized();
      } else if (error.status === 403) {
        // Handle forbidden
        this.handleForbidden();
      }
    }

    this.logger?.error(errorMessage, error);
    return throwError(() => new Error(errorMessage));
  }

  private handleUnauthorized(): void {
    // Logic xử lý unauthorized
  }

  private handleForbidden(): void {
    // Logic xử lý forbidden
  }
}
```

### 1.4 Routing

```typescript
// src/app/app-routing.module.ts
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';
import { AuthGuard } from './core/guards/auth.guard';
import { RoleGuard } from './core/guards/role.guard';
import { PreloadSelectedModules } from './core/strategies/custom-preloading.strategy';

const routes: Routes = [
  {
    path: '',
    redirectTo: '/dashboard',
    pathMatch: 'full'
  },
  {
    path: 'auth',
    loadChildren: () => import('./features/auth/auth.module').then(m => m.AuthModule),
    data: { preload: true }
  },
  {
    path: 'dashboard',
    loadChildren: () => import('./features/dashboard/dashboard.module').then(m => m.DashboardModule),
    canActivate: [AuthGuard],
    canLoad: [AuthGuard] // Lazy loading protection
  },
  {
    path: 'admin',
    loadChildren: () => import('./features/admin/admin.module').then(m => m.AdminModule),
    canActivate: [AuthGuard, RoleGuard],
    data: { roles: ['admin'], preload: false }
  },
  {
    path: '**',
    loadComponent: () => import('./shared/components/not-found/not-found.component').then(m => m.NotFoundComponent)
  }
];

@NgModule({
  imports: [RouterModule.forRoot(routes, {
    preloadingStrategy: PreloadSelectedModules,
    scrollPositionRestoration: 'enabled',
    anchorScrolling: 'enabled',
    onSameUrlNavigation: 'reload'
  })],
  exports: [RouterModule]
})
export class AppRoutingModule {}

// Custom Preloading Strategy
// src/app/core/strategies/custom-preloading.strategy.ts
import { Injectable } from '@angular/core';
import { PreloadingStrategy, Route } from '@angular/router';
import { Observable, of } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class PreloadSelectedModules implements PreloadingStrategy {
  preload(route: Route, load: () => Observable<any>): Observable<any> {
    return route.data?.['preload'] ? load() : of(null);
  }
}
```

### 1.5 Forms - Template-driven & Reactive

**Template-driven Form:**

```typescript
// template-driven.component.ts
import { Component, ViewChild } from '@angular/core';
import { NgForm } from '@angular/forms';

@Component({
  selector: 'app-template-form',
  template: `
    <form #userForm="ngForm" (ngSubmit)="onSubmit(userForm)" novalidate>
      <div>
        <label for="email">Email</label>
        <input 
          id="email" 
          name="email" 
          type="email" 
          [(ngModel)]="model.email"
          #email="ngModel"
          required
          email
          [class.is-invalid]="email.invalid && email.touched"
        >
        <div *ngIf="email.errors?.['required'] && email.touched" class="error">
          Email is required
        </div>
      </div>
      
      <div>
        <label for="phone">Phone</label>
        <input 
          id="phone" 
          name="phone" 
          type="tel" 
          [(ngModel)]="model.phone"
          #phone="ngModel"
          required
          pattern="^[0-9]{10}$"
          [class.is-invalid]="phone.invalid && phone.touched"
        >
      </div>

      <select name="country" [(ngModel)]="model.country" #country="ngModel" required>
        <option [ngValue]="null" disabled>Select country</option>
        <option *ngFor="let c of countries" [value]="c.code">{{c.name}}</option>
      </select>

      <button type="submit" [disabled]="userForm.invalid">Submit</button>
    </form>
  `
})
export class TemplateFormComponent {
  @ViewChild('userForm') userForm!: NgForm;
  
  model = { email: '', phone: '', country: null };
  countries = [
    { code: 'US', name: 'United States' },
    { code: 'VN', name: 'Vietnam' },
    { code: 'UK', name: 'United Kingdom' }
  ];

  onSubmit(form: NgForm): void {
    if (form.valid) {
      console.log('Form Submitted:', form.value);
    }
  }

  // Manual validation trigger
  validateForm(): boolean {
    if (this.userForm) {
      Object.keys(this.userForm.controls).forEach(key => {
        this.userForm.controls[key].markAsTouched();
      });
    }
    return this.userForm?.valid ?? false;
  }
}
```

**Reactive Form:**

```typescript
// reactive-form.component.ts
import { Component, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators, AbstractControl, ValidationErrors } from '@angular/forms';
import { forbiddenNameValidator } from './validators/forbidden-name.validator';
import { crossFieldValidator } from './validators/cross-field.validator';

@Component({
  selector: 'app-reactive-form',
  template: `
    <form [formGroup]="userForm" (ngSubmit)="onSubmit()">
      <div formGroupName="name">
        <input formControlName="firstName" placeholder="First Name">
        <div *ngIf="userForm.get('name.firstName')?.errors?.['required'] && 
                     userForm.get('name.firstName')?.touched">
          First name is required
        </div>
        
        <input formControlName="lastName" placeholder="Last Name">
      </div>

      <input formControlName="email" type="email">
      <div *ngIf="userForm.get('email')?.errors?.['email']">
        Invalid email format
      </div>

      <div formArrayName="aliases">
        <div *ngFor="let alias of aliases.controls; let i=index">
          <input [formControlName]="i" placeholder="Alias {{i + 1}}">
          <button type="button" (click)="removeAlias(i)">Remove</button>
        </div>
        <button type="button" (click)="addAlias()">Add Alias</button>
      </div>

      <div formGroupName="address">
        <input formControlName="street" placeholder="Street">
        <input formControlName="city" placeholder="City">
        <input formControlName="zip" placeholder="Zip Code">
      </div>

      <button type="submit" [disabled]="userForm.invalid">Submit</button>
    </form>

    <p>Form Status: {{ userForm.status }}</p>
    <p>Form Values: {{ userForm.value | json }}</p>
  `
})
export class ReactiveFormComponent implements OnInit {
  userForm!: FormGroup;

  constructor(private fb: FormBuilder) {}

  ngOnInit(): void {
    this.userForm = this.fb.group({
      name: this.fb.group({
        firstName: ['', [Validators.required, Validators.minLength(2)]],
        lastName: ['', [Validators.required]]
      }),
      email: ['', [Validators.required, Validators.email]],
      aliases: this.fb.array([this.fb.control('')]),
      address: this.fb.group({
        street: ['', Validators.required],
        city: [''],
        zip: ['', [Validators.required, Validators.pattern(/^\d{5}$/)]]
      })
    }, { 
      validators: crossFieldValidator,
      updateOn: 'blur' // Validation on blur instead of on change
    });
  }

  get aliases(): FormArray {
    return this.userForm.get('aliases') as FormArray;
  }

  addAlias(): void {
    this.aliases.push(this.fb.control(''));
  }

  removeAlias(i: number): void {
    this.aliases.removeAt(i);
  }

  onSubmit(): void {
    if (this.userForm.valid) {
      console.log('Form Submitted:', this.userForm.value);
    } else {
      this.markAllAsTouched();
    }
  }

  private markAllAsTouched(): void {
    Object.keys(this.userForm.controls).forEach(key => {
      const control = this.userForm.get(key);
      control?.markAsTouched();
      control?.markAsDirty();
    });
  }

  // Update form value dynamically
  patchFormData(userData: User): void {
    this.userForm.patchValue(userData);
    // Hoặc setValue(userData) để set tất cả fields
  }

  resetForm(): void {
    this.userForm.reset();
    this.userForm.markAsUntouched();
    this.userForm.markAsPristine();
  }
}

// Custom Validator
// src/app/validators/forbidden-name.validator.ts
import { AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';

export function forbiddenNameValidator(nameRe: RegExp): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const forbidden = nameRe.test(control.value);
    return forbidden ? { forbiddenName: { value: control.value } } : null;
  };
}

// Cross-field Validator
// src/app/validators/cross-field.validator.ts
import { AbstractControl, ValidationErrors } from '@angular/forms';

export function crossFieldValidator(group: AbstractControl): ValidationErrors | null {
  const password = group.get('password')?.value;
  const confirmPassword = group.get('confirmPassword')?.value;
  
  if (password && confirmPassword && password !== confirmPassword) {
    return { passwordMismatch: true };
  }
  return null;
}
```

### 1.6 Directives

```typescript
// highlight.directive.ts
import { Directive, ElementRef, Input, OnChanges, Renderer2 } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
  standalone: true
})
export class HighlightDirective implements OnChanges {
  @Input() appHighlight = '';
  @Input() defaultColor = 'yellow';

  constructor(private el: ElementRef, private renderer: Renderer2) {}

  ngOnChanges(): void {
    this.renderer.setStyle(this.el.nativeElement, 'background-color', 
      this.appHighlight || this.defaultColor);
  }
}

// Structural Directive
// src/app/directives/if-not.directive.ts
import { Directive, Input, TemplateRef, ViewContainerRef } from '@angular/core';

@Directive({
  selector: '[appIfNot]'
})
export class IfNotDirective {
  private hasView = false;

  constructor(
    private templateRef: TemplateRef<any>,
    private viewContainer: ViewContainerRef
  ) {}

  @Input() set appIfNot(condition: boolean) {
    if (!condition && !this.hasView) {
      this.viewContainer.createEmbeddedView(this.templateRef);
      this.hasView = true;
    } else if (condition && this.hasView) {
      this.viewContainer.clear();
      this.hasView = false;
    }
  }
}
```

### 1.7 Pipes

```typescript
// src/app/pipes/filter.pipe.ts
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
  name: 'filter',
  pure: false // Impure pipe - recomputes on every change (performance impact)
})
export class FilterPipe implements PipeTransform {
  transform<T>(items: T[], filterFn: (item: T) => boolean): T[] {
    if (!items) return [];
    return items.filter(filterFn);
  }
}

// Date pipe với timezone
// Built-in pipes: DatePipe, UpperCasePipe, LowerCasePipe, CurrencyPipe, DecimalPipe, PercentPipe, AsyncPipe, JSONPipe

// Sử dụng trong template
// {{ today | date:'fullDate':'+0700':'vi-VN' }}
// {{ amount | currency:'VND':'symbol':'1.0-0':'vi-VN' }}
// {{ name | uppercase }}
// {{ user$ | async | json }}
```

---

## 2. Angular CLI & Project Structure

### 2.1 Essential CLI Commands

```bash
# Create new project
ng new my-app --routing --style=scss --strict --standalone=false --ssr=false

# Generate components, services, modules, etc.
ng generate component features/users --module=users --export --skip-tests
ng generate service core/services/user --skip-tests
ng generate module features/products --routing
ng generate guard core/guards/auth
ng generate interceptor core/interceptors/token
ng generate directive shared/directives/hover
ng generate pipe shared/pipes/filter
ng generate resolver features/users/user.resolver

# Build
ng build --configuration=production --optimization
ng build --configuration=staging

# Serve
ng serve --port=4200 --open --live-reload

# Testing
ng test --watch=false --code-coverage
ng e2e --configuration=production

# Update Angular
ng update @angular/core @angular/cli
npx @angular/cli@latest update

# Add libraries
ng add @angular/material
ng add @ngrx/store
ng add @angular/pwa
```

### 2.2 Project Structure (Scalable Architecture)

```
src/
├── app/
│   ├── core/                           # Singleton services, guards, interceptors
│   │   ├── auth/
│   │   │   ├── auth.service.ts
│   │   │   ├── auth.guard.ts
│   │   │   └── auth.interceptor.ts
│   │   ├── services/
│   │   │   ├── api.service.ts
│   │   │   └── storage.service.ts
│   │   └── core.module.ts
│   │
│   ├── shared/                         # Shared components, directives, pipes
│   │   ├── components/
│   │   │   ├── loading/
│   │   │   ├── modal/
│   │   │   ├── table/
│   │   │   └── form-field/
│   │   ├── directives/
│   │   ├── pipes/
│   │   └── shared.module.ts
│   │
│   ├── features/                       # Feature modules (lazy loaded)
│   │   ├── dashboard/
│   │   │   ├── dashboard.component.ts
│   │   │   ├── dashboard.module.ts
│   │   │   └── dashboard-routing.module.ts
│   │   ├── users/
│   │   │   ├── components/
│   │   │   ├── services/
│   │   │   ├── models/
│   │   │   ├── users.module.ts
│   │   │   └── users-routing.module.ts
│   │   └── products/
│   │
│   ├── layouts/                        # Layout components
│   │   ├── main-layout/
│   │   └── auth-layout/
│   │
│   ├── app.component.ts
│   ├── app.module.ts
│   └── app-routing.module.ts
│
├── assets/
│   ├── images/
│   ├── i18n/
│   └── icons/
│
├── environments/                        # Environment configurations
│   ├── environment.ts
│   └── environment.prod.ts
│
├── styles/
│   ├── _variables.scss
│   ├── _mixins.scss
│   ├── _functions.scss
│   └── styles.scss
│
└── theme/                              # Angular Material custom theme
    └── theme.scss
```

### 2.3 Build Configuration

```typescript
// angular.json production configuration
{
  "projects": {
    "my-app": {
      "architect": {
        "build": {
          "configurations": {
            "production": {
              "budgets": [
                {
                  "type": "initial",
                  "maximumWarning": "500kb",
                  "maximumError": "1mb"
                },
                {
                  "type": "anyComponentStyle",
                  "maximumWarning": "2kb",
                  "maximumError": "4kb"
                }
              ],
              "optimization": true,
              "outputHashing": "all",
              "sourceMap": false,
              "namedChunks": false,
              "aot": true,
              "extractLicenses": true,
              "vendorChunk": true,
              "buildOptimizer": true
            },
            "staging": {
              "fileReplacements": [
                {
                  "replace": "src/environments/environment.ts",
                  "with": "src/environments/environment.staging.ts"
                }
              ]
            }
          }
        },
        "serve": {
          "configurations": {
            "production": {
              "browserTarget": "my-app:build:production"
            }
          }
        }
      }
    }
  }
}
```

```typescript
// environment.ts
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api',
  appVersion: '1.0.0-dev',
  appInsightsKey: ''
};

// environment.prod.ts
export const environment = {
  production: true,
  apiUrl: 'https://api.production.com/api',
  appVersion: '1.0.0',
  appInsightsKey: 'your-key'
};
```

---

## 3. State Management - RxJS Patterns

### 3.1 Observables & Subscriptions

```typescript
// src/app/core/services/data.service.ts
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { BehaviorSubject, Observable, Subject, ReplaySubject, interval, of, throwError } from 'rxjs';
import { map, filter, switchMap, debounceTime, distinctUntilChanged, takeUntil, retry, 
         shareReplay, catchError, tap, finalize } from 'rxjs/operators';

@Injectable({ providedIn: 'root' })
export class DataService {
  // Subject - multicast values
  private dataSubject = new Subject<any>();
  data$ = this.dataSubject.asObservable();

  // BehaviorSubject - holds current value
  private userStateSubject = new BehaviorSubject<UserState>({
    isLoggedIn: false,
    user: null,
    loading: false
  });
  userState$ = this.userStateSubject.asObservable();

  // ReplaySubject - replays last N values to new subscribers
  private notificationSubject = new ReplaySubject<Notification>(3);

  // Computed state from BehaviorSubject
  isLoggedIn$ = this.userState$.pipe(map(state => state.isLoggedIn));
  currentUser$ = this.userState$.pipe(map(state => state.user));

  // Example stream with operators
  searchResults$ = this.searchTerm$.pipe(
    debounceTime(300),
    distinctUntilChanged(),
    filter(term => term.length >= 3),
    switchMap(term => this.http.get(`/api/search?q=${term}`)),
    retry(3),
    catchError(error => {
      console.error('Search error:', error);
      return of({ results: [], error: true });
    }),
    shareReplay(1) // Cache last result
  );

  // Multicasting with shareReplay
  private expensiveData$ = this.http.get('/api/data').pipe(
    shareReplay(1) // Single subscription, cached
  );

  // Cleanup pattern - takeUntil
  private destroy$ = new Subject<void>();

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }

  getData(): Observable<any> {
    return this.expensiveData$.pipe(takeUntil(this.destroy$));
  }
}
```

### 3.2 HTTP Client Implementation

```typescript
// src/app/core/services/api.service.ts
import { Injectable } from '@angular/core';
import { HttpClient, HttpHeaders, HttpParams, HttpEvent, HttpInterceptor } from '@angular/common/http';
import { Observable } from 'rxjs';
import { timeout, retry, catchError, finalize } from 'rxjs/operators';

@Injectable({ providedIn: 'root' })
export class ApiService {
  constructor(private http: HttpClient) {}

  // GET with query params
  get<T>(url: string, params?: Record<string, string | number | boolean>): Observable<T> {
    let httpParams = new HttpParams();
    if (params) {
      Object.entries(params).forEach(([key, value]) => {
        httpParams = httpParams.set(key, String(value));
      });
    }

    return this.http.get<T>(url, { params: httpParams }).pipe(
      retry({ count: 3, delay: 1000 }),
      catchError(this.handleError)
    );
  }

  // POST
  post<T>(url: string, body: any): Observable<T> {
    return this.http.post<T>(url, body).pipe(catchError(this.handleError));
  }

  // PUT
  put<T>(url: string, body: any): Observable<T> {
    return this.http.put<T>(url, body).pipe(catchError(this.handleError));
  }

  // PATCH
  patch<T>(url: string, body: any): Observable<T> {
    return this.http.patch<T>(url, body).pipe(catchError(this.handleError));
  }

  // DELETE
  delete<T>(url: string): Observable<T> {
    return this.http.delete<T>(url).pipe(catchError(this.handleError));
  }

  // File upload with progress
  uploadFile<T>(url: string, file: File): Observable<{ progress: number, data: T }> {
    const formData = new FormData();
    formData.append('file', file);

    return new Observable(observer => {
      const xhr = new XMLHttpRequest();
      
      xhr.upload.onprogress = (event) => {
        if (event.lengthComputable) {
          const progress = (event.loaded / event.total) * 100;
          observer.next({ progress, data: null as any });
        }
      };

      xhr.onload = () => {
        if (xhr.status >= 200 && xhr.status < 300) {
          observer.next({ progress: 100, data: JSON.parse(xhr.responseText) });
          observer.complete();
        } else {
          observer.error(new Error(`Upload failed: ${xhr.status}`));
        }
      };

      xhr.onerror = () => observer.error(new Error('Network error'));

      xhr.open('POST', url);
      xhr.send(formData);

      return () => xhr.abort();
    });
  }

  private handleError(error: any): Observable<never> {
    // Error handling logic
    return throwError(() => error);
  }
}
```

### 3.3 HTTP Interceptors

```typescript
// token.interceptor.ts
import { Injectable } from '@angular/core';
import { HttpRequest, HttpHandler, HttpEvent, HttpInterceptor, HttpErrorResponse } from '@angular/common/http';
import { Observable, throwError } from 'rxjs';
import { catchError } from 'rxjs/operators';
import { AuthService } from '../services/auth.service';
import { Router } from '@angular/router';

@Injectable()
export class TokenInterceptor implements HttpInterceptor {
  constructor(
    private authService: AuthService,
    private router: Router
  ) {}

  intercept(request: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    // Skip token for public endpoints
    if (this.isPublicEndpoint(request.url)) {
      return next.handle(request);
    }

    const token = this.authService.getToken();
    if (token) {
      request = this.addToken(request, token);
    }

    return next.handle(request).pipe(
      catchError((error: HttpErrorResponse) => {
        if (error.status === 401) {
          this.authService.refreshToken().pipe(
            catchError(() => {
              this.authService.logout();
              this.router.navigate(['/auth/login']);
              return throwError(() => error);
            })
          ).subscribe(newToken => {
            // Retry with new token
            request = this.addToken(request, newToken);
            return next.handle(request);
          });
        }
        return throwError(() => error);
      })
    );
  }

  private addToken(request: HttpRequest<any>, token: string): HttpRequest<any> {
    return request.clone({
      setHeaders: {
        Authorization: `Bearer ${token}`
      }
    });
  }

  private isPublicEndpoint(url: string): boolean {
    const publicUrls = ['/auth/login', '/auth/register', '/public/'];
    return publicUrls.some(pattern => url.includes(pattern));
  }
}

// loading.interceptor.ts
@Injectable()
export class LoadingInterceptor implements HttpInterceptor {
  private requests: HttpRequest<any>[] = [];

  constructor(private loadingService: LoadingService) {}

  intercept(request: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    this.requests.push(request);
    this.loadingService.show();

    return next.handle(request).pipe(
      finalize(() => {
        this.removeRequest(request);
        if (this.requests.length === 0) {
          this.loadingService.hide();
        }
      })
    );
  }

  private removeRequest(request: HttpRequest<any>): void {
    const index = this.requests.indexOf(request);
    if (index >= 0) {
      this.requests.splice(index, 1);
    }
  }
}
```

```typescript
// app.module.ts (or app.config.ts for standalone)
providers: [
  { provide: HTTP_INTERCEPTORS, useClass: TokenInterceptor, multi: true },
  { provide: HTTP_INTERCEPTORS, useClass: LoadingInterceptor, multi: true },
  { provide: API_BASE_URL, useValue: environment.apiUrl }
]
```

### 3.4 NgRx Store (Optional but Recommended for Complex State)

```typescript
// counter.actions.ts
import { createAction, props } from '@ngrx/store';

export const increment = createAction('[Counter] Increment');
export const decrement = createAction('[Counter] Decrement');
export const setValue = createAction('[Counter] Set Value', props<{ value: number }>());

// counter.reducer.ts
import { createReducer, on } from '@ngrx/store';
import * as CounterActions from './counter.actions';

export interface CounterState {
  count: number;
}

export const initialState: CounterState = { count: 0 };

export const counterReducer = createReducer(
  initialState,
  on(CounterActions.increment, state => ({ ...state, count: state.count + 1 })),
  on(CounterActions.decrement, state => ({ ...state, count: state.count - 1 })),
  on(CounterActions.setValue, (state, { value }) => ({ ...state, count: value }))
);

// counter.selectors.ts
import { createFeatureSelector, createSelector } from '@ngrx/store';
import { CounterState } from './counter.reducer';

export const selectCounterState = createFeatureSelector<CounterState>('counter');
export const selectCount = createSelector(selectCounterState, state => state.count);
```

---

## 4. Best Practices & Architecture

### 4.1 Component Architecture

```typescript
// Smart/Dumb Component Pattern

// Dumb/Presentational Component
@Component({
  selector: 'app-user-list',
  template: `
    <div class="user-list">
      <h2>{{ title }}</h2>
      <div *ngFor="let user of users" class="user-item">
        <app-user-card [user]="user" (select)="onUserSelect($event)"></app-user-card>
      </div>
    </div>
  `,
  inputs: ['users', 'title'],
  outputs: ['userSelected']
})
export class UserListComponent {
  @Input() users: User[] = [];
  @Input() title = 'Users';
  
  @Output() userSelected = new EventEmitter<User>();

  onUserSelect(user: User): void {
    this.userSelected.emit(user);
  }
}

// Smart/Container Component
@Component({
  selector: 'app-user-list-container',
  template: `
    <app-user-list
      [users]="users$ | async"
      [title]="'Active Users'"
      (userSelected)="onUserSelected($event)"
    ></app-user-list>
  `
})
export class UserListContainerComponent {
  users$ = this.userService.getUsers();

  constructor(private userService: UserService) {}

  onUserSelected(user: User): void {
    console.log('Selected:', user);
  }
}
```

### 4.2 Lazy Loading

```typescript
// app-routing.module.ts
const routes: Routes = [
  // Full lazy loading
  {
    path: 'users',
    loadChildren: () => import('./features/users/users.module').then(m => m.UsersModule)
  },
  
  // Preloading with delay
  {
    path: 'products',
    loadChildren: () => import('./features/products/products.module').then(m => m.ProductsModule),
    data: { preload: true, delay: 2000 }
  },

  // Standalone component lazy loading
  {
    path: 'orders',
    loadComponent: () => import('./features/orders/orders.component').then(c => c.OrdersComponent)
  }
];

// Custom preloading với delay
@Injectable({ providedIn: 'root' })
export class PreloadWithDelay implements PreloadingStrategy {
  preload(route: Route, load: () => Observable<any>): Observable<any> {
    if (route.data?.['preload'] && route.data?.['delay']) {
      return timer(route.data['delay']).pipe(
        switchMap(() => load())
      );
    }
    return of(null);
  }
}
```

### 4.3 Route Guards

```typescript
// auth.guard.ts
@Injectable({ providedIn: 'root' })
export class AuthGuard implements CanActivate, CanLoad {
  constructor(
    private authService: AuthService,
    private router: Router
  ) {}

  canActivate(route: ActivatedRouteSnapshot, state: RouterStateSnapshot): boolean {
    if (this.authService.isAuthenticated()) {
      return true;
    }
    this.router.navigate(['/auth/login'], { 
      queryParams: { returnUrl: state.url } 
    });
    return false;
  }

  canLoad(route: Route): boolean {
    return this.canActivate(null as any, null as any);
  }
}

// role.guard.ts
@Injectable({ providedIn: 'root' })
export class RoleGuard implements CanActivate {
  constructor(private authService: AuthService) {}

  canActivate(route: ActivatedRouteSnapshot): boolean {
    const requiredRoles = route.data['roles'] as string[];
    const userRoles = this.authService.getUserRoles();
    
    return requiredRoles.some(role => userRoles.includes(role));
  }
}

// usage in routing
{
  path: 'admin',
  loadChildren: () => import('./admin/admin.module').then(m => m.AdminModule),
  canActivate: [AuthGuard, RoleGuard],
  data: { roles: ['admin'] }
}
```

### 4.4 Performance Optimization

```typescript
// 1. OnPush Change Detection
@Component({
  selector: 'app-user',
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class UserComponent {
  // Khi dùng OnPush, cần gọi markForCheck() sau khi cập nhật từ async operations
}

// 2. TrackBy cho ngFor
@Component({
  template: `
    <div *ngFor="let user of users; trackBy: trackByUserId">
      {{ user.name }}
    </div>
  `
})
export class UserListComponent {
  users: User[] = [];

  trackByUserId(index: number, user: User): string {
    return user.id; // Unique identifier
  }
}

// 3. Lazy loading images
@Component({
  template: `
    <img [src]="imageUrl" loading="lazy" alt="image">
  `
})

// 4. Virtual scrolling cho large lists
import { ScrollingModule } from '@angular/cdk/scrolling';

@Component({
  imports: [ScrollingModule],
  template: `
    <cdk-virtual-scroll-viewport itemSize="50" class="viewport">
      <div *cdkVirtualFor="let item of items" class="item">{{ item }}</div>
    </cdk-virtual-scroll-viewport>
  `
})

// 5. Memoized pipes
@Pipe({ name: 'summary', pure: true })
export class SummaryPipe implements PipeTransform {
  private cache = new Map<string, string>();

  transform(value: string, maxLength: number = 50): string {
    const key = `${value}-${maxLength}`;
    if (this.cache.has(key)) {
      return this.cache.get(key)!;
    }
    
    const result = value.length > maxLength 
      ? value.substring(0, maxLength) + '...' 
      : value;
    
    this.cache.set(key, result);
    return result;
  }
}

// 6. Unsubscribe with takeUntilDestroyed (Angular 16+)
import { DestroyRef, inject } from '@angular/core';

@Component({
  selector: 'app-user-list',
  template: `<div *ngFor="let user of users">{{ user.name }}</div>`
})
export class UserListComponent {
  private destroyRef = inject(DestroyRef);
  
  ngOnInit(): void {
    const subscription = this.userService.getUsers().subscribe();
    
    this.destroyRef.onDestroy(() => {
      subscription.unsubscribe();
    });
  }
}

// 7. AOT Compilation
// AOT enabled by default in production builds
// Ahead-of-Time compilation compiles templates at build time
// Benefits: Faster rendering, smaller bundle size, security

// 8. Web Workers for heavy computation
// offload.ts
addEventListener('message', ({ data }) => {
  const result = heavyComputation(data);
  postMessage(result);
});
```

---

## 6. Security

### 6.1 XSS Protection

```typescript
// Angular automatic XSS protection
// Sanitization (bypassSecurityTrustHtml, bypassSecurityTrustScript, etc.)
import { DomSanitizer, SafeHtml, SafeResourceUrl } from '@angular/platform-browser';

@Component({ selector: 'app-safe-content' })
export class SafeContentComponent {
  constructor(private sanitizer: DomSanitizer) {}

  getSafeHtml(html: string): SafeHtml {
    return this.sanitizer.bypassSecurityTrustHtml(html);
  }

  getSafeUrl(url: string): SafeResourceUrl {
    return this.sanitizer.bypassSecurityTrustResourceUrl(url);
  }
}

// Content Security Policy (CSP) headers
// server.js (Express)
app.use((req, res, next) => {
  res.setHeader('Content-Security-Policy', 
    "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'");
  next();
});

// HTTP Interceptor for security headers
@Injectable()
export class SecurityHeadersInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const secureReq = req.clone({
      setHeaders: {
        'X-Content-Type-Options': 'nosniff',
        'X-Frame-Options': 'DENY',
        'X-XSS-Protection': '1; mode=block',
        'Referrer-Policy': 'strict-origin-when-cross-origin'
      }
    });
    return next.handle(secureReq);
  }
}
```

### 6.2 Authentication & Authorization

```typescript
// auth.service.ts
@Injectable({ providedIn: 'root' })
export class AuthService {
  private readonly TOKEN_KEY = 'auth_token';
  private readonly REFRESH_TOKEN_KEY = 'refresh_token';

  constructor(
    private http: HttpClient,
    private router: Router
  ) {}

  login(credentials: { email: string; password: string }): Observable<AuthResponse> {
    return this.http.post<AuthResponse>('/api/auth/login', credentials).pipe(
      tap(response => this.storeTokens(response))
    );
  }

  logout(): void {
    localStorage.removeItem(this.TOKEN_KEY);
    localStorage.removeItem(this.REFRESH_TOKEN_KEY);
    this.router.navigate(['/auth/login']);
  }

  getToken(): string | null {
    return localStorage.getItem(this.TOKEN_KEY);
  }

  refreshToken(): Observable<AuthResponse> {
    const refreshToken = localStorage.getItem(this.REFRESH_TOKEN_KEY);
    return this.http.post<AuthResponse>('/api/auth/refresh', { refreshToken }).pipe(
      tap(response => this.storeTokens(response))
    );
  }

  isAuthenticated(): boolean {
    const token = this.getToken();
    if (!token) return false;
    
    try {
      const decoded = this.jwtHelper.decodeToken(token);
      return decoded.exp > Date.now() / 1000;
    } catch {
      return false;
    }
  }

  private storeTokens(response: AuthResponse): void {
    localStorage.setItem(this.TOKEN_KEY, response.token);
    localStorage.setItem(this.REFRESH_TOKEN_KEY, response.refreshToken);
  }
}

// JWT Helper (using jwt-decode or similar)
import { jwtDecode } from 'jwt-decode';

@Injectable({ providedIn: 'root' })
export class JwtHelperService {
  decodeToken(token: string): any {
    return jwtDecode(token);
  }

  getUserId(token: string): string {
    const decoded = this.decodeToken(token);
    return decoded.sub || decoded.userId;
  }

  getRoles(token: string): string[] {
    const decoded = this.decodeToken(token);
    return decoded.roles || decoded.realm_access?.roles || [];
  }

  isTokenExpired(token: string): boolean {
    try {
      const decoded = this.decodeToken(token);
      return decoded.exp < Date.now() / 1000;
    } catch {
      return true;
    }
  }
}
```

### 6.3 Route Guards Implementation

```typescript
// auth.guard.ts (Standalone)
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthService } from '../services/auth.service';

export const authGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);

  if (authService.isAuthenticated()) {
    return true;
  }

  router.navigate(['/auth/login'], {
    queryParams: { returnUrl: state.url }
  });
  return false;
};

// role.guard.ts
export const roleGuard = (requiredRoles: string[]): CanActivateFn => {
  return (route, state) => {
    const authService = inject(AuthService);
    const router = inject(Router);
    const userRoles = authService.getRoles();

    const hasRole = requiredRoles.some(role => userRoles.includes(role));
    
    if (!hasRole) {
      router.navigate(['/unauthorized']);
    }
    
    return hasRole;
  };
};

// Usage in routes
export const routes: Routes = [
  {
    path: 'dashboard',
    loadComponent: () => import('./dashboard.component').then(m => m.DashboardComponent),
    canActivate: [authGuard]
  },
  {
    path: 'admin',
    loadComponent: () => import('./admin.component').then(m => m.AdminComponent),
    canActivate: [authGuard, roleGuard(['admin', 'super-admin'])]
  }
];
```

---

## 7. Modern Angular Features

### 7.1 Standalone Components

```typescript
// Standalone component (Angular 14+)
@Component({
  selector: 'app-user-card',
  standalone: true,
  imports: [CommonModule, RouterLink, DatePipe],
  template: `
    <div class="card">
      <h3>{{ user.name }}</h3>
      <p>{{ user.email }}</p>
      <a [routerLink]="['/users', user.id]">View Profile</a>
      <small>Joined: {{ user.createdAt | date:'mediumDate' }}</small>
    </div>
  `,
  styles: [`
    .card { padding: 16px; border: 1px solid #ddd; }
  `]
})
export class UserCardComponent {
  @Input() user!: User;
}

// Standalone Service
@Injectable({ providedIn: 'root' })
export class UserService {
  // service implementation
}

// Standalone Directive
@Directive({
  selector: '[appHighlight]',
  standalone: true,
  host: {
    '(mouseenter)': 'onMouseEnter()',
    '(mouseleave)': 'onMouseLeave()'
  }
})
export class HighlightDirective {
  @Input() appHighlight = 'yellow';

  constructor(private el: ElementRef) {}

  onMouseEnter(): void {
    this.el.nativeElement.style.backgroundColor = this.appHighlight;
  }

  onMouseLeave(): void {
    this.el.nativeElement.style.backgroundColor = '';
  }
}
```

### 7.2 Signals (Angular 16+)

```typescript
import { Component, Signal, signal, computed, effect } from '@angular/core';

@Component({
  selector: 'app-counter',
  template: `
    <p>Count: {{ count() }}</p>
    <p>Doubled: {{ doubled() }}</p>
    <p>Formatted: {{ formatted() }}</p>
    <button (click)="increment()">+</button>
    <button (click)="decrement()">-</button>
    <button (click)="reset()">Reset</button>
  `
})
export class CounterComponent {
  // Basic signal
  count = signal(0);
  
  // Computed signal (derived state)
  doubled = computed(() => this.count() * 2);
  formatted = computed(() => `Count is ${this.count()}`);

  // Effect (side effects)
  constructor() {
    effect(() => {
      console.log('Count changed to:', this.count());
      document.title = `Count: ${this.count()}`;
    });
  }

  increment(): void {
    this.count.update(c => c + 1);
  }

  decrement(): void {
    this.count.update(c => c - 1);
  }

  reset(): void {
    this.count.set(0);
  }
}

// Signal in Service with RxJS interop
@Injectable({ providedIn: 'root' })
export class UserStateService {
  // Signal for state
  private _users = signal<User[]>([]);
  private _loading = signal(false);
  private _error = signal<string | null>(null);

  // Public readonly signals
  readonly users: Signal<User[]> = this._users.asReadonly();
  readonly loading: Signal<boolean> = this._loading.asReadonly();
  readonly error: Signal<string | null> = this._error.asReadonly();

  // Computed signal
  readonly userCount = computed(() => this._users().length);
  readonly hasUsers = computed(() => this._users().length > 0);

  // Update methods
  loadUsers(): void {
    this._loading.set(true);
    this._error.set(null);
    
    this.http.get<User[]>('/api/users').subscribe({
      next: (users) => {
        this._users.set(users);
        this._loading.set(false);
      },
      error: (error) => {
        this._error.set(error.message);
        this._loading.set(false);
      }
    });
  }

  addUser(user: User): void {
    this._users.update(users => [...users, user]);
  }

  removeUser(id: string): void {
    this._users.update(users => users.filter(u => u.id !== id));
  }
}
```

### 7.3 New Control Flow Syntax (@if, @for, @switch)

```typescript
@Component({
  selector: 'app-user-list',
  template: `
    <!-- @if (Angular 17+) -->
    @if (users.length > 0) {
      <div class="user-list">
        @for (user of users; track user.id) {
          <div class="user-item">
            <h4>{{ user.name }}</h4>
            <p>{{ user.email }}</p>
          </div>
        } @empty {
          <p>No users found</p>
        }
      </div>
    } @else if (isLoading) {
      <app-loading-spinner></app-loading-spinner>
    } @else {
      <p>No data available</p>
    }

    <!-- @switch -->
    @switch (user.status) {
      @case ('active') {
        <span class="badge success">Active</span>
      }
      @case ('inactive') {
        <span class="badge warning">Inactive</span>
      }
      @case ('suspended') {
        <span class="badge danger">Suspended</span>
      }
      @default {
        <span class="badge">Unknown</span>
      }
    }
  `
})
export class UserListComponent {
  users: User[] = [];
  isLoading = false;
}
```

### 7.4 Defer Blocks (Angular 17+)

```typescript
@Component({
  selector: 'app-dashboard',
  template: `
    <app-header></app-header>
    
    <!-- Lazy load heavy component -->
    @defer (on viewport) {
      <app-heavy-chart></app-heavy-chart>
    } @placeholder {
      <div class="placeholder">Loading chart...</div>
    } @loading (minimum 200ms) {
      <app-spinner></app-spinner>
    } @error {
      <p>Failed to load chart</p>
    }

    <!-- Defer on interaction -->
    @defer (on interaction; prefetch on hover) {
      <app-comments></app-comments>
    } @placeholder {
      <button>Load Comments</button>
    }

    <!-- Defer on timer -->
    @defer (on timer(5s)) {
      <app-newsletter></app-newsletter>
    }
  `
})
export class DashboardComponent {}
```

---

## 8. Real-world Integration

### 8.1 REST API Integration

```typescript
// api.service.ts - Complete API service
@Injectable({ providedIn: 'root' })
export class ApiService {
  private baseUrl = environment.apiUrl;
  
  constructor(private http: HttpClient) {}

  // GET request
  get<T>(endpoint: string, params?: Record<string, any>): Observable<T> {
    const queryParams = params ? `?${new URLSearchParams(params).toString()}` : '';
    return this.http.get<T>(`${this.baseUrl}${endpoint}${queryParams}`);
  }

  // POST request
  post<T>(endpoint: string, body: any): Observable<T> {
    return this.http.post<T>(`${this.baseUrl}${endpoint}`, body);
  }

  // PUT request
  put<T>(endpoint: string, body: any): Observable<T> {
    return this.http.put<T>(`${this.baseUrl}${endpoint}`, body);
  }

  // PATCH request
  patch<T>(endpoint: string, body: any): Observable<T> {
    return this.http.patch<T>(`${this.baseUrl}${endpoint}`, body);
  }

  // DELETE request
  delete<T>(endpoint: string): Observable<T> {
    return this.http.delete<T>(`${this.baseUrl}${endpoint}`);
  }

  // File upload
  uploadFile<T>(endpoint: string, file: File, metadata?: any): Observable<{ progress: number; data: T }> {
    return new Observable(observer => {
      const formData = new FormData();
      formData.append('file', file);
      
      if (metadata) {
        Object.keys(metadata).forEach(key => {
          formData.append(key, metadata[key]);
        });
      }

      const xhr = new XMLHttpRequest();

      xhr.upload.onprogress = (event) => {
        if (event.lengthComputable) {
          const progress = Math.round((event.loaded / event.total) * 100);
          observer.next({ progress, data: null as any });
        }
      };

      xhr.onload = () => {
        if (xhr.status >= 200 && xhr.status < 300) {
          const data = JSON.parse(xhr.responseText);
          observer.next({ progress: 100, data });
          observer.complete();
        } else {
          observer.error(new Error(`Upload failed: ${xhr.status}`));
        }
      };

      xhr.onerror = () => observer.error(new Error('Network error'));
      xhr.open('POST', `${this.baseUrl}${endpoint}`);
      xhr.setRequestHeader('Authorization', `Bearer ${localStorage.getItem('token')}`);
      xhr.send(formData);

      return () => xhr.abort();
    });
  }

  // Request with retry
  getWithRetry<T>(endpoint: string, retries = 3): Observable<T> {
    return this.http.get<T>(`${this.baseUrl}${endpoint}`).pipe(
      retry({ count: retries, delay: 1000 })
    );
  }
}

// user.service.ts - Domain-specific service
@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(private api: ApiService) {}

  getUsers(page = 1, limit = 10): Observable<PaginatedResponse<User>> {
    return this.api.get<PaginatedResponse<User>>('/users', { page, limit });
  }

  getUser(id: string): Observable<User> {
    return this.api.get<User>(`/users/${id}`);
  }

  createUser(user: CreateUserDto): Observable<User> {
    return this.api.post<User>('/users', user);
  }

  updateUser(id: string, user: UpdateUserDto): Observable<User> {
    return this.api.patch<User>(`/users/${id}`, user);
  }

  deleteUser(id: string): Observable<void> {
    return this.api.delete<void>(`/users/${id}`);
  }

  searchUsers(query: string): Observable<User[]> {
    return this.api.get<User[]>('/users/search', { q: query });
  }
}
```

### 8.2 WebSocket Integration

```typescript
// websocket.service.ts
@Injectable({ providedIn: 'root' })
export class WebSocketService {
  private socket: WebSocket | null = null;
  private reconnectAttempts = 0;
  private maxReconnectAttempts = 5;
  private reconnectDelay = 1000;

  constructor(
    private ngZone: NgZone,
    private toastService: ToastService
  ) {}

  connect(url: string): Observable<any> {
    return new Observable(observer => {
      this.socket = new WebSocket(url);

      this.socket.onopen = () => {
        console.log('WebSocket connected');
        this.reconnectAttempts = 0;
      };

      this.socket.onmessage = (event) => {
        const data = JSON.parse(event.data);
        this.ngZone.run(() => observer.next(data));
      };

      this.socket.onerror = (error) => {
        this.ngZone.run(() => observer.error(error));
      };

      this.socket.onclose = () => {
        console.log('WebSocket disconnected');
        this.handleReconnect(url, observer);
      };

      return () => {
        this.socket?.close();
      };
    });
  }

  send(data: any): void {
    if (this.socket?.readyState === WebSocket.OPEN) {
      this.socket.send(JSON.stringify(data));
    }
  }

  private handleReconnect(url: string, observer: Observer<any>): void {
    if (this.reconnectAttempts < this.maxReconnectAttempts) {
      this.reconnectAttempts++;
      console.log(`Reconnecting... Attempt ${this.reconnectAttempts}`);
      
      setTimeout(() => {
        this.connect(url).subscribe(observer);
      }, this.reconnectDelay * this.reconnectAttempts);
    } else {
      this.toastService.error('Connection lost. Please refresh the page.');
    }
  }

  disconnect(): void {
    this.socket?.close();
    this.socket = null;
  }
}

// Real-time notifications service
@Injectable({ providedIn: 'root' })
export class NotificationService {
  private notificationSubject = new Subject<Notification>();
  notifications$ = this.notificationSubject.asObservable();

  constructor(private wsService: WebSocketService) {
    this.initWebSocket();
  }

  private initWebSocket(): void {
    this.wsService.connect('wss://api.example.com/notifications')
      .subscribe({
        next: (notification) => {
          this.notificationSubject.next(notification);
          this.showToast(notification);
        },
        error: (error) => console.error('WebSocket error:', error)
      });
  }

  private showToast(notification: Notification): void {
    // Implementation using a toast service
  }
}
```

### 8.3 Third-party Library Integration

```typescript
// chart.service.ts - Using Chart.js
import { ElementRef, inject, OnDestroy, OnInit } from '@angular/core';
import Chart from 'chart.js/auto';

@Component({
  selector: 'app-chart',
  template: `<canvas #chartCanvas></canvas>`
})
export class ChartComponent implements OnInit, OnDestroy {
  @ViewChild('chartCanvas') chartCanvas!: ElementRef;
  private chart: Chart | null = null;

  ngOnInit(): void {
    this.createChart();
  }

  ngOnDestroy(): void {
    this.chart?.destroy();
  }

  private createChart(): void {
    const ctx = this.chartCanvas.nativeElement.getContext('2d');
    if (!ctx) return;

    this.chart = new Chart(ctx, {
      type: 'bar',
      data: {
        labels: ['Red', 'Blue', 'Yellow'],
        datasets: [{
          label: 'Votes',
          data: [12, 19, 3],
          backgroundColor: ['red', 'blue', 'yellow']
        }]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false
      }
    });
  }
}

// datepicker.integration.ts - Using date-fns
import { format, parseISO, addDays, differenceInDays } from 'date-fns';
import { vi } from 'date-fns/locale';

@Injectable({ providedIn: 'root' })
export class DateService {
  formatDate(date: string | Date, formatStr = 'PPP', locale = 'vi'): string {
    const dateObj = typeof date === 'string' ? parseISO(date) : date;
    const localeMap: Record<string, Locale> = { vi, en: enUS };
    return format(dateObj, formatStr, { locale: localeMap[locale] });
  }

  addDaysToDate(date: string | Date, days: number): Date {
    const dateObj = typeof date === 'string' ? parseISO(date) : date;
    return addDays(dateObj, days);
  }

  getDaysDifference(start: string | Date, end: string | Date): number {
    const startDate = typeof start === 'string' ? parseISO(start) : start;
    const endDate = typeof end === 'string' ? parseISO(end) : end;
    return differenceInDays(endDate, startDate);
  }
}

// lodash integration with pipe
import { pipe } from 'rxjs';
import { map } from 'rxjs/operators';
import { debounce, sortBy, groupBy, uniqBy } from 'lodash';

export function debounceOperator<T>(time: number) {
  return pipe(
    map((value: T) => debounce((v: T) => v, time)(value))
  );
}
```

### 8.4 Google Maps Integration

```typescript
// map.service.ts
@Injectable({ providedIn: 'root' })
export class MapService {
  private map: google.maps.Map | null = null;
  private markers: google.maps.Marker[] = [];

  initMap(element: HTMLElement, options?: google.maps.MapOptions): void {
    this.map = new google.maps.Map(element, {
      center: { lat: 10.8231, lng: 106.6297 },
      zoom: 12,
      ...options
    });
  }

  addMarker(position: { lat: number; lng: number }, title?: string): google.maps.Marker {
    if (!this.map) throw new Error('Map not initialized');

    const marker = new google.maps.Marker({
      position,
      map: this.map,
      title,
      animation: google.maps.Animation.DROP
    });

    this.markers.push(marker);
    return marker;
  }

  clearMarkers(): void {
    this.markers.forEach(marker => marker.setMap(null));
    this.markers = [];
  }

  fitBounds(positions: { lat: number; lng: number }[]): void {
    if (!this.map || positions.length === 0) return;

    const bounds = new google.maps.LatLngBounds();
    positions.forEach(pos => bounds.extend(pos));
    this.map.fitBounds(bounds);
  }
}
```

---

## 9. Common Pitfalls & Debugging

### 9.1 Memory Leaks

```typescript
// ❌ BAD: Memory leak
@Component({ selector: 'app-bad' })
export class BadComponent implements OnInit {
  ngOnInit(): void {
    this.userService.getUsers().subscribe(users => {
      this.users = users;
    });
    // Subscription never unsubscribed!
  }
}

// ✅ GOOD: Proper cleanup
@Component({ selector: 'app-good' })
export class GoodComponent implements OnInit, OnDestroy {
  private destroy$ = new Subject<void>();

  ngOnInit(): void {
    this.userService.getUsers()
      .pipe(takeUntil(this.destroy$))
      .subscribe(users => {
        this.users = users;
      });
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}

// ✅ BETTER: Using takeUntilDestroyed (Angular 16+)
@Component({ selector: 'app-better' })
export class BetterComponent {
  private destroyRef = inject(DestroyRef);

  constructor() {
    this.userService.getUsers()
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe(users => {
        this.users = users;
      });
  }
}

// ⚠️ Warning: Observable never completes
// ❌ BAD
interval(1000).subscribe(() => console.log('tick'));
// Will run forever!

// ✅ GOOD: Add completion condition
interval(1000).pipe(take(10)).subscribe(() => console.log('tick'));
// Stops after 10 ticks

// ✅ GOOD: Use takeWhile with condition
interval(1000).pipe(
  takeWhile(value => value < 10)
).subscribe(() => console.log('tick'));
```

### 9.2 Change Detection Issues

```typescript
// ❌ BAD: Mutating array directly with OnPush
@Component({
  selector: 'app-bad',
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class BadComponent {
  @Input() items: string[] = [];

  addItem(item: string): void {
    this.items.push(item); // Won't trigger change detection!
  }
}

// ✅ GOOD: Create new reference
@Component({
  selector: 'app-good',
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class GoodComponent {
  @Input() items: string[] = [];
  private cdr = inject(ChangeDetectorRef);

  addItem(item: string): void {
    this.items = [...this.items, item]; // Creates new reference
    this.cdr.markForCheck();
  }
}

// ✅ GOOD: Using signals (Angular 16+)
@Component({
  selector: 'app-signal',
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class SignalComponent {
  items = signal<string[]>([]);

  addItem(item: string): void {
    this.items.update(current => [...current, item]); // Signals handle this
  }
}

// OnPush with async pipe
@Component({
  selector: 'app-async-example',
  template: `
    <div *ngFor="let item of items$ | async">{{ item }}</div>
  `
})
export class AsyncExampleComponent {
  items$ = this.service.getItems();
  // async pipe automatically calls markForCheck
}
```

### 9.3 Common Runtime Errors

```typescript
// Error: Expression changed after it was checked
// ❌ BAD
@Component({ selector: 'app-error' })
export class ErrorComponent implements OnInit {
  value = '';

  ngOnInit(): void {
    this.value = this.getData(); // Change detection issue
  }
}

// ✅ GOOD: Use setter or ngAfterViewInit
@Component({ selector: 'app-fixed' })
export class FixedComponent implements AfterViewInit {
  value = '';

  ngAfterViewInit(): void {
    this.value = this.getData(); // Safe here
  }
}

// ✅ GOOD: Wrap in setTimeout
@Component({ selector: 'app-setTimeout' })
export class SetTimeoutComponent implements OnInit {
  value = '';

  ngOnInit(): void {
    setTimeout(() => {
      this.value = this.getData(); // Runs outside change detection
    });
  }
}

// Error: Cannot read property of undefined
// ❌ BAD
@Component({ selector: 'app-undefined' })
export class UndefinedComponent {
  user: User | undefined;

  get userName(): string {
    return this.user.name; // Error if user is undefined
  }
}

// ✅ GOOD: Optional chaining
@Component({ selector: 'app-safe' })
export class SafeComponent {
  user: User | undefined;

  get userName(): string {
    return this.user?.name ?? 'Guest'; // Safe
  }
}
```

### 9.4 Debugging Techniques

```typescript
// 1. Augury Chrome Extension
// Install Augury extension in Chrome DevTools
// Features: Component tree inspector, Router debugger, State inspection

// 2. Using console.log effectively
@Component({ selector: 'app-debug' })
export class DebugComponent implements OnInit {
  ngOnInit(): void {
    console.log('Component initialized');
    console.table(this.users); // Table view for arrays
    console.group('User Details');
    console.log('Name:', this.user.name);
    console.log('Email:', this.user.email);
    console.groupEnd();
  }
}

// 3. Debug RxJS streams
this.userService.getUsers().pipe(
  tap(users => console.log('Users:', users)),
  map(users => users.filter(u => u.active)),
  tap(users => console.log('Filtered:', users))
).subscribe();

// 4. Using ngIf with then/else for loading states
@Component({
  selector: 'app-user-view',
  template: `
    <div *ngIf="user$ | async as user; else loading">
      <h1>{{ user.name }}</h1>
      <p>{{ user.email }}</p>
    </div>
    <ng-template #loading>
      <app-spinner></app-spinner>
    </ng-template>
  `
})

// 5. Enable detailed error messages in development
// environment.ts
export const environment = {
  production: false,
  enableDebugTools: true
};

// 6. Zone.js configuration
// main.ts
import 'zone.js/dist/zone-error'; // Shows more detailed zone errors

// 7. VS Code Debugger for Angular
// launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "chrome",
      "request": "launch",
      "name": "Angular Debug",
      "url": "http://localhost:4200",
      "webRoot": "${workspaceFolder}",
      "sourceMaps": true
    }
  ]
}
```

### 9.5 Production Debugging

```typescript
// 1. Sentry Integration
// sentry.service.ts
import * as Sentry from '@sentry/browser';

Sentry.init({
  dsn: environment.sentryDsn,
  environment: environment.production ? 'production' : 'development',
  integrations: [
    new Sentry.Integrations.Angular()
  ],
  beforeSend(event) {
    console.log('Sentry event:', event);
    return event;
  }
});

// 2. Logging service with levels
@Injectable({ providedIn: 'root' })
export class LoggingService {
  constructor() {
    this.setupGlobalErrorHandler();
  }

  log(message: string, ...args: any[]): void {
    if (!environment.production) {
      console.log(`[LOG] ${message}`, ...args);
    }
  }

  error(message: string, error?: Error): void {
    if (environment.production) {
      Sentry.captureException(error);
    } else {
      console.error(`[ERROR] ${message}`, error);
    }
  }

  private setupGlobalErrorHandler(): void {
    window.addEventListener('error', (event) => {
      this.error('Unhandled error', event.error);
    });

    window.addEventListener('unhandledrejection', (event) => {
      this.error('Unhandled promise rejection', event.reason);
    });
  }
}

// 3. Performance monitoring
@Injectable({ providedIn: 'root' })
export class PerformanceService {
  measure(label: string, fn: () => void): void {
    const start = performance.now();
    fn();
    const duration = performance.now() - start;
    console.log(`${label}: ${duration.toFixed(2)}ms`);
  }

  mark(name: string): void {
    performance.mark(name);
  }

  measureFrom(startMark: string, endMark: string, name: string): void {
    performance.measure(name, startMark, endMark);
  }
}
```

---

## 10. Production Readiness Checklist

### 10.1 Code Quality

```markdown
## Checklist: Code Quality

### Architecture
- [ ] Follow Smart/Dumb component pattern
- [ ] Use feature modules with lazy loading
- [ ] Centralize shared modules/components
- [ ] Implement proper error boundaries
- [ ] Use lazy loading for all feature routes

### Code Standards
- [ ] Enable strict mode in tsconfig.json
- [ ] Use OnPush change detection strategy
- [ ] Implement proper cleanup in ngOnDestroy
- [ ] Use trackBy for all ngFor directives
- [ ] Avoid any type, use proper interfaces
- [ ] Follow naming conventions consistently
- [ ] Document complex business logic

### Performance
- [ ] Bundle size < 500KB (initial)
- [ ] Lazy load routes with loadChildren/loadComponent
- [ ] Use virtual scrolling for lists > 50 items
- [ ] Optimize images (WebP format, lazy loading)
- [ ] Enable AOT compilation
- [ ] Remove unused dependencies
- [ ] Implement service worker for PWA
```

### 10.2 Testing Requirements

```markdown
## Checklist: Testing

### Unit Tests
- [ ] Services: All public methods tested
- [ ] Components: Input/output tested
- [ ] Forms: Validation rules tested
- [ ] Guards: Authorization tested
- [ ] Pipes: Transform logic tested
- [ ] Minimum 70% code coverage

### Integration Tests
- [ ] Critical user flows tested
- [ ] API integration tested
- [ ] Error handling tested

### E2E Tests (Cypress/Playwright)
- [ ] Login/logout flow
- [ ] Critical user journeys
- [ ] Form submissions
- [ ] Error states
```

### 10.3 Security Checklist

```markdown
## Checklist: Security

### Authentication
- [ ] JWT token storage secure (httpOnly cookies preferred)
- [ ] Token refresh mechanism implemented
- [ ] Session timeout handling
- [ ] Logout clears all auth data

### Authorization
- [ ] Route guards implemented
- [ ] Role-based access control
- [ ] API endpoint protection
- [ ] UI element permission checks

### Data Protection
- [ ] Sanitize user inputs
- [ ] Validate API responses
- [ ] Use HTTPS in production
- [ ] Implement CORS properly
- [ ] Rate limiting on API

### Headers
- [ ] Content-Security-Policy
- [ ] X-Frame-Options: DENY
- [ ] X-Content-Type-Options
- [ ] Strict-Transport-Security
```

### 10.4 Deployment Checklist

```markdown
## Checklist: Deployment

### Pre-deployment
- [ ] Run production build
- [ ] Verify bundle sizes
- [ ] Test on multiple browsers
- [ ] Check all environment configs
- [ ] Backup current deployment

### Build Configuration
- [ ] AOT compilation enabled
- [ ] Production mode enabled
- [ ] Source maps disabled
- [ ] Bundle budgets met
- [ ] Asset optimization enabled

### Environment
- [ ] API URLs configured
- [ ] Feature flags set
- [ ] Monitoring enabled
- [ ] Error tracking configured

### Post-deployment
- [ ] Health check passed
- [ ] Smoke tests passed
- [ ] Performance metrics normal
- [ ] Error rates normal
- [ ] Rollback plan ready
```

### 10.5 Monitoring & Maintenance

```markdown
## Checklist: Monitoring

### Observability
- [ ] Error tracking (Sentry)
- [ ] Performance monitoring
- [ ] User analytics
- [ ] API monitoring

### Logging
- [ ] Application logs
- [ ] API request logs
- [ ] Error logs
- [ ] User action logs

### Alerts
- [ ] Error rate alerts
- [ ] Performance degradation
- [ ] API availability
- [ ] Security events
```

### 10.6 Success Criteria

```markdown
## Success Criteria Summary

### Performance Metrics
- First Contentful Paint < 1.5s
- Time to Interactive < 3s
- Largest Contentful Paint < 2.5s
- Cumulative Layout Shift < 0.1
- Bundle size < 500KB initial load

### Quality Metrics
- Unit test coverage > 70%
- Critical path tested
- All security checkpoints passed
- Zero high-severity vulnerabilities

### Business Metrics
- Error rate < 0.1%
- 99.9% uptime
- User satisfaction > 90%
- Page load time < 3s on 3G

### Process Metrics
- CI/CD pipeline working
- Automated testing integrated
- Code review process established
- Documentation complete
```

---

## Quick Reference Commands

```bash
# Development
ng serve --open --port=4200
ng serve --configuration=staging

# Build
ng build --configuration=production
ng build --configuration=staging
ng build --configuration=production --base-href=/my-app/

# Testing
ng test --watch=false --code-coverage
ng test --include='**/user.service.spec.ts'
ng e2e

# Linting
ng lint
npm run lint:fix

# Update Angular
ng update @angular/core @angular/cli
npx @angular/cli@latest update

# Generate
ng generate component features/users --skip-tests
ng generate service core/services/auth --skip-tests
ng generate guard core/guards/auth --skip-tests
ng generate module features/products --route products --module app

# Bundle Analysis
npm install -g webpack-bundle-analyzer
ng build --stats-json
webpack-bundle-analyzer dist/*-stats.json

# i18n
ng extract-i18n --output-path=src/locale
ng build --localize --configuration=production
```

---

## Common Error Solutions

```typescript
// Error: Can't bind to 'ngModel' since it isn't a known property
// Solution: Import FormsModule
import { FormsModule } from '@angular/forms';

// Error: No provider for HttpClient
// Solution: Import HttpClientModule in app.module.ts

// Error: Expression has changed after check
// Solution: Use setTimeout or ngAfterViewInit

// Error: Cannot find module './component'
// Solution: Check path and extensions (.ts vs .html)

// Error: NG0300: Multiple components match
// Solution: Use unique selectors

// Error: NullInjectorError: No provider for Service
// Solution: Add service to providers array

// Error: Object is possibly undefined
// Solution: Use optional chaining (?.) or nullish coalescing (??)

// Error: Maximum call stack size exceeded
// Solution: Check for recursive calls or infinite loops
```

---

## Additional Resources

### Official Documentation
- Angular Docs: https://angular.io/docs
- Angular CLI: https://angular.io/cli
- Angular Material: https://material.angular.io
- Angular Blog: https://blog.angular.io

### Community
- Angular Reddit: https://reddit.com/r/angular
- Angular Discord: https://discord.gg/angular
- Stack Overflow: https://stackoverflow.com/questions/tagged/angular

### Learning Paths
1. **Beginner**: Components, Directives, Pipes, Services
2. **Intermediate**: Forms, Routing, HTTP, State Management
3. **Advanced**: Performance, Testing, Security, Architecture
4. **Expert**: SSR, PWA, Custom Libraries, Angular Internals

---

*Document Version: 1.0*
*Last Updated: 2024*
*Angular Version: 17+*
        Stream error: SSE stream error: Transport error: error decoding response body (origin: downstream)