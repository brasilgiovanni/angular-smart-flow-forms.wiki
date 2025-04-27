# 💡 O que é a lib Stepper?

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
![BasicArchtypeStepperDarkMode](https://github.com/user-attachments/assets/feae8705-0a2a-49ec-bbfd-fec7cd8be1ab)

# 🧩 StepperComponent - Visão Detalhada

## Inputs disponíveis

| Input          | Tipo                        | Descrição |
|----------------|------------------------------|-----------|
| `stepsConfig`  | `StepperConfigModel[]`        | **Obrigatório.** Define a lista de etapas (steps) que o Stepper deve seguir. |

---

## Outputs disponíveis

| Output          | Tipo                         | Descrição |
|-----------------|-------------------------------|-----------|
| `completed`     | `EventEmitter<any>`           | Emitido quando o fluxo é completado. |
| `restarted`     | `EventEmitter<void>`          | Emitido quando o fluxo é reiniciado (restart). |
| `onExchangeStep`| `EventEmitter<StepExchangeModel>` | Emitido ao trocar de etapa (contém info do step anterior e atual). |

---

# 🧩 StepperConfigModel - Interface de Configuração

## Definição

```typescript
export interface StepperConfigModel {
  title: string;
  component: Type<any>;
  isValid: Signal<boolean>;
  outputs?: {
    [outputName: string]: (payload: any) => void;
  };
}
```
## Propriedades
 ```
| Propriedade | Tipo              | Descrição |
|-------------|-------------------|-----------|
| `title`     | `string`           | Título do step. Será exibido e utilizado para navegação. |
| `component` | `Type<any>`        | Componente que será renderizado dinamicamente. |
| `isValid`   | `Signal<boolean>`  | Indica se é possível avançar para o próximo step. |
| `outputs`   | `Record<string, (payload: any) => void>` | (Opcional) Mapeia outputs do componente criado para funções manipuladoras. |
 ```
# 🚀 Funções Úteis do StepperService
 ```
| Função           | Descrição |
|------------------|-----------|
| `next()`         | Avança para o próximo step, se o step atual for válido (`isValid === true`). |
| `previous()`     | Volta para o step anterior. |
| `goTo(index)`    | Vai diretamente para o step do índice informado (baseado em 1). |
| `goToTitle(title)` | Navega para o step cujo título corresponda ao fornecido (case insensitive). |
| `restart()`      | Reinicia o fluxo, voltando para o primeiro step. |
| `getCurrentComponent()` | Retorna o componente associado ao step atual. |
 ```

#📝 Observações
- O Stepper utiliza **Signals** para o gerenciamento reativo de estado.
- Não é necessário gerenciar manualmente `unsubscribe()`, pois o Angular Signals fazem o gerenciamento automático de reatividade.
- O sistema é altamente flexível, podendo renderizar qualquer tipo de componente como etapa (formulários, tabelas, etc).
- As etapas podem controlar a navegação chamando funções públicas do StepperService.
- A navegação entre etapas respeita a validação individual definida em `isValid`.
