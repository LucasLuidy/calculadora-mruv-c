# Calculadora de MRUV em C

Programa de console em **C** para calcular velocidade inicial, velocidade final, aceleração ou tempo no Movimento Retilíneo Uniformemente Variado (MRUV). Você escolhe a grandeza no menu, informa os outros três valores e recebe o resultado.

### Sobre a atividade

Esta atividade foi desenvolvidoa em **2023** para a disciplina de **Algoritmos e Estruturas de Dados I**, no **IFNMG Campus Salinas**. O programa aplica fórmulas do MRUV em uma calculadora com menu de opções, usando `switch` para selecionar o cálculo e `while` para permitir novas operações até o usuário escolher sair.

### Como funciona

O programa usa a relação `vf = vi + a × t` e reorganiza a fórmula de acordo com a opção escolhida.

| Opção | Grandeza calculada | Fórmula |
| --- | --- | --- |
| 1 | Velocidade inicial | `vi = vf - a × t` |
| 2 | Velocidade final | `vf = vi + a × t` |
| 3 | Aceleração | `a = (vf - vi) / t` |
| 4 | Tempo | `t = (vf - vi) / a` |
| 5 | Sair | Encerra o programa |

As velocidades são informadas em **km/h**, a aceleração em **km/h²** e o tempo em **horas**. Use essas unidades em todas as entradas e ponto para separar as casas decimais.

### Como compilar e executar

Com o **GCC** instalado, execute os comandos abaixo no terminal do Linux.

```bash
git clone https://github.com/LucasLuidy/calculadora-mruv-c.git
cd calculadora-mruv-c
gcc main.c -o calculadora
./calculadora
```

### Exemplo de uso

Para calcular a velocidade final, escolha a opção `2` e informe os valores abaixo.

| Dado | Valor |
| --- | --- |
| Velocidade inicial | 20 km/h |
| Aceleração | 10 km/h² |
| Tempo | 2 h |

Para esses valores, a saída é:

```text
Velocidade final de 40 Km/h
```

Após cada cálculo, o menu é exibido novamente. Escolha a opção `5` para encerrar.

### O que foi praticado

- Menu de opções com `switch` e `case`.
- Repetição com `while` e uso de `true` da biblioteca `<stdbool.h>`.
- Leitura de dados com `scanf()` e `getchar()`.
- Exibição de resultados com `printf()`.
- Manipulação de variáveis `float` e aplicação de fórmulas matemáticas.

### Limitações da versão atual

O programa ainda precisa validar as entradas numéricas e tratar divisões por zero. Para calcular a aceleração, o tempo precisa ser diferente de zero. Para calcular o tempo, a aceleração precisa ser diferente de zero.

Entradas com letras nos campos numéricos ou vários caracteres no menu também podem interferir nas leituras seguintes.

[![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)](https://github.com/LucasLuidy?tab=repositories&language=c)
