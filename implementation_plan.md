# Plano de Implementação - Sistema PDV (MVC)

## Descrição do Objetivo
Construir um sistema completo de Ponto de Venda (PDV) híbrido. O núcleo será um aplicativo Desktop (Windows) que funciona como **Servidor Local**, permitindo que celulares na mesma rede Wi-Fi acessem uma interface web para realizar vendas.

## Arquitetura e Tech Stack
- **Desktop (Servidor/Caixa Principal)**: Electron + React.
- **Mobile (Venda Volante)**: Web App React (servido pelo próprio Electron).
- **Backend (Controller)**:
    -   **Electron Main**: Gerencia janela e hardware.
    -   **Servidor HTTP Interno** (Fastify ou Express): Roda dentro do app Desktop para atender os celulares via Wi-Fi.
- **Banco de Dados (Model)**: SQLite + Prisma (Único e Centralizado no PC Principal).
- **Comunicação**:
    -   PC -> Banco (Direto via Prisma).
    -   Celular -> PC (Via API REST HTTP na rede local).

## Revisão do Usuário Necessária
> [!IMPORTANT]
> **Como funcionará a venda no celular**:
> 1. O PC (Caixa) deve estar ligado e aberto.
> 2. O Celular deve estar no **mesmo Wi-Fi** do PC.
> 3. No celular, o vendedor digitará o IP do computador (ex: `192.168.1.15:3000`) para abrir o sistema.
>
> **Benefício**: Não precisa de internet, não tem custo mensal de nuvem. Tudo fica salvo no seu computador.

## Mudanças Propostas

### Estrutura do Projeto
```
/
├── src/
│   ├── main/                 # Back-end (Node.js)
│   │   ├── index.ts
│   │   ├── server/           # NOVO: Servidor HTTP (API p/ Mobile)
│   │   │   ├── routes/
│   │   │   └── controllers/
│   │   └── database/
│   ├── renderer/             # Front-end (React)
│   │   ├── src/
│   │   │   ├── desktop/      # UI do Computador
│   │   │   └── mobile/       # NOVA: UI Simplificada p/ Celular
```

### Funcionalidades
1.  **Caixa Principal (PC)**:
    -   Todas as funções administrativas (Estoque, Relatórios).
    -   PDV completo.
    -   **Painel de Conexão**: Mostra o IP/QRCode para conectar os celulares.
2.  **Venda Móvel**:
    -   Interface Web leve.
    -   Listagem de produtos com fotos.
    -   Carrinho e envio do pedido para o Caixa (ou finalização direta se configurado).

## Plano de Verificação
### Testes
1.  **Conexão de Rede**: Iniciar o app no PC, abrir o navegador do celular e acessar o IP.
2.  **Sincronia**: Realizar venda no celular e verificar se o estoque baixou no PC instantaneamente.
