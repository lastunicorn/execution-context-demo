## 2) Solution Content

The solution contains two folders with projects:

### `Net`

A demo using .NET and ASP.NET Core

- `ExecutionContextDemo.NetCore` - The main Web API project.
- `ExecutionContextDemo.NetCore.Business` - Business logic

### `NetFramework`

A demo using .NET Framework and ASP.NET

- `ExecutionContextDemo` - The main Web API project
- `ExecutionContextDemo.Business` - Business logic

## 3) How To Use

Put a breakpoint in the `DummyController` and compare the `before` and `after` instances when `ConfigureAwait(false)` is used or not.