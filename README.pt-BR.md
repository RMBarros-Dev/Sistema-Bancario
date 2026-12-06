<p align="right"><strong>Idioma:</strong> <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.md">English</a></p>

<p align="center"><img src="assets/brand/banner.svg" alt="Sistema Bancário — simulação educacional em C#" width="100%" /></p>
<p align="center"><img src="assets/brand/logo.svg" alt="Logotipo do Sistema Bancário" width="76" /></p>
<h1 align="center">Sistema Bancário</h1>
<p align="center"><strong>Precisão nas regras. Clareza nas operações.</strong></p>
<p align="center">Simulação educacional de operações bancárias em C# para terminal.</p>
<p align="center">
  <img src="https://img.shields.io/badge/C%23-.NET%2010-512BD4?logo=dotnet&logoColor=white" alt="C# .NET 10" />
  <img src="https://img.shields.io/badge/Tests-xUnit-512BD4?logo=dotnet&logoColor=white" alt="xUnit" />
  <a href="https://github.com/RMBarros-Dev/Sistema-Bancario/actions/workflows/dotnet.yml"><img src="https://github.com/RMBarros-Dev/Sistema-Bancario/actions/workflows/dotnet.yml/badge.svg?branch=master" alt="Status da CI" /></a>
  <a href="https://github.com/RMBarros-Dev/Sistema-Bancario/actions/workflows/codeql.yml"><img src="https://github.com/RMBarros-Dev/Sistema-Bancario/actions/workflows/codeql.yml/badge.svg?branch=master" alt="Status do CodeQL" /></a>
</p>

## Índice

- [01 · Visão geral](#01--visão-geral)
- [02 · Objetivo e escopo educacional](#02--objetivo-e-escopo-educacional)
- [03 · Funcionalidades documentadas](#03--funcionalidades-documentadas)
- [04 · Modelo de domínio](#04--modelo-de-domínio)
- [05 · Arquitetura](#05--arquitetura)
- [06 · Tecnologias](#06--tecnologias)
- [07 · Requisitos](#07--requisitos)
- [08 · Restaurar e executar](#08--restaurar-e-executar)
- [09 · Executar os testes](#09--executar-os-testes)
- [10 · Precisão monetária](#10--precisão-monetária)
- [11 · Persistência](#11--persistência)
- [12 · Recursos de localização](#12--recursos-de-localização)
- [13 · Segurança e uso responsável](#13--segurança-e-uso-responsável)
- [14 · Qualidade e testes](#14--qualidade-e-testes)
- [15 · Estrutura do repositório](#15--estrutura-do-repositório)
- [16 · Metodologia de desenvolvimento](#16--metodologia-de-desenvolvimento)
- [17 · Limitações conhecidas](#17--limitações-conhecidas)
- [18 · Documentação e licença](#18--documentação-e-licença)

## 01 · Visão geral

Aplicação de console em C#/.NET organizada em modelos de domínio, serviços, interfaces de repositório e camada de interação com o usuário. O repositório também contém um projeto de testes automatizados com xUnit.

## 02 · Objetivo e escopo educacional

O projeto simula conceitos selecionados do domínio bancário para praticar orientação a objetos, regras de negócio, abstrações de persistência e testes automatizados. Não é um produto bancário nem um serviço financeiro real.

**Demonstração local:** Esta é uma aplicação de terminal. Siga [Restaurar e executar](#08--restaurar-e-executar) para experimentá-la localmente. O banner e o logotipo são peças da identidade visual, não capturas da aplicação em execução. O repositório não documenta uma demonstração web hospedada.

## 03 · Funcionalidades documentadas

- Operações de crédito e débito.
- Transferências entre contas.
- Modelos de conta corrente e conta poupança.
- Fluxos demonstrativos relacionados a cartões.
- Histórico e persistência local por repositório de arquivos.
- Implementação alternativa de repositório em memória.
- Recursos de texto para localização, incluindo português do Brasil.
- Testes automatizados de contas e cartões.

## 04 · Modelo de domínio

A aplicação representa conceitos de contas, cartões e usuários. Os serviços coordenam as operações de domínio, enquanto as abstrações de repositório isolam as opções de persistência. O modelo é educacional e não deve ser interpretado como uma especificação financeira completa.

## 05 · Arquitetura

```mermaid
flowchart TD
  UI[ConsoleUI] --> Program[Program]
  Program --> AccountService[AccountService]
  Program --> CardService[CardService]
  AccountService --> Interface[IAccountRepository]
  Interface --> FileRepo[FileAccountRepository]
  Interface --> MemoryRepo[InMemoryAccountRepository]
  AccountService --> Models[Domain Models]
  CardService --> Models
  Tests[xUnit Tests] --> AccountService
  Tests --> CardService
```

## 06 · Tecnologias

| Área | Implementação |
|---|---|
| Linguagem | C# |
| Plataforma | .NET 10 |
| Testes | xUnit |
| Domínio | Contas, cartões e usuários |
| Organização | Models, Services, UI e interfaces |
| Persistência demonstrativa | Repositório em arquivo e repositório em memória |
| Localização | Arquivos de recursos `.resx` |

## 07 · Requisitos

- SDK do .NET 10.
- Terminal ou IDE compatível com aplicações .NET.
- Git para clonar o repositório.

## 08 · Restaurar e executar

Na raiz do repositório:

```bash
dotnet restore "Sistema Bancario.slnx"
dotnet run --project "Sistema Bancario/Sistema Bancario.csproj"
```

## 09 · Executar os testes

```bash
dotnet test "SistemaBancario.Tests/SistemaBancario.Tests.csproj"
```

Os testes ficam separados da aplicação principal no diretório `SistemaBancario.Tests/`.

## 10 · Precisão monetária

O domínio utiliza `decimal` para representar valores monetários, em vez de tipos de ponto flutuante binário. Cálculos com valores financeiros simulados devem preservar regras explícitas de arredondamento e validação. Essa decisão melhora a representação decimal, mas não torna a aplicação adequada para transações reais.

## 11 · Persistência

O repositório contém uma implementação de persistência em arquivo e uma alternativa em memória. A gravação em arquivo utiliza substituição atômica para reduzir o risco de deixar um JSON parcialmente escrito. Arquivos JSON inválidos geram erros explícitos, em vez de serem ignorados silenciosamente.

O armazenamento é local e educacional; não é uma solução financeira gerenciada, criptografada ou de alta disponibilidade.

## 12 · Recursos de localização

O projeto contém arquivos de recursos `.resx` para localização de textos, incluindo português do Brasil. A presença desses arquivos não comprova cobertura completa de tradução ou seleção de idioma em todos os fluxos.

## 13 · Segurança e uso responsável

Este é um projeto educacional. Operações e fluxos são simulações. Não utilize dados bancários reais, credenciais reais ou este software para movimentar dinheiro. Um sistema financeiro real exigiria, entre outros controles, engenharia de segurança, auditabilidade, criptografia, conformidade regulatória, testes adicionais e revisão independente.

## 14 · Qualidade e testes

Os testes xUnit cobrem comportamentos selecionados de contas e cartões. Execute a suíte antes de depender de alterações. A cobertura e os resultados de CI devem ser avaliados a partir dos workflows atuais; eles não comprovam ausência de defeitos.

## 15 · Estrutura do repositório

```text
Sistema-Bancario/
├── .github/workflows/dotnet.yml
├── Sistema Bancario/
│   ├── Models/
│   ├── Resources/
│   ├── Services/
│   ├── UI/
│   ├── EnvConfig.cs
│   └── Program.cs
├── SistemaBancario.Tests/
├── assets/brand/
├── appsettings.json
├── build-release.ps1
└── Sistema Bancario.slnx
```

## 16 · Metodologia de desenvolvimento

Modelos representam conceitos de domínio, serviços coordenam operações, interfaces de repositório desacoplam persistência e testes verificam comportamentos selecionados. Alterações em regras financeiras simuladas devem incluir testes correspondentes.

## 17 · Limitações conhecidas

A aplicação é uma simulação local, sem integração bancária, autorização regulatória, processamento de pagamentos, infraestrutura de produção ou controles suficientes para uso financeiro real. Não utilize dados pessoais ou financeiros verdadeiros.

## 18 · Documentação e licença

- [Organização de arquivos](docs/project-structure.md).
- [Identidade visual](docs/brand/README.md).
- [Workflow .NET](.github/workflows/dotnet.yml).

Consulte [LICENSE.txt](LICENSE.txt) para os termos da licença.

Participação no projeto: [guia de contribuição](CONTRIBUTING.md) · [código de conduta](CODE_OF_CONDUCT.md) · [política de segurança](SECURITY.md).


## Métricas de Engenharia

<div align="center">
  <img src="https://img.shields.io/github/stars/RMBarros-Dev/Sistema-Bancario?style=flat-square&label=stars" alt="Estrelas no GitHub" />
  <img src="https://img.shields.io/github/forks/RMBarros-Dev/Sistema-Bancario?style=flat-square&label=forks" alt="Forks no GitHub" />
  <img src="https://img.shields.io/github/issues/RMBarros-Dev/Sistema-Bancario?style=flat-square&label=issues%20abertas" alt="Issues abertas" />
  <img src="https://img.shields.io/badge/runtime-.NET%2010-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET 10" />
</div>

<!-- REPOSITORY_METRICS_START -->
### Distribuição de linguagens (GitHub Linguist)

![Distribuição de linguagens do repositório](assets/metrics/repository-languages.svg)

| Linguagem | Bytes de código | Participação |
|---|---:|---:|
| C# | 28,507 | 98.56% |
| PowerShell | 416 | 1.44% |

_Total de bytes de código contabilizados: 28,923. Atualizado em: 2026-12-06 13:31 UTC._

<!-- REPOSITORY_METRICS_END -->

### Verificação técnica

| Dimensão | Evidência implementada | Limite da medição |
|---|---|---|
| Runtime / linguagem | C# com .NET 10 | Aplicação educacional de console. |
| Arquitetura | Models, services, UI e abstrações de repositório | Implementações de repositório em arquivo e em memória estão documentadas. |
| Persistência | Armazenamento local em JSON e alternativa em memória | Não é um armazenamento criptografado, gerenciado ou de alta disponibilidade. |
| Localização | Arquivos de recursos .resx, incluindo português brasileiro | A presença dos recursos não comprova cobertura completa de tradução. |
| Testes automatizados | Projeto de testes xUnit separado | Executar com dotnet test; percentual de cobertura não publicado. |
| CI | [Workflow dotnet](.github/workflows/dotnet.yml) | Resultado atual indicado pelo badge acima. |
| Análise estática de segurança | [Workflow CodeQL](.github/workflows/codeql.yml) | Execução do workflow não equivale a certificação de segurança. |
