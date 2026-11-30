# Semana 11 — Investigação forense com M57-Jean

Na semana 7, analisaram o registo de acessos de um servidor. Nesta sessão, vão
investigar uma fuga de informação a partir de uma imagem do disco de Jean, a
responsável financeira da M57.biz. Como terá uma folha de cálculo confidencial
saído do seu computador? Para justificar a vossa resposta, indiquem onde
encontraram cada pista e expliquem o que ela vos permite concluir.

Podem consultar a [descrição original do caso M57-Jean](https://digitalcorpora.org/corpora/scenarios/m57-jean/).

## Preparação

Antes da aula, descarreguem a imagem de disco e confirmem que a conseguem
abrir no computador que a equipa vai usar. Encontram as instruções no
[guia de preparação](week11-prep.md).

## O caso

A M57.biz prepara-se para uma nova ronda de financiamento quando surge, no
fórum de uma empresa concorrente, uma folha de cálculo com os salários dos seus
colaboradores. Segundo o enunciado, o documento veio do computador de Jean.

Jean diz que Alison, presidente da empresa, lhe pediu que preparasse e enviasse
a folha de cálculo. Diz também que desconhece como o documento chegou ao fórum
e suspeita que alguém tenha entrado no seu computador. Alison, por sua vez,
nega ter pedido ou recebido o documento.

Podem consultar os dois depoimentos na [apresentação do caso](https://downloads.digitalcorpora.org/corpora/drives/nps-2008-m57-jean/M57-Jean.pdf).

## Plano

| Horário | Actividade |
|---|---|
| 14:00–14:20 | Apresentação do caso, hipóteses iniciais e preservação dos dados originais |
| 14:20–14:40 | Abertura da imagem e primeira exploração do disco |
| 14:40–16:10 | Investigação em equipa e registo dos artefactos relevantes |
| 16:10–16:30 | Organização da cronologia e preparação das conclusões |
| 16:30–16:50 | Discussão dos resultados, dificuldades e limites da análise |

## Questões de investigação

1. Onde encontraram a folha de cálculo? O que vos permitiu reconhecê-la?
2. Que datas de criação e de modificação encontraram? O que representa cada
   uma e a que fuso horário se refere?
3. Como saiu o ficheiro do computador de Jean? Se encontraram outra cópia,
   como verificaram que o conteúdo era o mesmo?
4. Que mensagens ajudam a explicar o sucedido? Que endereços constam dessas
   mensagens e o que vos permitem concluir sobre a identidade de quem as enviou?
5. O que conseguiram apurar sobre a actuação de Jean? Que indícios há do
   envolvimento de outras pessoas? Que dúvidas subsistem?
6. Até onde conseguem seguir o percurso do documento? Que dados vos faltam
   para explicar como chegou ao fórum?

## Método de trabalho

- Anotem as vossas hipóteses iniciais. À medida que descobrirem novas pistas,
  registem quais reforçam essas hipóteses e quais vos levam a reconsiderá-las.
- Explorem os documentos e as comunicações no perfil de Jean. O nome e a
  extensão da folha de cálculo indicados nos diapositivos originais são
  imprecisos. Procurem ficheiros `.xls` e `.xlsx` e examinem o seu conteúdo.
- Para cada pista, anotem o caminho do ficheiro na imagem, a ferramenta que
  usaram e os passos que seguiram. Outra equipa deverá conseguir repetir a análise.
- Construam uma cronologia. Conservem as datas e horas tal como aparecem na
  fonte e indiquem ao lado a hora em UTC. Se o fuso horário for incerto,
  expliquem como isso afecta a sequência dos acontecimentos.
- Ao comparar dois ficheiros, calculem o hash de cada um com o mesmo algoritmo.
  Registem o algoritmo e os dois valores obtidos.
- Ao atribuir uma acção a alguém, indiquem o que observaram e como chegaram a
  essa conclusão. Se precisarem de dados de terceiros para esclarecer uma
  dúvida, identifiquem os dados que pediriam e porquê.

## Para aprofundar

Escolham uma pista que ponha à prova a vossa explicação. Podem explorar
conversas guardadas, ligações de dispositivos USB, entradas do registo do
Windows, instalações de aplicações ou ficheiros apagados. O acontecimento
encaixa na cronologia? Que outro registo poderia confirmar a ligação ao caso?

## Registo no repositório da equipa

Na pasta `week11/m57-jean/` do repositório da equipa, escrevam um `README.md`
que permita a um colega seguir a investigação. Incluam os seguintes elementos.

- Os nomes dos autores e o contributo de cada um.
- As ferramentas que usaram, as pistas que seguiram e as tentativas que vos
  levaram a mudar de rumo.
- A cronologia e as respostas às questões de investigação, com os caminhos dos
  ficheiros que as sustentam. Indiquem que dúvidas ficaram por esclarecer.
- O que aprenderam e que medidas poderiam ajudar a prevenir ou detectar um
  incidente semelhante.

Juntem os scripts que escreveram e os excertos de registos necessários para
acompanhar a explicação. Guardem a imagem de disco e os ficheiros de trabalho
volumosos fora do repositório.

## Pesquisa e utilização de IA

Durante a investigação, consultem a documentação das ferramentas e dos
formatos. Deixem a leitura de resoluções para depois da discussão em aula.

Como nas semanas anteriores, cabe à equipa interpretar as pistas e escrever o
`README.md`. Se usarem IA, por exemplo para compreender um formato ou tratar
dados, registem no `README.md` em que vos ajudou e como verificaram o resultado.
