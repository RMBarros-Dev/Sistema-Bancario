# Guia de contribuição: Sistema Bancário

Este projeto simula operações bancárias em um aplicativo de terminal C#/.NET. São bem-vindas correções nas regras simuladas, nos testes, na persistência local e nas traduções. Não é um serviço financeiro.

## Escolha o canal

| Situação | Canal |
| --- | --- |
| Bug comum, documentação ou proposta de melhoria | [Issues do repositório](https://github.com/RMBarros-Dev/Sistema-Bancario/issues) |
| Mudança pronta para revisão | Pull Request com escopo e evidências |
| Suspeita de vulnerabilidade ou exposição de dados | Canal privado da [política de segurança](SECURITY.md) |
| Problema de convivência ou assédio | Canal privado do [código de conduta](CODE_OF_CONDUCT.md) |

Antes de propor uma mudança ampla, procure discussões já abertas e descreva o comportamento esperado. Crie uma branch para uma alteração por vez. Se mudar instruções de uso, confira o [README em inglês](README.md) e o [README em português](README.pt-BR.md); não edite manualmente os blocos de métricas gerados.

## Valide antes de abrir o Pull Request

Use o SDK .NET 10 e execute na raiz:

```bash
dotnet restore "Sistema Bancario.slnx"
dotnet build "Sistema Bancario.slnx" --configuration Release
dotnet test "SistemaBancario.Tests/SistemaBancario.Tests.csproj" --configuration Release
dotnet run --project "Sistema Bancario/Sistema Bancario.csproj"
```

O último comando abre a simulação local. Faça ensaios em uma cópia de trabalho isolada com dados fictícios. Para mudanças no domínio, preserve o tipo decimal para valores monetários e cubra o comportamento afetado: saldo, cartão, transferência ou leitura/gravação de arquivos, conforme o caso. Consulte a [CI .NET](.github/workflows/dotnet.yml).

No PR, inclua motivo, escopo, comportamento observado e verificações realmente executadas. Use somente dados sintéticos e remova credenciais e informações pessoais de logs e capturas. Diga o que não foi possível verificar. Consulte os termos em [LICENSE.txt](LICENSE.txt).

## English summary

Use .NET 10 to restore the solution, build and run its xUnit tests. Use only synthetic banking data and test monetary or persistence changes. Keep both README editions consistent and preserve generated metrics. Use the [security policy](SECURITY.md) for confidential reports.
