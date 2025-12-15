# TypeScript + Next.js Cheatsheet

## TypeScript Základy

### Typy
```typescript
// Primitvní typy
const name: string = "John";
const age: number = 30;
const active: boolean = true;
const anything: any = "može být cokoliv";
const nothing: null = null;
const undefined_val: undefined = undefined;

// Union typy
const id: string | number = 123;
const status: "active" | "inactive" = "active";

// Array
const numbers: number[] = [1, 2, 3];
const strings: Array<string> = ["a", "b"];
const mixed: (string | number)[] = [1, "a", 2];

// Tuple
const tuple: [string, number, boolean] = ["hello", 42, true];

// Any vs Unknown
const unknown_val: unknown = "něco";
// unknown_val.toLowerCase(); // ERROR - musíš zkontrolovat typ
const any_val: any = "něco";
any_val.toLowerCase(); // OK - nebezpečné!
```

### Interfaces vs Types
```typescript
// Interface - pro objekty
interface User {
  id: number;
  name: string;
  email?: string; // optional
  readonly createdAt: Date; // readonly
}

// Interface - rozšíření
interface Admin extends User {
  role: "admin" | "user";
}

// Type - flexibilnější
type Status = "active" | "inactive";
type Callback = (data: string) => void;

// Type - objekty
type Product = {
  id: number;
  name: string;
};

// Intersection
type UserWithRole = User & { role: string };

// Generics
interface Container<T> {
  value: T;
  getValue(): T;
}

const stringContainer: Container<string> = {
  value: "hello",
  getValue() { return this.value; }
};
```

### Funkce
```typescript
// Definice
function add(a: number, b: number): number {
  return a + b;
}

// Arrow funkce
const multiply = (a: number, b: number): number => a * b;

// Optional parametry
function greet(name: string, age?: number): string {
  return `Hello ${name}`;
}

// Default parametry
function createUser(name: string, role: string = "user"): void {
  console.log(name, role);
}

// Rest parametry
function sum(...numbers: number[]): number {
  return numbers.reduce((a, b) => a + b, 0);
}

// Callback typy
type Handler = (data: string) => void;
function register(callback: Handler) {
  callback("event");
}

// Generic funkce
function getFirstItem<T>(arr: T[]): T {
  return arr[0];
}

const first = getFirstItem([1, 2, 3]); // number
const firstStr = getFirstItem(["a", "b"]); // string
```

### Utility Types
```typescript
// Partial - všechny pole optional
type PartialUser = Partial<User>;

// Required - všechny pole required
type RequiredUser = Required<User>;

// Readonly - všechna pole readonly
type ReadonlyUser = Readonly<User>;

// Pick - vyber určitá pole
type UserPreview = Pick<User, "id" | "name">;

// Omit - vynech určitá pole
type UserWithoutEmail = Omit<User, "email">;

// Record - key-value mapování
type RolePermissions = Record<"admin" | "user", string[]>;

// Exclude/Extract
type NonString = Exclude<string | number | boolean, string>; // number | boolean
type StringOrNumber = Extract<string | number | boolean, string | number>; // string | number

// ReturnType
function getUser() { return { id: 1, name: "John" }; }
type UserReturn = ReturnType<typeof getUser>; // { id: number; name: string }

// Awaited - rozbalení Promise
type ResolvedUser = Awaited<Promise<User>>;
```

---

## Next.js 15 (App Router)

### Struktura Projektu
```
app/
├── layout.tsx           # Root layout
├── page.tsx             # Home page (/)
├── [locale]/            # Dynamic segment
│   ├── layout.tsx
│   ├── page.tsx
│   ├── products/
│   │   ├── page.tsx     # /products
│   │   ├── [id]/
│   │   │   └── page.tsx # /products/:id
│   │   └── loading.tsx  # Loading stav
│   └── error.tsx        # Error handling
├── api/
│   ├── route.ts         # GET /api
│   └── users/
│       └── route.ts     # GET/POST /api/users
└── not-found.tsx        # 404 stránka

src/
├── components/          # React komponenty
├── lib/                 # Utility funkce
├── hooks/               # Custom hooks
├── types/               # TypeScript typy
└── config/              # Konfigurace
```

### Layouts
```typescript
// app/layout.tsx - Root layout
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Můj Web",
  description: "Popis",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="cs">
      <body>{children}</body>
    </html>
  );
}

// app/[locale]/layout.tsx - Nested layout
export default function LocaleLayout({
  children,
  params,
}: {
  children: React.ReactNode;
  params: Promise<{ locale: string }>;
}) {
  const { locale } = use(params); // Next.js 15 - params je Promise

  return (
    <div lang={locale}>
      {children}
    </div>
  );
}
```

### Stránky (Pages)
```typescript
// app/products/page.tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Produkty",
};

export default async function ProductsPage() {
  const products = await fetchProducts();

  return (
    <div>
      {products.map(p => (
        <div key={p.id}>{p.name}</div>
      ))}
    </div>
  );
}

// app/products/[id]/page.tsx - Dynamic route
export async function generateStaticParams() {
  const products = await fetchProducts();
  return products.map(p => ({ id: p.id }));
}

export const dynamicParams = false; // only pre-generated

type Props = {
  params: Promise<{ id: string }>;
};

export default async function ProductPage({ params }: Props) {
  const { id } = await params;
  const product = await fetchProduct(id);

  return <div>{product.name}</div>;
}
```

### Komponenty
```typescript
// Server Component (default)
export default async function ServerComponent() {
  const data = await fetchData();
  return <div>{data}</div>;
}

// Client Component
"use client";
import { useState } from "react";

export function ClientComponent() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}

// Component s Props typováním
interface Props {
  title: string;
  count?: number;
  children: React.ReactNode;
  onClick: (id: number) => void;
}

export function MyComponent({
  title,
  count = 0,
  children,
  onClick,
}: Props) {
  return <div>{title}</div>;
}

// Async Server Component
interface User {
  id: number;
  name: string;
}

export async function UserProfile({ userId }: { userId: number }) {
  const user = await fetch(`/api/users/${userId}`).then(r => r.json());
  return <div>{user.name}</div>;
}
```

### Routing a Navigace
```typescript
// app/page.tsx
"use client";
import { useRouter, usePathname, useSearchParams } from "next/navigation";
import Link from "next/link";

export default function HomePage() {
  const router = useRouter();
  const pathname = usePathname(); // "/cs/products"
  const searchParams = useSearchParams();
  const page = searchParams.get("page"); // "1"

  return (
    <>
      {/* Link - preload a navigace */}
      <Link href="/about">O nás</Link>

      {/* Programatická navigace */}
      <button onClick={() => router.push("/products")}>
        Produkty
      </button>

      {/* Zpět */}
      <button onClick={() => router.back()}>Zpět</button>

      {/* Refresh */}
      <button onClick={() => router.refresh()}>Obnovit</button>
    </>
  );
}
```

### Data Fetching
```typescript
// Server Component - Best Practice
async function getUser(id: number) {
  const res = await fetch(`/api/users/${id}`, {
    cache: "force-cache", // ISR
    next: { revalidate: 3600 } // revalidate každou hodinu
  });
  if (!res.ok) throw new Error("Failed");
  return res.json();
}

export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const user = await getUser(parseInt(id));

  return <div>{user.name}</div>;
}

// Client Component - useEffect
"use client";
import { useEffect, useState } from "react";

export function UserList() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch("/api/users")
      .then(r => r.json())
      .then(setUsers)
      .finally(() => setLoading(false));
  }, []);

  if (loading) return <div>Načítám...</div>;
  return <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

### API Routes
```typescript
// app/api/users/route.ts
import { NextRequest, NextResponse } from "next/server";

export async function GET(request: NextRequest) {
  const searchParams = request.nextUrl.searchParams;
  const page = searchParams.get("page") || "1";

  return NextResponse.json(
    { users: [], page },
    { status: 200 }
  );
}

export async function POST(request: NextRequest) {
  const body = await request.json();

  // Validace
  if (!body.name) {
    return NextResponse.json(
      { error: "Jméno je povinné" },
      { status: 400 }
    );
  }

  // Uložení do DB
  const user = await saveUser(body);

  return NextResponse.json(user, { status: 201 });
}

// Dynamic API route - app/api/users/[id]/route.ts
export async function GET(
  request: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;
  const user = await getUser(id);

  if (!user) {
    return NextResponse.json(
      { error: "Uživatel nenalezen" },
      { status: 404 }
    );
  }

  return NextResponse.json(user);
}
```

### Middleware
```typescript
// middleware.ts
import { NextRequest, NextResponse } from "next/server";

export function middleware(request: NextRequest) {
  // Přidej header
  const requestHeaders = new Headers(request.headers);
  requestHeaders.set("x-pathname", request.nextUrl.pathname);

  // Přesměruj
  if (request.nextUrl.pathname === "/old-page") {
    return NextResponse.redirect(new URL("/new-page", request.url));
  }

  return NextResponse.next({
    request: {
      headers: requestHeaders,
    },
  });
}

export const config = {
  matcher: [
    /*
     * Zahrň všechny request path kromě následujících:
     * - _next/static (static files)
     * - _next/image (image optimization)
     * - favicon.ico (favicon file)
     */
    "/((?!_next/static|_next/image|favicon.ico).*)",
  ],
};
```

### Forms
```typescript
// app/submit-form/page.tsx
"use client";
import { FormEvent } from "react";
import { useFormStatus } from "react-dom";

export function SubmitButton() {
  const { pending } = useFormStatus();

  return (
    <button type="submit" disabled={pending}>
      {pending ? "Odesílám..." : "Odeslat"}
    </button>
  );
}

export default function FormPage() {
  async function handleSubmit(formData: FormData) {
    "use server";

    const name = formData.get("name");
    const email = formData.get("email");

    await saveData({ name, email });
  }

  return (
    <form action={handleSubmit}>
      <input name="name" type="text" required />
      <input name="email" type="email" required />
      <SubmitButton />
    </form>
  );
}
```

### Loading a Error Handling
```typescript
// app/products/loading.tsx
export default function Loading() {
  return <div>Načítám produkty...</div>;
}

// app/products/error.tsx
"use client";
import { useEffect } from "react";

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  useEffect(() => {
    console.error(error);
  }, [error]);

  return (
    <div>
      <h2>Chyba!</h2>
      <button onClick={() => reset()}>Zkusit znovu</button>
    </div>
  );
}

// app/not-found.tsx
export default function NotFound() {
  return (
    <div>
      <h1>404 - Stránka nenalezena</h1>
    </div>
  );
}
```

### Metadata
```typescript
// app/layout.tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Můj Web",
  description: "Popis webu",
  keywords: ["typescript", "next.js"],
  authors: [{ name: "Jméno" }],
  openGraph: {
    type: "website",
    title: "Můj Web",
    description: "Popis",
    url: "https://example.com",
  },
};

// app/products/[id]/page.tsx - Dynamic metadata
export async function generateMetadata({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const product = await fetchProduct(id);

  return {
    title: product.name,
    description: product.description,
  };
}
```

### Styling
```typescript
// Inline styles
<div style={{ color: "red", padding: "10px" }}>Text</div>

// CSS modules
// app/page.module.css
.container {
  max-width: 1200px;
  margin: 0 auto;
}

// app/page.tsx
import styles from "./page.module.css";
export default function Page() {
  return <div className={styles.container}>Content</div>;
}

// Tailwind (config v tailwind.config.ts)
export default function Page() {
  return (
    <div className="max-w-4xl mx-auto px-4 py-8">
      <h1 className="text-3xl font-bold">Nadpis</h1>
    </div>
  );
}

// classnames utilita
import clsx from "clsx";

<div className={clsx(
  "base-class",
  isActive && "active",
  type === "primary" && "primary"
)}>
  Content
</div>
```

### Env Variables
```typescript
// .env.local
DATABASE_URL=postgresql://...
NEXT_PUBLIC_API_URL=https://api.example.com

// Použití
const dbUrl = process.env.DATABASE_URL; // Server-side only
const apiUrl = process.env.NEXT_PUBLIC_API_URL; // Client & Server

// Type safety
declare global {
  namespace NodeJS {
    interface ProcessEnv {
      DATABASE_URL: string;
      NEXT_PUBLIC_API_URL: string;
    }
  }
}
```

### Cookies a Sessions
```typescript
// app/api/route.ts
import { cookies } from "next/headers";

export async function POST(request: Request) {
  const cookieStore = await cookies();

  // Nastavit cookie
  cookieStore.set("sessionId", "123abc", {
    httpOnly: true,
    secure: true,
    maxAge: 60 * 60 * 24, // 1 den
    path: "/",
  });

  // Přečíst cookie
  const sessionId = cookieStore.get("sessionId");

  return Response.json({ ok: true });
}

// Client component
"use client";
import { useTransition } from "react";

export function LoginForm() {
  const [pending, startTransition] = useTransition();

  function handleLogin() {
    startTransition(async () => {
      const res = await fetch("/api/login", { method: "POST" });
    });
  }

  return <button onClick={handleLogin}>Login</button>;
}
```

### Performance
```typescript
// Image Optimization
import Image from "next/image";

export default function Page() {
  return (
    <Image
      src="/image.png"
      alt="Popis"
      width={600}
      height={400}
      priority // LCP image
    />
  );
}

// Dynamic import - Code splitting
import dynamic from "next/dynamic";

const DynamicComponent = dynamic(() => import("./heavy-component"), {
  loading: () => <p>Načítám...</p>,
});

export default function Page() {
  return <DynamicComponent />;
}

// Suspense - Progressive loading
"use client";
import { Suspense } from "react";

function SlowComponent() {
  throw new Promise(resolve => setTimeout(resolve, 3000));
}

export default function Page() {
  return (
    <Suspense fallback={<div>Načítám...</div>}>
      <SlowComponent />
    </Suspense>
  );
}
```

### Custom Hooks
```typescript
// hooks/useLocalStorage.ts
import { useState, useEffect } from "react";

export function useLocalStorage<T>(key: string, initialValue: T) {
  const [storedValue, setStoredValue] = useState<T>(initialValue);

  useEffect(() => {
    const item = localStorage.getItem(key);
    if (item) {
      setStoredValue(JSON.parse(item));
    }
  }, [key]);

  const setValue = (value: T) => {
    setStoredValue(value);
    localStorage.setItem(key, JSON.stringify(value));
  };

  return [storedValue, setValue] as const;
}

// Použití
const [name, setName] = useLocalStorage("name", "John");
```

---

## Česte Chyby a Řešení

### 1. Server vs Client
```typescript
// ❌ ŠPATNĚ - Data fetching v client component
"use client";
const data = await fetchData(); // ERROR!

// ✅ SPRÁVNĚ - Server component
export default async function Page() {
  const data = await fetchData();
  return <ClientComponent data={data} />;
}
```

### 2. Params a SearchParams v Next.js 15
```typescript
// ❌ STARÉ - Next.js 14
const { id } = params;

// ✅ NOVÉ - Next.js 15 (params je Promise)
const { id } = await params;
```

### 3. Hydration Mismatch
```typescript
// ❌ PROBLÉM
"use client";
export function Component() {
  const date = new Date(); // Různé na serveru a klientu!
  return <div>{date.toString()}</div>;
}

// ✅ ŘEŠENÍ
"use client";
import { useEffect, useState } from "react";

export function Component() {
  const [mounted, setMounted] = useState(false);

  useEffect(() => setMounted(true), []);

  if (!mounted) return null;

  const date = new Date();
  return <div>{date.toString()}</div>;
}
```

### 4. Infinity Loop
```typescript
// ❌ ŠPATNĚ
useEffect(() => {
  setData(fetchData()); // Causes infinite loop
}, [setData]); // setData se mění pokaždé

// ✅ SPRÁVNĚ
useEffect(() => {
  const loadData = async () => {
    const result = await fetchData();
    setData(result);
  };
  loadData();
}, []); // Empty dependency array
```

---

## Užitečné Balíčky

```bash
# State Management
npm install zustand          # Lightweight state
npm install jotai            # Atom-based state

# Form Handling
npm install react-hook-form  # Performance forms
npm install zod              # Schema validation

# HTTP
npm install axios            # HTTP client
npm install swr              # Data fetching

# Utils
npm install clsx             # Class merging
npm install date-fns         # Date utilities
npm install lodash-es        # Utility functions

# Development
npm install --save-dev prettier      # Code formatting
npm install --save-dev eslint         # Linting
npm install --save-dev typescript     # Type checking
```

---

## Nejlepší Praktiky

1. **Preferuj Server Components** - Výchozí volba
2. **Miniaturizuj Client Components** - Pouze kde je potřeba interaktivita
3. **Používej TypeScript** - Zachytávej chyby v buildtime
4. **Validuj na obou stranách** - Client + Server
5. **Caching** - Využívej Next.js caching strategie
6. **Metadata** - Pro SEO a OpenGraph
7. **Error Handling** - error.tsx a try-catch
8. **Type Safety** - Interfaces pro data struktury

---

*Poslední aktualizace: Next.js 15, TypeScript 5.9*
