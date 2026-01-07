# 🍺 DED Manager - Plataforma de Gestão de Eventos

> **Status:** 🚧 Em Desenvolvimento

O **DED Manager** é uma solução Fullstack para automatizar a organização, arrecadação financeira e gestão de convidados do evento anual "DED", organizado pelo grupo **Dedsec**. O sistema elimina conferências manuais de PIX, oferece feedback visual de arrecadação em tempo real e serve como CMS para múltiplos eventos (ex: `/2026`, `/2027`).

## 🏗 Arquitetura & Tech Stack

O projeto segue uma estrutura de **Monorepo Lógico** rodando inteiramente em Docker.

### Backend (API REST)

- **Linguagem:** Java 21
- **Framework:** Spring Boot 3
- **Segurança:** Spring Security (JWT ou Basic Auth para Admin)
- **Pagamentos:** Integração Mercado Pago (PIX Copia e Cola + Webhooks)
- **Banco de Dados:** PostgreSQL 15 (Imagem Alpine)

### Frontend (Client-Side)

- **Framework:** Next.js 14 (App Router)
- **Estilização:** Tailwind CSS + Shadcn/UI
- **Linguagem:** TypeScript
- **Foco:** Mobile First

### Infraestrutura

- **Containerização:** Docker & Docker Compose
- **Web Server:** Nginx (Proxy Reverso)
- **SSL:** Gerenciado pela **Cloudflare** (Modo Full/Flexible) - _Sem Certbot na VPS_

---

## 🚀 Funcionalidades (Blueprint)

### 👤 Área Pública (Convidados)

- [ ] **Landing Page do Evento:** Informações de data, local e carrossel de fotos (RF01/RF11).
- [ ] **Compra de Ingressos:** Formulário simples (Nome, Telefone) gerando PIX Copia e Cola (RF02).
- [ ] **Arrecadômetro:** Barra de progresso em tempo real mostrando % da meta atingida (RF03).
- [ ] **Feedback Instantâneo:** O site atualiza para "Pago" automaticamente após o pagamento (RNF02).
- [ ] **Lista de Confirmados:** (Opcional) Social proof de quem já pagou (RF05).

### 🛡️ Área Admin (Dedsec)

- [ ] **Login Seguro:** Acesso restrito para organizadores.
- [ ] **Gestão de Eventos:** Criar novos anos (ex: DED7 - 2027) e definir metas (RF08).
- [ ] **Dashboard Financeiro:** Visão de total líquido e lista de pendentes (RF07).
- [ ] **Gestão de Hosters:** Cadastrar membros da organização (RF09).
- [ ] **Upload de Fotos:** Gerenciar galeria de edições passadas (RF10).

---

## 💾 Modelagem de Dados (Draft)

Estrutura sugerida para o PostgreSQL:

- **Events:** `id, year (slug), target_amount, location_link, date, is_active`
- **Guests:** `id, event_id, name, phone, status (PENDING, PAID), pix_code, external_ref`
- **Members (Dedsec):** `id, name, role, photo_url`
- **Transactions:** `id, guest_id, provider_id, amount, status, payload_json`

---

## 🛠️ Como Rodar o Projeto

### Pré-requisitos

- Docker & Docker Compose instalados.

### Passo a Passo

1. Clone o repositório.
2. Crie o arquivo `.env` baseando-se no `.env.example` (configurar credenciais do DB e Token do Mercado Pago).
3. Execute o ambiente:

```bash
docker-compose up --build -d
```
