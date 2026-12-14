# Semana 13 — Engenharia reversa e fecho do relatório final

Esta é a última semana de atividades, e a prioridade é o **relatório individual**.
Há um conjunto curto de desafios de engenharia reversa no CyLab, pensado para ocupar
apenas uma parte da aula. O resto da aula e da semana é para começarem a fechar o
relatório: nesta fase, espera-se que estejam a concluí-lo, e não a iniciá-lo.

- **Organização:** os desafios são resolvidos em equipa, nas equipas habituais. Cada
  aluno utiliza a sua própria conta na plataforma, para que o progresso individual
  fique registado.
- **Trabalho previsto:** entre uma hora e uma hora e meia para os desafios. O tempo
  restante é para o relatório.
- **Entrega dos desafios:** as *flags* são submetidas na plataforma. Não é pedido um
  write-up por desafio; se quiserem, deixem uma nota curta em `week13/README.md`, no
  repositório da equipa.

## Parte 1 — Desafios no CyLab

Nas semanas 8 e 10, a exploração de binários foi sempre feita com acesso ao
respetivo código-fonte. Esta semana o objetivo é diferente: compreender o
funcionamento de um programa sem dispor de qualquer descrição ou documentação.

Os desafios estão no [CyLab Security Academy](https://learn.cylabacademy.org/). Depois
de iniciarem sessão, escolham **Classroom → Join with invite code** e introduzam o
código **`C13nLXzDB`**. Acedam aos desafios pela turma, para que o progresso fique
registado, e façam-nos pela ordem indicada: vão do mais legível para o menos legível.

| | Desafio | O que vos é dado | O que têm de fazer |
|---|---|---|---|
| R1 | keygenme-py | um script Python | Ler a função que valida uma chave de licença e calcular a chave válida. |
| R2 | FactCheck | um binário Linux | Descobrir a informação que o programa monta em memória mas não mostra. |
| R3 | packer | um binário Linux | Perceber por que razão o binário parece ilegível, resolver esse problema e só depois analisá-lo. |

Quem acabar cedo e quiser continuar pode experimentar, no catálogo geral da
plataforma, **Classic Crackme 0x100** e **perplexed** (este bastante mais difícil).

### O que devem ficar a saber

1. Ler código desconhecido e reconstituir a verificação que ele faz.
2. Usar um descompilador para navegar num binário: encontrar o `main`, seguir
   comparações e identificar constantes.
3. Distinguir análise estática de análise dinâmica, e saber quando compensa cada uma.
4. Reconhecer um binário empacotado e saber o que fazer antes de o analisar.

### Indicações práticas

- Vão precisar do `gdb`, de um descompilador (o [Ghidra](https://ghidra-sre.org/) é
  gratuito) e do `upx`.
- Tal como na semana 12, corram os binários numa VM ou noutro ambiente isolado.
- Antes de recorrerem ao descompilador, utilizem `file` e `strings`: fornecem
  informação útil sobre o ficheiro em análise.
- O R2 admite mais de uma abordagem. Se o código descompilado for difícil de seguir,
  considerem o que o programa mantém em memória no final da execução.
- No R3, se o descompilador apresentar muito pouca informação, procurem primeiro
  perceber a razão.

## Parte 2 — Fechar o relatório individual

O relatório final vale 30% da nota (6 valores) e é objeto de uma defesa individual.
Com o semestre a terminar, esta semana deve ser dedicada a levar o relatório até uma
versão quase final. Utilizem o tempo de aula para esse efeito, logo que concluam os
desafios.

As regras completas estão no [README da unidade curricular](../README.md); em resumo:

- é **individual**, mesmo quando o trabalho foi feito em equipa;
- tem um **máximo recomendado de 7500 palavras**, cerca de 500 por semana de atividade, sem
  obrigação de dar o mesmo espaço a todas;
- deve ser uma **síntese crítica**, e não uma compilação dos `README.md` técnicos:
  para cada atividade, o contexto, o problema, a abordagem, os conceitos principais,
  as dificuldades e o que aprenderam;
- não precisa de reproduzir comandos, *payloads* ou código, exceto quando forem
  necessários para justificar uma decisão.

- **Prazo do relatório:** _a anunciar_.
- **Defesa:** em horário a agendar no final do semestre.
