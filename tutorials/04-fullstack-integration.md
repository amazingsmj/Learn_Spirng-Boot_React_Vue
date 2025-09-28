# Tutoriel 4 : Intégration Fullstack - Frontend/Backend

## Table des matières
1. [Architecture Fullstack](#architecture)
2. [Communication API](#communication)
3. [Gestion d'état globale](#state-management)
4. [Gestion d'erreurs](#error-handling)
5. [Sécurité Frontend/Backend](#security)
6. [Optimisation des performances](#performance)
7. [Tests d'intégration](#testing)
8. [Exercices pratiques](#exercices)

## Architecture Fullstack {#architecture}

### Vue d'ensemble de l'architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Architecture Fullstack                    │
├─────────────────────────────────────────────────────────────────┤
│  Frontend (React + Vite)          │  Backend (Spring Boot)      │
│  ┌─────────────────────────────┐  │  ┌─────────────────────────┐ │
│  │ Components (UI)              │  │  │ Controllers (REST API)  │ │
│  │ ├── Auth Components          │  │  │ ├── AuthController     │ │
│  │ ├── Recipe Components      │  │  │ └── RecipeController    │ │
│  │ └── UI Components            │  │  │                        │ │
│  ├─────────────────────────────┤  │  ├─────────────────────────┤ │
│  │ Services (API Calls)         │  │  │ Services (Business)    │ │
│  │ ├── AuthService              │  │  │ ├── UserDetailsService │ │
│  │ └── RecipeService            │  │  │ └── Custom Services    │ │
│  ├─────────────────────────────┤  │  ├─────────────────────────┤ │
│  │ State Management             │  │  │ Data Access            │ │
│  │ ├── Context API              │  │  │ ├── Repositories       │ │
│  │ ├── Local Storage            │  │  │ └── Entities           │ │
│  │ └── Custom Hooks             │  │  │                        │ │
│  └─────────────────────────────┘  │  └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### Flux de données dans votre application

```
User Action → React Component → Service → API Call → Spring Controller → Service → Repository → Database
     ↑                                                                                              │
     └────────────────── Response ← JSON ← ResponseEntity ← Service ← Repository ← Database ←──────┘
```

## Communication API {#communication}

### Configuration Axios

```typescript
// services/api.ts
import axios from "axios";

const API_URL = 'https://localhost:8443/api';

const api = axios.create({
    baseURL: API_URL,
    headers: {
        "Content-Type": "application/json",
    }
});

// Intercepteur pour ajouter le token JWT
api.interceptors.request.use(
    (config) => {
        const token = localStorage.getItem('token');
        if (token) {
            config.headers.Authorization = `Bearer ${token}`;
        }
        return config;
    },
    (error) => Promise.reject(error)
);

// Intercepteur pour gérer les erreurs de réponse
api.interceptors.response.use(
    (response) => response,
    (error) => {
        if (error.response?.status === 401) {
            // Token expiré ou invalide
            localStorage.removeItem('token');
            window.location.href = '/login';
        }
        return Promise.reject(error);
    }
);
```

### Services API - Analyse détaillée

#### AuthService

```typescript
export const AuthService = {
    register: async (userData: UserRequest): Promise<any> => {
        const response = await api.post(`${API_URL}/auth/register`, userData);
        return response.data;
    },

    login: async (userData: UserRequest): Promise<any> => {
        const response = await api.post(`${API_URL}/auth/login`, userData);
        const { token } = response.data;

        if (token) {
            localStorage.setItem('token', token);
        }

        return response.data;
    },

    logout: (): void => {
        localStorage.removeItem('token');
    },

    isAuthenticated: (): boolean => {
        return !!localStorage.getItem('token');
    }
};
```

#### RecipeService

```typescript
export const RecipeService = {
    getRecipes: async (pageNumber = 0, pageSize = 10): Promise<PageRecipe> => {
        const response = await api.get(`${API_URL}/recipes`, {
            params: { pageNumber, pageSize }
        });
        return response.data;
    },

    getFilterRecipes: async (filters: RecipeFilters): Promise<Recipe[]> => {
        const response = await api.get(`${API_URL}/recipes/filter`, {
            params: filters
        });
        return response.data;
    }
};
```

### Gestion des types TypeScript

```typescript
// Interfaces partagées entre Frontend et Backend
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

## Gestion d'état globale {#state-management}

### Context API pour l'authentification

```typescript
// contexts/AuthContext.tsx
import { createContext, useContext, useState, useEffect, ReactNode } from 'react';
import { AuthService } from '../services/api';

interface AuthContextType {
    isAuthenticated: boolean;
    user: string | null;
    login: (username: string, password: string) => Promise<void>;
    logout: () => void;
    loading: boolean;
}

const AuthContext = createContext<AuthContextType | undefined>(undefined);

export function AuthProvider({ children }: { children: ReactNode }) {
    const [isAuthenticated, setIsAuthenticated] = useState(false);
    const [user, setUser] = useState<string | null>(null);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        // Vérifier l'authentification au chargement
        const checkAuth = () => {
            const token = localStorage.getItem('token');
            if (token) {
                setIsAuthenticated(true);
                // Optionnel: décoder le token pour récupérer le username
                setUser('current_user'); // À améliorer avec le décodage JWT
            }
            setLoading(false);
        };

        checkAuth();
    }, []);

    const login = async (username: string, password: string) => {
        try {
            const response = await AuthService.login({ username, password });
            setIsAuthenticated(true);
            setUser(username);
        } catch (error) {
            throw error;
        }
    };

    const logout = () => {
        AuthService.logout();
        setIsAuthenticated(false);
        setUser(null);
    };

    return (
        <AuthContext.Provider value={{ isAuthenticated, user, login, logout, loading }}>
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

### Custom Hook pour les recettes

```typescript
// hooks/useRecipes.ts
import { useState, useEffect } from 'react';
import { RecipeService, Recipe, RecipeFilters, PageRecipe } from '../services/api';

export function useRecipes(pageNumber = 0, pageSize = 10) {
    const [recipes, setRecipes] = useState<Recipe[]>([]);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState<string | null>(null);
    const [pagination, setPagination] = useState({
        totalPages: 0,
        currentPage: 0,
        totalElements: 0
    });

    const fetchRecipes = async () => {
        try {
            setLoading(true);
            setError(null);
            const response: PageRecipe = await RecipeService.getRecipes(pageNumber, pageSize);
            setRecipes(response.content);
            setPagination({
                totalPages: response.totalPages,
                currentPage: response.number,
                totalElements: response.totalElements
            });
        } catch (err) {
            setError(err instanceof Error ? err.message : 'An error occurred');
        } finally {
            setLoading(false);
        }
    };

    useEffect(() => {
        fetchRecipes();
    }, [pageNumber, pageSize]);

    const filterRecipes = async (filters: RecipeFilters) => {
        try {
            setLoading(true);
            setError(null);
            const filteredRecipes = await RecipeService.getFilterRecipes(filters);
            setRecipes(filteredRecipes);
        } catch (err) {
            setError(err instanceof Error ? err.message : 'An error occurred');
        } finally {
            setLoading(false);
        }
    };

    return {
        recipes,
        loading,
        error,
        pagination,
        refetch: fetchRecipes,
        filterRecipes
    };
}
```

## Gestion d'erreurs {#error-handling}

### Error Boundary pour les erreurs React

```typescript
// components/ErrorBoundary.tsx
import { Component, ErrorInfo, ReactNode } from 'react';

interface Props {
    children: ReactNode;
    fallback?: ReactNode;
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
        // Ici vous pourriez envoyer l'erreur à un service de monitoring
    }

    render() {
        if (this.state.hasError) {
            return this.props.fallback || (
                <div className="min-h-screen flex items-center justify-center">
                    <div className="text-center">
                        <h2 className="text-2xl font-bold text-red-600 mb-4">
                            Something went wrong
                        </h2>
                        <p className="text-gray-600 mb-4">
                            {this.state.error?.message || 'An unexpected error occurred'}
                        </p>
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

### Gestion d'erreurs API

```typescript
// utils/errorHandler.ts
export interface ApiError {
    message: string;
    status: number;
    details?: any;
}

export function handleApiError(error: any): ApiError {
    if (error.response) {
        // Erreur de réponse du serveur
        return {
            message: error.response.data?.message || 'Server error',
            status: error.response.status,
            details: error.response.data
        };
    } else if (error.request) {
        // Erreur de réseau
        return {
            message: 'Network error - Please check your connection',
            status: 0
        };
    } else {
        // Autre erreur
        return {
            message: error.message || 'An unexpected error occurred',
            status: 0
        };
    }
}

// Hook pour gérer les erreurs
export function useErrorHandler() {
    const [error, setError] = useState<ApiError | null>(null);

    const handleError = (error: any) => {
        const apiError = handleApiError(error);
        setError(apiError);
        
        // Auto-clear après 5 secondes
        setTimeout(() => setError(null), 5000);
    };

    const clearError = () => setError(null);

    return { error, handleError, clearError };
}
```

### Composant de notification d'erreur

```typescript
// components/ErrorNotification.tsx
import { useEffect } from 'react';

interface ErrorNotificationProps {
    error: string | null;
    onClose: () => void;
}

export default function ErrorNotification({ error, onClose }: ErrorNotificationProps) {
    useEffect(() => {
        if (error) {
            const timer = setTimeout(onClose, 5000);
            return () => clearTimeout(timer);
        }
    }, [error, onClose]);

    if (!error) return null;

    return (
        <div className="fixed top-4 right-4 bg-red-500 text-white px-6 py-3 rounded-lg shadow-lg z-50">
            <div className="flex items-center justify-between">
                <span>{error}</span>
                <button 
                    onClick={onClose}
                    className="ml-4 text-white hover:text-gray-200"
                >
                    ×
                </button>
            </div>
        </div>
    );
}
```

## Sécurité Frontend/Backend {#security}

### Validation côté client

```typescript
// utils/validation.ts
export interface ValidationError {
    field: string;
    message: string;
}

export function validateUserInput(userData: UserRequest): ValidationError[] {
    const errors: ValidationError[] = [];

    if (!userData.username || userData.username.trim().length < 3) {
        errors.push({
            field: 'username',
            message: 'Username must be at least 3 characters long'
        });
    }

    if (!userData.password || userData.password.length < 6) {
        errors.push({
            field: 'password',
            message: 'Password must be at least 6 characters long'
        });
    }

    return errors;
}

// Hook pour la validation
export function useValidation<T>(validator: (data: T) => ValidationError[]) {
    const [errors, setErrors] = useState<ValidationError[]>([]);

    const validate = (data: T): boolean => {
        const validationErrors = validator(data);
        setErrors(validationErrors);
        return validationErrors.length === 0;
    };

    const clearErrors = () => setErrors([]);

    return { errors, validate, clearErrors };
}
```

### Sécurisation des tokens

```typescript
// utils/tokenManager.ts
export class TokenManager {
    private static readonly TOKEN_KEY = 'token';
    private static readonly REFRESH_TOKEN_KEY = 'refresh_token';

    static setToken(token: string): void {
        localStorage.setItem(this.TOKEN_KEY, token);
    }

    static getToken(): string | null {
        return localStorage.getItem(this.TOKEN_KEY);
    }

    static removeToken(): void {
        localStorage.removeItem(this.TOKEN_KEY);
        localStorage.removeItem(this.REFRESH_TOKEN_KEY);
    }

    static isTokenExpired(token: string): boolean {
        try {
            const payload = JSON.parse(atob(token.split('.')[1]));
            const currentTime = Date.now() / 1000;
            return payload.exp < currentTime;
        } catch {
            return true;
        }
    }

    static getTokenPayload(token: string): any {
        try {
            return JSON.parse(atob(token.split('.')[1]));
        } catch {
            return null;
        }
    }
}
```

## Optimisation des performances {#performance}

### Lazy Loading des composants

```typescript
// Lazy loading des pages
import { lazy, Suspense } from 'react';

const RecipeList = lazy(() => import('./components/recipes/RecipeList'));
const LoginForm = lazy(() => import('./components/auth/LoginForm'));

function App() {
    return (
        <BrowserRouter>
            <Suspense fallback={<div className="flex justify-center items-center min-h-screen">
                <div className="animate-spin rounded-full h-32 w-32 border-b-2 border-blue-500"></div>
            </div>}>
                <Routes>
                    <Route path="/recipes" element={<RecipeList />} />
                    <Route path="/login" element={<LoginForm />} />
                </Routes>
            </Suspense>
        </BrowserRouter>
    );
}
```

### Mémorisation des composants

```typescript
// components/RecipeCard.tsx
import { memo, useMemo } from 'react';

interface RecipeCardProps {
    recipe: Recipe;
    onSelect?: (recipe: Recipe) => void;
}

const RecipeCard = memo(function RecipeCard({ recipe, onSelect }: RecipeCardProps) {
    const formattedCookingTime = useMemo(() => {
        return `${recipe.cookingTime} min`;
    }, [recipe.cookingTime]);

    const handleClick = useMemo(() => {
        return () => onSelect?.(recipe);
    }, [recipe, onSelect]);

    return (
        <div 
            className="bg-white rounded-lg shadow-md p-6 cursor-pointer hover:shadow-lg transition-shadow"
            onClick={handleClick}
        >
            <h3 className="text-lg font-semibold mb-2">{recipe.title}</h3>
            <p className="text-gray-600 text-sm mb-4">{recipe.description}</p>
            <div className="flex justify-between items-center">
                <span className="text-sm text-gray-500">{recipe.cuisine}</span>
                <span className="text-sm font-medium">{formattedCookingTime}</span>
            </div>
        </div>
    );
});

export default RecipeCard;
```

### Pagination optimisée

```typescript
// hooks/usePagination.ts
import { useState, useMemo } from 'react';

export function usePagination(totalItems: number, itemsPerPage: number = 10) {
    const [currentPage, setCurrentPage] = useState(0);
    
    const totalPages = Math.ceil(totalItems / itemsPerPage);
    
    const paginationInfo = useMemo(() => ({
        currentPage,
        totalPages,
        hasNext: currentPage < totalPages - 1,
        hasPrevious: currentPage > 0,
        startIndex: currentPage * itemsPerPage,
        endIndex: Math.min((currentPage + 1) * itemsPerPage, totalItems)
    }), [currentPage, totalPages, itemsPerPage, totalItems]);

    const goToPage = (page: number) => {
        if (page >= 0 && page < totalPages) {
            setCurrentPage(page);
        }
    };

    const nextPage = () => {
        if (paginationInfo.hasNext) {
            setCurrentPage(currentPage + 1);
        }
    };

    const previousPage = () => {
        if (paginationInfo.hasPrevious) {
            setCurrentPage(currentPage - 1);
        }
    };

    return {
        ...paginationInfo,
        goToPage,
        nextPage,
        previousPage
    };
}
```

## Tests d'intégration {#testing}

### Tests des services API

```typescript
// __tests__/services/api.test.ts
import { AuthService, RecipeService } from '../../services/api';

// Mock axios
jest.mock('axios');
import axios from 'axios';
const mockedAxios = axios as jest.Mocked<typeof axios>;

describe('AuthService', () => {
    beforeEach(() => {
        jest.clearAllMocks();
    });

    test('should login successfully', async () => {
        const mockResponse = {
            data: { token: 'mock-token', type: 'Bearer' }
        };
        mockedAxios.post.mockResolvedValue(mockResponse);

        const result = await AuthService.login({
            username: 'testuser',
            password: 'testpass'
        });

        expect(mockedAxios.post).toHaveBeenCalledWith(
            'https://localhost:8443/api/auth/login',
            { username: 'testuser', password: 'testpass' }
        );
        expect(result).toEqual(mockResponse.data);
        expect(localStorage.getItem('token')).toBe('mock-token');
    });

    test('should handle login error', async () => {
        const mockError = new Error('Login failed');
        mockedAxios.post.mockRejectedValue(mockError);

        await expect(AuthService.login({
            username: 'testuser',
            password: 'wrongpass'
        })).rejects.toThrow('Login failed');
    });
});
```

### Tests des hooks personnalisés

```typescript
// __tests__/hooks/useRecipes.test.ts
import { renderHook, waitFor } from '@testing-library/react';
import { useRecipes } from '../../hooks/useRecipes';
import { RecipeService } from '../../services/api';

jest.mock('../../services/api');
const mockedRecipeService = RecipeService as jest.Mocked<typeof RecipeService>;

describe('useRecipes', () => {
    beforeEach(() => {
        jest.clearAllMocks();
    });

    test('should fetch recipes successfully', async () => {
        const mockRecipes = {
            content: [
                { id: 1, title: 'Recipe 1', description: 'Desc 1', ingredients: 'Ing 1', cuisine: 'Italian', cookingTime: 30 },
                { id: 2, title: 'Recipe 2', description: 'Desc 2', ingredients: 'Ing 2', cuisine: 'French', cookingTime: 45 }
            ],
            totalPages: 1,
            number: 0,
            totalElements: 2
        };

        mockedRecipeService.getRecipes.mockResolvedValue(mockRecipes);

        const { result } = renderHook(() => useRecipes());

        await waitFor(() => {
            expect(result.current.loading).toBe(false);
        });

        expect(result.current.recipes).toEqual(mockRecipes.content);
        expect(result.current.pagination.totalPages).toBe(1);
    });
});
```

## Exercices pratiques {#exercices}

### Exercice 1 : Créer un système de cache

1. **Implémentez un cache** pour les recettes
2. **Gérez l'invalidation** du cache
3. **Testez** les performances

```typescript
// utils/cache.ts
class ApiCache {
    private cache = new Map<string, { data: any; timestamp: number }>();
    private readonly TTL = 5 * 60 * 1000; // 5 minutes

    set(key: string, data: any): void {
        this.cache.set(key, {
            data,
            timestamp: Date.now()
        });
    }

    get(key: string): any | null {
        const cached = this.cache.get(key);
        if (!cached) return null;

        if (Date.now() - cached.timestamp > this.TTL) {
            this.cache.delete(key);
            return null;
        }

        return cached.data;
    }

    clear(): void {
        this.cache.clear();
    }
}

export const apiCache = new ApiCache();
```

### Exercice 2 : Implémenter le retry automatique

1. **Créez un système** de retry pour les requêtes échouées
2. **Gérez les backoff** exponentiels
3. **Testez** avec des erreurs réseau

```typescript
// utils/retry.ts
export async function withRetry<T>(
    fn: () => Promise<T>,
    maxRetries: number = 3,
    delay: number = 1000
): Promise<T> {
    let lastError: Error;

    for (let i = 0; i <= maxRetries; i++) {
        try {
            return await fn();
        } catch (error) {
            lastError = error as Error;
            
            if (i === maxRetries) {
                throw lastError;
            }

            // Backoff exponentiel
            const waitTime = delay * Math.pow(2, i);
            await new Promise(resolve => setTimeout(resolve, waitTime));
        }
    }

    throw lastError!;
}
```

### Exercice 3 : Créer un système de monitoring

1. **Ajoutez des métriques** de performance
2. **Implémentez** le logging des erreurs
3. **Créez un dashboard** de monitoring

```typescript
// utils/monitoring.ts
export class PerformanceMonitor {
    private static metrics: Map<string, number[]> = new Map();

    static startTimer(operation: string): () => void {
        const startTime = performance.now();
        
        return () => {
            const endTime = performance.now();
            const duration = endTime - startTime;
            
            if (!this.metrics.has(operation)) {
                this.metrics.set(operation, []);
            }
            
            this.metrics.get(operation)!.push(duration);
            
            // Garder seulement les 100 dernières mesures
            const measurements = this.metrics.get(operation)!;
            if (measurements.length > 100) {
                measurements.shift();
            }
        };
    }

    static getMetrics(operation: string): { avg: number; min: number; max: number } | null {
        const measurements = this.metrics.get(operation);
        if (!measurements || measurements.length === 0) return null;

        const avg = measurements.reduce((a, b) => a + b, 0) / measurements.length;
        const min = Math.min(...measurements);
        const max = Math.max(...measurements);

        return { avg, min, max };
    }
}
```

## Points clés à retenir

1. **Architecture claire** : Séparation Frontend/Backend
2. **Communication API** : Axios avec intercepteurs
3. **Gestion d'état** : Context API + Custom Hooks
4. **Gestion d'erreurs** : Error Boundaries + API Error Handling
5. **Sécurité** : Validation + Token Management
6. **Performance** : Lazy Loading + Mémorisation
7. **Tests** : Tests d'intégration complets

## Bonnes pratiques

1. **Types partagés** : Interfaces communes Frontend/Backend
2. **Gestion d'erreurs** : Centralisée et cohérente
3. **Performance** : Monitoring et optimisation
4. **Sécurité** : Validation côté client ET serveur
5. **Tests** : Couverture complète des intégrations

## Prochaines étapes

Dans le prochain tutoriel, nous approfondirons :
- **Concepts avancés** : Microservices, Docker, CI/CD
- **Bonnes pratiques** : Architecture hexagonale, DDD
- **Monitoring** : Observabilité et métriques
- **Déploiement** : Production et scaling

---

**Note** : Ce tutoriel se base sur votre projet existant. Chaque concept est illustré avec votre code réel.
