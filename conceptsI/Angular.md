Angular Interview Questions and Answers – Complete Guide
Here is a beginner-to-advanced Angular interview preparation guide, following the same format as the React guide.

It covers Angular fundamentals, components, directives, data binding, services, dependency injection, RxJS, routing, forms, performance optimization, and advanced concepts with practical code examples.

The answers are written in simple language so you can understand them and explain them confidently in interviews.

1. Angular Basic Interview Questions
1. What is Angular?
Angular is an open-source, TypeScript-based frontend framework developed and maintained by Google.

It is used to build dynamic, scalable, and single-page web applications (SPAs).

We use Angular because:

It provides a component-based architecture.

It supports two-way data binding.

It provides dependency injection.

It has built-in routing.

It provides reactive forms and template-driven forms.

It supports RxJS for asynchronous programming.

2. What are the main features of Angular?
The main features are:

Components

Directives

Data binding

Dependency Injection (DI)

Services

Routing

Pipes

Forms

RxJS and Observables

Lazy loading

TypeScript support

3. What is the difference between Angular and JavaScript?
Angular

JavaScript

Frontend framework

Programming language

Used to build web applications

Used to implement application logic

Uses TypeScript primarily

Uses JavaScript

Provides routing and dependency injection

These features need libraries or custom implementation

Has a structured architecture

Does not enforce a particular architecture

4. What is the difference between Angular and React?
Angular

React

Frontend framework

UI library

Developed by Google

Developed by Meta

Uses TypeScript primarily

Uses JavaScript or TypeScript

Has built-in routing options through Angular Router

Usually uses an external routing library

Uses dependency injection

Does not have built-in general-purpose DI

Supports template-based HTML

Commonly uses JSX

Supports RxJS

Can use RxJS or other state management tools

5. What is TypeScript, and why does Angular use it?
TypeScript is a programming language developed by Microsoft. It is a superset of JavaScript that adds static typing and other features.

Angular uses TypeScript because:

It provides type safety.

It helps detect errors during development.

It supports interfaces and classes.

It improves code readability and maintainability.

It provides better IDE support.

Example:

typescript
let name: string = "Rahul";
let age: number = 25;
let isActive: boolean = true;
6. What is a Single Page Application (SPA)?
A Single Page Application is a web application that loads a main HTML page and dynamically updates its content without requiring a full page reload for every navigation.

Examples:

Gmail

Google Maps

Angular-based dashboards

7. What is a component in Angular?
A component is the basic building block of an Angular application.

A component controls a part of the user interface.

It generally consists of:

TypeScript file

HTML template

CSS/SCSS styles

Component metadata

Example:

typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-home',
  template: '<h1>Hello Angular</h1>'
})
export class HomeComponent {}
8. What is a module in Angular?
An NgModule is a class decorated with @NgModule that groups related components, directives, pipes, and services.

Example:

typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

@NgModule({
  declarations: [],
  imports: [BrowserModule],
  providers: [],
  bootstrap: []
})
export class AppModule {}
Important: Modern Angular also supports standalone components, which do not require an NgModule.

9. What is the difference between Angular and AngularJS?
Angular

AngularJS

Modern Angular framework

Older JavaScript framework

Uses TypeScript primarily

Uses JavaScript

Component-based architecture

Controller and scope-based architecture

Supports modern dependency injection

Uses its own DI system

Better support for modern application development

Legacy framework

Uses modern change detection mechanisms

Uses digest cycle

10. What is a template in Angular?
A template is the HTML structure used to display a component's UI.

Example:

typescript
@Component({
  selector: 'app-user',
  template: `
    <h1>{{ name }}</h1>
  `
})
export class UserComponent {
  name = 'Rahul';
}
11. What is a selector in Angular?
A selector defines the HTML tag or CSS selector used to display a component.

Example:

typescript
@Component({
  selector: 'app-header',
  template: '<h1>Header</h1>'
})
export class HeaderComponent {}
Usage:

<app-header></app-header>
12. What is data binding in Angular?
Data binding connects component data with the HTML template.

Angular supports four main types:

Interpolation

Property binding

Event binding

Two-way data binding

13. What is interpolation?
Interpolation is used to display component data in HTML.

Syntax:

{{ expression }}
Example:

typescript
export class AppComponent {
  name = 'Rahul';
}
<h1>Hello {{ name }}</h1>
Output: Hello Rahul.

14. What is property binding?
Property binding is used to bind component data to an HTML element property.

Syntax:

[property]="value"
Example:

<img [src]="imageUrl">
<button [disabled]="isDisabled">Submit</button>
15. What is event binding?
Event binding is used to handle user events such as clicks, input, and keyboard events.

Syntax:

(event)="method()"
Example:

typescript
export class AppComponent {
  showMessage() {
    alert('Button clicked!');
  }
}
<button (click)="showMessage()">Click Me</button>
16. What is two-way data binding?
Two-way data binding means data can flow from the component to the template and from the template back to the component.

Angular uses [(ngModel)] for two-way binding.

Example:

typescript
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-root',
  imports: [FormsModule],
  template: `
    <input [(ngModel)]="name">
    <h2>{{ name }}</h2>
  `
})
export class AppComponent {
  name = 'Rahul';
}
When the user changes the input, the component property is also updated.

17. What is the difference between interpolation and property binding?
Interpolation

Property Binding

Uses {{ }}

Uses [ ]

Commonly displays text

Sets DOM element properties

Converts expression results to strings

Passes values as property values

Example: {{ name }}

Example: [disabled]="isDisabled"

18. What are directives in Angular?
Directives are classes that add behavior to elements in Angular applications.

There are three main types:

Component directives

Structural directives

Attribute directives

Examples:

*ngIf

*ngFor

ngClass

ngStyle

19. What is the difference between structural and attribute directives?
Structural Directives

Attribute Directives

Change the DOM structure

Change the appearance or behavior of an element

Add or remove elements

Modify existing elements

Examples: *ngIf, *ngFor

Examples: ngClass, ngStyle

Modern Angular also supports built-in control flow syntax such as @if and @for.

20. What are pipes in Angular?
Pipes are used to transform data in templates.

Common built-in pipes:

DatePipe

UpperCasePipe

LowerCasePipe

CurrencyPipe

DecimalPipe

PercentPipe

JsonPipe

Example:

<h1>{{ name | uppercase }}</h1>
<p>{{ today | date:'dd/MM/yyyy' }}</p>
21. What is a custom pipe?
A custom pipe is a pipe created by developers to transform data according to application requirements.

Example:

typescript
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
  name: 'reverse',
  standalone: true
})
export class ReversePipe implements PipeTransform {
  transform(value: string): string {
    return value.split('').reverse().join('');
  }
}
Usage:

<h1>{{ 'Angular' | reverse }}</h1>
22. What is the difference between a component and a directive?
Component

Directive

Has its own template

Usually does not have its own template

Controls a UI section

Adds behavior or changes existing elements

Uses @Component

Uses @Directive

Example: HeaderComponent

Example: HighlightDirective

Technically, a component is also a special kind of directive.

23. What is lifecycle in Angular?
Angular lifecycle refers to the stages a component goes through from creation to destruction.

Important lifecycle hooks:

ngOnChanges()

ngOnInit()

ngDoCheck()

ngAfterContentInit()

ngAfterContentChecked()

ngAfterViewInit()

ngAfterViewChecked()

ngOnDestroy()

24. What is ngOnInit()?
ngOnInit() is a lifecycle hook that runs after Angular initializes the component's input properties.

It is commonly used for:

Initializing component data.

Calling APIs.

Setting initial values.

Loading data.

Example:

typescript
export class AppComponent implements OnInit {
  ngOnInit() {
    console.log('Component initialized');
  }
}
25. What is the difference between constructor and ngOnInit()?
Constructor

ngOnInit

TypeScript class feature

Angular lifecycle hook

Runs when the class is instantiated

Runs after Angular initializes inputs

Commonly used for dependency injection

Commonly used for initialization logic

Not an Angular lifecycle hook

Angular lifecycle hook

26. What is ngOnDestroy()?
ngOnDestroy() is a lifecycle hook that runs just before Angular destroys a component or directive.

It is used for:

Unsubscribing from Observables.

Clearing timers.

Removing event listeners.

Cleaning up resources.

Example:

typescript
export class AppComponent implements OnDestroy {
  ngOnDestroy() {
    console.log('Component destroyed');
  }
}
27. What is ngOnChanges()?
ngOnChanges() is a lifecycle hook that runs whenever an input property changes.

Example:

typescript
import { Component, Input, OnChanges } from '@angular/core';

@Component({
  selector: 'app-child',
  template: '<h1>{{ name }}</h1>'
})
export class ChildComponent implements OnChanges {
  @Input() name = '';

  ngOnChanges() {
    console.log('Input property changed');
  }
}
28. What is the difference between ngOnInit and ngOnChanges?
ngOnInit

ngOnChanges

Runs once after initial input initialization

Runs when input values change

Used for initialization

Used to respond to input changes

Does not run again during normal updates

Can run multiple times

Runs after the first ngOnChanges

Runs before ngOnInit on initial initialization

29. What is the purpose of @Input()?
@Input() is used to pass data from a parent component to a child component.

Example:

Parent component:

<app-child [username]="userName"></app-child>
Child component:

typescript
@Input() username = '';
30. What is the purpose of @Output()?
@Output() is used to send events from a child component to a parent component.

It commonly works with EventEmitter.

Example:

Child component:

typescript
import { Component, Output, EventEmitter } from '@angular/core';

@Component({
  selector: 'app-child',
  template: `
    <button (click)="sendData()">Send</button>
  `
})
export class ChildComponent {
  @Output() messageEvent = new EventEmitter<string>();

  sendData() {
    this.messageEvent.emit('Hello Parent');
  }
}
Parent component:

<app-child
  (messageEvent)="receiveData($event)">
</app-child>
typescript
receiveData(message: string) {
  console.log(message);
}
31. What is the difference between @Input() and @Output()?
@Input()

@Output()

Parent to child communication

Child to parent communication

Receives data

Emits events

Uses property binding

Uses event binding

Example: [name]="username"

Example: (messageEvent)="handle($event)"

32. What is ViewChild in Angular?
@ViewChild() is used to access a child component, directive, or DOM element from the component's view.

Example:

typescript
import { Component, ElementRef, ViewChild, AfterViewInit } from '@angular/core';

@Component({
  selector: 'app-root',
  template: `<input #myInput>`
})
export class AppComponent implements AfterViewInit {
  @ViewChild('myInput') myInput!: ElementRef;

  ngAfterViewInit() {
    this.myInput.nativeElement.focus();
  }
}
33. What is the difference between ViewChild and ContentChild?
ViewChild

ContentChild

Accesses elements in the component's own view

Accesses projected content

Uses @ViewChild()

Uses @ContentChild()

Commonly used with template elements

Commonly used with ng-content

34. What is ng-content in Angular?
ng-content is used for content projection.

It allows a parent component to pass HTML content into a child component.

Example:

Child component:

<div class="card">
  <ng-content></ng-content>
</div>
Parent component:

<app-card>
  <h2>Hello Angular</h2>
  <p>This is projected content.</p>
</app-card>
35. What is the purpose of trackBy in Angular?
trackBy helps Angular identify items in a list using a unique identifier.

It reduces unnecessary DOM updates when a list changes.

Example using modern Angular syntax:

@for (user of users; track user.id) {
  <p>{{ user.name }}</p>
}
With the older *ngFor syntax, we can use trackBy.

36. What is the difference between ngIf and ngFor?
ngIf

ngFor

Used for conditional rendering

Used for list rendering

Displays an element when a condition is true

Repeats an element for each item

Example: *ngIf

Example: *ngFor

Modern alternative: @if

Modern alternative: @for

2. Angular Services and Dependency Injection Interview Questions
37. What is a service in Angular?
A service is a TypeScript class used to share data and business logic between multiple components.

Services are commonly used for:

API calls.

Authentication.

Data sharing.

Business logic.

Reusable functionality.

Example:

typescript
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'
})
export class UserService {
  getUser() {
    return 'Rahul';
  }
}
38. What is Dependency Injection (DI) in Angular?
Dependency Injection is a design pattern in which Angular provides the required dependencies to a class instead of the class creating them manually.

Example:

typescript
import { Component, inject } from '@angular/core';

@Component({
  selector: 'app-root',
  template: '<h1>{{ user }}</h1>'
})
export class AppComponent {
  private userService = inject(UserService);

  user = this.userService.getUser();
}
Benefits:

Code reusability.

Loose coupling.

Easy testing.

Better maintainability.

39. What is the purpose of @Injectable()?
@Injectable() is a decorator that allows Angular to treat a class as available for dependency injection.

Example:

typescript
@Injectable({
  providedIn: 'root'
})
export class AuthService {}
providedIn: 'root' makes the service available through the application's root injector.

40. What is the difference between a component and a service?
Component

Service

Controls UI

Contains reusable logic

Has a template

Usually does not have a template

Uses @Component

Commonly uses @Injectable

Handles user interaction

Handles data and business logic

41. What is providedIn: 'root'?
providedIn: 'root' tells Angular to provide a service through the root application injector.

Example:

typescript
@Injectable({
  providedIn: 'root'
})
export class AuthService {}
It generally provides one shared service instance throughout the application when injected from the root injector.

42. What are different types of dependency injection providers?
Common provider configurations include:

useClass: Provides an instance of a class.

useValue: Provides a fixed value.

useFactory: Creates a dependency using a factory function.

useExisting: Uses an existing provider as an alias.

Example:

typescript
providers: [
  { provide: 'APP_NAME', useValue: 'My Angular App' }
]
43. What is lazy loading in Angular?
Lazy loading means loading a feature or route only when the user navigates to it.

It reduces the initial application bundle size.

Example:

typescript
const routes: Routes = [
  {
    path: 'admin',
    loadComponent: () =>
      import('./admin/admin.component')
        .then(m => m.AdminComponent)
  }
];
44. What is the difference between eager loading and lazy loading?
Eager Loading

Lazy Loading

Loads code as part of initial loading

Loads code when required

Can increase initial bundle size

Can reduce initial bundle size

Useful for frequently needed features

Useful for large or less frequently used features

45. What is an HTTP Interceptor in Angular?
An HTTP interceptor is used to intercept HTTP requests and responses.

Common use cases:

Adding authentication tokens.

Handling errors.

Logging requests.

Adding common headers.

Managing loading indicators.

Example using a functional interceptor:

typescript
import { HttpInterceptorFn } from '@angular/common/http';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = 'sample-token';

  const authReq = req.clone({
    setHeaders: {
      Authorization: `Bearer ${token}`
    }
  });

  return next(authReq);
};
3. Angular Hooks, RxJS and Observables Interview Questions
46. What is RxJS in Angular?
RxJS stands for Reactive Extensions for JavaScript.

It is a library used for reactive programming with asynchronous data streams.

Angular uses RxJS for:

HTTP requests.

Event handling.

Reactive forms.

Routing events.

Asynchronous data handling.

47. What is an Observable?
An Observable is a data stream that can emit multiple values over time.

Example:

typescript
import { Observable } from 'rxjs';

const observable = new Observable(observer => {
  observer.next('Hello');
  observer.next('Angular');
  observer.complete();
});

observable.subscribe(value => {
  console.log(value);
});
Output:

text
Hello
Angular
48. What is the difference between Observable and Promise?
Observable

Promise

Can emit multiple values

Resolves one value or rejects

Lazy by default

Starts its work when created

Can be cancelled through unsubscription

No built-in cancellation

Supports RxJS operators

Supports then/catch/finally

Can be synchronous or asynchronous

Represents an asynchronous result

49. What is subscribe() in Angular?
subscribe() is used to listen to values emitted by an Observable.

Example:

typescript
this.http.get('/api/users').subscribe({
  next: data => console.log(data),
  error: error => console.log(error),
  complete: () => console.log('Completed')
});
50. What are RxJS operators?
RxJS operators are functions used to transform, filter, combine, or control Observable streams.

Important operators:

map(): Transforms values.

filter(): Filters values.

tap(): Performs side effects.

switchMap(): Switches to a new Observable.

mergeMap(): Runs inner Observables concurrently.

concatMap(): Processes inner Observables sequentially.

debounceTime(): Delays emissions until a period of inactivity.

catchError(): Handles errors.

take(): Takes a specified number of values.

51. What is the difference between map and switchMap?
map

switchMap

Transforms emitted values

Transforms values into Observables and switches to the latest one

Does not flatten nested Observables

Flattens inner Observables

Useful for simple transformations

Useful for search and API requests

Example:

typescript
searchControl.valueChanges.pipe(
  switchMap(value =>
    this.http.get(`/api/search?q=${value}`)
  )
);
52. What is the difference between switchMap, mergeMap and concatMap?
Operator

Behavior

switchMap

Cancels the previous inner subscription when a new value arrives

mergeMap

Runs inner subscriptions concurrently

concatMap

Processes inner subscriptions one by one

Use cases:

switchMap: Search suggestions.

mergeMap: Independent parallel requests.

concatMap: Ordered operations.

53. What is BehaviorSubject?
BehaviorSubject is a special type of Subject that stores the latest value and immediately emits it to new subscribers.

Example:

typescript
import { BehaviorSubject } from 'rxjs';

const userSubject = new BehaviorSubject('Rahul');

userSubject.subscribe(value => {
  console.log(value);
});

userSubject.next('Amit');
The first subscriber receives Rahul, then receives Amit.

54. What is the difference between Subject and BehaviorSubject?
Subject

BehaviorSubject

Does not require an initial value

Requires an initial value

Does not store the latest value for new subscribers

Stores the latest value

New subscribers receive future emissions

New subscribers immediately receive the current value

55. What is the difference between Subject and Observable?
Observable

Subject

Usually used as a data source

Can act as both an Observable and an Observer

Usually unicast

Multicasts to multiple subscribers

Subscribers receive emissions independently

Multiple subscribers share emissions

56. What is async pipe in Angular?
The async pipe automatically subscribes to an Observable or Promise in the template and returns its latest emitted value.

It also handles unsubscription when the view is destroyed or the expression reference changes.

Example:

typescript
users$ = this.http.get('/api/users');
<div *ngIf="users$ | async as users">
  @for (user of users; track user.id) {
    <p>{{ user.name }}</p>
  }
</div>
57. How do you unsubscribe from an Observable?
We can unsubscribe using:

unsubscribe()

takeUntil()

takeUntilDestroyed()

Async pipe

Modern Angular provides takeUntilDestroyed() for managing subscription cleanup.

Example:

typescript
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { DestroyRef, inject } from '@
ChatGPT is AI and can make mistakes.


Chat with ChatGPT
Ask ChatGPT
