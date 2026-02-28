# Horarium — Apresentação Comercial

> **Plataforma SaaS de Agendamento Online para Prestadores de Serviço**

---

## 🎯 O Problema

Prestadores de serviço (salões, clínicas, consultórios, personal trainers, advogados, etc.) perdem horas por semana gerenciando agendamentos por WhatsApp, ligações e planilhas. Clientes não conseguem agendar fora do horário comercial. Conflitos de horário causam cancelamentos e desorganização. **O Horarium resolve isso.**

---

## 🚀 O que é o Horarium?

O **Horarium** é uma plataforma completa de agendamento online, white-label e multi-tenant, que permite a prestadores de serviço:

- Disponibilizar uma **página pública de agendamento** personalizada com sua marca
- **Gerenciar toda a agenda** em um painel administrativo moderno
- **Prevenir double-bookings** com sistema de reserva temporária (Soft Lock)
- **Notificar clientes e equipe** automaticamente via webhooks/email
- **Controlar uma equipe** com múltiplos níveis de acesso
- **Analisar o negócio** com relatórios e métricas em tempo real

---

## ✨ Funcionalidades Principais

### 📅 Calendário Avançado
- Visualizações: **Dia, Semana, Mês e Agenda**
- Criação de eventos por clique no calendário
- Suporte a **eventos de bloco** (indisponibilidade), **compromissos** e **agendamentos de clientes**
- **Indicador de horário atual** em tempo real (linha vermelha)
- Eventos com cores personalizadas por agenda ou status
- Suporte a **eventos de dia inteiro**
- **Responsivo para mobile** — visualização semanal com scroll horizontal, focado no dia atual
- Múltiplas agendas por organização com filtros independentes

### 🌐 Página Pública de Agendamento
- URL personalizada: `horarium.com.br/@seunegocio` ou domínio próprio
- Exibe logotipo, nome e descrição da organização
- Lista de serviços com nome, duração, preço e imagens
- Seleção de data e horário disponível com **atualização em tempo real**
- **Sistema Soft Lock**: ao selecionar um horário, uma reserva temporária de 7 minutos é criada, com countdown visível para o cliente
- Proteção contra double-booking por múltiplas camadas (soft lock + validação atômica no banco)
- Suporte a **campos personalizados** por serviço (ex.: "Qual o seu tipo de cabelo?", CPF, etc.)
- Confirmação com código único para acompanhamento e cancelamento
- **Reagendamento e cancelamento** pelo cliente via link no email

### 🏢 Multi-Tenant e White-Label
- Cada organização tem seu próprio espaço isolado com RLS (Row Level Security) no banco
- Personalização de **cor primária, secundária e de destaque**
- Upload de **logotipo** próprio
- Título e descrição da página de agendamento personalizáveis
- Localização da empresa

### 👥 Gestão de Equipe
- Convite de membros com **criação automática de usuário** e envio de credenciais por email
- **5 níveis de permissão**: Proprietário, Administrador, Gerente, Atendente, Somente Leitura
- Cada membro pode ter sua própria agenda
- Remoção de membros com controle total pelo proprietário

### 📊 Relatórios e Métricas
- **Dashboard em tempo real** com: agendamentos de hoje, pendentes, total do mês, taxa de conversão
- Gráfico de agendamentos por dia (últimos 7 dias)
- Distribuição por status (gráfico de pizza)
- Receita total e ticket médio
- **Exportação para PDF** (sempre em tema claro, sem alterar o tema da plataforma)
- **Exportação para CSV** com todos os dados dos agendamentos

### 🔔 Notificações em Tempo Real
- Push notifications nativas (browser/mobile) via Service Worker
- Toast notifications instantâneas para: novo agendamento, cancelamento
- Atualização automática de todos os dados via Supabase Realtime (sem refresh de página)

### ⚙️ Configurações Completas
- **Horários de funcionamento** por agenda e dia da semana, com intervalo de almoço
- **Presets de horários** reutilizáveis para múltiplas agendas
- **Bloqueio de feriados nacionais** por agenda
- Configuração detalhada de cada serviço: duração, preço, buffer antes/depois, antecedência mínima/máxima, tipo de aprovação (automático/manual)
- Campos visíveis e obrigatórios por serviço (nome, email, telefone + campos personalizados)
- Imagens dos serviços em carrossel

### 🔗 Webhooks e Integrações
- Sistema de webhooks customizáveis por organização
- Eventos: criação, confirmação, início, fim, cancelamento e reagendamento de agendamentos
- Payload padronizado com assinatura HMAC SHA-256
- Logs detalhados de cada disparo com status de resposta
- **Email transacional via webhook externo** (n8n, Make/Integromat): os dados são enviados para um endpoint configurável com Basic Auth, mantendo total controle do template no lado da automação

### 🔐 Segurança e Autenticação
- Autenticação completa: email/senha, recuperação de senha
- Row Level Security (RLS) em todas as tabelas
- **Painel administrativo** separado para super-administradores
- Impersonação de usuários (para suporte)
- Logs de auditoria para ações administrativas
- Banimento/desbanimento de usuários

---

## 🏗️ Arquitetura Técnica

| Camada | Tecnologia |
|--------|-----------|
| Frontend | React 18 + TypeScript + Vite |
| Estilização | Tailwind CSS + shadcn/ui |
| Backend / DB | Supabase (PostgreSQL + Auth + Storage + Realtime) |
| Edge Functions | Deno (Supabase Edge Functions) |
| Estado / Cache | TanStack Query (React Query) |
| Formulários | React Hook Form + Zod |
| Gráficos | Recharts |
| Datas | date-fns |
| Notificações | Sonner + Service Worker |
| PDF Export | html2canvas + jsPDF |
| Deploy | Docker / Nginx (self-hosted compatível) |

### Segurança do Banco de Dados
- Todas as tabelas protegidas por RLS
- Funções PostgreSQL para operações atômicas (ex.: `reserve_slot`, `confirm_reservation`)
- Triggers automáticos: `check_appointment_overlap`, `handle_new_user`, `handle_updated_at`
- Suporte completo a self-hosted via script SQL consolidado

### Sistema Anti-Double-Booking (Soft Lock)
1. Cliente seleciona horário → função `reserve_slot()` cria reserva temporária (7 min) no banco
2. Timer visível de countdown no frontend
3. Polling a cada 30s atualiza disponibilidade para todos os usuários simultâneos
4. Ao confirmar → `confirm_reservation()` valida atomicamente no banco
5. Edge Function `cleanup-reservations` roda a cada 2 minutos limpando locks expirados

---

## 💼 Casos de Uso

| Segmento | Exemplos |
|----------|---------|
| **Beleza & Estética** | Salões, barbearias, studios de nail art, clínicas de estética |
| **Saúde & Bem-estar** | Clínicas médicas, psicólogos, nutricionistas, personal trainers |
| **Serviços Profissionais** | Advogados, contadores, consultores, coaches |
| **Educação** | Aulas particulares, reforço escolar, escolas de idiomas |
| **Automotivo** | Oficinas mecânicas, detailing, borracharias |
| **Pet** | Veterinários, pet shops, banho & tosa |
| **Outros** | Fotógrafos, tatuadores, instrutores, etc. |

---

## 💰 Proposta de Valor

### Para o Prestador de Serviço
- ✅ **Zero conflito de horários** — sistema anti-double-booking automático
- ✅ **Agendamentos 24/7** — cliente agenda a qualquer hora, sem precisar ligar
- ✅ **Redução de no-show** — notificações automáticas por email/webhook
- ✅ **Gestão centralizada** — tudo em um painel: agenda, equipe, serviços, relatórios
- ✅ **Profissionalismo** — página de agendamento com sua marca e cores

### Para o Cliente Final
- ✅ **Experiência fluida** — seleciona serviço, data, horário e confirma em minutos
- ✅ **Transparência** — countdown de reserva, sem surpresas
- ✅ **Autonomia** — pode cancelar ou reagendar pelo link no email, sem precisar ligar
- ✅ **Confiança** — confirmação instantânea com código único

---

## 📱 Experiência Mobile-First

O Horarium foi desenvolvido com foco total em mobile:
- Interface responsiva sem scroll horizontal indesejado
- Calendário semanal com scroll natural para os 7 dias
- Menu inferior fixo com acesso rápido às principais seções
- Notificações push nativas via Service Worker
- PWA-ready (pode ser adicionado à tela inicial do celular)

---

## 🔧 Modelos de Deploy

### SaaS Multi-tenant (recomendado)
- Um único deploy atende múltiplas organizações
- Cada organização isolada por RLS
- Escalável horizontalmente

### Self-Hosted
- Docker + Nginx: arquivos de configuração incluídos
- Script SQL consolidado em `docs/migration-self-hosted.sql`
- Ideal para clientes que exigem dados on-premise

---

## 🗺️ Roadmap (Próximas Funcionalidades)

- [ ] Pagamento online integrado (Stripe)
- [ ] Lembretes automáticos por WhatsApp (Via EvolutionAPI ou Z-API)
- [ ] Programa de fidelidade / pacotes de sessões
- [ ] Lista de espera para horários lotados
- [ ] Relatórios avançados com filtros por período e serviço

---

## 📞 Contato

**Horarium** — Simplificando o agendamento para quem vende tempo.

🌐 [www.horarium.com.br](https://www.horarium.com.br)

---

*Documento gerado automaticamente com base na versão atual do produto.*
*Última atualização: Fevereiro 2026*
