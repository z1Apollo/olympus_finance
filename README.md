# Olympus Finance

> App de controle financeiro pessoal com dashboard, relatórios e assistente de IA.

🔗 Acesse: [olympus-finances.vercel.app](https://olympus-finances.vercel.app)

---

## Sobre

Olympus Finance é uma aplicação web full-stack de gestão financeira pessoal. Permite registrar entradas e saídas, acompanhar a evolução do patrimônio mês a mês, comparar períodos, exportar relatórios em PDF e CSV, e receber insights automáticos sobre padrões de gasto através da Freya IA — uma assistente em português integrada ao app.

O projeto foi desenvolvido como solução pessoal de organização financeira, com foco em simplicidade de uso, boas práticas de segurança e uma experiência fluida em mobile e desktop.

---

## Funcionalidades

### Gestão financeira
- Cadastro e login com autenticação segura
- Lançamento de transações (entradas e saídas) com categoria, descrição e data
- Categorias personalizáveis com cores
- Filtros por mês e categoria

### Visualização e análise
- Dashboard com totais do mês, comparativo com o mês anterior e tendências
- Gráficos de distribuição por categoria (pizza)
- Histórico mensal configurável (3, 6, 12 ou 24 meses)
- Comparativo livre entre dois meses quaisquer

### Relatórios
- Exportação em PDF com layout estilizado
- Exportação em CSV para análise externa
- Geração sob demanda do mês atual ou de qualquer mês selecionado

### Freya IA — assistente integrada
- Chat para tirar dúvidas sobre as próprias finanças
- Categorização automática de novas transações com base na descrição
- Insights mensais sobre padrões de gasto, gerados sob demanda e cacheados
- Fluxo com fallback automático entre provedores de IA pra garantir disponibilidade

### Experiência
- Layout 100% responsivo (mobile, tablet, desktop)
- Interface em português, com formatação brasileira de datas e moeda
- Tema claro com identidade visual própria

---

## Stack

Frontend
- React 18 + TypeScript
- Vite
- Tailwind CSS
- Recharts (gráficos)
- React Router
- @react-pdf/renderer (geração de PDF no client)

Backend
- Node.js 20 + TypeScript
- Express 4
- PostgreSQL (Neon serverless)
- JWT em cookie httpOnly
- Helmet + rate limiting + Zod

IA
- Google Gemini 2.5 Flash (provedor primário)
- Groq / Llama 3.3 70B (fallback automático)

Infraestrutura
- Vercel (frontend)
- Render (backend)
- Neon (banco de dados)

---

## Arquitetura e segurança

Decisões técnicas centrais:

- Autenticação JWT em cookie httpOnly + Secure + SameSite=None em produção. O token nunca é exposto a JavaScript, mitigando ataques XSS — diferente da abordagem comum de armazenar JWT em localStorage.
- Cookies cross-domain configurados corretamente entre Vercel (frontend) e Render (backend), domínios distintos.
- Senhas com bcrypt (10 rounds) e SQL 100% parametrizado via driver pg.
- Rate limiting por IP nas rotas de autenticação (10 logins / 15min, 5 registros / hora).
- Validação de entrada com Zod em todas as rotas que recebem body.
- Isolamento por usuário no banco — toda transação e categoria carrega user_id com ON DELETE CASCADE.
- Helmet ativo, CORS restrito aos domínios do frontend, trust proxy habilitado pra cookies funcionarem atrás do proxy do Render.
- Fallback de IA sequencial (nunca paralelo) com retries exponenciais, detecção de erros de sobrecarga e degradação graciosa quando ambos os providers falham.

---

## Por que o código está privado?

Este é um projeto pessoal, com configurações específicas de uso e dados sensíveis envolvidos. Para evitar exposição acidental de chaves, lógica de banco e padrões de configuração específicos do meu ambiente, o repositório de código fica privado.

Caso você seja recrutador, colega de área ou tenha interesse técnico no código, ficarei feliz em compartilhar acesso por solicitação direta.

---

## Contato

Para dúvidas, feedback ou pedidos de acesso ao código:

- 📧 Abra uma issue neste repositório
- 💼 [LinkedIn](https://www.linkedin.com/in/z1apollo/)
- 🌐 [Live demo](https://olympus-finances.vercel.app)

---

<sub>Desenvolvido por Apollo · 2026</sub>
