# Angular Production Development Handbook

Document này tổng hợp toàn diện kiến thức Angular từ cơ bản đến nâng cao, phù hợp cho môi trường sản xuất thực tế.

---

## Mục lục

1. [Core Concepts](#1-core-concepts)
2. [Angular CLI & Project Structure](#2-angular-cli--project-structure)
3. [State Management & HTTP](#3-state-management--http)
4. [Best Practices & Performance](#4-best-practices--performance)
5. [Testing](#5-testing)
6. [Security](#6-security)
7. [Modern Angular Features](#7-modern-angular-features)
8. [Real-World Integration](#8-real-world-integration)
9. [Common Pitfalls & Debugging](#9-common-pitfalls--debugging)
10. [Production Readiness Checklist](#10-production-readiness-checklist)

---

## 1. Core Concepts

### 1.1 Components

```typescript
// app.component.ts - Standalone Component (Angular 14+)
import { Component, Input, Output, EventEmitter, OnInit, OnDestroy } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-user-card',
  standalone: true,
  imports: [CommonModule],
  template: `
    <div class="card" [class.active]="isActive">
      <h3>{{ userName | titlecase }}</h3>
      <p>Status: {{ status }}</p>
      <button (click)="onSelect.emit(user)">Select</button>
    </div>
  `,
  styles: [`
    .card { padding: 16px; border-radius: 8px; }
    .active { border: 2px solid green; }
  `]
})
export class UserCardComponent implements OnInit, OnDestroy {
  @Input() user!: { id: number; name: string };
  @Input() isActive = false;
  @Output() onSelect = new EventEmitter<any>();

  status = 'online';

  ngOnInit() {
    console.log('Component initialized');
  }

  ngOnDestroy() {
    console.log('Component destroyed');
  }
}
```

**Smart vs Presentational Components:**
```typescript
// Smart Component (Container) - có logic nghiệp vụ
@Component({
  selector: 'app-user-list',
  template: `<app-user-card *ngFor="let user of users" [user]="user" (onSelect)="handleSelect($event)"></app-user-card>`
})
export class UserListComponent {
  users = this.userService.getUsers();
  handleSelect(user: any) { /* xử lý */ }
}

// Presentational Component (Dumb) - chỉ hiển thị data
@Component({
  selector: 'app-user-card',
  template: `<div>{{ user.name }}</div>`
})
export class UserCardComponent {
  @Input() user: any;
}
```

### 1.2 Modules

```typescript
// app.module.ts
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { HttpClientModule } from '@angular/common/http';
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';

@NgModule({
  declarations: [
    AppComponent,
    UserListComponent,
    UserCardComponent
  ],
  imports: [
    BrowserModule,
    HttpClientModule,
    BrowserAnimationsModule,
    SharedModule
  ],
  providers: [
    UserService,
    { provide: API_BASE_URL, useValue: 'https://api.example.com' }
  ],
  bootstrap: [AppComponent],
  exports: [UserListComponent] // export để module khác dùng được
})
export class AppModule {}
```

**SharedModule pattern:**
```typescript
// shared.module.ts
@NgModule({
  declarations: [CommonComponentsModule],
  imports: [CommonModule, FormsModule, ReactiveFormsModule],
  exports: [CommonModule, FormsModule, ReactiveFormsModule, CommonComponentsModule]
})
export class SharedModule {}
```

### 1.3 Services & Dependency Injection

```typescript
// user.service.ts
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';
import { tap, catchError } from 'rxjs/operators';

@Injectable({
  providedIn: 'root' // Singleton toàn app
})
export class UserService {
  private http = inject(HttpClient);
  private apiUrl = '/api/users';

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>(this.apiUrl);
  }

  createUser(user: Partial<User>): Observable<User> {
    return this.http.post<User>(this.apiUrl, user);
  }
}

// Inject với factory
@Injectable()
export class ConfigService {
  private config = inject(CONFIG_TOKEN);
}
```

**Injection Tokens:**
```typescript
// config.token.ts
import { InjectionToken } from '@angular/core';

export const CONFIG_TOKEN = new InjectionToken<IConfig>('app.config', {
  providedIn: 'root',
  factory: () => ({
    apiUrl: 'https://api.example.com',
    maxRetries: 3,
    timeout: 5000
  })
});
```

### 1.4 Routing

```typescript
// app.routes.ts
import { Routes } from '@angular/router';
import { authGuard } from './guards/auth.guard';
import { adminGuard } from './guards/admin.guard';

export const routes: Routes = [
  {
    path: '',
    redirectTo: 'home',
    pathMatch: 'full'
  },
  {
    path: 'home',
    loadComponent: () => import('./pages/home/home.component').then(m => m.HomeComponent)
  },
  {
    path: 'users',
    loadChildren: () => import('./features/users/users.routes').then(m => m.USER_ROUTES),
    canActivate: [authGuard]
  },
  {
    path: 'admin',
    loadComponent: () => import('./pages/admin/admin.component').then(m => m.AdminComponent),
    canActivate: [authGuard, adminGuard]
  },
  {
    path: '**',
    loadComponent: () => import('./pages/not-found/not-found.component').then(m => m.NotFoundComponent)
  }
];

// users.routes.ts
export const USER_ROUTES: Routes = [
  { path: '', component: UserListComponent },
  { path: ':id', component: UserDetailComponent }
];
```

**Router Events:**
```typescript
// app.component.ts
import { Router, NavigationStart, NavigationEnd } from '@angular/router';

export class AppComponent {
  private router = inject(Router);

  constructor() {
    this.router.events.subscribe(event => {
      if (event instanceof NavigationStart) {
        console.log('Navigation started');
      }
      if (event instanceof NavigationEnd) {
        console.log('Navigation ended');
      }
    });
  }
}
```

### 1.5 Forms

**Template-driven Forms:**
```typescript
// login.component.ts
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { NgForm } from '@angular/forms';

@Component({
  selector: 'app-login',
  template: `
    <form #loginForm="ngForm" (ngSubmit)="onSubmit(loginForm)">
      <input name="email" [(ngModel)]="email" required email #emailCtrl="ngModel">
      <div *ngIf="emailCtrl.invalid && emailCtrl.touched">Email không hợp lệ</div>

      <input name="password" [(ngModel)]="password" required minlength="6" #passCtrl="ngModel" type="password">
      <div *ngIf="passCtrl.errors?.['minlength']">Password phải ít nhất 6 ký tự</div>

      <button [disabled]="loginForm.invalid">Login</button>
    </form>
  `,
  imports: [FormsModule]
})
export class LoginComponent {
  email = '';
  password = '';

  onSubmit(form: NgForm) {
    console.log(form.value);
  }
}
```

**Reactive Forms:**
```typescript
// signup.component.ts
import { Component } from '@angular/core';
import { FormBuilder, FormGroup, Validators, AbstractControl, ValidationErrors } from '@angular/forms';

@Component({
  selector: 'app-signup',
  template: `
    <form [formGroup]="signupForm" (ngSubmit)="onSubmit()">
      <input formControlName="email">
      <div *ngIf="signupForm.get('email')?.invalid && signupForm.get('email')?.touched">
        Email không hợp lệ
      </div>

      <div formGroupName="passwordGroup">
        <input formControlName="password" type="password">
        <input formControlName="confirmPassword" type="password">
        <div *ngIf="signupForm.get('passwordGroup')?.hasError('mismatch')">
          Password không khớp
        </div>
      </div>

      <button type="submit" [disabled]="signupForm.invalid">Signup</button>
    </form>
  `
})
export class SignupComponent {
  signupForm: FormGroup;

  constructor(private fb: FormBuilder) {
    this.signupForm = this.fb.group({
      email: ['', [Validators.required, Validators.email]],
      passwordGroup: this.fb.group({
        password: ['', [Validators.required, Validators.minLength(6)]],
        confirmPassword: ['', Validators.required]
      }, { validators: this.passwordMatchValidator })
    });
  }

  passwordMatchValidator(control: AbstractControl): ValidationErrors | null {
    const password = control.get('password');
    const confirmPassword = control.get('confirmPassword');
    return password?.value === confirmPassword?.value ? null : { mismatch: true };
  }

  onSubmit() {
    if (this.signupForm.valid) {
      console.log(this.signupForm.value);
    }
  }
}
```

### 1.6 Directives

**Attribute Directives:**
```typescript
// highlight.directive.ts
import { Directive, ElementRef, HostListener, Input, Renderer2 } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
  standalone: true
})
export class HighlightDirective {
  @Input() appHighlight = 'yellow';

  constructor(private el: ElementRef, private renderer: Renderer2) {}

  @HostListener('mouseenter') onMouseEnter() {
    this.renderer.setStyle(this.el.nativeElement, 'backgroundColor', this.appHighlight);
  }

  @HostListener('mouseleave') onMouseLeave() {
    this.renderer.removeStyle(this.el.nativeElement, 'backgroundColor');
  }
}
```

**Structural Directives:**
```typescript
// *ngIf, *ngFor, *ngSwitch - built-in

// Custom structural directive
@Directive({ selector: '[appUnless]' })
export class UnlessDirective {
  @Input() set appUnless(condition: boolean) {
    if (!condition) {
      // ViewContainerRef và TemplateRef để control DOM
    }
  }
}
```

### 1.7 Pipes

```typescript
// currency-format.pipe.ts
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
  name: 'currencyFormat',
  standalone: true,
  pure: false // impure pipe - chạy mỗi change detection
})
export class CurrencyFormatPipe implements PipeTransform {
  transform(value: number, currency: string = 'VND', locale: string = 'vi-VN'): string {
    return new Intl.NumberFormat(locale, {
      style: 'currency',
      currency: currency
    }).format(value);
  }
}

// Sử dụng: {{ amount | currencyFormat:'USD':'en-US' }}
```

---

## 2. Angular CLI & Project Structure

### 2.1 Essential CLI Commands

```bash
# Tạo project mới
ng new my-app --routing --style=scss --standalone --skip-git --ssr=false

# Tạo component/service/guard/interceptor
ng generate component features/users --standalone --skip-tests
ng generate service services/user --skip-tests
ng generate guard guards/auth
ng generate interceptor interceptors/jwt
ng generate directive directives/highlight

# Lazy load module
ng generate module features/dashboard --routing

# Build production
ng build --configuration=production

# Serve với proxy (dev)
ng serve --proxy-config proxy.conf.json

# Analysis
ng build --configuration=production --stats-json
npx webpack-bundle-analyzer dist/my-app/stats.json
```

### 2.2 Project Structure

```
src/
├── app/
│   ├── core/                    # Singleton services, guards, interceptors
│   │   ├── services/
│   │   │   ├── auth.service.ts
│   │   │   └── api.service.ts
│   │   ├── guards/
│   │   │   ├── auth.guard.ts
│   │   │   └── admin.guard.ts
│   │   ├── interceptors/
│   │   │   ├── jwt.interceptor.ts
│   │   │   └── error.interceptor.ts
│   │   └── models/
│   │       └── user.model.ts
│   │
│   ├── shared/                  # Reusable components, pipes, directives
│   │   ├── components/
│   │   │   ├── button/
│   │   │   ├── modal/
│   │   │   └── loading-spinner/
│   │   ├── pipes/
│   │   │   ├── currency-format.pipe.ts
│   │   │   └── truncate.pipe.ts
│   │   └── directives/
│   │       └── click-outside.directive.ts
│   │
│   ├── features/                # Feature modules (lazy loaded)
│   │   ├── dashboard/
│   │   ├── users/
│   │   ├── products/
│   │   └── orders/
│   │
│   ├── layouts/                 # Layout components
│   │   ├── main-layout/
│   │   └── auth-layout/
│   │
│   ├── app.component.ts         # Root component
│   ├── app.config.ts            # Standalone app config
│   ├── app.routes.ts            # Root routes
│   └── app.module.ts            # Root module (non-standalone)
│
├── assets/                      # Static files
├── environments/                # Environment configs
│   ├── environment.ts
│   └── environment.prod.ts
└── styles/                      # Global styles
    ├── _variables.scss
    ├── _mixins.scss
    └── styles.scss
```

### 2.3 Build Configuration

```json
// angular.json - Production build config
{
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
            "assets": ["src/assets"],
            "styles": ["src/styles.scss"],
            "scripts": []
          },
          "configurations": {
            "production": {
              "budgets": [
                { "type": "initial", "maximumWarning": "500kb", "maximumError": "1mb" },
                { "type": "anyComponentStyle", "maximumWarning": "2kb", "maximumError": "4kb" }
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

```bash
# Build và deploy
ng build --configuration=production

# Vercel
vercel --prod

# Firebase Hosting
firebase deploy --only hosting

# Nginx config cho Angular
server {
    listen 80;
    server_name example.com;
    root /var/www/my-app;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://localhost:3000;
    }

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

---

## 3. State Management & HTTP

### 3.1 RxJS Fundamentals

```typescript
// Observable creation
of(1, 2, 3).pipe(
  map(x => x * 2),
  filter(x => x > 2),
  tap(console.log),
  catchError(err => { console.error(err); return of(null); }),
  finalize(() => console.log('Completed'))
).subscribe();

// Common operators
fromEvent(button, 'click').pipe(
  debounceTime(300),
  distinctUntilChanged(),
  switchMap(() => this.http.get('/api/data')), // cancel previous
  retry({ count: 3, delay: 1000 })
).subscribe();

// Combining streams
combineLatest([user$, settings$]).pipe(
  map(([user, settings]) => ({ ...user, ...settings }))
).subscribe();

// Higher-order mapping
// switchMap: cancel & switch (search)
// concatMap: queue & wait (sequential)
// mergeMap: parallel (multiple requests)
// exhaustMap: ignore until complete (form submit)
```

### 3.2 Subjects

```typescript
// Subject - basic pub/sub
const subject = new Subject<string>();
subject.subscribe(val => console.log('A:', val));
subject.subscribe(val => console.log('B:', val));
subject.next('hello'); // A: hello, B: hello

// BehaviorSubject - requires initial value, emits last value to new subscribers
const behaviorSubject = new BehaviorSubject<string>('initial');
behaviorSubject.subscribe(val => console.log(val));
behaviorSubject.next('updated'); // new subscribers get 'updated'

// ReplaySubject - replay last N values
const replaySubject = new ReplaySubject<string>(2);
replaySubject.next('a'); replaySubject.next('b'); replaySubject.next('c');
replaySubject.subscribe(val => console.log(val)); // receives b, c

// AsyncSubject - emits only last value on completion
const asyncSubject = new AsyncSubject<string>();
asyncSubject.next('a'); asyncSubject.next('b');
asyncSubject.subscribe(val => console.log(val)); // nothing yet
asyncSubject.complete(); // emits 'b'
```

### 3.3 Service State Management Pattern

```typescript
// state/user.state.ts
@Injectable({ providedIn: 'root' })
export class UserStateService {
  private usersSubject = new BehaviorSubject<User[]>([]);
  private loadingSubject = new BehaviorSubject<boolean>(false);
  private errorSubject = new BehaviorSubject<string | null>(null);

  // Selectors
  users$ = this.usersSubject.asObservable();
  loading$ = this.loadingSubject.asObservable();
  error$ = this.errorSubject.asObservable();

  // Computed state
  activeUsers$ = this.users$.pipe(
    map(users => users.filter(u => u.isActive))
  );

  userCount$ = this.users$.pipe(map(users => users.length));

  // Actions
  loadUsers() {
    this.loadingSubject.next(true);
    this.errorSubject.next(null);

    this.http.get<User[]>('/api/users').pipe(
      tap(users => this.usersSubject.next(users)),
      catchError(err => {
        this.errorSubject.next(err.message);
        return throwError(() => err);
      }),
      finalize(() => this.loadingSubject.next(false))
    ).subscribe();
  }

  addUser(user: User) {
    const current = this.usersSubject.getValue();
    this.usersSubject.next([...current, user]);
  }
}
```

### 3.4 HTTP Client Implementation

```typescript
// api.service.ts
@Injectable({ providedIn: 'root' })
export class ApiService {
  private http = inject(HttpClient);
  private apiUrl = environment.apiUrl;

  get<T>(endpoint: string, params?: HttpParams): Observable<T> {
    return this.http.get<T>(`${this.apiUrl}${endpoint}`, { params }).pipe(
      catchError(this.handleError)
    );
  }

  post<T>(endpoint: string, body: any): Observable<T> {
    return this.http.post<T>(`${this.apiUrl}${endpoint}`, body).pipe(
      catchError(this.handleError)
    );
  }

  put<T>(endpoint: string, body: any): Observable<T> {
    return this.http.put<T>(`${this.apiUrl}${endpoint}`, body).pipe(
      catchError(this.handleError)
    );
  }

  delete<T>(endpoint: string): Observable<T> {
    return this.http.delete<T>(`${this.apiUrl}${endpoint}`).pipe(
      catchError(this.handleError)
    );
  }

  private handleError(error: HttpErrorResponse) {
    let message = 'Unknown error';
    if (error.error instanceof ErrorEvent) {
      message = `Client Error: ${error.error.message}`;
    } else {
      message = `Server Error: ${error.status} - ${error.message}`;
    }
    console.error(message);
    return throwError(() => new Error(message));
  }
}
```

**HTTP Interceptors:**
```typescript
// jwt.interceptor.ts
@Injectable()
export class JwtInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const token = this.authService.getToken();

    if (token) {
      const cloned = req.clone({
        headers: req.headers.set('Authorization', `Bearer ${token}`)
      });
      return next.handle(cloned);
    }
    return next.handle(req);
  }
}

// error.interceptor.ts
@Injectable()
export class ErrorInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    return next.handle(req).pipe(
      catchError((error: HttpErrorResponse) => {
        if (error.status === 401) {
          this.authService.logout();
          this.router.navigate(['/login']);
        }
        return throwError(() => error);
      })
    );
  }
}

// app.config.ts - Register interceptors
export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(withInterceptors([jwtInterceptor, errorInterceptor]))
  ]
};
```

---

## 4. Best Practices & Performance

### 4.1 Component Architecture

```typescript
// Single Responsibility Principle
// Tách biệt data fetching, presentation, và business logic

// UserListComponent - Data fetching
@Component({
  selector: 'app-user-list',
  template: `<app-user-presentational [users]="vm$ | async"></app-user-presentational>`
})
export class UserListComponent {
  vm$ = this.userState.users$.pipe(
    map(users => ({ users, loading: false }))
  );

  constructor(private userState: UserStateService) {}
}

// UserPresentationalComponent - Pure presentation
@Component({
  selector: 'app-user-presentational',
  template: `
    <div *ngIf="!loading; else skeleton">
      <div *ngFor="let user of users" class="user-card">
        {{ user.name }}
      </div>
    </div>
    <ng-template #skeleton>Loading...</ng-template>
  `
})
export class UserPresentationalComponent {
  @Input() users: User[] = [];
  @Input() loading = false;
}
```

### 4.2 Lazy Loading

```typescript
// app.routes.ts - Full lazy loading với Standalone
export const routes: Routes = [
  {
    path: 'dashboard',
    loadComponent: () => import('./features/dashboard/dashboard.component')
      .then(m => m.DashboardComponent),
    resolve: { dashboardData: dashboardResolver }
  },
  {
    path: 'users',
    loadChildren: () => import('./features/users/users.routes')
      .then(m => m.USER_ROUTES)
  }
];

// dashboard.routes.ts
export const routes: Routes = [
  { path: '', component: DashboardComponent }
];

// Preloading Strategy
export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes, withPreloading(PreloadAllModules))
  ]
};
```

### 4.3 Route Guards

```typescript
// auth.guard.ts
@Injectable({ providedIn: 'root' })
export class AuthGuard implements CanActivate {
  constructor(private auth: AuthService, private router: Router) {}

  canActivate(): boolean {
    if (this.auth.isAuthenticated()) {
      return true;
    }
    this.router.navigate(['/login']);
    return false;
  }
}

// admin.guard.ts with role check
@Injectable({ providedIn: 'root' })
export class AdminGuard implements CanActivate {
  constructor(private auth: AuthService, private router: Router) {}

  canActivate(route: ActivatedRouteSnapshot): boolean {
    const requiredRole = route.data['role'];
    if (this.auth.hasRole(requiredRole)) {
      return true;
    }
    this.router.navigate(['/unauthorized']);
    return false;
  }
}

// Route config với guard
{ path: 'admin', component: AdminComponent, canActivate: [AuthGuard, AdminGuard] }
```

### 4.4 Performance Optimization

```typescript
// OnPush Change Detection
@Component({
  selector: 'app-user-card',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `...`
})
export class UserCardComponent {
  @Input() user!: User;
}

// trackBy for ngFor
@Component({ template: `<div *ngFor="let user of users; trackBy: trackById">{{ user.name }}</div>` })
export class UserListComponent {
  trackById(index: number, user: User): number { return user.id; }
}

// Lazy load images
@Component({
  template: `<img [src]="user.avatar" loading="lazy" alt="avatar">`
})

// Virtual scrolling cho large lists
import { ScrollingModule } from '@angular/cdk/scrolling';
@Component({
  imports: [ScrollingModule],
  template: `<cdk-virtual-scroll-viewport itemSize="50" class="viewport">
    <div *cdkVirtualFor="let user of users" class="user-row">{{ user.name }}</div>
  </cdk-virtual-scroll-viewport>`
})

// Unsubscribe properly
export class UserComponent implements OnInit, OnDestroy {
  private destroy$ = new Subject<void>();

  ngOnInit() {
    this.userService.getUser().pipe(
      takeUntil(this.destroy$)
    ).subscribe();
  }

  ngOnDestroy() {
    this.destroy$.next();
    this.destroy$.complete();
  }
}

// Hoặc dùng async pipe (tự động unsubscribe)
@Component({
  template: `<div *ngIf="user$ | async as user">{{ user.name }}</div>`
})
export class UserComponent {
  user$ = this.userService.getUser();
}
```

### 4.5 Error Handling

```typescript
// Global error handler
@Injectable({ providedIn: 'root' })
export class GlobalErrorHandler implements ErrorHandler {
  handleError(error: Error) {
    console.error('Global error:', error);
    // Send to logging service (Sentry, LogRocket)
    this.errorService.log(error);
  }
}

// app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [
    { provide: ErrorHandler, useClass: GlobalErrorHandler }
  ]
};

// Retry策略
this.http.get('/api/data').pipe(
  retry({
    count: 3,
    delay: (error, retryCount) => timer(retryCount * 1000)
  })
);

// Catch and display locally
this.data$.pipe(
  catchError(err => {
    this.errorMessage = 'Failed to load data. Please try again.';
    return EMPTY;
  })
);
```

---

## 5. Testing

### 5.1 Unit Testing with Jasmine/Karma

```typescript
// user.service.spec.ts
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

    const req = httpMock.expectOne('/api/users');
    expect(req.request.method).toBe('GET');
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

### 5.2 Component Testing

```typescript
// user-card.component.spec.ts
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

### 5.3 Integration Testing

```typescript
// app.component.integration.spec.ts
describe('AppComponent Integration', () => {
  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [
        HttpClientTestingModule,
        RouterTestingModule.withRoutes([
          { path: '', component: HomeComponent },
          { path: 'users', component: UsersComponent }
        ])
      ],
      declarations: [AppComponent, HomeComponent, UsersComponent]
    }).compileComponents();
  });

  it('should navigate to users', () => {
    const router = TestBed.inject(Router);
    router.navigate(['/users']);
    expect(router.url).toBe('/users');
  });
});
```

### 5.4 Testing Best Practices

```typescript
// Test BehaviorSubjects as real state
describe('UserStateService', () => {
  let service: UserStateService;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [UserStateService, HttpClientTestingModule]
    });
    service = TestBed.inject(UserStateService);
  });

  it('should update users$ when addUser is called', () => {
    const user = { id: 1, name: 'Test' };
    service.addUser(user);

    service.users$.subscribe(users => {
      expect(users).toContain(user);
    });
  });
});

// Test Reactive Forms
it('should validate form correctly', () => {
  component.signupForm.setValue({
    email: 'invalid',
    passwordGroup: { password: '123', confirmPassword: '456' }
  });

  expect(component.signupForm.invalid).toBeTrue();
  expect(component.signupForm.get('email')?.valid).toBeFalse();
});
```

---

## 6. Security

### 6.1 XSS Protection

```typescript
// Angular tự động sanitize HTML
// Nhưng cần cẩn thận với:

// 1. Bypass sanitization (chỉ dùng khi cần)
import { DomSanitizer } from '@angular/platform-browser';

constructor(private sanitizer: DomSanitizer) {}

getSafeHtml(html: string) {
  return this.sanitizer.bypassSecurityTrustHtml(html);
}

// 2. DomSanitizer methods:
// - bypassSecurityTrustHtml(value)
// - bypassSecurityTrustStyle(value)
// - bypassSecurityTrustUrl(value)
// - bypassSecurityTrustResourceUrl(value)

// 3. Sử dụng [innerHTML] thay vì curHtml (có thể bị hack)
// Bad: <div [innerHTML]="userProvidedHtml"></div>
// Good: <div>{{ userProvidedHtml }}</div>

// 4. Content Security Policy (CSP) trong index.html
// <meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self'">
```

### 6.2 Authentication & Authorization

```typescript
// auth.service.ts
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

  private isTokenExpired(token: string): boolean {
    try {
      const payload = JSON.parse(atob(token.split('.')[1]));
      return payload.exp * 1000 < Date.now();
    } catch {
      return true;
    }
  }

  logout() {
    localStorage.removeItem(this.tokenKey);
  }

  hasRole(role: string): boolean {
    const payload = this.getTokenPayload();
    return payload?.roles?.includes(role) ?? false;
  }

  private getTokenPayload() {
    const token = this.getToken();
    if (!token) return null;
    try {
      return JSON.parse(atob(token.split('.')[1]));
    } catch {
      return null;
    }
  }
}
```

**HTTP Interceptor for Auth:**
```typescript
// auth.interceptor.ts
@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const token = this.authService.getToken();

    if (token && !this.isPublicRequest(req)) {
      req = req.clone({
        setHeaders: { Authorization: `Bearer ${token}` }
      });
    }
    return next.handle(req);
  }

  private isPublicRequest(req: HttpRequest<any>): boolean {
    return req.url.includes('/login') || req.url.includes('/register');
  }
}
```

### 6.3 Security Checklist

```typescript
// 1. Input validation (client + server)
// 2. HTTPS only
// 3. HttpOnly cookies cho tokens (thay vì localStorage)
// 4. CORS configuration đúng
// 5. Rate limiting
// 6. SQL injection prevention
// 7. CSRF tokens
// 8. Content Security Policy headers
```

---

## 7. Modern Angular Features

### 7.1 Standalone Components

```typescript
// Standalone component - không cần NgModule
import { Component, Input } from '@angular/core';
import { CommonModule } from '@angular/common';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-simple',
  standalone: true,
  imports: [CommonModule, FormsModule], // Import dependencies
  template: `<div>{{ name }}</div>`,
  styles: [`div { color: blue; }`]
})
export class SimpleComponent {
  @Input() name = '';
}

// Standalone Directive
@Directive({
  selector: '[appHighlight]',
  standalone: true,
  host: { '(mouseenter)': 'onMouseEnter()' }
})
export class HighlightDirective {
  @Input() appHighlight = 'yellow';
  constructor(private el: ElementRef) {}
  onMouseEnter() { this.el.nativeElement.style.backgroundColor = this.appHighlight; }
}

// Standalone Pipe
@Pipe({ name: 'reverse', standalone: true })
export class ReversePipe implements PipeTransform {
  transform(value: string): string { return value.split('').reverse().join(''); }
}
```

### 7.2 Angular Signals

```typescript
// Signals - Reactive state primitive
import { Component, signal, computed, effect } from '@angular/core';

@Component({
  selector: 'app-counter',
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
      // Cleanup: return () => console.log('effect cleaned up');
    });
  }

  increment() {
    this.count.update(c => c + 1);
  }
}

// Signal inputs (Angular 17.1+)
@Component({
  selector: 'app-user-card',
  template: `<p>{{ user().name }}</p>`
})
export class UserCardComponent {
  user = input.required<User>();
}

// Signal outputs
export class UserCardComponent {
  selected = output<User>();

  selectUser() {
    this.selected.emit({ id: 1, name: 'John' });
  }
}
```

### 7.3 New Control Flow Syntax (Angular 17+)

```typescript
// @if, @for, @switch - built-in control flow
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

    @switch (status) {
      @case ('active') { <span>Active</span> }
      @case ('inactive') { <span>Inactive</span> }
      @default { <span>Unknown</span> }
    }
  `
})
```

### 7.4 Defer Blocks (Angular 17+)

```typescript
@Component({
  template: `
    <button>Show Details</button>

    @defer (on interaction; on timer(5s)) {
      <heavy-component />
    } @placeholder {
      <img src="placeholder.svg" alt="Loading...">
    } @loading {
      <loading-spinner />
    } @error {
      <p>Failed to load</p>
    }
  `
})
```

### 7.5 Server-Side Rendering (SSR) & SSG

```typescript
// app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [
    provideClientHydration(),
    provideRouter(routes, withViewTransitions())
  ]
};

// Static Site Generation (SSG)
@Injectable({ providedIn: 'root' })
export class PrerenderService {
  constructor(private rendererFactory: RendererFactory2) {}

  static render(callback: Function) {
    // Prerender logic
  }
}
```

---

## 8. Real-World Integration

### 8.1 REST API Integration

```typescript
// api.service.ts
@Injectable({ providedIn: 'root' })
export class ApiService {
  private http = inject(HttpClient);
  private baseUrl = environment.apiUrl;

  // Paginated request
  getUsers(page = 1, limit = 10): Observable<PaginatedResponse<User>> {
    return this.http.get<PaginatedResponse<User>>(`${this.baseUrl}/users`, {
      params: { page: page.toString(), limit: limit.toString() }
    });
  }

  // File upload
  uploadAvatar(file: File): Observable<UploadResponse> {
    const formData = new FormData();
    formData.append('avatar', file);
    return this.http.post<UploadResponse>(`${this.baseUrl}/upload`, formData);
  }

  // Batch request
  getDashboardData(): Observable<[User[], Product[], Order[]]> {
    return forkJoin({
      users: this.http.get<User[]>(`${this.baseUrl}/users`),
      products: this.http.get<Product[]>(`${this.baseUrl}/products`),
      orders: this.http.get<Order[]>(`${this.baseUrl}/orders`)
    });
  }
}
```

### 8.2 WebSocket Integration

```typescript
// websocket.service.ts
@Injectable({ providedIn: 'root' })
export class WebSocketService {
  private socket: WebSocket | null = null;
  private messagesSubject = new Subject<WsMessage>();
  private reconnectAttempts = 0;
  private maxReconnectAttempts = 5;

  messages$ = this.messagesSubject.asObservable();

  connect(url: string) {
    this.socket = new WebSocket(url);

    this.socket.onopen = () => {
      console.log('WebSocket connected');
      this.reconnectAttempts = 0;
    };

    this.socket.onmessage = (event) => {
      const data = JSON.parse(event.data);
      this.messagesSubject.next(data);
    };

    this.socket.onclose = () => {
      console.log('WebSocket disconnected');
      this.reconnect();
    };

    this.socket.onerror = (error) => {
      console.error('WebSocket error:', error);
    };
  }

  send(message: any) {
    if (this.socket?.readyState === WebSocket.OPEN) {
      this.socket.send(JSON.stringify(message));
    }
  }

  private reconnect() {
    if (this.reconnectAttempts < this.maxReconnectAttempts) {
      this.reconnectAttempts++;
      setTimeout(() => this.connect(''), 1000 * this.reconnectAttempts);
    }
  }

  disconnect() {
    this.socket?.close();
  }
}

// RxJS WebSocket wrapper
import { webSocket } from 'rxjs/webSocket';

const ws$ = webSocket<WsMessage>({
  url: 'wss://api.example.com/ws',
  openObserver: { next: () => console.log('connected') },
  closeObserver: { next: () => console.log('disconnected') }
});

ws$.subscribe(msg => console.log(msg));
ws$.next({ type: 'subscribe', channel: 'orders' });
```

### 8.3 Third-Party Library Integration

```typescript
// chartjs integration - chart.component.ts
import { Component, ViewChild, ElementRef, AfterViewInit, OnDestroy, Input } from '@angular/core';
import { Chart, registerables } from 'chart.js';

Chart.register(...registerables);

@Component({
  selector: 'app-chart',
  template: `<canvas #chartCanvas></canvas>`,
  standalone: true
})
export class ChartComponent implements AfterViewInit, OnDestroy {
  @ViewChild('chartCanvas') chartCanvas!: ElementRef;
  @Input() data: number[] = [];
  private chart: Chart | null = null;

  ngAfterViewInit() {
    this.createChart();
  }

  private createChart() {
    const ctx = this.chartCanvas.nativeElement.getContext('2d');
    this.chart = new Chart(ctx!, {
      type: 'bar',
      data: {
        labels: ['Jan', 'Feb', 'Mar'],
        datasets: [{ data: this.data, label: 'Sales' }]
      }
    });
  }

  ngOnDestroy() {
    this.chart?.destroy();
  }
}
```

**Lodash integration:**
```typescript
// Usage via pipe or direct import
import { cloneDeep, debounce } from 'lodash-es';

// Or create a service wrapper
@Injectable({ providedIn: 'root' })
export class LodashService {
  private _ = inject(Lodash); // lodash-es injected

  debounce<T extends (...args: any[]) => any>(fn: T, wait: number): T {
    return this._.debounce(fn, wait);
  }
}
```

### 8.4 Environment Configuration

```typescript
// environment.ts
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api',
  wsUrl: 'ws://localhost:3000',
  features: {
    enableChat: true,
    enableAnalytics: false
  }
};

// environment.prod.ts
export const environment = {
  production: true,
  apiUrl: 'https://api.production.com/api',
  wsUrl: 'wss://api.production.com',
  features: {
    enableChat: true,
    enableAnalytics: true
  }
};
```

---

## 9. Common Pitfalls & Debugging

### 9.1 Memory Leaks

```typescript
// Problem: Not unsubscribing causes memory leaks
// Bad
ngOnInit() {
  this.dataService.getData().subscribe(data => this.data = data);
}

// Good - Multiple approaches
// 1. async pipe
template: `<div>{{ data$ | async }}</div>`

// 2. takeUntil pattern
private destroy$ = new Subject<void>();

ngOnInit() {
  this.dataService.getData().pipe(
    takeUntil(this.destroy$)
  ).subscribe(data => this.data = data);
}

ngOnDestroy() {
  this.destroy$.next();
  this.destroy$.complete();
}

// 3. takeUntilDestroyed (Angular 15+)
ngOnInit() {
  this.dataService.getData().pipe(
    takeUntilDestroyed(this.destroyRef)
  ).subscribe(data => this.data = data);
}

// 4. Subscription management
private subscriptions = new Subscription();

ngOnInit() {
  this.subscriptions.add(
    this.dataService.getData().subscribe(data => this.data = data)
  );
}

ngOnDestroy() {
  this.subscriptions.unsubscribe();
}
```

### 9.2 Change Detection Issues

```typescript
// Problem: OnPush still triggers unnecessarily
// Solution: Use immutable data patterns

// Bad - mutate array
this.users.push(newUser);

// Good - create new array
this.users = [...this.users, newUser];

// Problem: Object mutation
this.user.name = 'New Name';

// Good - create new object
this.user = { ...this.user, name: 'New Name' };

// For complex state, use immutable.js or Immer
import { produce } from 'immer';

this.state = produce(this.state, draft => {
  draft.users.push(newUser);
});
```

### 9.3 Debugging Techniques

```typescript
// 1. Enable debug mode
// app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [
    provideZoneChangeDetection({ eventCoalescing: true })
  ]
};

// 2. Augury Chrome Extension - Visual debugging

// 3. Console logging
constructor() {
  const original.ngOnInit = this.ngOnInit.bind(this);
  this.ngOnInit = (...args) => {
    console.log('ngOnInit called', args);
    return original.ngOnInit.apply(this, args);
  };
}

// 4. Webpack Bundle Analyzer
// npm install -g webpack-bundle-analyzer
// ng build --stats-json
// webpack-bundle-analyzer dist/my-app/stats.json

// 5. Angular DevTools Chrome extension

// 6. Production debugging
// Enable source maps in production (for debugging only)
"configurations": {
  "production": {
    "sourceMap": true, // NOT for production, just for debugging
    "namedChunks": true
  }
}
```

### 9.4 Common Errors & Solutions

```typescript
// Error: Expression changed after it was checked
// Solution 1: Use setTimeout
ngAfterViewInit() {
  setTimeout(() => this.value = 'new value', 0);
}

// Solution 2: Use ChangeDetectorRef
constructor(private cdr: ChangeDetectorRef) {}
ngAfterViewInit() {
  this.value = 'new value';
  this.cdr.detectChanges();
}

// Solution 3: Use OnPush and trigger change manually

// Error: NG0100: Expression has changed after check
// Similar solution - avoid mutating state in lifecycle hooks

// Error: Cannot find module './path'
// Check tsconfig.json paths or relative imports

// Error: NullInjectorError
// Ensure service is provided in correct scope (providedIn: 'root' vs module)

// Error: CORS policy
// Configure backend to allow Angular origin
// Access-Control-Allow-Origin: http://localhost:4200
```

### 9.5 Performance Profiling

```typescript
// Add to component for profiling
ngDoCheck() {
  console.time('UserListComponent render');
  // component logic
  console.timeEnd('UserListComponent render');
}

// Chrome DevTools Performance tab
// 1. Record while interacting
// 2. Look for long tasks (>50ms)
// 3. Check main thread blocking

// Angular DevTools
// - Component inspector
// - Change detection profiler
// - Dependency graph
```

---

## 10. Production Readiness Checklist

### 10.1 Code Quality ✅❌

```
□ TypeScript strict mode enabled
□ No any types (use unknown for truly unknown data)
□ Proper error handling (try-catch, catchError)
□ No console.log in production code
□ Commented code removed
□ Consistent naming conventions (camelCase for vars, PascalCase for components)
□ Constants for magic numbers
□ Environment-specific configurations
□ API endpoints externalized
□ Sensitive data not in code (use environment variables)
```

### 10.2 Performance ✅❌

```
□ Bundle size < 500KB (initial), < 2MB (total)
□ Lazy loading configured for all feature modules
□ OnPush change detection strategy used
□ trackBy functions for ngFor
□ Images lazy-loaded and optimized
□ Heavy computations use trackBy and memoization
□ Virtual scrolling for lists > 100 items
□ Bundle analysis performed (webpack-bundle-analyzer)
□ No unnecessary dependencies
□ Production build optimized (AOT, tree-shaking)
```

### 10.3 Testing ✅❌

```
□ Unit test coverage > 70% (services, guards, pipes)
□ All critical paths tested
□ Integration tests for key flows
□ E2E tests for happy paths
□ No failing tests
□ Mock external dependencies (API calls)
□ Test coverage report generated
□ Karma/Jasmine configured correctly
□ All tests pass in CI/CD pipeline
```

### 10.4 Security ✅❌

```
□ HTTPS enforced
□ JWT stored securely (HttpOnly cookies preferred over localStorage)
□ XSS protection (Angular sanitization, no bypassSecurityTrust)
□ CSRF tokens implemented
□ CORS properly configured
□ Input validation (client + server)
□ No sensitive data in URLs
□ Content Security Policy headers configured
□ Dependencies audited (npm audit)
□ No known vulnerabilities in dependencies
```

### 10.5 Error Handling & Monitoring ✅❌

```
□ Global error handler implemented
□ Error logging service integrated (Sentry, LogRocket, etc.)
□ User-friendly error messages
□ Fallback UI for errors
□ Retry logic for transient failures
□ Health check endpoint configured
□ Analytics/monitoring in place
□ Performance monitoring (Web Vitals)
□ Logging strategy defined (development vs production)
```

### 10.6 Build & Deployment ✅❌

```
□ Production build succeeds without errors
□ Environment variables configured
□ Build artifacts versioned
□ Deploy script documented
□ Rollback plan exists
□ CDN configured for static assets
□ Cache headers configured correctly
□ index.html properly configured
□ .gitignore excludes sensitive files
□ Documentation updated
```

### 10.7 Architecture ✅❌

```
□ Module structure follows feature-based organization
□ Shared module for reusable components
□ Core module for singleton services
□ Routing properly configured
□ Guards protect sensitive routes
□ Lazy loading for non-critical routes
□ Preloading strategy configured
□ State management approach documented
□ API service abstraction layer
□ Interceptors properly configured
```

### 10.8 Deliverables

| Deliverable | Status | Notes |
|------------|--------|-------|
| Production build | ⬜ | `ng build --configuration=production` |
| Test coverage report | ⬜ | Coverage > 70% |
| Bundle analysis | ⬜ | < 500KB initial |
| Security audit | ⬜ | No critical vulnerabilities |
| Error monitoring setup | ⬜ | Sentry/LogRocket integrated |
| Deployment documentation | ⬜ | Step-by-step guide |
| API documentation | ⬜ | Swagger/OpenAPI |
| Runbook | ⬜ | Operations guide |

### 10.9 Success Criteria (Measurable)

```typescript
// Performance Metrics
- First Contentful Paint (FCP) < 1.8s
- Largest Contentful Paint (LCP) < 2.5s
- Time to Interactive (TTI) < 3.8s
- Cumulative Layout Shift (CLS) < 0.1
- Bundle size < 500KB initial load

// Code Quality Metrics
- TypeScript strict mode: PASSED
- No `any` types: VERIFIED
- Test coverage: > 70%
- All tests passing: 100%
- ESLint/Prettier: No errors

// Security Metrics
- npm audit: 0 critical vulnerabilities
- HTTPS: ENFORCED
- CSP: CONFIGURED
- XSS protection: VERIFIED

// Operational Metrics
- Error rate: < 0.1%
- Page load time (production): < 3s
- Bundle analysis: Within budget
- CI/CD pipeline: GREEN
```

### 10.10 Pre-Production Checklist Command

```bash
#!/bin/bash
# Pre-production validation

echo "Running Angular Production Checklist..."

# 1. Build check
echo "1. Building production..."
ng build --configuration=production
if [ $? -eq 0 ]; then echo "✓ Build successful"; else echo "✗ Build failed"; fi

# 2. Bundle size check
echo "2. Checking bundle size..."
du -h dist/my-app/*.js | head -5

# 3. Run tests
echo "3. Running tests..."
ng test --watch=false --browsers=ChromeHeadless
if [ $? -eq 0 ]; then echo "✓ All tests passed"; else echo "✗ Tests failed"; fi

# 4. Security audit
echo "4. Running security audit..."
npm audit
if [ $? -eq 0 ]; then echo "✓ No vulnerabilities"; else echo "✗ Vulnerabilities found"; fi

# 5. Lint check
echo "5. Running linter..."
npm run lint
if [ $? -eq 0 ]; then echo "✓ Lint passed"; else echo "✗ Lint errors"; fi

echo "Production checklist complete!"
```

---

## Quick Reference

### Essential Commands

```bash
# Development
ng serve                    # Start dev server
ng serve --open            # Auto-open browser
ng build --configuration=development  # Dev build

# Production
ng build --configuration=production   # Production build
ng build --configuration=production --stats-json  # For bundle analysis
npx webpack-bundle-analyzer dist/my-app/stats.json

# Testing
ng test                     # Run unit tests
ng test --watch=false --browsers=ChromeHeadless  # CI mode
ng e2e                      # Run e2e tests

# Code quality
ng lint                     # Run linter
npm audit                  # Security audit
```

### Key Imports (Angular 17+)

```typescript
// Standalone APIs
import { Component, Input, Output, signal, computed, effect } from '@angular/core';
import { CommonModule } from '@angular/common';
import { RouterOutlet, RouterLink, RouterLinkActive } from '@angular/router';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { HttpClient, provideHttpClient, withInterceptors } from '@angular/common/http';
import { provideRouter, withViewTransitions, withComponentInputBinding } from '@angular/router';
import { provideClientHydration } from '@angular/platform-browser';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
```

### VS Code Extensions

```
- Angular Language Service
- Angular Snippets
- ESLint
- Prettier
- GitLens
- Angular DevTools
```

---

*Document này được tạo để hỗ trợ học tập và phát triển Angular trong môi trường sản xuất. Cập nhật theo Angular 17+ với Standalone Components, Signals, và new control flow syntax.*
