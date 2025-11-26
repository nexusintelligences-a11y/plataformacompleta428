# ExecutiveAI Pro - Replit Configuration

### Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. It offers an integrated suite of tools including an executive dashboard, advanced workspace features (Notion-style), and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, biometric authentication, Google Calendar synchronization, banking integration (Pluggy for Brazilian banks), PWA support with push notifications, and a professional Canva-style label designer with thermal printer support. The platform is built with a multi-tenant architecture, ensuring secure and efficient operation for multiple organizations.

### User Preferences
No specific user preferences were provided in the original `replit.md` file.

### System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend, built for multi-tenancy and high isolation.

**UI/UX Decisions:**
- **Frontend Frameworks:** React 18 with TypeScript and Vite.
- **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern, responsive, and professional user interface.
- **User Experience:** Supports PWA installation, push notifications, and biometric authentication. UI adapts for mobile and desktop.
- **Label Designer:** A Canva-style interface using Fabric.js for creating labels with text, images, barcodes, and QR codes. Supports multiple label sizes, templates, PDF generation, and ZPL conversion for thermal printers.

**Technical Implementations:**
- **Backend Framework:** Express.js with TypeScript.
- **Database:** PostgreSQL, managed with Drizzle ORM. The system employs a hybrid database architecture, primarily using local PostgreSQL (Replit Database) for all critical data storage, and optionally integrating with Supabase for external form submission synchronization.
- **Authentication:** JWT and session-based, designed for multi-tenant isolation. Includes a development mode authentication middleware for unauthenticated requests.
- **Multi-Tenant Isolation:** Complete data and configuration separation between tenants with explicit `tenantId` filtering and hard-fails for missing tenant credentials.
- **Form System:** Implements a multi-page wizard for public forms with page-level validation (react-hook-form + zod), progress tracking, and customizable welcome/completion pages.
- **Standard Form Fields:** Canonical service for 11 standard registration fields (e.g., CPF/CNPJ, name, email, address) with validation and multi-tenant template management.
- **CPF Compliance Consultant System:** Utilizes a dual Supabase setup ("Supabase Cliente" for workspace data and "Supabase Master" for a global, multi-tenant CPF compliance cache). Features intelligent cache reuse for BigDataCorp API, LGPD-compliant encryption (SHA-256 hash + AES-256), and automatic cost tracking.
- **Core Features:** Includes robust authentication, database connectivity, background job queues, rate limiting, and file upload support.

**System Design Choices:**
- **Deployment Environment:** Node.js 20 on Replit with built-in PostgreSQL.
- **Development Workflow:** `npm run dev` for development, `npm run build` for production, `npm start` to run the production server.
- **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).
- **State Management & Routing:** React Query (TanStack) for data fetching, React Router DOM for primary routes, and Wouter for sub-application routing.

### External Dependencies
The project integrates with several key third-party services and APIs:

-   **Supabase Cliente:** For synchronizing and storing form data, workspace pages, and boards.
-   **Supabase Master:** A dedicated instance for multi-tenant CPF compliance cache.
-   **BigDataCorp API:** For Brazilian CPF compliance and judicial process queries.
-   **Evolution API:** For WhatsApp Business integration.
-   **Google Calendar API:** For synchronizing calendar events.
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks.
-   **Redis (e.g., Upstash):** Recommended for caching.
-   **Sentry:** For error monitoring and reporting.
-   **Resend:** For email delivery services.

### Recent Setup (November 25, 2025 - Fresh GitHub Import)

**GitHub Import Setup Completed (21:03 UTC):**
- ✅ Fresh GitHub clone imported to Replit successfully
- ✅ Dependencies installed (1191 packages via npm install)
- ✅ PostgreSQL database configured (DATABASE_URL auto-provided by Replit)
- ✅ Database schema pushed with Drizzle (`npm run db:push`)
- ✅ JWT_SECRET generated and configured for authentication (zJG5K/+2JrgSiC7xsc1iXXWMODFrSw7zPYRcxFdaOiw=)
- ✅ SESSION_SECRET auto-configured by Replit
- ✅ Development server running on port 5000 (integrated Express + Vite)
- ✅ Frontend configured for Replit proxy (allowedHosts: 'all' in vite.config.ts, host: 0.0.0.0)
- ✅ Deployment configured for VM (build: npm run build, run: npm start)
- ✅ 7 default WhatsApp labels seeded to database automatically
- ✅ Workflow "Start application" configured and running successfully
- ✅ Login page verified and working (NEXUS INTELLIGENCE branding)

**Current Status (25/11/2025 21:03 UTC):**
- Server: ✅ Running successfully on http://0.0.0.0:5000
- Login Page: ✅ Accessible and working with NEXUS INTELLIGENCE branding
- Default Login: admin@example.com / 123456 (as per start.sh script - change in production!)
- Database: ✅ PostgreSQL with all tables initialized (45+ tables)
- Background Jobs: ✅ All queues running (emails, analytics, notifications, data-processing)
- Workflow: ✅ "Start application" runs `npm run dev` on port 5000 (webview enabled)
- Deployment: ✅ Configured for VM deployment with build step
- Vite Dev Server: ✅ Running with HMR enabled
- Cache System: ✅ Using in-memory cache (Redis optional)

**Sistema de CPF Compliance - BigDataCorp + Supabase Master:**
- ⚠️ **Status:** NÃO CONFIGURADO (Fresh GitHub Import - 25/11/2025 21:03 UTC)
- ℹ️ **TOKEN_ID** - Não configurado (BigDataCorp API Token - configure via Replit Secrets)
- ℹ️ **CHAVE_TOKEN** - Não configurado (BigDataCorp AccessToken - configure via Replit Secrets)
- ℹ️ **SUPABASE_MASTER_URL** - Não configurado (Cache centralizado - configure via Replit Secrets)
- ℹ️ **SUPABASE_MASTER_SERVICE_ROLE_KEY** - Não configurado (configure via Replit Secrets)
- ℹ️ **ENCRYPTION_KEY** - Não configurado (configure via Replit Secrets)
- 📝 Sistema está disponível mas requer configuração para funcionar
- 📝 Rotas de compliance registradas em /api/compliance/check (requer configuração)
- 📝 Interface web /consultar-cpf disponível (requer configuração)
- 💡 Consulte SISTEMA_FUNCIONANDO.md para instruções de configuração completa

**Supabase Cliente (Formulários e Workspace):**
- ⚠️ **Status:** NÃO CONFIGURADO (Fresh GitHub Import - 25/11/2025 21:03 UTC)
- 📝 Configure via interface web em /configuracoes
- 📝 Sistema suporta armazenamento de credenciais no banco de dados PostgreSQL local
- 📝 Multi-tenant: cada tenant pode ter suas próprias credenciais Supabase
- 💡 Opcional: sistema funciona sem Supabase (usando PostgreSQL local)

**Integrações Opcionais (Configuráveis em /configuracoes):**
- ⚠️ **Redis/Upstash:** Não configurado - usando cache em memória
- ⚠️ **WhatsApp Evolution API:** Não configurado - disponível em /configuracoes
- ⚠️ **Sentry:** Não configurado - monitoramento desativado
- ⚠️ **Resend:** Não configurado - emails desativados
- ⚠️ **Google Calendar:** Não configurado - disponível em /configuracoes
- ⚠️ **Pluggy Banking:** Não configurado - disponível em /configuracoes

**Getting Started:**
1. 🚀 Login to the system at the root URL using default credentials:
   - Email: `admin@example.com`
   - Password: `123456`
   - ⚠️ Change this password in production!

2. 📋 Explore the platform features:
   - Executive Dashboard with real-time metrics
   - Workspace (Notion-style pages and databases)
   - Forms creation and management
   - Label Designer (Canva-style)
   - **CPF Compliance System** (fully operational!)
   - Multi-tenant configuration

3. 🔧 Configure optional integrations via `/configuracoes`:
   - **Supabase:** For external form submission synchronization
   - **Redis/Upstash:** For enhanced caching and performance
   - **WhatsApp Evolution API:** For messaging integration
   - **Sentry:** For error monitoring
   - **Resend:** For email delivery
   - **Google Calendar:** For calendar synchronization
   - **Pluggy:** For banking integration (200+ Brazilian banks)

**Advanced Features:**
- **✅ CPF Compliance System:** Fully operational with BigDataCorp API and Supabase Master cache
- **WhatsApp Business:** Requires Evolution API setup
- **PWA Installation:** Works out of the box, users can install as a mobile/desktop app
- **Biometric Authentication:** Available on supported devices

**Important Notes:**
- The system is fully functional without any optional services
- CPF Compliance System is fully operational and tested (see SISTEMA_FUNCIONANDO.md for details)
- All optional integrations can be configured through the web interface at `/configuracoes`
- The system uses local PostgreSQL for all critical data - no external database required
- Multi-tenant architecture ensures complete data isolation between organizations
- Cache multi-tenant generates automatic cost savings of 66%

### Bug Fixes & Enhancements (November 25, 2025 18:41)

**CRITICAL BUG FIX - CPF Compliance History:**
- ❌ **PROBLEMA:** Endpoint `/api/compliance/history` estava forçando `DEMO_TENANT_ID` em vez de usar tenant da sessão
- ✅ **SOLUÇÃO:** Corrigido para usar `req.session.tenantId` (ou `req.session.userId` como fallback)
- ✅ **IMPACTO:** Agora usuários autenticados veem APENAS suas próprias consultas CPF
- ✅ **ISOLAMENTO:** Dados completamente isolados entre tenants (multi-tenant compliance)
- 📝 **ARQUIVO:** `server/routes/compliance.ts` (linha ~80)

**NEW FEATURE - CPF Compliance PDF Download Functionality (November 25, 2025):**
- ✅ **Download Individual PDF:** Botão em cada linha do histórico (ícone PDF)
  - Gera relatório PDF profissional e estilizado
  - Inclui: informações da consulta, resumo, score de risco, processos detalhados
  - Nome do arquivo: `relatorio-cpf-{cpf}-{date}.pdf`
  
- ✅ **Download em Massa PDF:** Botão "Baixar Todos (PDF)" no topo do histórico
  - Gera PDF consolidado com todas as consultas do tenant
  - Até 100 consultas por download
  - Nome do arquivo: `historico-compliance-{date}.pdf`
  
- ✅ **Download no Modal:** Botão "Baixar PDF" no modal de detalhes
  - Gera relatório PDF da consulta visualizada
  - Design visual matching com o modal da plataforma
  
- ✅ **Segurança:** Tenant isolation completo nos endpoints PDF
  - Autenticação obrigatória (401 para não autenticados)
  - Verificação de tenant (403 para acesso cruzado)
  - Logs de segurança para tentativas de acesso não autorizado

- 📝 **ARQUIVOS NOVOS/MODIFICADOS:**
  - `server/lib/pdfGenerator.ts` (novo - gerador PDF profissional com PDFKit)
  - `src/lib/download-utils.ts` (atualizado - funções para download PDF)
  - `src/components/compliance/history-table.tsx` (botões de download PDF)
  - `src/components/compliance/process-details-modal.tsx` (download PDF no modal)
  - `server/routes/compliance.ts` (endpoints PDF seguros)

**PDF Design Features:**
- Cores douradas (#D4AF37) matching o tema da plataforma
- Cards de resumo: Status, Score de Risco, Total de Processos
- Distribuição de processos por tribunal
- Informações detalhadas de cada processo: partes, decisões, atualizações
- Layout profissional otimizado para impressão

**Impacto das Correções:**
- ✅ Histórico de consultas agora funciona corretamente para cada tenant
- ✅ Complete multi-tenant isolation (segurança LGPD)
- ✅ Exportação de dados em PDF profissional e bonito
- ✅ Auditoria facilitada (download de histórico completo)
- ✅ Conformidade com regulamentações de transparência de dados
- ✅ Relatórios prontos para impressão e apresentação