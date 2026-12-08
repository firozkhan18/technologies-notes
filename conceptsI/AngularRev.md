# Angular Interview Questions and Answers – Basic to Advanced + Scenario-Based

Below is a comprehensive Angular interview preparation guide covering frequently asked theoretical questions, practical coding questions, and real-time scenario-based questions with answers.

It is useful for Angular developers preparing for interviews at the 2–3 years, 3–5 years, and 5+ years experience levels.

# 1. Angular Basic Interview Questions

### 1. What is Angular?

Angular is an open-source TypeScript-based frontend framework developed by Google. It is used to build single-page applications (SPAs).

Key features:

- Component-based architecture.
- Two-way data binding.
- Dependency injection.
- Routing.
- Directives and pipes.
- Reactive and template-driven forms.
- RxJS and Observables.

### 2. What is the difference between Angular and AngularJS?

| AngularJS | Angular |
| --- | --- |
| JavaScript-based | TypeScript-based |
| Uses controllers and scopes | Uses components |
| Supports one-way and two-way binding | Supports one-way and two-way binding |
| Uses `$scope` | Uses component classes |
| Older architecture | Modern component-based architecture |
| Generally slower | Improved performance |

### 3. What is a component in Angular?

A component is the basic building block of an Angular application.

It consists of:

- TypeScript file – business logic.
- HTML file – UI.
- CSS file – styling.
- Metadata – component configuration.

Example:

typescript

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-user',
  standalone: true,
  template: `<h2>{{ userName }}</h2>`
})
export class UserComponent {
  userName = 'John';
}
```

### 4. What is data binding in Angular?

Data binding connects component data with the HTML template.

There are four types:

| Type | Syntax | Purpose |
| --- | --- | --- |
| Interpolation | `{{name}}` | Display data |
| Property binding | `[value]="name"` | Bind component data to properties |
| Event binding | `(click)="save()"` | Handle events |
| Two-way binding | `[(ngModel)]="name"` | Synchronize UI and component |

### 5. What is the difference between constructor and ngOnInit?

Constructor:

- Called when the class is instantiated.
- Used for dependency injection.
- Not specifically an Angular lifecycle hook.

ngOnInit:

- Called after Angular initializes the component's inputs.
- Used for initialization logic and API calls.

typescript

```typescript
constructor(private service: UserService) {
  console.log('Constructor called');
}

ngOnInit() {
  console.log('ngOnInit called');
}
```

### 6. What are Angular lifecycle hooks?

Lifecycle hooks allow us to execute code at different stages of a component's lifecycle.

Important hooks:

1. `ngOnChanges()` – Called when input properties change.
2. `ngOnInit()` – Called after initial input initialization.
3. `ngDoCheck()` – Custom change detection.
4. `ngAfterContentInit()` – After projected content initialization.
5. `ngAfterContentChecked()` – After projected content checking.
6. `ngAfterViewInit()` – After component view initialization.
7. `ngAfterViewChecked()` – After view checking.
8. `ngOnDestroy()` – Before component destruction.

### 7. What are directives in Angular?

Directives are used to modify the behavior or appearance of DOM elements.

Three types:

- Component directives – Components with templates.
- Structural directives – Change DOM structure.
- Attribute directives – Change appearance or behavior.

Examples:

HTMLWrap linesCopy code

```html
<div *ngIf="isVisible">Hello</div>

<li *ngFor="let item of items">
  {{ item }}
</li>

<p [ngClass]="{'active': isActive}">
  Welcome
</p>
```

Note: Modern Angular also supports built-in control flow such as `@if`, `@for`, and `@switch`.

### 8. What is dependency injection (DI)?

Dependency Injection is a design pattern in which Angular provides required dependencies to a class instead of the class creating them manually.

Example:

typescript

```typescript
@Injectable({
  providedIn: 'root'
})
export class UserService {
  getUsers() {
    return ['John', 'David'];
  }
}
```

Injecting the service:

typescript

```typescript
constructor(private userService: UserService) {}
```

Modern alternative:

typescript

```typescript
private userService = inject(UserService);
```

### 9. What is the difference between Subject and BehaviorSubject?

| Subject | BehaviorSubject |
| --- | --- |
| Does not store the latest value | Stores the latest value |
| No initial value required | Requires initial value |
| New subscribers receive future emissions | New subscribers immediately receive the latest value |
| Useful for event communication | Useful for shared state |

Example:

typescript

```typescript
userSubject = new BehaviorSubject<string>('Guest');

this.userSubject.next('John');

this.userSubject.subscribe(value => {
  console.log(value);
});
```

### 10. What is the difference between Observable and Promise?

| Observable | Promise |
| --- | --- |
| Can emit multiple values | Resolves or rejects once |
| Lazy execution | Executes immediately |
| Can be cancelled through unsubscription | No built-in cancellation |
| Supports RxJS operators | Supports then/catch |
| Used extensively in Angular | Used for single asynchronous results |

# 2. Angular Intermediate Interview Questions

### 11. What is Angular Routing?

Angular Routing allows navigation between different components without reloading the entire application.

Example:

typescript

```typescript
const routes: Routes = [
  { path: 'home', component: HomeComponent },
  { path: 'about', component: AboutComponent },
  { path: 'users', component: UserComponent }
];
```

HTML:

HTMLWrap linesCopy code

```html
<a routerLink="/home">Home</a>
<a routerLink="/about">About</a>

<router-outlet></router-outlet>
```

### 12. What are route guards?

Route guards control whether users can navigate to a particular route.

Types include:

- `CanActivate` – Controls access to a route.
- `CanActivateChild` – Controls child route access.
- `CanDeactivate` – Controls leaving a route.
- `CanMatch` – Controls whether a route can match.

Example:

typescript

```typescript
export const authGuard: CanActivateFn = () => {
  const authService = inject(AuthService);
  const router = inject(Router);

  return authService.isLoggedIn()
    ? true
    : router.createUrlTree(['/login']);
};
```

### 13. What is lazy loading?

Lazy loading loads feature modules or standalone components only when required.

Benefits:

- Reduces initial bundle size.
- Improves initial application loading.
- Improves performance.

Example:

typescript

```typescript
{
  path: 'dashboard',
  loadComponent: () =>
    import('./dashboard/dashboard.component')
      .then(c => c.DashboardComponent)
}
```

### 14. What are Angular pipes?

Pipes transform data before displaying it in the template.

Examples:

HTMLWrap linesCopy code

```html
{{ name | uppercase }}

{{ today | date:'dd/MM/yyyy' }}

{{ price | currency:'INR' }}

{{ percentage | percent }}
```

Custom pipe:

typescript

```typescript
@Pipe({
  name: 'reverse',
  standalone: true
})
export class ReversePipe implements PipeTransform {
  transform(value: string): string {
    return value.split('').reverse().join('');
  }
}
```

### 15. What is the difference between Template-driven and Reactive Forms?

| Template-driven Forms | Reactive Forms |
| --- | --- |
| Defined mainly in HTML | Defined in TypeScript |
| Uses `ngModel` | Uses FormControl and FormGroup |
| Suitable for simple forms | Suitable for complex forms |
| Less control | More control |
| Asynchronous validation support | More flexible validation |

Reactive form example:

typescript

```typescript
userForm = new FormGroup({
  name: new FormControl('', Validators.required),
  email: new FormControl('', [
    Validators.required,
    Validators.email
  ])
});
```

### 16. What is an HTTP interceptor?

An HTTP interceptor intercepts outgoing HTTP requests and incoming responses.

Common uses:

- Adding authorization tokens.
- Handling common API errors.
- Logging requests.
- Adding common headers.

Example:

typescript

```typescript
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = localStorage.getItem('token');

  const clonedRequest = req.clone({
    setHeaders: {
      Authorization: `Bearer ${token}`
    }
  });

  return next(clonedRequest);
};
```

### 17. What is ViewChild?

`ViewChild` allows us to access a child component, directive, or DOM element from the parent component.

Example:

typescript

```typescript
@ViewChild('myInput')
myInput!: ElementRef;

ngAfterViewInit() {
  this.myInput.nativeElement.focus();
}
```

HTML:

HTMLWrap linesCopy code

```html
<input #myInput />
```

### 18. What is the difference between ng-content and ng-template?

| ng-content | ng-template |
| --- | --- |
| Used for content projection | Used for defining template fragments |
| Parent provides content | Template can be rendered conditionally |
| Content is projected into a component | Rendered using `ngTemplateOutlet` or `ViewContainerRef` |

### 19. What is Change Detection in Angular?

Change Detection is the mechanism Angular uses to identify changes in application data and update the UI.

Two commonly discussed strategies:

- Default – Angular checks the component subtree according to its change-detection scheduling.
- OnPush – Reduces unnecessary checks by using specific triggers such as changed inputs, events, signals, and explicit marking.

Example:

typescript

```typescript
@Component({
  selector: 'app-user',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `{{ user.name }}`
})
export class UserComponent {
  @Input() user!: User;
}
```

### 20. What is the difference between switchMap, mergeMap, concatMap and exhaustMap?

These are RxJS operators used to manage asynchronous operations.

| Operator | Behavior | Use case |
| --- | --- | --- |
| switchMap | Cancels previous inner subscription | Search autocomplete |
| mergeMap | Runs inner operations concurrently | Parallel API calls |
| concatMap | Executes sequentially | Ordered save operations |
| exhaustMap | Ignores new emissions while current operation runs | Prevent duplicate form submissions |

# 3. Angular Advanced Interview Questions

### 21. What are Signals in Angular?

Signals are a reactive state-management primitive that tracks values and their dependencies.

Three important APIs:

- `signal()` – Creates writable reactive state.
- `computed()` – Creates derived state.
- `effect()` – Runs side effects when tracked signals change.

Example:

typescript

```typescript
count = signal(0);

doubleCount = computed(() => this.count() * 2);

increment() {
  this.count.update(value => value + 1);
}
```

### 22. What is the difference between Subject, ReplaySubject and BehaviorSubject?

| Feature | Subject | BehaviorSubject | ReplaySubject |
| --- | --- | --- | --- |
| Initial value | No | Yes | No |
| Stores latest value | No | Yes | Configurable buffer |
| Sends previous values to new subscribers | No | Latest only | Buffered values |
| Main use | Events | Shared state | Event history |

### 23. What is NgRx?

NgRx is a reactive state-management library based on Redux principles and RxJS.

Main concepts:

- Store – Holds application state.
- Actions – Describe events.
- Reducers – Update state immutably.
- Selectors – Read and derive state.
- Effects – Handle side effects such as API calls.

### 24. How do you optimize Angular application performance?

Important techniques:

1. Use lazy loading.
2. Use OnPush change detection where appropriate.
3. Use trackBy or `track` in loops.
4. Avoid unnecessary subscriptions.
5. Use async pipe.
6. Optimize images and assets.
7. Use production builds.
8. Avoid unnecessary function calls in templates.
9. Use pagination or virtual scrolling for large lists.
10. Use Angular DevTools to identify performance issues.

### 25. What is the difference between forkJoin and combineLatest?

| forkJoin | combineLatest |
| --- | --- |
| Waits for all observables to complete | Emits when any source emits after all have emitted once |
| Emits final values once | Can emit multiple times |
| Useful for parallel API calls | Useful for combining ongoing streams |

Example:

typescript

```typescript
forkJoin({
  users: this.http.get('/api/users'),
  products: this.http.get('/api/products')
}).subscribe(result => {
  console.log(result.users);
  console.log(result.products);
});
```

### 26. What is AOT and JIT compilation?

- AOT (Ahead-of-Time): Compiles Angular templates and code during the build process.
- JIT (Just-in-Time): Compiles during runtime in the browser.

AOT is generally used for production builds because it improves startup performance and catches certain errors during compilation.

# 4. Scenario-Based Angular Interview Questions and Answers

These are particularly important because interviewers often ask how you solve real-world application problems.

### Scenario 1: Search API should not be called on every keystroke. How will you handle it?

Expected answer: Use `debounceTime`, `distinctUntilChanged`, and `switchMap`.

typescript

```typescript
searchControl = new FormControl('');

ngOnInit() {
  this.searchControl.valueChanges.pipe(
    debounceTime(500),
    distinctUntilChanged(),
    switchMap(value =>
      this.http.get(`/api/users?search=${value ?? ''}`)
    )
  ).subscribe(response => {
    console.log(response);
  });
}
```

Explanation:

- `debounceTime(500)` waits for 500 milliseconds.
- `distinctUntilChanged()` prevents duplicate consecutive values.
- `switchMap()` switches to the latest API request and unsubscribes from the previous inner observable.

### Scenario 2: You have two APIs. The second API depends on the first API response. How will you handle it?

Expected answer: Use `switchMap`.

typescript

```typescript
this.http.get<any>('/api/user').pipe(
  switchMap(user =>
    this.http.get(`/api/orders/${user.id}`)
  )
).subscribe(orders => {
  console.log(orders);
});
```

### Scenario 3: You need to call three independent APIs simultaneously. What will you use?

Expected answer: Use `forkJoin` when all APIs are finite and you need their final responses together.

typescript

```typescript
forkJoin({
  users: this.http.get('/api/users'),
  products: this.http.get('/api/products'),
  orders: this.http.get('/api/orders')
}).subscribe(result => {
  this.users = result.users;
  this.products = result.products;
  this.orders = result.orders;
});
```

### Scenario 4: How do you prevent multiple API calls when a user clicks the Submit button multiple times?

Expected answer: Use `exhaustMap` or disable the button while the request is in progress.

typescript

```typescript
submitClicks.pipe(
  exhaustMap(() => this.http.post('/api/save', this.form.value))
).subscribe();
```

While one request is running, subsequent clicks are ignored.

### Scenario 5: How do you pass data from parent to child component?

Expected answer: Use `@Input()` or the newer `input()` API.

Parent:

HTMLWrap linesCopy code

```html
<app-child [userName]="name"></app-child>
```

Child:

typescript

```typescript
@Input() userName = '';
```

### Scenario 6: How do you pass data from child to parent?

Expected answer: Use `@Output()` and `EventEmitter`, or the newer `output()` API.

Child:

typescript

```typescript
@Output() userEvent = new EventEmitter<string>();

sendData() {
  this.userEvent.emit('Hello Parent');
}
```

Parent:

HTMLWrap linesCopy code

```html
<app-child
  (userEvent)="receiveData($event)">
</app-child>
```

### Scenario 7: You have to share data between two unrelated components. How will you do it?

Expected answer: Use a shared service with BehaviorSubject or Signals.

typescript

```typescript
@Injectable({
  providedIn: 'root'
})
export class DataService {
  private dataSubject = new BehaviorSubject<string>('');

  data$ = this.dataSubject.asObservable();

  updateData(value: string) {
    this.dataSubject.next(value);
  }
}
```

Component A:

typescript

```typescript
this.dataService.updateData('Angular');
```

Component B:

typescript

```typescript
this.dataService.data$.subscribe(value => {
  this.data = value;
});
```

### Scenario 8: How do you prevent users from accessing the dashboard without logging in?

Expected answer: Implement authentication using route guards.

typescript

```typescript
export const authGuard: CanActivateFn = () => {
  const auth = inject(AuthService);
  const router = inject(Router);

  if (auth.isLoggedIn()) {
    return true;
  }

  return router.createUrlTree(['/login']);
};
```

Remember: Route guards improve navigation control, but backend APIs must independently validate authentication and authorization.

### Scenario 9: Your component has multiple subscriptions. How do you avoid memory leaks?

Expected answer: Use the async pipe or `takeUntilDestroyed()`.

typescript

```typescript
private destroyRef = inject(DestroyRef);

ngOnInit() {
  this.userService.getUsers().pipe(
    takeUntilDestroyed(this.destroyRef)
  ).subscribe(users => {
    this.users = users;
  });
}
```

### Scenario 10: API response takes a long time. How will you show a loader?

Expected answer: Maintain a loading flag.

typescript

```typescript
isLoading = false;

getUsers() {
  this.isLoading = true;

  this.http.get('/api/users').pipe(
    finalize(() => this.isLoading = false)
  ).subscribe({
    next: response => this.users = response,
    error: error => console.error(error)
  });
}
```

HTML:

HTMLWrap linesCopy code

```html
<div *ngIf="isLoading">
  Loading...
</div>

<div *ngIf="!isLoading">
  User data loaded
</div>
```

### Scenario 11: How do you handle API errors globally?

Expected answer: Use an HTTP interceptor.

typescript

```typescript
export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  return next(req).pipe(
    catchError(error => {
      if (error.status === 401) {
        console.log('Unauthorized');
      } else if (error.status === 500) {
        console.log('Server error');
      }

      return throwError(() => error);
    })
  );
};
```

### Scenario 12: You have 10,000 records to display in a table. How will you improve performance?

Expected answer:

- Server-side pagination.
- Virtual scrolling.
- Search and filtering on the backend.
- Track items using a unique ID.
- OnPush change detection.
- Avoid rendering unnecessary columns and rows.

### Scenario 13: How do you implement role-based access?

Expected answer: Use role-based route guards and backend authorization.

typescript

```typescript
export const roleGuard: CanActivateFn = (route) => {
  const auth = inject(AuthService);

  const allowedRoles = route.data['roles'] as string[];

  return allowedRoles.some(role => auth.hasRole(role));
};
```

Route:

typescript

```typescript
{
  path: 'admin',
  component: AdminComponent,
  canActivate: [roleGuard],
  data: {
    roles: ['ADMIN']
  }
}
```

### Scenario 14: A child component is not updating when the parent object changes. What could be the reason?

Expected answer: With OnPush change detection, mutating an existing object may not change its reference.

Incorrect:

typescript

```typescript
this.user.name = 'David';
```

Correct:

typescript

```typescript
this.user = {
  ...this.user,
  name: 'David'
};
```

Creating a new reference helps Angular detect the changed input.

### Scenario 15: How do you implement auto logout when a token expires?

Expected answer:

1. Track token expiration.
2. Check expiry during authentication initialization.
3. Use a timer or token-expiry mechanism.
4. Clear authentication state when expired.
5. Redirect to login.
6. Handle 401 responses through an interceptor.
7. Enforce token validity on the backend.

### Scenario 16: How do you implement dependent dropdowns, such as Country and State?

Expected answer: Use `valueChanges` with `switchMap`.

typescript

```typescript
countryControl.valueChanges.pipe(
  distinctUntilChanged(),
  switchMap(countryId =>
    countryId
      ? this.http.get(`/api/states/${countryId}`)
      : of([])
  )
).subscribe(states => {
  this.states = states;
});
```

When the country changes, the state list is refreshed.

### Scenario 17: How do you implement file upload in Angular?

Expected answer: Use `FormData` and HttpClient.

typescript

```typescript
uploadFile(file: File) {
  const formData = new FormData();

  formData.append('file', file);

  return this.http.post('/api/upload', formData);
}
```

### Scenario 18: You want to cache API responses. How will you implement it?

Expected answer: Use `shareReplay()` for sharing and caching an observable response.

typescript

```typescript
private users$ = this.http.get('/api/users').pipe(
  shareReplay(1)
);

getUsers() {
  return this.users$;
}
```

For production applications, consider cache invalidation, errors, authentication changes, and expiration.

# 5. Angular Practical Coding Interview Questions

These questions are commonly asked in coding rounds.

| No. | Coding question | Concept |
| --- | --- | --- |
| 1 | Reverse a string | JavaScript |
| 2 | Find duplicate elements in an array | Array methods |
| 3 | Remove duplicate objects from an array | Map / Set |
| 4 | Find the second-largest number | Array sorting |
| 5 | Implement search functionality | RxJS |
| 6 | Implement pagination | Angular |
| 7 | Create custom pipe | Pipes |
| 8 | Create custom directive | Directives |
| 9 | Implement parent-child communication | Input / Output |
| 10 | Implement dynamic forms | Reactive Forms |
| 11 | Implement file upload | FormData |
| 12 | Implement HTTP interceptor | HttpClient |
| 13 | Implement route guards | Routing |
| 14 | Implement autocomplete | RxJS |
| 15 | Create reusable components | Component architecture |

## 6. Real-Time Project-Based Interview Questions

Interviewers frequently ask questions about your actual project. Prepare these answers with examples from your experience.

1. Explain your current Angular project architecture.
2. Which Angular version are you using?
3. How many modules or feature areas are there?
4. How do you manage authentication?
5. How do you handle API integration?
6. How do you share data between components?
7. How do you handle global errors?
8. How do you implement role-based access?
9. How do you manage state?
10. How do you optimize application performance?
11. How do you handle reusable components?
12. How do you implement lazy loading?
13. How do you manage environment configurations?
14. How do you deploy an Angular application?
15. What was the most challenging issue you solved in your project?

### Sample answer: Explain your Angular project architecture.

You can structure your answer like this:

"My application follows a component-based architecture. We have separate feature areas for Login, Dashboard, Users, Reports, and Settings.

We maintain reusable components for common UI elements. Services handle business logic and API integration. HTTP interceptors manage authentication headers and common error handling. Angular Router handles navigation, and route guards protect secured pages.

We use Reactive Forms for form validation and RxJS for asynchronous operations. We also follow lazy loading to improve initial application performance."

# 7. Important Quick-Fire Interview Questions

| Question | Short answer |
| --- | --- |
| What is SPA? | Single Page Application |
| What is CLI? | Command Line Interface |
| What is RxJS? | Reactive Extensions for JavaScript |
| What is async pipe? | Subscribes and unsubscribes automatically |
| What is trackBy? | Helps Angular identify list items efficiently |
| What is ng-container? | Logical container without an extra DOM element |
| What is ng-template? | Defines a template fragment |
| What is ng-content? | Used for content projection |
| What is CORS? | Cross-Origin Resource Sharing |
| What is SSR? | Server-Side Rendering |
| What is hydration? | Reusing server-rendered HTML on the client |
| What is standalone component? | Component that doesn't require an NgModule declaration |
| What is zone.js? | Traditionally tracks asynchronous activity for change detection |
| What is resolver? | Loads required data before route activation |
| What is a pure pipe? | Runs when its input arguments change |
| What is a custom validator? | User-defined form validation logic |

# 8. Practice Your Angular Interview

Here is a small interactive mock interview. Try answering before checking the expected answer.

Angular Mock Interview

5 Questions

1. Which RxJS operator is best for search autocomplete?

mergeMap

switchMap

concatMap

exhaustMap

2. Which operator waits for all finite API calls to complete and emits their final values together?

combineLatest

forkJoin

debounceTime

Subject

3. How do you share data between unrelated Angular components?

ViewChild only

Shared service with Subject or Signal

ngOnInit

Constructor only

4. Which change detection strategy can reduce unnecessary component checks?

Default only

OnPush

JIT

None

5. Which API helps clean up subscriptions when a component is destroyed?

takeUntilDestroyed

setTimeout

map

filter

 Submit answers

## My recommendation for interview preparation

Focus on these five areas first:

1. JavaScript and TypeScript: Closures, promises, async/await, array methods, ES6.
2. Angular fundamentals: Components, lifecycle hooks, directives, pipes, dependency injection.
3. RxJS: Subject, BehaviorSubject, switchMap, mergeMap, forkJoin, combineLatest.
4. Real-time scenarios: API integration, authentication, interceptors, forms, performance optimization.
5. Project explanation: Architecture, challenges, responsibilities, and deployment.

I can also prepare a complete Angular interview question bank with 100+ questions and detailed answers, including real-time scenarios and coding examples, organized according to your experience level.
