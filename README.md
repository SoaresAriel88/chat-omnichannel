# Chat Omnichannel

Plataforma de atendimento em tempo real, multi-tenant, com back-end, front-end web e app mobile. Este repositório reúne a documentação e aponta para o código de cada parte.

## Repositórios

| Parte | Repositório | Tecnologias |
| --- | --- | --- |
| Back-end | [chat-api](https://github.com/SoaresAriel88/chat-api) | NestJS, Prisma, PostgreSQL, Redis, BullMQ, Socket.IO, Firebase |
| Front-end web | [chat-front](https://github.com/SoaresAriel88/chat-front) | React, TypeScript, Vite, Socket.IO |
| App mobile | [chat-mobile](https://github.com/SoaresAriel88/chat-mobile) | Flutter, Socket.IO, Firebase |

## O que o sistema faz

- **Multi-tenant:** cada cliente (tenant) tem seus próprios usuários e conversas, isolados dentro do mesmo sistema.
- **Autenticação:** cadastro com verificação de e-mail por OTP, login com JWT e recuperação de senha.
- **Chat em tempo real:** mensagens entre usuários com Socket.IO, indicador de digitação e anexos.
- **Notificações push:** avisos para quem está offline, com Firebase.
- **E-mails em fila:** envio assíncrono com BullMQ e Redis, sem travar a requisição.
- **Permissões:** módulos de papéis (roles) e permissões no back-end.

## Como as partes se conectam

```text
chat-front (React)  ─┐
                     ├─ HTTP + Socket.IO ─> chat-api (NestJS) ─> PostgreSQL
chat-mobile (Flutter)┘                          │
                                                ├─ Redis + BullMQ (fila de e-mails)
                                                └─ Firebase (push)
```

## Status

- Back-end, front-end web e app mobile funcionando para autenticação e chat em tempo real.
- Integração com WhatsApp: em desenvolvimento, em branches do `chat-api`.
- O código dos três repositórios está sendo atualizado.

## Como rodar

Cada repositório tem as suas instruções. Requisitos gerais:

- Node.js, PostgreSQL e Redis para o back-end.
- Node.js para o front-end web.
- Flutter para o app mobile.
- Um projeto Firebase para as notificações push.

## Autor

Ariel Soares Lobo · [LinkedIn](https://linkedin.com/in/ariel-soares772) · [GitHub](https://github.com/SoaresAriel88)
