# JavaScript + React Cheatsheet

## JavaScript Základy (ES6+)

### Deklarace Proměnných
```javascript
// var - staré, vyhni se je používat
var x = 10;

// let - blokový scope, lze měnit později
let counter = 0;
counter = 1; // OK - bez problémů

// const - blokový scope, NELZE měnit
const name = "John";
// name = "Jane"; // CHYBA!

// Dobrá praxe: defaultně const, pak let, nikdy var
// const používáme pro věci, co se nemění
// let používáme, když víme, že se bude měnit
```

### Arrow Funkcí (Šipkové Funkce)
```javascript
// Tradiční zápis - starý styl
function add(a, b) {
  return a + b;
}

// Arrow funkce - nový styl (kratší)
const add = (a, b) => a + b;

// Bez parametrů - prázdné závorky
const greet = () => "Ahoj!";

// Jeden parametr - závorky nejsou povinné
const square = n => n * n;

// Více řádků - nutné složené závorky a return
const calculate = (x, y) => {
  const sum = x + y;
  return sum * 2;
};

// Pozor na "this" - arrow funkce ho mají jinak
const obj = {
  name: "John",
  greet: () => console.log(this.name), // undefined - ŠPATNĚ!
  greetCorrect: function() { console.log(this.name); } // OK
};
```

### Destructuring (Rozbalování)
```javascript
// Rozbalení pole - vytáhne prvky na jednotlivé proměnné
const [first, second, ...rest] = [1, 2, 3, 4, 5];
// first = 1
// second = 2
// rest = [3, 4, 5]

// Přeskočení prvků
const [, , third] = [1, 2, 3];
// third = 3

// Rozbalení objektu
const user = { name: "John", age: 30, email: "john@example.com" };
const { name, age, email = "bez-emailu" } = user;
// Jak funguje: z objektu user vytáhni name, age, email
// email má defaultní hodnotu "bez-emailu" pokud neexistuje

// Přejmenování při rozbalení
const { name: fullName, age: userAge } = user;
// fullName = "John"
// userAge = 30

// Vnořené rozbalení
const { address: { city } } = user;
// Vezmu city z address objektu

// Rozbalení v parametrech funkce
function printUser({ name, age }) {
  console.log(name, age);
}
printUser(user);

// Defaultní hodnoty
const { theme = "light" } = settings;
// Pokud settings.theme neexistuje,ใช้ "light"
```

### Spread Operator (Operátor Rozprostření)
```javascript
// Rozprostření pole - rozšíří prvky do nového pole
const arr1 = [1, 2, 3];
const arr2 = [...arr1, 4, 5];
// arr2 = [1, 2, 3, 4, 5]

// Kombinování více polí
const merged = [...arr1, ...arr2];
// [1, 2, 3, 1, 2, 3, 4, 5]

// Rozprostření objektu - zkopíruje všechny properties
const obj1 = { a: 1, b: 2 };
const obj2 = { ...obj1, c: 3 };
// obj2 = { a: 1, b: 2, c: 3 }

// Přepis některých properties
const updated = { ...user, name: "Jane" };
// Vezmeš všechno z user, ale jméno bude "Jane"

// Rest parametr v funkcích - sbírá zbylé parametry
function sum(...numbers) {
  // numbers je pole všech parametrů
  return numbers.reduce((a, b) => a + b, 0);
}
sum(1, 2, 3); // 6
```

### Template Literals (Šablony)
```javascript
const name = "John";
const age = 30;

// Řetězení pomocí ${}
const message = `Ahoj ${name}, je ti ${age} let`;
// "Ahoj John, je ti 30 let"

// Víceřádkový text - zachová formátování
const html = `
  <div>
    <h1>${name}</h1>
    <p>Věk: ${age}</p>
  </div>
`;

// Výrazy v {}
const result = `2 + 2 = ${2 + 2}`; // "2 + 2 = 4"

// Funkce v {}
const greeting = `Ahoj ${getName()}`;

// Podmíněný výraz
const status = `Uživatel je ${age >= 18 ? "dospělý" : "nezletilý"}`;
```

### Promise & Async/Await
```javascript
// Promise - pro asynchronní operace
// resolve = úspěch, reject = chyba
const fetchData = () => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve("data!");
    }, 1000);
  });
};

// Řetězení .then()
fetchData()
  .then(data => console.log(data))
  .catch(error => console.error(error))
  .finally(() => console.log("Hotovo!"));

// Async/Await - lépe čitelné, modernější zápis
async function getData() {
  try {
    const data = await fetchData(); // Čeká až se promise vyřeší
    console.log(data);
  } catch (error) {
    console.error(error);
  } finally {
    console.log("Hotovo!");
  }
}

// Paralelní spouštění - počkej na všechny
async function parallel() {
  const [data1, data2] = await Promise.all([
    fetch("/api/users"),
    fetch("/api/posts")
  ]);
}

// Race - první který se vyřeší
const first = await Promise.race([promise1, promise2]);
```

### Array Metody
```javascript
const numbers = [1, 2, 3, 4, 5];

// map - transformuj každý element
numbers.map(n => n * 2); // [2, 4, 6, 8, 10]

// filter - vyber jen určité elementy
numbers.filter(n => n > 2); // [3, 4, 5]

// reduce - sečti do jedné hodnoty
numbers.reduce((sum, n) => sum + n, 0); // 15
// Jak funguje: sum začína 0, pak 0+1, 1+2, 3+3, 6+4, 10+5 = 15

// find - najdi první element
numbers.find(n => n > 3); // 4

// findIndex - pozice prvního elementu
numbers.findIndex(n => n > 3); // 3 (pozice)

// some - existuje element splňující podmínku?
numbers.some(n => n > 4); // true (5 je > 4)

// every - všechny splňují podmínku?
numbers.every(n => n > 0); // true (všechna > 0)

// includes - je obsaženo?
numbers.includes(3); // true

// sort - seřaď pole
numbers.sort((a, b) => a - b); // [1, 2, 3, 4, 5]

// reverse - obrátit pořadí
numbers.reverse(); // [5, 4, 3, 2, 1]

// flat - sploš vnořené pole
[[1, 2], [3, 4]].flat(); // [1, 2, 3, 4]

// flatMap - map + flat dohromady
[[1, 2], [3, 4]].flatMap(a => a); // [1, 2, 3, 4]
```

### Objekt Metody
```javascript
const user = { name: "John", age: 30, email: "john@example.com" };

// Keys - vrátí všechny klíče
Object.keys(user); // ["name", "age", "email"]

// Values - vrátí všechny hodnoty
Object.values(user); // ["John", 30, "john@example.com"]

// Entries - vrátí páry [klíč, hodnota]
Object.entries(user); // [["name", "John"], ["age", 30], ...]

// Assign - sloučí objekty dohromady
Object.assign({}, user, { age: 31 }); // Nový objekt s věkem 31

// fromEntries - opak entries
Object.fromEntries([["name", "John"], ["age", 30]]);
// { name: "John", age: 30 }

// Freeze - zabráni jakýmkoli změnám objektu
const frozen = Object.freeze(user);
// frozen.name = "Jane"; // CHYBA!

// Seal - nelze přidat/odstranit properties, jen měnit
const sealed = Object.seal(user);
```

### Map & Set
```javascript
// Map - slovník (klíč-hodnota), klíči mohou být cokoliv
const map = new Map();
map.set("name", "John");
map.set(1, "jeden");
map.set(user, "objekt jako klíč");

map.get("name"); // "John"
map.has("name"); // true
map.delete("name");
map.size; // kolik prvků v mapě

// Iterace přes map
for (const [key, value] of map) {
  console.log(key, value);
}

// Set - sbírka unikátních hodnot (bez duplikátů)
const set = new Set([1, 2, 2, 3, 3, 3]);
set.size; // 3 (duplikáty se ignorují)

set.add(4);
set.has(2); // true
set.delete(2);

// Užitečné: odstranit duplikáty z pole
const unique = [...new Set([1, 2, 2, 3])]; // [1, 2, 3]
```

### Regular Expressions (Regulární Výrazy)
```javascript
// Vytvoření
const regex = /pattern/flags;
const regex2 = new RegExp("pattern", "flags");

// Flags: g (globální), i (case-insensitive), m (multiline)

// Test - vrátí true/false
/hello/i.test("Hello"); // true (i = case-insensitive)

// Match - najdi a vrátí match
"hello world".match(/world/); // Match objekt

// Replace - nahraď
"hello world".replace(/world/, "universe");

// Split - rozděl podle patternu
"a,b,c".split(/,/); // ["a", "b", "c"]

// Praktické příklady:
/^\d+$/.test("123"); // pouze čísla?
/^[a-z]+$/i.test("abc"); // pouze písmena?
/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test("test@example.com"); // email?
/^(?=.*[A-Za-z])(?=.*\d)[A-Za-z\d]{8,}$/.test("Heslo123"); // silné heslo?
```

---

## React Fundamentals

### Komponenty
```javascript
// Funkční komponenta - nejjednoduší
function Welcome() {
  return <h1>Ahoj!</h1>;
}

// Arrow funkce - kratší zápis
const Welcome = () => <h1>Ahoj!</h1>;

// Komponenta s props (parametry)
function Greeting(props) {
  return <h1>Ahoj {props.name}</h1>;
}

// Destructuring props - nejčastěji používáno
function Greeting({ name, age }) {
  return <h1>Ahoj {name}, je ti {age} let</h1>;
}

// Defaultní hodnota pro prop
function Greeting({ name = "Hosté" }) {
  return <h1>Ahoj {name}</h1>;
}

// Children prop - obsah mezi otevírací a zavírací značkou
function Card({ children }) {
  return <div className="card">{children}</div>;
}

// Použití
<Card>
  <h1>Nadpis</h1>
  <p>Obsah</p>
</Card>
```

### JSX - Jak Napsat HTML v JavaScriptu
```javascript
// JSX - vypadá jako HTML, ale je to JavaScript
const element = <h1>Ahoj světe!</h1>;

// Výrazy v { } - můžeš tam dát JS kód
const name = "John";
const greeting = <h1>Ahoj {name}</h1>;

// Funkce v JSX
const greeting = <h1>{getName()}</h1>;

// Podmiňování - ternární operátor
const user = isLoggedIn ? <Dashboard /> : <Login />;

// && operátor - zobraz jen pokud je true
const { isAdmin } = user;
{isAdmin && <AdminPanel />}

// Seznam - map přes array
const numbers = [1, 2, 3];
<ul>
  {numbers.map(n => <li key={n}>{n}</li>)}
</ul>

// Class atribut se jmenuje className (class je rezervované slovo)
<div className="container active">Obsah</div>

// Style jako objekt
const styles = { color: "red", fontSize: "16px" };
<h1 style={styles}>Nadpis</h1>;

// Fragment - bez wrapperu (bez <div>)
<>
  <h1>Nadpis</h1>
  <p>Obsah</p>
</>
```

### Hooks - useState (Stav)
```javascript
import { useState } from "react";

// Jednoduchý stav
function Counter() {
  const [count, setCount] = useState(0);
  // count = aktuální hodnota
  // setCount = funkce na změnu

  return (
    <div>
      <p>Počet: {count}</p>
      <button onClick={() => setCount(count + 1)}>Přidat</button>
    </div>
  );
}

// Aktualizace s předchozí hodnotou
// Tímto způsobem je bezpečnější (asynchronní updaty)
setCount(prevCount => prevCount + 1);

// Více stavů - prostuapplied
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

// Objekt jako stav
function User() {
  const [user, setUser] = useState({ name: "John", age: 30 });

  // Jak změnit name, ale zachovat age?
  const updateName = (newName) => {
    setUser(prev => ({ ...prev, name: newName }));
    // ...prev = všechno co bylo, name: newName = nové jméno
  };

  return <div>{user.name}</div>;
}

// Pole jako stav
function TodoList() {
  const [todos, setTodos] = useState([]);

  // Přidej todo
  const addTodo = (todo) => {
    setTodos([...todos, todo]);
  };

  // Smaž todo podle id
  const removeTodo = (id) => {
    setTodos(todos.filter(t => t.id !== id));
  };

  return <div>{todos.length} úkolů</div>;
}
```

### Hooks - useEffect (Vedlejší Efekty)
```javascript
import { useEffect } from "react";

// Efekt po každém rendu - POZOR! Nekonečná loop!
function Component() {
  useEffect(() => {
    console.log("Komponenta se vyrenderovala!");
  });
  // Tenhle efekt se spustí po KAŽDÉM rendu
}

// Efekt jen na začátku (při mountování)
function Component() {
  useEffect(() => {
    console.log("Komponenta se poprvé vyrenderovala!");
  }, []); // Prázdné dependency = jen jednou
}

// Efekt když se změní dependency
function Component({ userId }) {
  useEffect(() => {
    console.log("userId se změnilo na:", userId);
  }, [userId]); // Spustí se jen když se změní userId
}

// Cleanup funkce - čištění
function Component() {
  useEffect(() => {
    // Spusť timer
    const timer = setInterval(() => console.log("tick"), 1000);

    // Cleanup - zastavit timer když komponenta zmizí
    return () => clearInterval(timer);
  }, []);
}

// Praktický příklad: Stažení dat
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
  }, [userId]); // Znovu stáhni když se změní userId

  if (loading) return <div>Načítám...</div>;
  return <div>{user?.name}</div>;
}

// Více effectů - můžeš mít více useEffect callů
function Component() {
  useEffect(() => {
    console.log("Efekt 1");
  }, []);

  useEffect(() => {
    console.log("Efekt 2");
  }, []);
}
```

### Hooks - useContext (Globální Stav)
```javascript
import { createContext, useContext, useState } from "react";

// Vytvoř kontext - jako globální proměnná
const ThemeContext = createContext("light");

// Poskytovatel - na vrchu aplikace
function App() {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={theme}>
      <Header />
      <Main />
    </ThemeContext.Provider>
  );
}

// Spotřebitel - v libovolné komponentě uvnitř Provideru
function Header() {
  const theme = useContext(ThemeContext);
  return <header className={theme}>Hlavička</header>;
}

// Kontext s funkcí - aby se dal měnit
const ThemeContext = createContext();

function App() {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      <Component />
    </ThemeContext.Provider>
  );
}

function Component() {
  const { theme, setTheme } = useContext(ThemeContext);
  return <button onClick={() => setTheme("dark")}>Přepnout</button>;
}
```

### Hooks - useReducer (Komplexnější Stav)
```javascript
import { useReducer } from "react";

const initialState = { count: 0 };

// Reducer - funkce která zpracovává akce
function reducer(state, action) {
  switch (action.type) {
    case "INCREMENT":
      return { count: state.count + 1 };
    case "DECREMENT":
      return { count: state.count - 1 };
    case "RESET":
      return initialState;
    default:
      return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, initialState);
  // state = aktuální stav
  // dispatch = funkce na spuštění akcí

  return (
    <div>
      <p>Počet: {state.count}</p>
      <button onClick={() => dispatch({ type: "INCREMENT" })}>+</button>
      <button onClick={() => dispatch({ type: "DECREMENT" })}>-</button>
      <button onClick={() => dispatch({ type: "RESET" })}>Reset</button>
    </div>
  );
}

// S daty v akci
function reducer(state, action) {
  switch (action.type) {
    case "ADD_TODO":
      return { todos: [...state.todos, action.payload] };
    default:
      return state;
  }
}

dispatch({ type: "ADD_TODO", payload: { id: 1, text: "Učit se" } });
```

### Hooks - useRef (Odkaz na DOM)
```javascript
import { useRef } from "react";

// Přístup k input poli - zaměř se na něj
function TextInput() {
  const inputRef = useRef(null);

  const focusInput = () => {
    inputRef.current.focus(); // Zaměř se
  };

  return (
    <>
      <input ref={inputRef} />
      <button onClick={focusInput}>Zaměř se</button>
    </>
  );
}

// Uložení mutable hodnoty - která se nezmění pri rendu
function Stopwatch() {
  const intervalRef = useRef(null);

  const start = () => {
    intervalRef.current = setInterval(() => {
      // ...
    }, 1000);
  };

  const stop = () => {
    clearInterval(intervalRef.current);
  };

  return (
    <>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
    </>
  );
}
```

### Custom Hooks (Vlastní Háčky)
```javascript
// useLocalStorage - ulož data do localStorage
function useLocalStorage(key, initialValue) {
  const [storedValue, setStoredValue] = useState(() => {
    try {
      const item = localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch {
      return initialValue;
    }
  });

  const setValue = (value) => {
    try {
      setStoredValue(value);
      localStorage.setItem(key, JSON.stringify(value));
    } catch {
      console.error("Chyba při ukládání");
    }
  };

  return [storedValue, setValue];
}

// Použití
const [name, setName] = useLocalStorage("name", "John");

// useFetch - stáhni data z API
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
const { data: users, loading, error } = useFetch("/api/users");
if (loading) return <div>Načítám...</div>;
if (error) return <div>Chyba!</div>;
return <div>{users.length} uživatelů</div>;
```

### Zpracování Событij (Event Handling)
```javascript
// onClick - když se klikne na tlačítko
<button onClick={() => alert("Klikl si!")}>Klikni na mě</button>

// Předání parametru
<button onClick={() => handleClick(id)}>Smaž</button>

// Event objekt - informace o eventu
function handleChange(e) {
  console.log(e.target.value); // Co je napsáno v inputu
}
<input onChange={handleChange} />

// Formulář - submit
function Form() {
  const [input, setInput] = useState("");

  const handleSubmit = (e) => {
    e.preventDefault(); // Zabráni obnovení stránky
    console.log("Odeslal jsem:", input);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input value={input} onChange={(e) => setInput(e.target.value)} />
      <button type="submit">Odeslat</button>
    </form>
  );
}

// Klávesnice - když si stiskneš klávesu
function Input() {
  const handleKeyPress = (e) => {
    if (e.key === "Enter") {
      console.log("Stiskl si Enter!");
    }
  };

  return <input onKeyPress={handleKeyPress} />;
}
```

### Seznam a Keys
```javascript
// Renderování seznamu
const items = ["Jablko", "Banán", "Třešeň"];

<ul>
  {items.map((item, index) => (
    <li key={index}>{item}</li>
  ))}
</ul>

// ❌ Index jako key - ŠPATNĚ!
// Používej jedinečný identifikátor
const users = [
  { id: 1, name: "John" },
  { id: 2, name: "Jane" },
];

<ul>
  {users.map(user => (
    <li key={user.id}>{user.name}</li>
  ))}
</ul>

// Filtrování a mapování dohromady
const todos = [
  { id: 1, text: "Učit se React", done: true },
  { id: 2, text: "Vytvořit projekt", done: false },
];

<ul>
  {todos
    .filter(todo => !todo.done) // Jen nedokončené
    .map(todo => (
      <li key={todo.id}>{todo.text}</li>
    ))}
</ul>
```

### Lifting State (Přesunutí Stavu)
```javascript
// ❌ ŠPATNĚ - Stav v obou komponentách
function Parent() {
  return (
    <>
      <Child1 />
      <Child2 />
    </>
  );
}

// ✅ SPRÁVNĚ - Stav v Parent, props do Children
function Parent() {
  const [name, setName] = useState("");

  return (
    <>
      <Child1 name={name} onNameChange={setName} />
      <Child2 name={name} />
    </>
  );
}

function Child1({ name, onNameChange }) {
  return (
    <input
      value={name}
      onChange={(e) => onNameChange(e.target.value)}
    />
  );
}

function Child2({ name }) {
  return <p>Jméno: {name}</p>;
}
```

### Podmíněné Vykreslování
```javascript
// If/else
function Greeting({ isLoggedIn }) {
  if (isLoggedIn) {
    return <h1>Vítej zpět!</h1>;
  }
  return <h1>Prosím přihlaste se.</h1>;
}

// Ternární operátor - kratší zápis
{isLoggedIn ? <Dashboard /> : <Login />}

// && operátor - zobraz jen pokud je true
{isAdmin && <AdminPanel />}

// Switch - více možností
function render() {
  switch (status) {
    case "načítám":
      return <Loading />;
    case "chyba":
      return <Error />;
    case "úspěch":
      return <Success />;
    default:
      return null;
  }
}
```

### Composition vs Inheritance (Skládání vs Dědictví)
```javascript
// ✅ COMPOSITION - Preferuj toto (mnohem lépe)
function Dialog({ title, children }) {
  return (
    <div className="dialog">
      <h2>{title}</h2>
      {children}
    </div>
  );
}

function WelcomeDialog() {
  return (
    <Dialog title="Vítej!">
      <p>Vítej v naší aplikaci!</p>
    </Dialog>
  );
}

// Render props pattern - funkce jako child
function DataProvider({ children }) {
  const [data, setData] = useState(null);
  return children(data); // children je funkce
}

function App() {
  return (
    <DataProvider>
      {(data) => <div>{data}</div>}
    </DataProvider>
  );
}

// High Order Component - funkce která vrátí komponentu
function withTheme(Component) {
  return function ThemedComponent(props) {
    const [theme, setTheme] = useState("light");
    return <Component theme={theme} {...props} />;
  };
}

const ThemedButton = withTheme(Button);
```

### Optimalizace Výkonu
```javascript
import { memo, useMemo, useCallback } from "react";

// memo - zabráni zbytečnému rendu
const Button = memo(function Button({ label, onClick }) {
  console.log("Button se renderuje");
  return <button onClick={onClick}>{label}</button>;
});
// Button se nebude renderovat když se props nezměnily

// useCallback - zapamatuj funkci
function Parent() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("Klikl jsem");
  }, []); // Funkce se nezmění pokud jsou dependencies prázdné

  return <Button onClick={handleClick} />;
}

// useMemo - zapamatuj hodnotu
function Component({ count }) {
  const expensiveValue = useMemo(() => {
    return calculateExpensive(count); // Nákladná operace
  }, [count]); // Přepočítej jen když se změní count

  return <div>{expensiveValue}</div>;
}

// Lazy loading - stáhni komponentu jen když je potřeba
import { lazy, Suspense } from "react";

const HeavyComponent = lazy(() => import("./HeavyComponent"));

function App() {
  return (
    <Suspense fallback={<div>Načítám...</div>}>
      <HeavyComponent />
    </Suspense>
  );
}
```

### Formuláře
```javascript
// Controlled component - React řídí hodnotu
function LoginForm() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  const handleSubmit = (e) => {
    e.preventDefault(); // Zabráni obnovení stránky
    console.log({ email, password });
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        required
      />
      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        required
      />
      <button type="submit">Přihlásit</button>
    </form>
  );
}

// Uncontrolled component - bez state
function FileInput() {
  const fileRef = useRef(null);

  const handleSubmit = () => {
    console.log(fileRef.current.files[0]);
  };

  return (
    <>
      <input ref={fileRef} type="file" />
      <button onClick={handleSubmit}>Nahrát</button>
    </>
  );
}

// Select
<select value={selected} onChange={(e) => setSelected(e.target.value)}>
  <option value="">Vyber...</option>
  <option value="opt1">Možnost 1</option>
  <option value="opt2">Možnost 2</option>
</select>

// Checkbox
<input
  type="checkbox"
  checked={isChecked}
  onChange={(e) => setIsChecked(e.target.checked)}
/>

// Radio buttons
<label>
  <input
    type="radio"
    value="opt1"
    checked={selected === "opt1"}
    onChange={(e) => setSelected(e.target.value)}
  />
  Možnost 1
</label>
```

---

## Běžné Chyby a Jak je Opravit

### 1. State v Loopu
```javascript
// ❌ ŠPATNĚ - NELZE hooks v loopu!
for (let i = 0; i < 5; i++) {
  const [state, setState] = useState(0);
}

// ✅ SPRÁVNĚ - Hooks musí být na top-level
const items = [1, 2, 3];
items.map(item => <Component key={item.id} />);
```

### 2. Přímá Mutace State
```javascript
// ❌ ŠPATNĚ - Změníš přímo, React to nevidí
state.name = "Jane";

// ✅ SPRÁVNĚ - Vytvoř nový objekt
setState({ ...state, name: "Jane" });

// Nebo pro pole:
setState([...state, newItem]); // Přidej
setState(state.filter(item => item.id !== id)); // Smaž
```

### 3. Hydration Mismatch (Server a Klient Renderují Jinak)
```javascript
// ❌ ŠPATNĚ
function Component() {
  const [isClient, setIsClient] = useState(false);
  return isClient ? <div>Jen na klientu</div> : null;
}

// ✅ SPRÁVNĚ
function Component() {
  const [isMounted, setIsMounted] = useState(false);

  useEffect(() => {
    setIsMounted(true);
  }, []);

  if (!isMounted) return null;
  return <div>Jen na klientu</div>;
}
```

### 4. Nekonečná Loop v useEffect
```javascript
// ❌ ŠPATNĚ - Efekt bez dependencies se spustí nekonečně
useEffect(() => {
  setData(fetchData());
});

// ✅ SPRÁVNĚ - Přidej empty dependencies
useEffect(() => {
  const fetch = async () => {
    const result = await fetchData();
    setData(result);
  };
  fetch();
}, []); // Jen jednou při mount
```

### 5. Props Drilling (Předávání Skrze Všechny Komponenty)
```javascript
// ❌ ŠPATNĚ - Theme projde skrze všechny
<Parent theme={theme}>
  <Child theme={theme}>
    <GrandChild theme={theme} />
  </Child>
</Parent>

// ✅ SPRÁVNĚ - Použij Context
const ThemeContext = createContext();

<ThemeContext.Provider value={theme}>
  <Parent>
    <Child>
      <GrandChild /> {/* Vezme si theme z contextu */}
    </Child>
  </Parent>
</ThemeContext.Provider>
```

### 6. Chybějící Key v Seznamu
```javascript
// ❌ ŠPATNĚ - Index se změní když se smažou prvky
{items.map((item, index) => (
  <li key={index}>{item.name}</li>
))}

// ✅ SPRÁVNĚ - Unikátní ID
{items.map(item => (
  <li key={item.id}>{item.name}</li>
))}
```

---

## React Best Practices (Doporučení)

1. **Funkční komponenty** - Vždy preferuj (ne class komponenty)
2. **Hooks** - Moderní a lepší způsob stavu
3. **Props validace** - Ověřuj vstupní data
4. **Memoization** - Optimalizuj só performanci
5. **Error boundaries** - Zachytávej chyby
6. **Keys v listy** - Vždy dej unikátní key
7. **Lifting state** - Přesuň stav výšš když je potřeba
8. **Composition** - Preferuj skládání nad dědičností
9. **Separation of concerns** - Odděl logiku od UI
10. **DRY** - Neopakuj kód, vytvoř komponenty

---

## Užitečné Knihovny

```bash
# State Management
npm install zustand           # Lehký stav
npm install jotai             # Atomový stav

# Formuláře
npm install react-hook-form   # Výkon
npm install formik            # Plnohodnotný

# UI Komponenty
npm install shadcn/ui         # Krásné UI
npm install react-icons       # Ikony

# Datové stažení
npm install swr               # React hooks
npm install react-query       # Mocný sync

# Routing (mimo Next.js)
npm install react-router-dom  # Klientské routování

# Utility
npm install clsx              # Slučování tříd
npm install lodash-es         # Utility funkce
npm install date-fns          # Práce s daty
```

---

## React Patterns (Vzory)

### Custom Hook Pattern
```javascript
// Vlastní hook na šířku okna
function useWindowWidth() {
  const [width, setWidth] = useState(window.innerWidth);

  useEffect(() => {
    const handleResize = () => setWidth(window.innerWidth);
    window.addEventListener("resize", handleResize);
    return () => window.removeEventListener("resize", handleResize);
  }, []);

  return width;
}

// Použití
const width = useWindowWidth();
```

### Compound Components (Skládané Komponenty)
```javascript
// Komponenty které pracují dohromady
function Card({ children }) {
  return <div className="card">{children}</div>;
}

Card.Header = function({ children }) {
  return <div className="card-header">{children}</div>;
};

Card.Body = function({ children }) {
  return <div className="card-body">{children}</div>;
};

// Použití - čistý a intuitivní zápis
<Card>
  <Card.Header>Nadpis</Card.Header>
  <Card.Body>Obsah</Card.Body>
</Card>
```

### Render Props (Funkce jako Child)
```javascript
function DataFetcher({ url, children }) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch(url)
      .then(r => r.json())
      .then(setData)
      .finally(() => setLoading(false));
  }, [url]);

  return children({ data, loading });
}

// Použití
<DataFetcher url="/api/users">
  {({ data, loading }) => (
    loading ? <div>Načítám...</div> : <div>{data}</div>
  )}
</DataFetcher>
```

---

*Poslední aktualizace: React 18+, JavaScript ES2023+*
