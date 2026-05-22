# Arquitetura do Projeto {NOME_DO_PROJETO}

## Tecnologias
- **Framework**: {ex: Next.js 15 / React 19 + Vite / Laravel 11}
- **Linguagem**: {TypeScript / PHP 8.x}
- **Estilização**: {Tailwind CSS v4 (tokens HSL via CSS variables) / outro}
- **Roteamento**: {App Router / React Router DOM v7 / outro}
- **Backend/Auth/DB**: {Supabase / Postgres direto / MySQL}
- **Deploy**: {Vercel / cPanel / VPS}

## Design System — Tokens obrigatórios
Use **sempre** tokens CSS, nunca cores hardcoded:
```
text-foreground       bg-card           border-border
text-muted-foreground bg-muted          bg-primary
text-primary
```
Nunca usar: `text-gray-*`, `bg-white`, `bg-gray-*`, `border-gray-*`, `bg-[#hex]`.

## Módulos de Negócio
- **{Módulo 1}**: {descrição curta}
- **{Módulo 2}**: {descrição curta}

## Rotas
| Rota | Componente | Descrição |
|------|-----------|-----------|
| `/` | `{Componente}` | {descrição} |

## Padrões de código

### Padrão de busca de dados (exemplo Supabase)
```tsx
const [data, setData] = useState<T[]>([]);
useEffect(() => {
  const load = async () => {
    const { data } = await supabase.from('tabela').select('*');
    if (data) setData(data);
  };
  load();
}, []);
```

## Comandos
```bash
{ex: npm run dev    # servidor local}
{ex: npm run build  # build de produção}
```

## Aprendizado (atualizar conforme o projeto evolui)
- {padrão arquitetural aprendido na vN.N.N}
