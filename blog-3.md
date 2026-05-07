# How Generics Help Build Reusable and Strictly Typed Code in TypeScript

Generics in TypeScript allow developers to create reusable functions, components, and classes while still keeping strong type safety.

Instead of writing separate logic for different data types, Generics let you write one flexible solution that works with multiple types.

---

# Why Generics Are Useful

Without Generics, developers often duplicate code.

Example:

```ts
function getString(value: string): string {
  return value;
}

function getNumber(value: number): number {
  return value;
}
```

This creates unnecessary repetition.

---

# Using Generics

With Generics, one function can work for any type safely.

```ts
function getValue<T>(value: T): T {
  return value;
}
```

Now it works with:

```ts
getValue<string>("Hello");
getValue<number>(100);
getValue<boolean>(true);
```

---

# How Type Safety Is Maintained

The type passed into the function becomes the same type returned from the function.

Example:

```ts
const name = getValue("Jahir");
```

TypeScript automatically understands:

```ts
name: string;
```

So Generics keep flexibility **without losing type safety**.

---

# Reusable Generic Interfaces

```ts
interface ApiResponse<T> {
  success: boolean;
  data: T;
}
```

Usage:

```ts
const userResponse: ApiResponse<{ name: string }> = {
  success: true,
  data: {
    name: "Jahir",
  },
};
```

Now the same interface can work with any data structure.

---

# Generic React Component Example

```ts
type ListProps<T> = {
  items: T[];
};

function List<T>({ items }: ListProps<T>) {
  return console.log(items);
}
```

This component can handle:

- users
- products
- posts
- any data type

while remaining strictly typed.

---

# Generic Constraints

Sometimes you want to use Generics but limit which types can be passed. This is called a **Generic Constraint**.

```ts
function getLength<T extends { length: number }>(item: T): number {
  return item.length;
}
```

Now, TypeScript only allows types that have a `.length` property (like strings or arrays). This prevents errors while keeping the code reusable.

---

# Benefits of Generics

- Reusable code
- Strong type safety
- Less duplication
- Better scalability
- Improved developer experience
- Smart autocomplete and IntelliSense

---

# Final Thoughts

Generics are one of the most powerful features in TypeScript.

They help developers write flexible and reusable code while preserving strict typing.

Instead of sacrificing safety for reusability, Generics give you both at the same time.