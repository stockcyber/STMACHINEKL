<p align="center">
  <img src="MACHINESTLKN.png" alt="STMACHINEKL" width="520">
</p>

# STMACHINEKL

> **Status:** em desenvolvimento. O código ainda será publicado neste repositório.

Uma IA **local**, escrita em Python e **treinada do zero**, que roda no seu próprio computador, só na CPU, e aprende com o que você mandar ela ler: documentação da internet, seus códigos, textos e imagens. Ela tem uma página única, minimalista, com visual de vidro.

> **Leia antes:** isto é um projeto de estudo. Os modelos são pequenos e a IA **não é um chatbot como o ChatGPT**. Veja a seção [Limitações](#limitações).

## O que ela faz

- **Texto e código:** um GPT pequeno (~11 milhões de parâmetros, em nível de byte) que **continua** o texto ou o código que você começar.
- **Aprende da internet:** você cola o link de uma documentação e ela lê as páginas, respeitando o `robots.txt`.
- **Aprende com seus arquivos:** tudo que estiver na pasta `dados/` entra no treino.
- **Treino contínuo:** treina em segundo plano, salva sozinha e continua de onde parou.
- **Imagens:** um modelo de difusão pequeno (~2 milhões de parâmetros) que gera imagens de **32×32 px** a partir de uma legenda e **reimagina** uma imagem enviada por você. Aprende com a pasta `imagens/`.
- **Interface:** mensagens em caixas de vidro, código colorido (Python, JavaScript, HTML, CSS, SQL, JSON, Shell e família C), histórico de chats, painel de configurações e botão de copiar código.

## Requisitos

- Windows (desenvolvido e testado no Windows 10), Python **3.12**
- Funciona só com CPU. Desenvolvido em um Ryzen 7 5700X com 16 GB de RAM; a placa de vídeo não é usada
- Internet apenas para instalar e para ler sites

> Versões muito novas do Python (como a 3.15) podem não ter pacotes prontos para o PyTorch. Use a 3.12.

## Instalação

Em um terminal, dentro da pasta do projeto:

```bat
py -3.12 -m venv venv
venv\Scripts\activate
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt
python server.py
```

O navegador abre em `http://127.0.0.1:8000`. Quando o `venv` estiver ativo, o terminal mostra `(venv)` no início da linha.

## Como usar

1. Clique no **+** da barra (ou no contador no topo) para abrir o painel de aprendizado.
2. Clique em **Ler o básico**, ou cole o link de uma documentação e clique em **Ler**.
3. Clique em **Treinar** e deixe rodando. Acompanhe o **passo** e a **perda** no topo.
4. Escreva o começo de um texto ou código e envie: ela continua.

Sobre a **perda**: começa perto de 5,5 (chute aleatório) e cai com o treino. Abaixo de ~1,5 ela já imita bem a sintaxe. Com pouco material, a perda pode ficar muito baixa só porque ela **decorou** o texto.

**Seus próprios arquivos de texto/código:** coloque na pasta `dados/` (`.py .js .ts .html .css .c .cpp .java .cs .go .rs .sql .md .txt`, em UTF-8). Eles entram no treino sozinhos.

**Imagens:**
1. Coloque imagens em `imagens/` (`png jpg jpeg jfif jpe webp bmp gif tif tiff avif`). Subpastas funcionam. O lado menor precisa ter ao menos 16 px, e ela recorta um quadrado no centro.
2. A legenda vem de um `.txt` com o mesmo nome da imagem (`gato.png` + `gato.txt`) ou, se não houver, do nome do arquivo (`gato_laranja.png` vira "gato laranja"). Use sempre as mesmas palavras para as mesmas coisas.
3. São necessárias pelo menos 4 imagens utilizáveis; o ideal são dezenas ou milhares. Clique em **Treinar imagens** no painel.
4. Para gerar, ligue o **modo imagem** (ícone na barra), descreva e envie. Para editar, anexe uma imagem com o clipe e descreva como ela deve ficar.

Não treine o texto e as imagens ao mesmo tempo: os dois disputam a CPU.

## Configurações

Pelo ícone de controles, no topo, você ajusta: criatividade e tamanho das respostas, núcleos da CPU, lote de treino, treino automático ao abrir, parâmetros de geração de imagens, salvar cópias do cérebro, recomeçar do zero e apagar todos os chats. Elas ficam em `config.json`.

O tamanho dos modelos muda só por variáveis de ambiente, e exige apagar o `.pt` correspondente:

| Variável | Padrão | O que controla |
|---|---|---|
| `D`, `L`, `T` | 384, 6, 256 | Largura, camadas e contexto (em bytes) do modelo de texto |
| `IMG` | 32 | Lado das imagens geradas (64 é ~4x mais lento) |
| `IMGC` | 64 | Largura da rede de imagens |
| `THREADS`, `BATCH`, `LR` | 8, 16, 3e-4 | Núcleos, lote e taxa de aprendizado iniciais |

## Estrutura

```
server.py        servidor (FastAPI), modelo de texto, crawler, treino, histórico e configurações
imagem.py        modelo de imagens (difusão), treino, geração e edição
static/
  index.html     a página (HTML, CSS e JavaScript em um arquivo só)
```

Arquivos criados ao rodar (não vão para o Git): `modelo.pt` e `imagem.pt` (os cérebros), `memoria.db` (o que ela leu, seus chats e imagens aprendidas), `config.json`, `dados/` e `imagens/`.

**Para não perder treino:** pause antes de editar o `server.py`, feche o servidor com **Ctrl+C** (isso salva) e faça uma cópia do `modelo.pt`.

## Limitações

- **Não é um chatbot.** O modelo de texto só continua o que você escreve. Para responder perguntas, ele precisaria treinar com milhares de exemplos no formato pergunta/resposta, e mesmo assim as respostas seriam curtas e limitadas. Esse modo ainda não existe.
- **Modelos pequenos, treino lento.** Do zero e só na CPU, ficar coerente leva horas ou dias e muito material.
- **Imagens em 32×32.** A edição não entende ordens como "tire o fundo": o texto só descreve como a imagem final deve ficar.
- **Só texto e imagem pequena.** Ela não entende o conteúdo de imagens enviadas.

## Ideias para o futuro

- Modo conversa (pergunta e resposta) com treino no formato certo
- Prévia de imagens geradas durante o treino
- Mais linguagens no colorido de código

## Uso responsável

- O crawler respeita o `robots.txt` e espera entre as páginas, mas **você é responsável** pelo que manda ela ler. Treine só com conteúdo e imagens que você tem direito de usar. As opções de aprender imagens dos sites e de guardar as imagens enviadas ficam nas configurações.
- O servidor escuta apenas em `127.0.0.1` e **não tem senha**. Não o exponha na internet. Seus chats ficam em texto simples no `memoria.db`.

## Créditos

Projeto feito por **[seu nome]** e **[nome do amigo]**.

Feito com ajuda de IA:

- **ChatGPT (OpenAI):** gerou os arquivos `.txt` usados no treinamento de texto.
- **Claude (Anthropic):** ajudou a escrever o código: servidor, modelos de texto e de imagem e a interface web.

As decisões, os testes e o treino dos modelos são dos autores.

## Licença

Veja o arquivo [LICENSE](LICENSE).
