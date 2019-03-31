# IGAMT Client Developer's Documentation

1. **File Structure**
2. **Actions**
3. **Shared Components**
4. **CSS**

## 1. File Structure
This section explains the general pattern of the file structure followed in the app, config files and implementations have been omitted for simplicity.

```bash
├── app
│   ├── modules (contains modules of the application)
│   │   ├── core (main module of the application features, contains core features such as Login,Register,Home...) 
│   │   │   ├── components
│   │   │   ├── services
│   │   │   ├── models
│   │   │   └── core.module.ts
│   │   ├── shared (module containing all the shared components between the other modules of the application)
│   │   │   ├── components
│   │   │   ├── services
│   │   │   └── shared.module.ts
│   │   └── [Other Modules (Ig, ValueSet, Segment ...)]
│   ├── root-store (folder containing the definition of the NgRx store of the application)
│   │   ├── index.ts (definition of the whole state of the application)
│   │   └── [Feature Stores] (folder containing state/action/effects/selectors/reducer of a particular 
│   │       feature such as Authentication, Alerts)
│   ├── app-routing.module.ts (main routing definition)
│   └── app.module.ts (main module of the application (bootstrapped))
└── [...]
```

## 2. Actions
### 2.1. Authentication
List of all the authentication related actions.

```ts
// [Bootstrap Authentication] Check Authentication Status, dispatched when bootstrapping the app to check the user's authentication status
export class BootstrapCheckAuthStatus implements Action {
  readonly type = AuthenticationActionTypes.BootstrapCheckAuthStatus;
}

export class LoginRequest {
  username: string;
  password: string;
}

// [Login Page Authentication] Login Request, dispatched when a User tries to login from the login page
export class LoginPageRequest implements Action {
  readonly type = AuthenticationActionTypes.LoginPageRequest;
  constructor(readonly payload: LoginRequest) { }
}

// [Authentication] Login Success, dispatched when Login was successful
export class LoginSuccess implements Action {
  readonly type = AuthenticationActionTypes.LoginSuccess;
  constructor(readonly payload: User) { }
}

// [Authentication] Login Failure, dispatched when login attempt has failed
export class LoginFailure implements Action {
  readonly type = AuthenticationActionTypes.LoginFailure;
  constructor(readonly errors: string[]) { }
}

// [Interceptor Authentication] Unauthorized Request, dispatched when a request was unauthorized which means cookie token has expired'
export class UnauthorizedRequest implements Action {
  readonly type = AuthenticationActionTypes.UnauthorizedRequest;
  constructor(readonly errors: string[]) { }
}

// [Logout Button Authentication] Logout Request, dispatched when the user click the Logout button
export class LogoutRequest implements Action {
  readonly type = AuthenticationActionTypes.LogoutRequest;
}

// [Authentication] dispatched when logout was successful
export class LogoutSuccess implements Action {
  readonly type = AuthenticationActionTypes.LogoutSuccess;
}

// [Authentication] Update Authentication Status, dispatched to update the User's authentication state
export class UpdateAuthStatus implements Action {
  readonly type = AuthenticationActionTypes.UpdateAuthStatus;
  constructor(readonly payload: {
    userInfo: User,
    status: boolean,
    errors: string[],
  }) { }
}
```

### 2.2. Alert Messages
List of action to use in order to interact with page alerts.

```ts
// [PageMessages] Add Messages, dispatched to add alert messages
export class AddMessages implements Action {
  readonly type = PageMessagesActionTypes.AddMessages;
  constructor(readonly payload: Message[]) { }
}

// [PageMessages] Delete Messages, dispatched to delete alert messages
export class DeleteMessages implements Action {
  readonly type = PageMessagesActionTypes.DeleteMessage;
  constructor(readonly payload: number) { }
}

// [PageMessages] Clear All, Dispatched to clear all alerts
export class ClearAll implements Action {
  readonly type = PageMessagesActionTypes.ClearAll;
}
```


