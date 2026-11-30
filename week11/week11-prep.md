# Preparação para a sessão da semana 11

Antes da aula, confirmem que conseguem abrir a imagem do disco de Jean e
extrair um ficheiro no computador que a equipa vai usar.

## Descarregar a imagem de disco

A imagem está dividida em dois ficheiros no formato EWF (EnCase). Guardem
ambos na mesma pasta, com os nomes originais.

| Ficheiro | Tamanho em bytes |
|---|---|
| `nps-2008-jean.E01` | 1 572 860 321 |
| `nps-2008-jean.E02` | 1 466 890 611 |

Os dois ficheiros ocupam cerca de **3,04 GB (2,83 GiB)**. Reservem espaço
adicional para a base de dados da ferramenta, índices e ficheiros extraídos.

- [Primeiro segmento, E01](https://downloads.digitalcorpora.org/corpora/drives/nps-2008-m57-jean/nps-2008-jean.E01)
- [Segundo segmento, E02](https://downloads.digitalcorpora.org/corpora/drives/nps-2008-m57-jean/nps-2008-jean.E02)

Escolham uma pasta fora do repositório Git. Em Linux ou macOS, podem
descarregar os ficheiros com estes comandos em Bash.

```bash
mkdir -p ~/labcs2-evidence/m57-jean
cd ~/labcs2-evidence/m57-jean
curl --fail --location --continue-at - --output nps-2008-jean.E01 \
  https://downloads.digitalcorpora.org/corpora/drives/nps-2008-m57-jean/nps-2008-jean.E01
curl --fail --location --continue-at - --output nps-2008-jean.E02 \
  https://downloads.digitalcorpora.org/corpora/drives/nps-2008-m57-jean/nps-2008-jean.E02
```

Em Windows, podem descarregar os dois segmentos pelo navegador para uma pasta
local acessível ao Autopsy.

## Preparar a ferramenta

O **Autopsy** é uma opção para a sessão. Suporta imagens EnCase segmentadas e
permite navegar nos ficheiros, pesquisar e exportar artefactos. A instalação
depende do sistema operativo.

- Em **Windows**, utilizem o instalador de 64 bits.
- Em **Linux e macOS**, sigam as instruções oficiais para o pacote ZIP e as
  dependências necessárias.

A documentação do Autopsy recomenda 16 GB de RAM. Se a instalação falhar ou o
computador tiver pouca memória, experimentem abrir a imagem noutro computador
da equipa. Se a dificuldade persistir, avisem a equipa docente.

- [Downloads e instruções de instalação do Autopsy](https://www.autopsy.com/download/)
- [Requisitos de instalação](https://sleuthkit.org/autopsy/docs/user-docs/4.21.0/installation_page.html)

Podem usar outra ferramenta que permita ler a imagem segmentada, extrair
ficheiros e consultar documentos e mensagens. Se precisarem de extrair
mensagens de uma caixa de correio do Outlook em formato PST, podem usar
`readpst`.

## Abrir a imagem no Autopsy

1. Confirmem que os dois ficheiros estão na mesma pasta e que o tamanho de cada
   um corresponde ao indicado na tabela.
2. Criem um caso no Autopsy. Para guardar os resultados, escolham uma pasta
   fora do repositório Git e separada da pasta onde guardaram a imagem.
3. Adicionem uma fonte do tipo **Disk Image or VM File** e seleccionem
   `nps-2008-jean.E01`. A ferramenta procura automaticamente o segundo
   segmento na mesma pasta.
4. Anotem o fuso horário que escolheram e verifiquem como o Autopsy apresenta
   as datas e horas. Vão precisar dessa informação para construir a cronologia.
5. Comecem por explorar os ficheiros. Escolham os módulos de processamento em
   função das necessidades da investigação e do tempo disponível.
6. Confirmem que conseguem consultar o perfil de Jean e extrair um ficheiro.
   A indexação pode continuar em segundo plano depois da abertura inicial.

- [Adicionar uma imagem de disco no Autopsy](https://sleuthkit.org/autopsy/docs/user-docs/4.22.0/ds_page.html)

## Preservar a imagem original

Nas notas de trabalho, indiquem de onde descarregaram os segmentos e em que
data. Na pasta onde os guardaram, calculem e registem o hash SHA-256 de cada um.

**Linux**

```bash
sha256sum nps-2008-jean.E01 nps-2008-jean.E02
```

**macOS**

```bash
shasum -a 256 nps-2008-jean.E01 nps-2008-jean.E02
```

**Windows (PowerShell)**

```powershell
Get-FileHash .\nps-2008-jean.E01 -Algorithm SHA256
Get-FileHash .\nps-2008-jean.E02 -Algorithm SHA256
```

Se voltarem a calcular os hashes mais tarde, podem compará-los com os que
registaram para detectar alterações. Para confirmar que os ficheiros coincidem
com os originais, a comparação exige hashes de referência do Digital Corpora.
A tabela de tamanhos permite apenas identificar diferenças no número de bytes.

Conservem os segmentos originais e guardem os ficheiros extraídos noutra
pasta. Anotem o caminho de cada ficheiro na imagem e os passos da extracção.

## Antes da aula

Leiam os depoimentos de Jean e Alison na apresentação original e consultem as
questões de investigação no guião da sessão.

- [Apresentação M57-Jean](https://downloads.digitalcorpora.org/corpora/drives/nps-2008-m57-jean/M57-Jean.pdf)
- [Guião da semana 11](week11.md)
