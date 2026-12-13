# Genea

**Abra o editor: <https://lucasnogm.github.io/Genea/>**

Um editor de árvore genealógica para o navegador. Você cria pessoas, liga
parentes, guarda fotos e notas, e exporta a árvore como imagem ou como
página navegável. É um arquivo estático só, sem build e sem servidor.

## Rodar localmente (opcional)

Você não precisa disto se usa o link acima. Para rodar na sua máquina,
clone o repositório e abra o `index.html` no navegador. O arquivo funciona
sem servidor. Se preferir um servidor local:

```sh
git clone https://github.com/LucasNogM/Genea.git
cd Genea
python -m http.server 8000
```

Depois acesse <http://localhost:8000>.

## Recursos

- **Pessoas.** Nome, sexo, nascimento e falecimento (data completa ou só o
  ano), locais, residência, uma cor para o cartão e uma biografia.
- **Relações.** Pai, mãe, filho, filha, cônjuge, ex-cônjuge, namorado(a),
  noivo(a), enteado(a) e outro. A relação é lida nos dois sentidos: o mesmo
  vínculo mostra "Pai" de um lado e "Filho" do outro. Os tipos disponíveis
  mudam conforme o sexo da pessoa.
- **Fotos.** Cada pessoa tem várias fotos, cada uma com um ano. A foto de
  ano mais recente aparece no cartão. As fotos ficam dentro do arquivo
  salvo, então a árvore viaja completa.
- **Canvas livre.** Arraste as pessoas, dê zoom com a roda ou os botões e
  mova a tela arrastando o fundo. O botão Organizar refaz o layout, e o
  Ajustar enquadra a árvore inteira.
- **Notas do projeto.** Um campo para fontes e observações da árvore.
- **Busca.** Filtre a lista de pessoas pelo nome.
- **Salvar e abrir.** Salvar gera um arquivo `.genea.json` com pessoas,
  relações, notas e fotos. Abrir carrega esse arquivo de volta.
- **Exportar.** Imagem PNG da árvore, ou um HTML interativo com zoom, pan e
  detalhes da pessoa.

O projeto fica na memória da aba. Nada é enviado a servidor e nada é
gravado automático no navegador, então use Salvar (ou Ctrl+S) para guardar
o arquivo.

## Controles

| Ação | Como |
|---|---|
| Adicionar pessoa | Botão `+ Pessoa` |
| Selecionar | Ferramenta Selecionar, ou tecla `V` |
| Conectar duas pessoas | Ferramenta Conectar, ou tecla `C` |
| Editar pessoa | Clique no cartão e use o painel da direita |
| Arrastar pessoa | Arraste o cartão |
| Mover a tela | Arraste o fundo do canvas |
| Zoom | Roda do mouse, botões, ou `+` e `-` |
| Enquadrar a árvore | Botão Ajustar, ou tecla `F` |
| Organizar o layout | Botão Organizar |
| Apagar pessoa | Tecla `Delete` com a pessoa selecionada |
| Fechar janela | Tecla `Esc` |
| Salvar arquivo | Botão Salvar, ou `Ctrl+S` |

## Arquivos

| Arquivo | Papel |
|---|---|
| `index.html` | Página inteira: estrutura, estilo e código |
| `.gitmessage` | Modelo de mensagem de commit |

Não há gerenciador de pacotes nem etapa de build. O HTML, o CSS e o
JavaScript ficam todos no `index.html`.

## Publicação

O repositório é publicado com GitHub Pages da branch `main`, na raiz, em
<https://lucasnogm.github.io/Genea/>. Um push para `main` atualiza o site.
Por ser um site estático, qualquer outro host estático também serve.

## Notas

- As imagens exportadas usam as fontes Fraunces, DM Sans e DM Mono do
  Google Fonts. O arquivo salvo guarda as fotos como texto (data URL), então
  arquivos com muitas fotos ficam grandes.
- O tema é escuro e fixo.
- A interface está em português.
