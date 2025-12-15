# JavaScript vs TypeScript - React/Next/React Native Cheatsheet

## Základní Syntax Srovnání

### Deklarace Proměnných

| Concept | JavaScript | TypeScript |
|---------|-----------|-----------|
| Const | `const name = "John";` | `const name: string = "John";` |
| Let | `let count = 0;` | `let count: number = 0;` |
| Multiple types | `const value = 123;` | `const value: string \| number = 123;` |
| Any (vyhni se) | `const x = something;` | `const x: any = something;` |

### Funkce

**JavaScript:**
```javascript
// Tradiční
function add(a, b) {
  return a + b;
}

// Arrow funkce
const add = (a, b) => a + b;

// S objektem
const greet = (user) => {
  return `Ahoj ${user.name}`;
};
```

**TypeScript:**
```typescript
// Tradiční
function add(a: number, b: number): number {
  return a + b;
}

// Arrow funkce
const add = (a: number, b: number): number => a + b;

// S objektem a typem
interface User {
  name: string;
  age: number;
}

const greet = (user: User): string => {
  return `Ahoj ${user.name}`;
};

// Optional parametr
const greet = (user: User, greeting?: string): string => {
  return `${greeting || "Ahoj"} ${user.name}`;
};

// Default parametr
const greet = (user: User, greeting: string = "Ahoj"): string => {
  return `${greeting} ${user.name}`;
};
```

---

## React Komponenty

### Základní Komponenta

**JavaScript:**
```javascript
function Welcome() {
  return <h1>Ahoj!</h1>;
}

// Arrow
const Welcome = () => <h1>Ahoj!</h1>;

// S props
function Greeting(props) {
  return <h1>Ahoj {props.name}</h1>;
}

// Destructured
function Greeting({ name, age }) {
  return <h1>Ahoj {name}, věk {age}</h1>;
}
```

**TypeScript:**
```typescript
// Funkční komponenta
function Welcome(): JSX.Element {
  return <h1>Ahoj!</h1>;
}

// S React.FC typem (starší styl)
const Welcome: React.FC = () => <h1>Ahoj!</h1>;

// S props typem - DOPORUČENO
interface GreetingProps {
  name: string;
  age: number;
  email?: string; // optional
}

function Greeting({ name, age, email }: GreetingProps): JSX.Element {
  return <h1>Ahoj {name}, věk {age}</h1>;
}

// S children typem
interface CardProps {
  title: string;
  children: React.ReactNode;
}

function Card({ title, children }: CardProps): JSX.Element {
  return (
    <div>
      <h2>{title}</h2>
      {children}
    </div>
  );
}
```

---

### useState Hook

**JavaScript:**
```javascript
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Počet: {count}</p>
      <button onClick={() => setCount(count + 1)}>+</button>
    </div>
  );
}

// Více stavů
function Form() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");

  return (
    <>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <input value={email} onChange={(e) => setEmail(e.target.value)} />
    </>
  );
}

// Objekt stav
function User() {
  const [user, setUser] = useState({ name: "John", age: 30 });

  const updateName = (newName) => {
    setUser(prev => ({ ...prev, name: newName }));
  };

  return <div>{user.name}</div>;
}
```

**TypeScript:**
```typescript
import { useState } from "react";

function Counter(): JSX.Element {
  const [count, setCount] = useState<number>(0);
  // nebo bez explicitního typu:
  // const [count, setCount] = useState(0);

  return (
    <div>
      <p>Počet: {count}</p>
      <button onClick={() => setCount(count + 1)}>+</button>
    </div>
  );
}

// Více stavů s typy
interface FormState {
  name: string;
  email: string;
}

function Form(): JSX.Element {
  const [form, setForm] = useState<FormState>({
    name: "",
    email: ""
  });

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const { name, value } = e.target;
    setForm(prev => ({ ...prev, [name]: value }));
  };

  return (
    <>
      <input name="name" value={form.name} onChange={handleChange} />
      <input name="email" value={form.email} onChange={handleChange} />
    </>
  );
}

// Objekt stav s typem
interface User {
  name: string;
  age: number;
}

function UserComponent(): JSX.Element {
  const [user, setUser] = useState<User>({ name: "John", age: 30 });

  const updateName = (newName: string): void => {
    setUser(prev => ({ ...prev, name: newName }));
  };

  return <div>{user.name}</div>;
}
```

---

### useEffect Hook

**JavaScript:**
```javascript
import { useEffect, useState } from "react";

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const fetchUser = async () => {
      try {
        const response = await fetch(`/api/users/${userId}`);
        const data = await response.json();
        setUser(data);
      } finally {
        setLoading(false);
      }
    };

    fetchUser();
  }, [userId]);

  if (loading) return <div>Načítám...</div>;
  return <div>{user?.name}</div>;
}

// Cleanup
useEffect(() => {
  const timer = setInterval(() => console.log("tick"), 1000);
  return () => clearInterval(timer);
}, []);
```

**TypeScript:**
```typescript
import { useEffect, useState } from "react";

interface User {
  id: number;
  name: string;
  email: string;
}

interface UserProfileProps {
  userId: number;
}

function UserProfile({ userId }: UserProfileProps): JSX.Element {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState<boolean>(true);

  useEffect(() => {
    const fetchUser = async (): Promise<void> => {
      try {
        const response = await fetch(`/api/users/${userId}`);
        const data: User = await response.json();
        setUser(data);
      } finally {
        setLoading(false);
      }
    };

    fetchUser();
  }, [userId]);

  if (loading) return <div>Načítám...</div>;
  return <div>{user?.name}</div>;
}

// Cleanup s typem
useEffect(() => {
  const timer: NodeJS.Timeout = setInterval(() => console.log("tick"), 1000);
  return () => clearInterval(timer);
}, []);
```

---

### useContext Hook

**JavaScript:**
```javascript
import { createContext, useContext, useState } from "react";

const ThemeContext = createContext("light");

function App() {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      <Header />
    </ThemeContext.Provider>
  );
}

function Header() {
  const { theme, setTheme } = useContext(ThemeContext);
  return (
    <button onClick={() => setTheme(theme === "light" ? "dark" : "light")}>
      Toggle
    </button>
  );
}
```

**TypeScript:**
```typescript
import { createContext, useContext, useState, ReactNode } from "react";

interface ThemeContextType {
  theme: "light" | "dark";
  setTheme: (theme: "light" | "dark") => void;
}

const ThemeContext = createContext<ThemeContextType | undefined>(undefined);

interface AppProps {
  children: ReactNode;
}

function App({ children }: AppProps): JSX.Element {
  const [theme, setTheme] = useState<"light" | "dark">("light");

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

function Header(): JSX.Element {
  const context = useContext(ThemeContext);

  if (!context) {
    throw new Error("useTheme musí být v App Provideru");
  }

  const { theme, setTheme } = context;

  return (
    <button onClick={() => setTheme(theme === "light" ? "dark" : "light")}>
      Toggle
    </button>
  );
}

// Vlastní hook na context
function useTheme(): ThemeContextType {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error("useTheme musí být v App Provideru");
  }
  return context;
}
```

---

### Custom Hook

**JavaScript:**
```javascript
import { useState, useEffect } from "react";

function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchData = async () => {
      try {
        const response = await fetch(url);
        const json = await response.json();
        setData(json);
      } catch (err) {
        setError(err);
      } finally {
        setLoading(false);
      }
    };

    fetchData();
  }, [url]);

  return { data, loading, error };
}

// Použití
function App() {
  const { data: users, loading } = useFetch("/api/users");
  if (loading) return <div>Načítám...</div>;
  return <div>{users.length} uživatelů</div>;
}
```

**TypeScript:**
```typescript
import { useState, useEffect } from "react";

interface FetchState<T> {
  data: T | null;
  loading: boolean;
  error: Error | null;
}

function useFetch<T>(url: string): FetchState<T> {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState<boolean>(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    const fetchData = async (): Promise<void> => {
      try {
        const response = await fetch(url);
        const json: T = await response.json();
        setData(json);
      } catch (err) {
        setError(err as Error);
      } finally {
        setLoading(false);
      }
    };

    fetchData();
  }, [url]);

  return { data, loading, error };
}

// Použití
interface User {
  id: number;
  name: string;
}

function App(): JSX.Element {
  const { data: users, loading } = useFetch<User[]>("/api/users");
  if (loading) return <div>Načítám...</div>;
  return <div>{users?.length || 0} uživatelů</div>;
}
```

---

## Next.js Specifické

### Server Component vs Client Component

**JavaScript:**
```javascript
// Server component (default) - bez "use client"
// Lze použít async
export default async function Page() {
  const data = await fetch("http://localhost:3000/api/data");
  const posts = await data.json();

  return <div>{posts.length} příspěvků</div>;
}

// Client component - musí mít "use client"
"use client";
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

**TypeScript:**
```typescript
// Server component
import { ReactElement } from "react";

interface Post {
  id: number;
  title: string;
}

export default async function Page(): Promise<ReactElement> {
  const response = await fetch("http://localhost:3000/api/data");
  const posts: Post[] = await response.json();

  return <div>{posts.length} příspěvků</div>;
}

// Client component
"use client";
import { useState, ReactElement } from "react";

export default function Counter(): ReactElement {
  const [count, setCount] = useState<number>(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

---

### Dynamic Routing

**JavaScript:**
```javascript
// app/products/[id]/page.js
export async function generateStaticParams() {
  const products = await fetch("http://api/products").then(r => r.json());
  return products.map(p => ({ id: p.id.toString() }));
}

export default async function ProductPage({ params }) {
  const { id } = await params;
  const product = await fetch(`http://api/products/${id}`).then(r => r.json());

  return <h1>{product.name}</h1>;
}
```

**TypeScript:**
```typescript
// app/products/[id]/page.tsx
import { ReactElement } from "react";

interface Product {
  id: number;
  name: string;
  price: number;
}

export async function generateStaticParams(): Promise<{ id: string }[]> {
  const products: Product[] = await fetch("http://api/products").then(r => r.json());
  return products.map(p => ({ id: p.id.toString() }));
}

interface PageProps {
  params: Promise<{ id: string }>;
}

export default async function ProductPage({ params }: PageProps): Promise<ReactElement> {
  const { id } = await params;
  const product: Product = await fetch(`http://api/products/${id}`).then(r => r.json());

  return <h1>{product.name}</h1>;
}
```

---

### API Routes

**JavaScript:**
```javascript
// app/api/users/route.js
export async function GET(request) {
  const users = [
    { id: 1, name: "John" },
    { id: 2, name: "Jane" }
  ];

  return Response.json(users);
}

export async function POST(request) {
  const body = await request.json();

  if (!body.name) {
    return Response.json(
      { error: "Jméno je povinné" },
      { status: 400 }
    );
  }

  return Response.json(body, { status: 201 });
}
```

**TypeScript:**
```typescript
// app/api/users/route.ts
import { NextRequest, NextResponse } from "next/server";

interface User {
  id: number;
  name: string;
  email: string;
}

interface CreateUserRequest {
  name: string;
  email: string;
}

export async function GET(request: NextRequest): Promise<Response> {
  const users: User[] = [
    { id: 1, name: "John", email: "john@example.com" },
    { id: 2, name: "Jane", email: "jane@example.com" }
  ];

  return NextResponse.json(users);
}

export async function POST(request: NextRequest): Promise<Response> {
  try {
    const body: CreateUserRequest = await request.json();

    if (!body.name || !body.email) {
      return NextResponse.json(
        { error: "Jméno a email jsou povinné" },
        { status: 400 }
      );
    }

    const newUser: User = {
      id: 3,
      name: body.name,
      email: body.email
    };

    return NextResponse.json(newUser, { status: 201 });
  } catch (error) {
    return NextResponse.json(
      { error: "Server error" },
      { status: 500 }
    );
  }
}
```

---

### Middleware

**JavaScript:**
```javascript
// middleware.js
import { NextRequest, NextResponse } from "next/server";

export function middleware(request) {
  // Přidej header
  const requestHeaders = new Headers(request.headers);
  requestHeaders.set("x-pathname", request.nextUrl.pathname);

  // Přesměruj
  if (request.nextUrl.pathname === "/old") {
    return NextResponse.redirect(new URL("/new", request.url));
  }

  return NextResponse.next({
    request: { headers: requestHeaders }
  });
}

export const config = {
  matcher: ["/((?!_next|.*\\..*|public).*)"]
};
```

**TypeScript:**
```typescript
// middleware.ts
import { NextRequest, NextResponse } from "next/server";

export function middleware(request: NextRequest): NextResponse {
  // Přidej header
  const requestHeaders = new Headers(request.headers);
  requestHeaders.set("x-pathname", request.nextUrl.pathname);

  // Přesměruj
  if (request.nextUrl.pathname === "/old") {
    return NextResponse.redirect(new URL("/new", request.url));
  }

  return NextResponse.next({
    request: { headers: requestHeaders }
  });
}

export const config = {
  matcher: ["/((?!_next|.*\\..*|public).*)"]
};
```

---

## React Native

### Základní Komponenta

**JavaScript:**
```javascript
import { View, Text, StyleSheet } from "react-native";

function Welcome() {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Ahoj!</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: "center",
    alignItems: "center",
    backgroundColor: "#fff"
  },
  title: {
    fontSize: 24,
    fontWeight: "bold"
  }
});

export default Welcome;
```

**TypeScript:**
```typescript
import { View, Text, StyleSheet } from "react-native";
import { ReactElement } from "react";

function Welcome(): ReactElement {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Ahoj!</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: "center",
    alignItems: "center",
    backgroundColor: "#fff"
  },
  title: {
    fontSize: 24,
    fontWeight: "bold"
  }
});

export default Welcome;
```

---

### Button a Inputs

**JavaScript:**
```javascript
import { View, Button, TextInput, Alert } from "react-native";
import { useState } from "react";

function Form() {
  const [name, setName] = useState("");

  const handlePress = () => {
    Alert.alert("Ahoj", name);
  };

  return (
    <View>
      <TextInput
        placeholder="Tvoje jméno"
        value={name}
        onChangeText={setName}
      />
      <Button title="Odeslat" onPress={handlePress} />
    </View>
  );
}

export default Form;
```

**TypeScript:**
```typescript
import { View, Button, TextInput, Alert, ViewStyle, TextInputChangeEventData } from "react-native";
import { useState, ReactElement } from "react";

function Form(): ReactElement {
  const [name, setName] = useState<string>("");

  const handlePress = (): void => {
    Alert.alert("Ahoj", name);
  };

  const handleChangeText = (text: string): void => {
    setName(text);
  };

  return (
    <View>
      <TextInput
        placeholder="Tvoje jméno"
        value={name}
        onChangeText={handleChangeText}
      />
      <Button title="Odeslat" onPress={handlePress} />
    </View>
  );
}

export default Form;
```

---

### FlatList (Seznam)

**JavaScript:**
```javascript
import { FlatList, View, Text, StyleSheet } from "react-native";

function UserList() {
  const data = [
    { id: "1", name: "John" },
    { id: "2", name: "Jane" },
    { id: "3", name: "Bob" }
  ];

  const renderItem = ({ item }) => (
    <View style={styles.item}>
      <Text>{item.name}</Text>
    </View>
  );

  return (
    <FlatList
      data={data}
      renderItem={renderItem}
      keyExtractor={item => item.id}
    />
  );
}

const styles = StyleSheet.create({
  item: {
    padding: 10,
    borderBottomWidth: 1,
    borderBottomColor: "#ccc"
  }
});

export default UserList;
```

**TypeScript:**
```typescript
import { FlatList, View, Text, StyleSheet, ListRenderItem } from "react-native";
import { ReactElement } from "react";

interface User {
  id: string;
  name: string;
}

function UserList(): ReactElement {
  const data: User[] = [
    { id: "1", name: "John" },
    { id: "2", name: "Jane" },
    { id: "3", name: "Bob" }
  ];

  const renderItem: ListRenderItem<User> = ({ item }) => (
    <View style={styles.item}>
      <Text>{item.name}</Text>
    </View>
  );

  return (
    <FlatList
      data={data}
      renderItem={renderItem}
      keyExtractor={(item: User) => item.id}
    />
  );
}

const styles = StyleSheet.create({
  item: {
    padding: 10,
    borderBottomWidth: 1,
    borderBottomColor: "#ccc"
  }
});

export default UserList;
```

---

### Hook v React Native

**JavaScript:**
```javascript
import { useState, useEffect } from "react";
import { View, Text } from "react-native";

function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    console.log("Counter se změnilo na:", count);
  }, [count]);

  return (
    <View>
      <Text>Počet: {count}</Text>
      <Text onPress={() => setCount(count + 1)}>Přidat</Text>
    </View>
  );
}

export default Counter;
```

**TypeScript:**
```typescript
import { useState, useEffect, ReactElement } from "react";
import { View, Text } from "react-native";

function Counter(): ReactElement {
  const [count, setCount] = useState<number>(0);

  useEffect(() => {
    console.log("Counter se změnilo na:", count);
  }, [count]);

  const handlePress = (): void => {
    setCount(count + 1);
  };

  return (
    <View>
      <Text>Počet: {count}</Text>
      <Text onPress={handlePress}>Přidat</Text>
    </View>
  );
}

export default Counter;
```

---

## Srovnění Event Handlers

| Situace | JavaScript | TypeScript |
|---------|-----------|-----------|
| Click | `onClick={() => handleClick()}` | `onClick={() => handleClick()}: void` |
| Input | `onChange={(e) => setName(e.target.value)}` | `onChange={(e: React.ChangeEvent<HTMLInputElement>) => setName(e.target.value)}: void` |
| Submit | `onSubmit={(e) => { e.preventDefault(); }}` | `onSubmit={(e: React.FormEvent<HTMLFormElement>): void => { e.preventDefault(); }}` |
| Native Touch | `onPress={() => console.log("pressed")}` | `onPress={(): void => console.log("pressed")}` |

---

## Poznámky k TypeScript

### Kdy Není Nutný Explicitní Typ

```typescript
// TypeScript sám pozná typ - nemusíš psát
const count = useState(0); // Pozná: [number, (value: number) => void]

const message = "Hello"; // string
const age = 30; // number
const active = true; // boolean

// Ovšem v komplexních případech je typ užitečný:
const result = useState<{ name: string; age: number }>({ name: "John", age: 30 });
```

### Generics - Universální Typy

```typescript
// Hook pro libovolný typ
function useFetch<T>(url: string): { data: T | null; loading: boolean } {
  // ...
}

// Použití
const { data: users } = useFetch<User[]>("/api/users");
const { data: post } = useFetch<Post>("/api/posts/1");
```

### Union Types - Více Možností

```typescript
// Proměnná může být string nebo number
const id: string | number = 123;

// Status může být jen určité hodnoty
const status: "loading" | "error" | "success" = "loading";

// Function return
function getStatus(): "online" | "offline" {
  return Math.random() > 0.5 ? "online" : "offline";
}
```

### Optional Chaining a Nullish Coalescing

```typescript
// Bezpečný přístup k properties
const name = user?.address?.city; // Vrátí undefined pokud user není

// Default hodnota
const city = user?.address?.city ?? "Neznámé"; // ?? pracuje s null/undefined
const theme = settings.theme || "light"; // || ignoruje falsy hodnoty
```

---

## Porovnání: Jaký Typ Zvolit?

### Kdy Používat JavaScript

✅ Malé projekty
✅ Prototypování
✅ Učení React
✅ Věřiš si s testováním

### Kdy Používat TypeScript

✅ Velké projekty
✅ Tým vývojářů
✅ Komplexní logika
✅ Chceš zachytit chyby v buildtime
✅ Čtivější dokumentace v kódu

### Kdy Používat React

✅ Web aplikace
✅ SPA (Single Page Application)
✅ Interaktivní UI
✅ React ekosystém

### Kdy Používat Next.js

✅ SEO potřeba
✅ Server-side rendering
✅ Plné-stack aplikace
✅ API potřeba
✅ Lepší performace

### Kdy Používat React Native

✅ Mobilní aplikace iOS/Android
✅ Cross-platform
✅ Sdílení kódu s webem
✅ Nativní performance

---

## Quick Debugging Tips

**JavaScript:**
```javascript
console.log(value); // Tisk do konzole
console.error(error); // Error zpráva
console.table(data); // Tabulka
debugger; // Breakpoint
```

**TypeScript:**
```typescript
// Vyzkoušej Ctrl+Space pro autocomplete!
// Hover přes proměnnou pro typ info

// Type assertion (když TypeScript nevěří)
const str = value as string;

// Non-null assertion
const value = data!.name; // Říkáš TypeScriptu: věř mi, není null
```

---

## Užitečné Resources

- [React Docs](https://react.dev)
- [Next.js Docs](https://nextjs.org/docs)
- [React Native Docs](https://reactnative.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs)
- [MDN Web Docs](https://developer.mozilla.org)

---

*Poslední aktualizace: React 18+, Next.js 15, TypeScript 5.9, React Native 0.72*
