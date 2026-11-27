# NutriPlan Backend

Regras de negócio do **NutriPlan** (planejador de dieta e controle de peso): cálculos corporais, geração de
cardápio por análise combinatória, conquistas semanais e validação do perfil. Não tem interface nem banco de dados:
é uma biblioteca C# (.NET 10) usada pelo site.

Trabalho A3 – Garantia da Qualidade de Software (GQS) · Prof. Daniel Henrique Matos de Paiva.

> O site (telas, SQLite, API Open Food Facts) está em **nutriplan-web**, que usa este repositório como submódulo.

## Equipe

| Nome | RA |
|------|----|
| Arthur Felipe Pereira dos Santos | 325131390 |
| Matheus Moreira Lopes | 325128108 |
| Gabriel Ribeiro de Oliveira | 325127609 |
| Claudio Camilo Junior | 325131687 |
| Luiz Felipe Chaves Vaz | 326215812 |
| Claudio Camilo | 325131832 |

## Estrutura

```
nutriplan-backend/
├── src/NutriPlan.Core/            # biblioteca de regras de negócio
│   ├── Calculations/              # BodyCalculator (IMC, TMB, meta calórica) e Combinatorics C(n,k)
│   ├── Diet/                      # DietGenerator e MealRules (cardápio de 7 dias)
│   ├── Achievements/              # ProgressEvaluator (metas semanais e emblemas)
│   ├── Validation/                # ProfileValidator (maioridade, pisos de kcal, meta semanal)
│   ├── Models/                    # UserProfile, Food, FoodCatalog, enums
│   └── Foods/IFoodApi.cs          # contrato da API externa de alimentos
├── tests/NutriPlan.Core.Tests/    # xUnit
└── .github/workflows/ci.yml       # restore, dotnet format, build e testes
```

## Como rodar os testes

Requisito: [.NET SDK 10](https://dotnet.microsoft.com/download).

```bash
dotnet test
```

Com cobertura:

```bash
dotnet test --collect:"XPlat Code Coverage" --results-directory ./coverage
```
