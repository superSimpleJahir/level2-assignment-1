# How `Pick` and `Omit` Utility Types Keep Your TypeScript Code DRY

When building large TypeScript applications, one common problem developers face is **code duplication**.

The same properties often appear in multiple interfaces:

- API response types
- form types
- update payloads
- public user data
- admin data
- database models

If we repeatedly rewrite similar interfaces, the code becomes:

- harder to maintain
- error-prone
- inconsistent
- difficult to scale

This is where TypeScript utility types like:

- `Pick`
- `Omit`

become extremely powerful.

They help developers create specialized "slices" of a larger interface without rewriting code.

This keeps the codebase **DRY (Don't Repeat Yourself)**.

In this article, we'll deeply explore:

- What DRY means
- Problems caused by duplicated interfaces
- What `Pick` does
- What `Omit` does
- How they create specialized slices
- Real-world examples
- Best practices

---

# What Does DRY Mean?

DRY stands for:

> Don't Repeat Yourself

It is one of the most important software engineering principles.

The idea is simple:

> Avoid duplicating logic, structures, and definitions.

Instead of rewriting the same information multiple times, create it once and reuse it everywhere.

This improves:

- maintainability
- readability
- consistency
- scalability

---

# The Problem with Duplicate Interfaces

Suppose we have a master interface:

```ts
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
  createdAt: string;
}
```

Now imagine we need different versions of this data.

For example:

- Public profile
- Login form
- Registration form
- Admin dashboard
- User update payload

Without utility types, developers often rewrite interfaces manually.

---

# Example of Code Duplication

```ts
interface PublicUser {
  id: number;
  name: string;
  email: string;
}

interface UserUpdate {
  name: string;
  email: string;
}
```

This seems harmless at first.

But problems quickly appear.

---

# Why Duplication Is Dangerous

Suppose later we rename:

```ts
name;
```

to:

```ts
fullName;
```

Now we must manually update every duplicated interface.

Missing even one place creates inconsistency and bugs.

This becomes painful in large applications.

---

# Enter TypeScript Utility Types

TypeScript provides built-in utility types to solve this problem.

Two of the most useful are:

- `Pick`
- `Omit`

They allow us to derive smaller interfaces from a master interface.

Instead of rewriting properties manually, we generate them automatically.

---

# Understanding `Pick`

`Pick` creates a new type by selecting specific properties from another type.

---

# Syntax

```ts
Pick<Type, Keys>;
```

- `Type` → the original interface
- `Keys` → the properties you want

---

# Example

```ts
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
  createdAt: string;
}

type PublicUser = Pick<User, "id" | "name" | "email">;
```

---

# Result

```ts
type PublicUser = {
  id: number;
  name: string;
  email: string;
};
```

We created a smaller "slice" of the `User` interface without duplicating code.

---

# Why `Pick` Is Powerful

If the original `User` interface changes, the derived type automatically stays updated.

Example:

```ts
interface User {
  id: number;
  fullName: string;
  email: string;
}
```

Now `PublicUser` also updates automatically.

No duplication.

No inconsistency.

---

# Real-World Example of `Pick`

Suppose an API returns full user data:

```ts
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
  role: string;
}
```

But a React component only needs:

- name
- email

Instead of rewriting a new interface:

```ts
type UserCardProps = Pick<User, "name" | "email">;
```

This keeps the component connected to the source of truth.

---

# Understanding `Omit`

`Omit` works in the opposite way.

Instead of selecting properties, it removes properties.

---

# Syntax

```ts
Omit<Type, Keys>;
```

- `Type` → original interface
- `Keys` → properties to remove

---

# Example

```ts
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
}
```

Now create a safe public version:

```ts
type SafeUser = Omit<User, "password">;
```

---

# Result

```ts
type SafeUser = {
  id: number;
  name: string;
  email: string;
};
```

The `password` field is removed automatically.

---

# Why `Omit` Is Extremely Useful

In real applications, some fields should never be exposed publicly.

Examples:

- passwords
- tokens
- internal IDs
- private metadata

`Omit` helps safely exclude them without rewriting interfaces.

---

# Creating Specialized "Slices" of a Master Interface

This is one of the biggest advantages of `Pick` and `Omit`.

You define one master interface:

```ts
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
  role: string;
  createdAt: string;
}
```

Then generate specialized slices for different purposes.

---

# Example Slices

## Public User

```ts
type PublicUser = Omit<User, "password">;
```

---

## Login Data

```ts
type LoginData = Pick<User, "email" | "password">;
```

---

## User Card

```ts
type UserCard = Pick<User, "name" | "email">;
```

---

## Admin View

```ts
type AdminView = Pick<User, "id" | "name" | "email" | "role">;
```

---

# Why This Approach Is Better

Instead of creating multiple disconnected interfaces, all slices stay connected to the master interface.

This creates:

- consistency
- scalability
- maintainability

---

# Keeping Code DRY

Without utility types:

```ts
interface LoginData {
  email: string;
  password: string;
}

interface UserCard {
  name: string;
  email: string;
}
```

Repeated properties appear everywhere.

With utility types:

```ts
type LoginData = Pick<User, "email" | "password">;

type UserCard = Pick<User, "name" | "email">;
```

Now there is only one source of truth.

This perfectly follows the DRY principle.

---

# Easier Refactoring

Suppose we rename:

```ts
email;
```

to:

```ts
emailAddress;
```

If we manually duplicated interfaces, we must update everything ourselves.

But with `Pick` and `Omit`, derived types automatically reflect the change.

This makes refactoring safer and faster.

---

# Better Scalability

Large applications may contain hundreds of related interfaces.

Using utility types prevents the codebase from becoming messy.

Especially useful in:

- React apps
- Next.js apps
- APIs
- Node.js backends
- large enterprise systems

---

# Combining `Pick` and `Omit`

You can even combine them.

---

# Example

```ts
type UpdateUserData = Partial<Pick<User, "name" | "email">>;
```

This creates a type where only `name` and `email` are allowed, and they are both optional (useful for update forms).

---

# Another Real-World Example

Imagine an e-commerce app.

---

# Master Product Interface

```ts
interface Product {
  id: number;
  title: string;
  description: string;
  price: number;
  stock: number;
  supplierCost: number;
  createdAt: string;
}
```

---

# Product Card

```ts
type ProductCard = Pick<Product, "title" | "price">;
```

---

# Public Product API

```ts
type PublicProduct = Omit<Product, "supplierCost">;
```

---

# Admin Product View

```ts
type AdminProduct = Product;
```

One master interface.

Multiple specialized slices.

Zero duplication.

---

# Benefits of Using `Pick` and `Omit`

---

# 1. Reduces Repetition

No need to rewrite properties again and again.

---

# 2. Creates a Single Source of Truth

The master interface controls all derived types.

---

# 3. Makes Refactoring Easier

Changes automatically propagate.

---

# 4. Improves Consistency

All types stay synchronized.

---

# 5. Prevents Bugs

Less duplication means fewer mismatches.

---

# 6. Improves Readability

Intent becomes clearer.

Example:

```ts
type PublicUser = Omit<User, "password">;
```

This instantly explains the purpose.

---

# Best Practices

## Create a Strong Master Interface

Start with a complete source-of-truth interface.

---

## Use `Pick` for Small Subsets

Good when selecting a few properties.

---

## Use `Omit` for Excluding Sensitive Fields

Especially useful for API responses.

---

## Avoid Excessive Manual Interfaces

If interfaces repeat many properties, utility types are probably better.

---

# Important Concept: Derived Types Stay Connected

This is the key idea.

With manual duplication:

```ts
interface A {
  name: string;
}

interface B {
  name: string;
}
```

These interfaces are disconnected.

But with utility types:

```ts
type B = Pick<A, "name">;
```

`B` is now linked to `A`.

Changes stay synchronized automatically.

---

# Final Thoughts

`Pick` and `Omit` are some of the most practical and powerful utility types in TypeScript.

They allow developers to create smaller, specialized versions of large interfaces without duplicating code.

This keeps applications:

- cleaner
- safer
- easier to maintain
- more scalable

Most importantly, they help enforce the DRY principle by ensuring there is only one true definition of your data structures.

In professional TypeScript applications, mastering utility types like `Pick` and `Omit` is essential for writing maintainable code.

---

# Quick Recap

- `Pick` selects specific properties
- `Omit` removes specific properties
- Both create specialized slices of interfaces
- They reduce duplication
- They keep code DRY
- Derived types stay connected to the master interface
- Easier refactoring and maintenance