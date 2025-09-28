# Tutoriel 3 : React + Vite + TypeScript - Frontend Moderne

## Table des matières
1. [Introduction à React](#introduction)
2. [Vite - Build Tool moderne](#vite)
3. [TypeScript - JavaScript typé](#typescript)
4. [Architecture React](#architecture)
5. [Hooks et State Management](#hooks)
6. [Routing avec React Router](#routing)
7. [Styling avec Tailwind CSS](#styling)
8. [Exercices pratiques](#exercices)

## Introduction à React {#introduction}

### Qu'est-ce que React ?

React est une bibliothèque JavaScript pour construire des interfaces utilisateur, développée par Facebook. Elle se base sur :

- **Composants** : Blocs réutilisables d'interface
- **Virtual DOM** : Optimisation des performances
- **Unidirectional Data Flow** : Flux de données unidirectionnel
- **JSX** : Syntaxe qui combine HTML et JavaScript

### Concepts fondamentaux

1. **Composants** : Fonctions ou classes qui retournent du JSX
2. **Props** : Données passées aux composants
3. **State** : État local d'un composant
4. **Lifecycle** : Cycle de vie des composants
5. **Hooks** : Fonctions pour utiliser les fonctionnalités React

### Analyse de votre App.tsx

```tsx
import './App.css'
import {BrowserRouter, Navigate, Route, Routes} from "react-router-dom";
import NavBar from "./components/ui/NavBar.tsx";
import HomePage from "./pages/HomePage.tsx";
import LoginForm from "./components/auth/LoginForm.tsx";
import RegisterForm from "./components/auth/RegisterForm.tsx";
import ProtectedRoute from "./components/ui/ProtectedRoute.tsx";
import RecipeList from "./components/recipes/RecipeList.tsx";

function App() {
    return (
        <BrowserRouter>
            <div className="min-h-screen bg-gray-100">
                <NavBar/>
                <main className="container mx-auto px-4 py-8">
                    <Routes>
                        <Route path="/" element={<HomePage/>}/>
                        <Route path="/login" element={<LoginForm/>}/>
                        <Route path="/register" element={<RegisterForm/>}/>
                        <Route
                            path="/recipes"
                            element={
                                <ProtectedRoute>
                                  <RecipeList />
                                </ProtectedRoute>
                            }/>
                      <Route path="*" element={<Navigate to="/" replace /> } />
                    </Routes>
                </main>
            </div>
        </BrowserRouter>
    )
}
```

## Vite - Build Tool moderne {#vite}

### Qu'est-ce que Vite ?

Vite (prononcé "veet", français pour "rapide") est un build tool moderne qui offre :

- **Développement ultra-rapide** : Hot Module Replacement (HMR) instantané
- **Build optimisé** : Utilise Rollup pour la production
- **Support natif** : TypeScript, JSX, CSS modules
- **Plugins** : Écosystème riche de plugins

### Configuration Vite

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
})
```

### Avantages de Vite vs Webpack

| Aspect | Vite | Webpack |
|--------|------|---------|
| **Démarrage** | Instantané | Lent |
| **HMR** | Instantané | Rapide |
| **Build** | Rapide | Rapide |
| **Configuration** | Minimale | Complexe |
| **Bundle size** | Optimisé | Optimisé |

### Scripts dans package.json

```json
{
  "scripts": {
    "dev": "vite",                    // Serveur de développement
    "build": "tsc -b && vite build", // Build de production
    "lint": "eslint .",              // Linting
    "preview": "vite preview"        // Prévisualisation du build
  }
}
```

## TypeScript - JavaScript typé {#typescript}

### Qu'est-ce que TypeScript ?

TypeScript est un sur-ensemble de JavaScript qui ajoute :
- **Types statiques** : Vérification des types à la compilation
- **Interfaces** : Définition de contrats
- **Generics** : Types génériques
- **Enums** : Énumérations
- **Advanced Types** : Types avancés

### Configuration TypeScript

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true
  }
}
```

### Types dans votre projet

```typescript
// services/api.ts
export interface Recipe {
    id: number;
    title: string;
    description: string;
    ingredients: string;
    cuisine: string;
    cookingTime: number;
}

export interface UserRequest {
    username: string;
    password: string;
}

export interface PageRecipe {
    content: Recipe[];
    totalElements: number;
    totalPages: number;
    size: number;
    number: number;
    numberOfElements: number;
    first: boolean;
    last: boolean;
    empty: boolean;
    pageable: PageableObject;
    sort: SortObject;
}
```

## Architecture React {#architecture}

### Structure de votre projet

```
src/
├── App.tsx                    # Composant racine
├── main.tsx                   # Point d'entrée
├── components/                # Composants réutilisables
│   ├── auth/                 # Composants d'authentification
│   │   ├── LoginForm.tsx
│   │   └── RegisterForm.tsx
│   ├── recipes/              # Composants de recettes
│   │   ├── RecipeCard.tsx
│   │   ├── RecipeFilter.tsx
│   │   └── RecipeList.tsx
│   └── ui/                   # Composants d'interface
│       ├── NavBar.tsx
│       ├── Pagination.tsx
│       └── ProtectedRoute.tsx
├── pages/                    # Pages de l'application
│   └── HomePage.tsx
├── services/                 # Services et API
│   └── api.ts
└── assets/                   # Ressources statiques
```

### Principes d'architecture

1. **Séparation des responsabilités** : Chaque dossier a un rôle
2. **Composants réutilisables** : Logique métier séparée
3. **Services centralisés** : API calls dans services/
4. **Types partagés** : Interfaces dans services/

## Hooks et State Management {#hooks}

### Hooks essentiels

#### useState - Gestion d'état local

```typescript
import { useState } from 'react';

function Counter() {
    const [count, setCount] = useState(0);
    
    return (
        <div>
            <p>Count: {count}</p>
            <button onClick={() => setCount(count + 1)}>
                Increment
            </button>
        </div>
    );
}
```

#### useEffect - Effets de bord

```typescript
import { useEffect, useState } from 'react';

function RecipeList() {
    const [recipes, setRecipes] = useState<Recipe[]>([]);
    const [loading, setLoading] = useState(true);
    
    useEffect(() => {
        const fetchRecipes = async () => {
            try {
                const data = await RecipeService.getRecipes();
                setRecipes(data.content);
            } catch (error) {
                console.error('Error fetching recipes:', error);
            } finally {
                setLoading(false);
            }
        };
        
        fetchRecipes();
    }, []); // Dépendances vides = exécution une seule fois
    
    if (loading) return <div>Loading...</div>;
    
    return (
        <div>
            {recipes.map(recipe => (
                <RecipeCard key={recipe.id} recipe={recipe} />
            ))}
        </div>
    );
}
```

#### useContext - Partage d'état global

```typescript
// AuthContext.tsx
import { createContext, useContext, useState, ReactNode } from 'react';

interface AuthContextType {
    isAuthenticated: boolean;
    login: (token: string) => void;
    logout: () => void;
}

const AuthContext = createContext<AuthContextType | undefined>(undefined);

export function AuthProvider({ children }: { children: ReactNode }) {
    const [isAuthenticated, setIsAuthenticated] = useState(
        !!localStorage.getItem('token')
    );
    
    const login = (token: string) => {
        localStorage.setItem('token', token);
        setIsAuthenticated(true);
    };
    
    const logout = () => {
        localStorage.removeItem('token');
        setIsAuthenticated(false);
    };
    
    return (
        <AuthContext.Provider value={{ isAuthenticated, login, logout }}>
            {children}
        </AuthContext.Provider>
    );
}

export function useAuth() {
    const context = useContext(AuthContext);
    if (context === undefined) {
        throw new Error('useAuth must be used within an AuthProvider');
    }
    return context;
}
```

### Custom Hooks

```typescript
// hooks/useApi.ts
import { useState, useEffect } from 'react';

interface UseApiResult<T> {
    data: T | null;
    loading: boolean;
    error: string | null;
    refetch: () => void;
}

export function useApi<T>(apiCall: () => Promise<T>): UseApiResult<T> {
    const [data, setData] = useState<T | null>(null);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState<string | null>(null);
    
    const fetchData = async () => {
        try {
            setLoading(true);
            setError(null);
            const result = await apiCall();
            setData(result);
        } catch (err) {
            setError(err instanceof Error ? err.message : 'An error occurred');
        } finally {
            setLoading(false);
        }
    };
    
    useEffect(() => {
        fetchData();
    }, []);
    
    return { data, loading, error, refetch: fetchData };
}
```

## Routing avec React Router {#routing}

### Configuration du routing

```typescript
// App.tsx
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom';

function App() {
    return (
        <BrowserRouter>
            <Routes>
                <Route path="/" element={<HomePage />} />
                <Route path="/login" element={<LoginForm />} />
                <Route path="/register" element={<RegisterForm />} />
                <Route 
                    path="/recipes" 
                    element={
                        <ProtectedRoute>
                            <RecipeList />
                        </ProtectedRoute>
                    } 
                />
                <Route path="*" element={<Navigate to="/" replace />} />
            </Routes>
        </BrowserRouter>
    );
}
```

### ProtectedRoute - Protection des routes

```typescript
// components/ui/ProtectedRoute.tsx
import { Navigate } from 'react-router-dom';
import { useAuth } from '../hooks/useAuth';

interface ProtectedRouteProps {
    children: React.ReactNode;
}

export default function ProtectedRoute({ children }: ProtectedRouteProps) {
    const { isAuthenticated } = useAuth();
    
    return isAuthenticated ? <>{children}</> : <Navigate to="/login" />;
}
```

### Navigation programmatique

```typescript
import { useNavigate } from 'react-router-dom';

function LoginForm() {
    const navigate = useNavigate();
    const { login } = useAuth();
    
    const handleLogin = async (credentials: UserRequest) => {
        try {
            const response = await AuthService.login(credentials);
            login(response.token);
            navigate('/recipes'); // Redirection après login
        } catch (error) {
            console.error('Login failed:', error);
        }
    };
    
    // ...
}
```

## Styling avec Tailwind CSS {#styling}

### Qu'est-ce que Tailwind CSS ?

Tailwind CSS est un framework CSS utility-first qui permet de :
- **Styling rapide** : Classes utilitaires
- **Design system** : Cohérence visuelle
- **Responsive design** : Mobile-first
- **Customization** : Personnalisation facile

### Classes Tailwind dans votre projet

```tsx
// NavBar.tsx
<nav className="bg-white shadow-lg">
    <div className="max-w-7xl mx-auto px-4">
        <div className="flex justify-between h-16">
            <div className="flex items-center">
                <h1 className="text-xl font-bold text-gray-800">
                    Recipe App
                </h1>
            </div>
            <div className="flex items-center space-x-4">
                <button className="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded">
                    Login
                </button>
            </div>
        </div>
    </div>
</nav>
```

### Responsive Design

```tsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
    {recipes.map(recipe => (
        <div key={recipe.id} className="bg-white rounded-lg shadow-md p-6">
            <h3 className="text-lg font-semibold mb-2">{recipe.title}</h3>
            <p className="text-gray-600 text-sm mb-4">{recipe.description}</p>
            <div className="flex justify-between items-center">
                <span className="text-sm text-gray-500">{recipe.cuisine}</span>
                <span className="text-sm font-medium">{recipe.cookingTime}min</span>
            </div>
        </div>
    ))}
</div>
```

## Exercices pratiques {#exercices}

### Exercice 1 : Créer un composant Counter

1. **Créez un composant** `Counter.tsx`
2. **Utilisez useState** pour gérer le compteur
3. **Ajoutez des boutons** pour incrémenter/décrémenter

```typescript
// components/Counter.tsx
import { useState } from 'react';

export default function Counter() {
    const [count, setCount] = useState(0);
    
    return (
        <div className="text-center">
            <h2 className="text-2xl font-bold mb-4">Counter: {count}</h2>
            <div className="space-x-2">
                <button 
                    onClick={() => setCount(count - 1)}
                    className="bg-red-500 hover:bg-red-700 text-white px-4 py-2 rounded"
                >
                    -
                </button>
                <button 
                    onClick={() => setCount(count + 1)}
                    className="bg-green-500 hover:bg-green-700 text-white px-4 py-2 rounded"
                >
                    +
                </button>
            </div>
        </div>
    );
}
```

### Exercice 2 : Créer un hook personnalisé useLocalStorage

1. **Créez un hook** `useLocalStorage.ts`
2. **Gérez la synchronisation** avec localStorage
3. **Testez** avec différents types de données

```typescript
// hooks/useLocalStorage.ts
import { useState, useEffect } from 'react';

export function useLocalStorage<T>(key: string, initialValue: T) {
    const [storedValue, setStoredValue] = useState<T>(() => {
        try {
            const item = window.localStorage.getItem(key);
            return item ? JSON.parse(item) : initialValue;
        } catch (error) {
            console.error(error);
            return initialValue;
        }
    });
    
    const setValue = (value: T | ((val: T) => T)) => {
        try {
            const valueToStore = value instanceof Function ? value(storedValue) : value;
            setStoredValue(valueToStore);
            window.localStorage.setItem(key, JSON.stringify(valueToStore));
        } catch (error) {
            console.error(error);
        }
    };
    
    return [storedValue, setValue] as const;
}
```

### Exercice 3 : Améliorer la gestion d'erreurs

1. **Créez un composant** `ErrorBoundary.tsx`
2. **Implémentez** la gestion d'erreurs React
3. **Testez** avec des erreurs simulées

```typescript
// components/ErrorBoundary.tsx
import { Component, ErrorInfo, ReactNode } from 'react';

interface Props {
    children: ReactNode;
}

interface State {
    hasError: boolean;
    error?: Error;
}

export class ErrorBoundary extends Component<Props, State> {
    constructor(props: Props) {
        super(props);
        this.state = { hasError: false };
    }
    
    static getDerivedStateFromError(error: Error): State {
        return { hasError: true, error };
    }
    
    componentDidCatch(error: Error, errorInfo: ErrorInfo) {
        console.error('ErrorBoundary caught an error:', error, errorInfo);
    }
    
    render() {
        if (this.state.hasError) {
            return (
                <div className="min-h-screen flex items-center justify-center">
                    <div className="text-center">
                        <h2 className="text-2xl font-bold text-red-600 mb-4">
                            Something went wrong
                        </h2>
                        <button 
                            onClick={() => this.setState({ hasError: false })}
                            className="bg-blue-500 hover:bg-blue-700 text-white px-4 py-2 rounded"
                        >
                            Try again
                        </button>
                    </div>
                </div>
            );
        }
        
        return this.props.children;
    }
}
```

### Exercice 4 : Optimisation avec React.memo

1. **Analysez** les re-renders inutiles
2. **Utilisez React.memo** pour optimiser
3. **Testez** les performances

```typescript
// components/RecipeCard.tsx
import { memo } from 'react';

interface RecipeCardProps {
    recipe: Recipe;
    onSelect?: (recipe: Recipe) => void;
}

const RecipeCard = memo(function RecipeCard({ recipe, onSelect }: RecipeCardProps) {
    return (
        <div 
            className="bg-white rounded-lg shadow-md p-6 cursor-pointer hover:shadow-lg transition-shadow"
            onClick={() => onSelect?.(recipe)}
        >
            <h3 className="text-lg font-semibold mb-2">{recipe.title}</h3>
            <p className="text-gray-600 text-sm mb-4">{recipe.description}</p>
            <div className="flex justify-between items-center">
                <span className="text-sm text-gray-500">{recipe.cuisine}</span>
                <span className="text-sm font-medium">{recipe.cookingTime}min</span>
            </div>
        </div>
    );
});

export default RecipeCard;
```

## Points clés à retenir

1. **React** = Composants + Hooks + JSX
2. **Vite** = Build tool rapide et moderne
3. **TypeScript** = JavaScript avec types
4. **Architecture** = Séparation des responsabilités
5. **Hooks** = Gestion d'état et effets de bord
6. **Routing** = Navigation entre pages
7. **Styling** = Tailwind CSS pour un design rapide

## Bonnes pratiques

1. **Composants petits** : Une responsabilité par composant
2. **Types stricts** : Utilisez TypeScript au maximum
3. **Hooks personnalisés** : Réutilisez la logique
4. **Performance** : React.memo et useMemo quand nécessaire
5. **Accessibilité** : Utilisez les bonnes pratiques a11y
6. **Tests** : Testez vos composants

## Prochaines étapes

Dans le prochain tutoriel, nous approfondirons :
- **Intégration Frontend/Backend** : Communication API
- **Gestion d'état avancée** : Redux Toolkit
- **Tests** : Jest et React Testing Library
- **Déploiement** : Vercel, Netlify, Docker

---

**Note** : Ce tutoriel se base sur votre projet existant. Chaque concept est illustré avec votre code réel.
