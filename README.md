# Microstack Frontend

The official Angular frontend for the **Microstack** platform.  
This application provides the complete user interface and communicates exclusively through the **API Gateway**, interacting with the distributed microservices architecture (Users, Orders, Inventory, Notifications).
This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 20.3.7.

---

## 🚀 Features

- Modular and scalable Angular application  
- Fully decoupled from backend implementation  
- Integrated with the API Gateway  
- Ready to consume distributed microservices  
- Modern UI architecture using Angular Material  

---

## 📦 Tech Stack

- **Angular 17+**
- **TypeScript**
- **Angular Material**
- **RxJS**
- Communicates with backend through **REST via API Gateway**

---

## 📁 Project Structure

``` text
microstack-frontend/
├── src/
│ ├── app/
│ ├── assets/
│ ├── environments/
│ └── index.html
├── angular.json
├── package.json
├── tsconfig.json
└── README.md
```

## Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

## Running unit tests

To execute unit tests with the [Karma](https://karma-runner.github.io) test runner, use the following command:

```bash
ng test
```

## Running end-to-end tests

For end-to-end (e2e) testing, run:

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
