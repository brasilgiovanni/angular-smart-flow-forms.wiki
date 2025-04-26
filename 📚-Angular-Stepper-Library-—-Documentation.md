# 📚 O que é a lib Stepper?

## Descrição
A **Stepper Library** é uma biblioteca Angular standalone (sem dependências externas) para construção de **fluxos de formulários multi-etapas** (form wizards) de maneira **modular**, **reutilizável** e **reativa**.

## O que ela faz:
- Renderiza dinamicamente **etapas** (steps) de acordo com uma configuração fornecida.
- Gerencia o **estado interno** do fluxo usando **Signals** nativos do Angular.
- Controla **validações**, **avanço**, **retrocesso** e **navegação direta** entre etapas.
- Se integra facilmente a qualquer projeto Angular 17+.
- Permite adicionar headers, footers e customizações sem esforço.

---

# 🏗️ Arquitetura Geral

## Visão Geral
A arquitetura da lib é baseada em separação de responsabilidades e utilização intensiva de **componentes autônomos** + **serviços de gerenciamento de estado**.

Fluxo principal:

```
[ App (Cliente) ]
       ↓
[ <app-stepper> Componente ]
       ↓
[ StepperService (Gerencia estado e lógica) ]
       ↓
[ Steps dinâmicos carregados via ViewContainerRef ]
```
## Componentes principais:
- **StepperComponent**: Componente pai que gerencia a renderização e o fluxo.
- **StepperService**: Serviço singleton que controla estado, navegação e validações.
- **StepperHeaderComponent**: Cabeçalho opcional mostrando o progresso.
- **StepperFooterComponent**: Rodapé opcional com botões de navegação.

## Diagrama
![BasicArchtypeStepper](https://github.com/user-attachments/assets/2a93bc3f-535a-4140-98f6-9ff120f5f1ca)
