![Project Banner](assets/banner.png)

# PROMETHEUS: Protheus Automation Framework

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Build Status](https://github.com/rodolphoborges/prometheus/actions/workflows/compile.yml/badge.svg)](https://github.com/rodolphoborges/prometheus/actions)
[![Protheus 2310](https://img.shields.io/badge/Protheus-2310-brightgreen.svg)](https://www.totvs.com/)

O **PROMETHEUS** é um framework profissional para automação de CI/CD em ambientes TOTVS Protheus. Ele permite o gerenciamento e a compilação automática de fontes AdvPL/TLPP utilizando GitHub Actions, integrado perfeitamente com ambientes Protheus rodando em Docker.

> **Aviso legal:** projeto independente, sem afiliação, endosso ou vínculo com a TOTVS. `Protheus`, `AdvPL` e `TLPP` são marcas da TOTVS. Nenhum binário proprietário é distribuído neste repositório — o `advpls`/TDS-CLI deve ser obtido pelo usuário diretamente nos canais oficiais da TOTVS, sob a licença dele.

## 🚀 Funcionalidades

- **Compilação Automatizada**: Integração completa com `advpls` CLI para compilação remota.
- **Diagnostics Integrado**: Testes de latência e conectividade TCP integrados ao workflow.
- **Suporte Harpia (2310)**: Configurado nativamente para os requisitos de build e handshake da Release 2310.
- **Docker-Ready**: Otimizado para o projeto `emebatista/docker-protheus-2310`.

## 📁 Estrutura do Projeto

- `src/`: Fontes do projeto (.prw, .tlpp, .prg).
- `includes/`: cabeçalhos `.ch`. Os oficiais da TOTVS não são versionados: veja `includes/README.md`.
- `bin/`: (vazio no git) coloque aqui localmente o `advpls`/TDS-CLI obtido nos canais oficiais TOTVS. Nunca commite binários.
- `.github/workflows/`: Definições da automação GitHub Actions.

## 🛠️ Instalação e Uso

### Pré-requisitos
- Ambiente Protheus (Release 2310 preferencialmente).
- Repositório no GitHub.

### Configuração de Secrets
Adicione os seguintes segredos nas configurações do seu repositório GitHub (Settings > Secrets and variables > Actions):

| Secret | Descrição | Exemplo |
| --- | --- | --- |
| `PROTHEUS_SERVER` | IP do Servidor | `123.456.78.9` |
| `PROTHEUS_ENV` | Ambiente Protheus | `P2310` |
| `PROTHEUS_USER` | Usuário de Compilação | `Admin` |
| `PROTHEUS_PASS` | Senha (Padrão Docker: `msadm`) | `********` |

## 🧪 Testando a Conexão
A compilação por push está pausada. O workflow `Compile Protheus` tem disparo manual em **Actions** e requer a CLI oficial `advpls` em `bin/advpls` no ambiente do job. O checkout do GitHub Actions não fornece esse binário. Provisione a CLI no runner conforme a licença da TOTVS antes de iniciar uma compilação. O job retorna erro se a CLI estiver ausente ou se o compilador falhar.

---
Desenvolvido com foco em alta performance e escalabilidade para ecossistemas TOTVS.
