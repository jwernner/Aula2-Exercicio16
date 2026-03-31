# Aula2-Exercicio16
Projeto Java (NetBeans) que implementa uma **calculadora simples** utilizando estrutura de decisão `switch`, operando sobre dois números informados pelo usuário.
## Objetivo
Praticar:
- leitura de dados com `JOptionPane`;
- uso de variáveis numéricas (`int` e `double`);
- tomada de decisão com `switch` para escolher a operação matemática.
## Funcionalidades
O programa:
1. Lê dois números reais (`numero1` e `numero2`).
2. Pergunta qual operação o usuário deseja realizar:
   - `1` - adição
   - `2` - subtração
   - `3` - multiplicação
   - `4` - divisão
3. Calcula o resultado da operação escolhida.
4. Exibe o resultado em uma janela de mensagem.
5. Se a opção digitada não for 1, 2, 3 ou 4, mostra que a opção é inválida.
## Tecnologias
- Java
- `javax.swing.JOptionPane`
## Requisitos
- JDK 8 ou superior (recomendado JDK 17+)
- NetBeans (opcional, mas recomendado para abrir o projeto)
## Como executar no NetBeans
1. Abrir o NetBeans.
2. Menu **File > Open Project**.
3. Selecionar a pasta `Aula2-Exercicio16`.
4. Executar o projeto (`F6` ou botão **Run Project**).
## Como compilar e executar no PowerShell
```powershell
cd "C:\Users\jwern\OneDrive\Documentos\NetBeansProjects\Aula2-Exercicio16"
javac -d build src\aula2\exercicio16\Aula2Exercicio16.java
java -cp build aula2.exercicio16.Aula2Exercicio16
```
## Estrutura do projeto
- Arquivo principal: `src/aula2/exercicio16/Aula2Exercicio16.java`
- Fluxo principal:
  - leitura dos dois números com `JOptionPane.showInputDialog`
  - leitura da opção de operação (1–4)
  - escolha da operação em um `switch (controle)`
  - exibição do resultado com `JOptionPane.showMessageDialog`
## Exemplo de uso
- Entrada:
  - Primeiro número: `10`
  - Segundo número: `5`
  - Operação: `3` (multiplicação)
- Saída:
  - `O resultado é: 50.0`
## Observações
- Não há validação específica para divisão por zero; se `numero2` for 0 na opção 4, ocorrerá divisão por zero de acordo com as regras de `double` em Java (Infinity ou NaN).
