# Async Execution Context (Demo Project)

## 1) Solution Content

The solution contains two folders with projects:

### `.NET`

A demo using .NET and ASP.NET Core

- `ExecutionContextDemo.NetCore` - The main Web API project.
- `ExecutionContextDemo.NetCore.Business` - Business logic

### `.NET Framework`

A demo using .NET Framework and ASP.NET

- `ExecutionContextDemo` - The main Web API project
- `ExecutionContextDemo.Business` - Business logic

## 2) How To Use

For each of the two projects (NetCore and NetFramework) do:

- Put a breakpoint in the `DemoController` and compare the `before` and `after` instances when `ConfigureAwait(false)` method is used.
  - Observe that ASP.NET is behaving differently than ASP.NET Core.

- Remove the `ConfigureAwait(false)` method call and check again the `before` and `after` instances.
  - Same behavior is obtained if the method is called with `true` argument: `ConfigureAwait(true)`
- Add/Remove `ConfigureAwait(false)` in the business layer class (`ValuesUseCase`) and observe that, back in the `DemoController` the  `before` and `after` instances are not influenced at all.