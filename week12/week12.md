# Semana 12 — Para além do disco: análise forense e resposta a incidentes

Na [semana 11](../week11/week11.md), investigaram o caso M57-Jean a partir
de uma imagem de disco. Esta semana vão trabalhar com artefactos de uma aplicação
Android, registos de eventos do Windows, memória volátil, tráfego de rede e
artefactos de malware.

Os cinco desafios do CyLab permitem experimentar técnicas específicas. No
exercício final, Lockdown, vão relacionar diferentes fontes de evidência para
reconstruir um incidente e propor medidas de resposta.

- **Organização:** equipas de dois alunos.
- **Trabalho previsto:** cerca de 6–7 horas por aluno ao longo da semana,
  incluindo as três horas de laboratório. É uma estimativa de esforço, não um
  limite de tempo nem um horário obrigatório.
- **Ritmo:** autónomo; aproveitem a aula para começar, discutir descobertas e
  esclarecer dificuldades, continuando o trabalho durante a semana.
- **Entrega:** um repositório por equipa, com um único relatório técnico em
  `week12/README.md` e evidência de suporte. Ambos os alunos devem contribuir.
- **Prazo de entrega:** sábado, **12 de dezembro de 2026, às 23:59 AoE**
  (*Anywhere on Earth*, UTC−12).
- **Canal de entrega:** sigam as indicações habituais da unidade curricular
  ou as que forem anunciadas pela equipa docente.

O objectivo é explicar como chegaram às conclusões. Explorem ferramentas,
registem tentativas falhadas e justifiquem as vossas decisões; a obtenção de
uma *flag*, por si só, não demonstra a investigação.

## Objectivos de aprendizagem

1. Identificar e preservar diferentes formatos de evidência digital.
2. Inspeccionar uma aplicação empacotada e distinguir codificação de cifra.
3. Extrair eventos relevantes do Windows e construir uma cronologia.
4. Explicar o valor da memória volátil e os limites de uma análise apenas do disco.
5. Analisar capturas de rede e reconstruir comunicações ou dados transferidos.
6. Relacionar artefactos de rede, memória e malware para reconstruir uma intrusão.
7. Identificar indicadores de compromisso (IoCs), avaliar a confiança nas
   conclusões e propor medidas de resposta.
8. Documentar uma investigação reproduzível e fundamentada, usando Git.

## Acesso e preparação

Cada aluno deve usar a sua própria conta no
[CyLab Security Academy](https://learn.cylabacademy.org/). Depois de iniciarem
sessão, escolham **Classroom → Join with invite code** e introduzam o código
**`C5WBGIPIO`**. Acedam aos desafios pela turma atribuída para que o progresso
fique registado; as ligações directas abaixo servem de referência.

Para o exercício final, criem ou utilizem uma conta gratuita no
[CyberDefenders](https://cyberdefenders.org/). Cada aluno usa a sua conta nas
plataformas; a investigação e o relatório são conjuntos. Não partilhem credenciais.

Utilizem uma VM de laboratório ou outro ambiente isolado aprovado. Descarreguem
a evidência directamente das plataformas, conservem os originais e trabalhem
sobre cópias. Registem o nome e o SHA-256 dos ficheiros fornecidos, distinguindo
o arquivo comprimido dos artefactos extraídos. Reservem espaço para as imagens
de memória descomprimidas.

### Ferramentas sugeridas

| Ferramenta | Utilização |
|---|---|
| `file`, `unzip`, `find`, `strings`, `grep`, `xxd`, `sha256sum` | Identificação, extracção, codificação e integridade de ficheiros |
| Visualizador de Eventos do Windows ou `python-evtx` | Análise de registos de eventos guardados |
| [Wireshark](https://www.wireshark.org/) / `tshark` | Análise de capturas de rede |
| [Volatility 3](https://github.com/volatilityfoundation/volatility3) | Análise estruturada de memória |
| Python 3 ou [CyberChef](https://gchq.github.io/CyberChef/) | Reconstrução e descodificação de dados |
| [MemProcFS](https://github.com/ufrisk/MemProcFS) | Alternativa opcional para análise de memória |
| [VirusTotal](https://www.virustotal.com/) | Consulta de informação sobre ameaças pelo hash |
| [MITRE ATT&CK](https://attack.mitre.org/) | Mapeamento opcional de técnicas sustentadas pela evidência |
| Git | Colaboração e documentação com controlo de versões |

Podem usar ferramentas equivalentes; não é necessário utilizar todas. Para
artefactos sensíveis, usem ferramentas de descodificação locais. Não executem
malware, não contactem infra-estruturas suspeitas e não enviem amostras ou
evidência original para serviços de análise online. Nas consultas sobre malware,
pesquisem apenas pelo hash. Se não existir informação, registem essa limitação
e peçam orientação à equipa docente.

## Parte I — CyLab Security Academy

Os cinco desafios são de tentativa obrigatória. A ordem é recomendada, não
obrigatória. A dificuldade é uma estimativa da equipa docente.

| # | Desafio | Evidência | Competência principal | Dificuldade sugerida |
|---|---|---|---|---|
| 1 | [Mob psycho](https://learn.cylabacademy.org/library/420) (2024) | APK Android | Análise de artefactos de aplicações | Acessível |
| 2 | [Event-Viewing](https://learn.cylabacademy.org/library/456) (2025) | EVTX Windows | Interpretação de eventos e cronologia | Moderada |
| 3 | [Bitlocker-2](https://learn.cylabacademy.org/library/454) (2025) | Memória e armazenamento cifrado | Evidência volátil | Acessível–moderada |
| 4 | [Wireshark twoo twooo two twoo...](https://learn.cylabacademy.org/library/110) (2021) | PCAPNG | Análise de rede e exfiltração | Moderada |
| 5 | [Rogue Tower](https://learn.cylabacademy.org/library/533) (2026) | PCAP | Análise avançada e reconstrução de tráfego | Exigente |

### 1. Mob psycho — Artefactos de uma aplicação Android

Inspeccionem o pacote fornecido sem instalar nem executar a aplicação.
Identifiquem os artefactos relevantes e recuperem a informação pedida.

No relatório, expliquem a estrutura do pacote, o caminho interno do artefacto
que vos levou ao resultado e a forma como interpretaram ou transformaram o seu
conteúdo. Discutam as implicações de guardar informação sensível numa aplicação
e distingam codificação de cifra. Trata-se de inspecção estática de um APK,
não da aquisição forense completa de um dispositivo móvel.

### 2. Event-Viewing — Registos de eventos do Windows

Investiguem o registo fornecido para compreender a actividade suspeita e
recuperar a informação pedida.

Identifiquem os IDs dos eventos, fornecedores (*providers*), datas, horas e
campos relevantes. Expliquem o que os registos revelam sobre instalação de
software, alterações ao registo do Windows e encerramento do sistema.
Construam uma pequena cronologia, indicando o fuso horário. Distingam o que
podem concluir do que permanece incerto e identifiquem a evidência adicional
que ajudaria a confirmar um compromisso.

### 3. Bitlocker-2 — Memória volátil e armazenamento cifrado

Investiguem a evidência de um sistema com armazenamento cifrado e uma imagem
de memória. Identifiquem informação relevante e expliquem por que pode estar
disponível numa fonte e não noutra.

Registem ferramentas e comandos, comparem o valor forense do disco e da RAM e
expliquem o que se pode perder ao desligar um sistema. Discutam a ordem de
aquisição e os compromissos envolvidos, incluindo alterações à evidência viva.
Encontrar texto legível não demonstra, por si só, recuperação de uma chave ou
quebra do algoritmo de cifra. Uma pesquisa simples na memória, bem explicada,
é suficiente; a análise estruturada de memória surge no exercício final.

### 4. Wireshark twoo twooo two twoo... — Análise de rede

Analisem a captura, isolem a comunicação relevante e recuperem a informação
pedida. Tenham atenção a artefactos enganadores.

Expliquem como identificaram os sistemas e protocolos suspeitos, que filtros
ou comandos de extracção usaram, como reconstruíram os dados e por que
rejeitaram outros resultados aparentes. Indiquem números de tramas ou
identificadores de fluxos e proponham formas de detectar actividade semelhante.

### 5. Rogue Tower — Análise avançada de rede

Investiguem a captura de um cenário simulado de infra-estrutura celular
ilegítima. Identifiquem comunicações relevantes, relacionem artefactos e
recuperem a informação pedida. O cenário usa protocolos de rede convencionais;
não é uma captura real da camada rádio celular.

Documentem os extremos das comunicações, mensagens e identificadores, a
evidência que os relaciona, as transformações dos dados e a validação do
resultado. Citem números de tramas e preservem a ordem dos dados extraídos.
Discutam medidas defensivas e os limites da simulação. Prevê-se que este seja
o desafio CyLab mais exigente da semana.

### O que registar em cada desafio

- Objectivo e fonte da evidência: nome do ficheiro e SHA-256, podendo usar um
  manifesto comum.
- Método de investigação: ferramentas, comandos, filtros e raciocínio.
- Resultados sustentados por capturas de ecrã sanitizadas, pequenos excertos
  ou referências a pacotes/eventos.
- Estado de conclusão e *flag* ocultada ou captura de aceitação com os valores
  sensíveis ocultados. Submetam a *flag* completa apenas na plataforma.
- Respostas às questões acima, limitações e aprendizagens.

Prefiram uma explicação curta e clara a uma colecção de imagens sem contexto.
Se não concluírem um desafio, documentem o progresso, as tentativas e o bloqueio.

## Parte II — CyberDefenders: Lockdown

É obrigatória a tentativa do [Lockdown](https://cyberdefenders.org/blueteam-ctf-challenges/lockdown/).
Esta actividade foi planeada para acesso gratuito; a plataforma apresenta-o
como Easy, com uma estimativa de uma hora. Reservem esforço adicional para investigar
e documentar. **Não é necessária qualquer compra para esta actividade.** Se o
acesso exigir pagamento, contactem a equipa docente antes de avançar.

### Cenário e investigação

Actuem como uma equipa de resposta a incidentes que investiga actividade
suspeita num servidor exposto. Analisem a captura de rede, a imagem de memória
Windows e o executável recuperado fornecidos pelo desafio. Tentem responder
às perguntas da plataforma e construam uma explicação fundamentada da intrusão.

| Área | Questões a desenvolver no relatório |
|---|---|
| Rede | Que sistemas e serviços são relevantes? Que actividade suspeita ocorreu? Que evidência sustenta a sequência dos eventos de rede? |
| Memória | Que contexto do sistema, processos, linhas de comando ou ligações são relevantes? Conseguem relacioná-los com as observações de rede? |
| Artefactos de malware | O que indica a inspecção estática segura ou a pesquisa pelo hash? Que conclusões são observações directas e quais vêm de informação externa? |
| Reconstrução | O que aconteceu, em que ordem e com que suporte? Que factos estão confirmados e quais são inferências? |
| Resposta | O que conter primeiro? Como preservar a evidência? Que acções de erradicação, recuperação e monitorização se justificam? |

O relatório deve relacionar os resultados numa investigação coerente, com
cronologia, tabela de IoCs e recomendações de resposta por prioridade. Não
substituam a análise por uma lista de perguntas e respostas da plataforma.
Podem acrescentar técnicas MITRE ATT&CK quando sustentadas pela evidência.

### Correlação, cronologia e indicadores

Expliquem pelo menos uma ligação relevante entre a captura de rede e a
evidência do sistema/memória, ou demonstrem por que os dados disponíveis não
permitem estabelecê-la. Identifiquem separadamente indicadores observados e
indicadores obtidos de informação externa sobre ameaças. Não inventem datas,
relações entre processos ou acções do atacante.

| Data/hora (UTC ou fuso indicado) | Evento | Fonte e localização | Confiança / notas |
|---|---|---|---|
| … | … | … | … |

Se não houver uma data absoluta, usem `desconhecida` ou uma sequência relativa.
Expliquem conversões de fuso e diferenças entre relógios.

| Tipo | Indicador (neutralizado quando aplicável) | Fonte / localização | Contexto e confiança |
|---|---|---|---|
| IP / domínio / hash / caminho | … | … | … |

Neutralizem domínios e URLs suspeitos (*defanging*) e não os visitem.

## Parte III — Repositório e relatório técnico

Entreguem um único URL de repositório por equipa pelo canal indicado na unidade
curricular. Utilizem o repositório habitual da equipa se já existir; caso
contrário, criem um repositório privado e concedam acesso à equipa docente.
Mantenham as submissões privadas durante a avaliação. O repositório público
da unidade curricular contém os enunciados; os vossos relatórios e resoluções
ficam no repositório da equipa.

Uma publicação posterior depende das regras das plataformas e da autorização
docente. Submetam *flags* e respostas completas nas plataformas. Ocultem
*flags*, credenciais, dados pessoais e outros valores sensíveis nas imagens e
no relatório. Os indicadores necessários à avaliação podem constar do relatório
privado, com domínios e URLs maliciosos neutralizados.

Estrutura sugerida no repositório da equipa:

```text
week12/
├── README.md
├── evidence/
│   ├── hashes.txt
│   └── screenshots/
│       ├── mob-psycho/
│       ├── event-viewing/
│       ├── bitlocker-2/
│       ├── wireshark/
│       ├── rogue-tower/
│       └── lockdown/
├── scripts/             # opcional: scripts seguros usados na análise
└── findings/            # opcional: timeline.csv, iocs.csv
```

Podem começar pelo [modelo de relatório](MODELO_RELATORIO.md), copiando-o para
`week12/README.md` no vosso repositório. O modelo inclui as secções recomendadas:
autores, objectivos, ambiente e integridade, cinco desafios CyLab, Lockdown,
limitações, contributos individuais e referências/assistência utilizada.
A cronologia e os IoCs podem ficar no README ou em CSV ligado a partir dele.
São obrigatórios o relatório e evidência de suporte suficiente, não uma pasta
ou ficheiro separado para cada elemento.

Documentem à medida que investigam. Usem ligações relativas para imagens,
blocos de código com linguagem e legendas informativas. Ambos devem contribuir
para a investigação e o histórico Git, explicando brevemente os seus papéis.
O número de commits, isoladamente, não demonstra autoria ou divisão do trabalho.

**Não coloquem no Git PCAPs originais, imagens de memória ou disco, APKs,
malware, payloads maliciosos extraídos, arquivos originais dos desafios,
credenciais ou segredos.** Conservem-nos fora do repositório, usem `.gitignore`
e revejam os ficheiros preparados para commit. Apagar depois um ficheiro não o
remove do histórico. Incluam apenas imagens sanitizadas, resultados textuais,
hashes e scripts de análise seguros.

## Grelha de avaliação da actividade

Esta grelha avalia o trabalho desta semana. O enquadramento da avaliação da
unidade curricular mantém-se no [README geral](../README.md).

| Componente | Critério | Peso |
|---|---|---:|
| **CyLab Academy** | **Resultados técnicos e raciocínio específico** | **40%** |
| Mob psycho | Identificação e interpretação dos artefactos da aplicação. | 5% |
| Event-Viewing | Eventos relevantes, interpretação e cronologia. | 8% |
| Bitlocker-2 | Recuperação de evidência volátil e discussão da cifra/aquisição. | 8% |
| Wireshark twoo twooo two twoo... | Selecção de tráfego, reconstrução e rejeição de pistas enganadoras. | 9% |
| Rogue Tower | Análise avançada, correlação e reconstrução. | 10% |
| **CyberDefenders — Lockdown** | **Investigação com várias fontes e resposta** | **35%** |
| Análise de rede | Interpretação correcta da actividade relevante. | 8% |
| Análise de memória | Identificação e interpretação de artefactos voláteis. | 8% |
| Artefactos de malware | Caracterização segura e interpretação da informação externa. | 5% |
| Reconstrução do incidente | Correlação, cronologia e IoCs. | 9% |
| Resposta ao incidente | Medidas adequadas e priorizadas de contenção, erradicação e recuperação. | 5% |
| **Documentação técnica** | **Qualidade e reprodutibilidade do conjunto** | **20%** |
| Método e reprodutibilidade | Passos, comandos, filtros e versões claros. | 8% |
| Evidência de suporte | Evidência rastreável, relevante e interpretada; registos de integridade. | 5% |
| Qualidade do relatório | Clareza, rigor técnico e organização do repositório. | 4% |
| Reflexão crítica | Limitações, tentativas falhadas, alternativas e aprendizagens. | 3% |
| **Colaboração** | **Contributo significativo de ambos os alunos** | **5%** |
| **Total** | | **100%** |

As linhas de subtotal não acrescentam pontos.

| Nível | Fracção da pontuação do critério | Descrição |
|---|---:|---|
| Excelente | 90–100% | Resultados completos, correctos e bem sustentados; raciocínio claro. |
| Bom | 75–89% | Trabalho globalmente correcto e justificado, com pequenas omissões. |
| Suficiente | 50–74% | Progresso e compreensão relevantes, mas incompletos ou parcialmente sustentados. |
| Insuficiente | 1–49% | Progresso limitado, erros substanciais ou suporte fraco. |
| Não demonstrado | 0% | Sem tentativa ou evidência significativa. |

As *flags* não chegam para obter a pontuação máxima. Investigações parciais
bem documentadas podem ser valorizadas. Identifiquem a documentação, resoluções
ou assistência de IA que consultaram, respeitando as regras do curso e das
plataformas. Tentem primeiro por vossa iniciativa, verifiquem os resultados
assistidos e sejam capazes de os explicar.

Como nas semanas anteriores, a equipa interpreta as pistas e escreve o
`README.md`. Registem em que a IA ajudou e como verificaram a sua contribuição;
não deleguem a resolução completa ou a escrita do relatório.

## Antes de entregar

- [ ] Ambos os autores identificados e acesso da equipa docente concedido.
- [ ] Cinco desafios CyLab e Lockdown tentados, com estado de conclusão registado.
- [ ] Hashes, versões, comandos e filtros documentados.
- [ ] Evidência sanitizada ligada e explicada.
- [ ] Cronologia, IoCs, correlação e recomendações de resposta no Lockdown.
- [ ] Limitações, contributos individuais e assistência externa identificados.
- [ ] Sem evidência original, malware, segredos ou flags completas no Git/histórico.
- [ ] README verificado e URL do repositório entregue pelo canal indicado.
