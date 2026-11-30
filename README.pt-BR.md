<p align="center">
  <img src="branding/caderna/icon.png" width="128" height="128" alt="Ícone do Caderna: um caderno aberto em traço claro sobre um ladrilho oliva">
</p>

<h1 align="center">Caderna</h1>

<p align="center"><b>Feito sobre a base white-label do Know Giver</b></p>

<h3 align="center">Sua prova. Seu plano. Um professor que conversa com você.</h3>

<p align="center">
  <a href="README.md">English</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a>
</p>

<p align="center">
  <b>Um app de desktop que monta planos de estudo para provas, feito em Rust puro.</b><br>
  Envie o programa da prova (edital de concurso ou da OAB, matriz do ENEM, manual do vestibular), receba um plano semana a semana e estude em voz alta com um tutor que escuta, explica e faz perguntas.
</p>

<p align="center">
  <a href="https://www.rust-lang.org"><img alt="Pure Rust, 2024 edition" src="https://img.shields.io/badge/pure%20Rust-2024-52613c?style=flat-square&logo=rust&logoColor=white"></a>
  <a href="https://github.com/emilk/egui"><img alt="UI: egui" src="https://img.shields.io/badge/UI-egui%200.36-52613c?style=flat-square"></a>
  <a href="https://www.sqlite.org"><img alt="Storage: SQLite" src="https://img.shields.io/badge/storage-SQLite-52613c?style=flat-square&logo=sqlite&logoColor=white"></a>
  <a href="https://typst.app"><img alt="Handouts: Typst" src="https://img.shields.io/badge/handouts-Typst-52613c?style=flat-square&logo=typst&logoColor=white"></a>
  <a href="https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b"><img alt="Speech to text: Nemotron, Parakeet and Whisper" src="https://img.shields.io/badge/speech-Nemotron%20%C2%B7%20Parakeet%20%C2%B7%20Whisper-52613c?style=flat-square&logo=huggingface&logoColor=white"></a>
  <a href="https://github.com/rhasspy/piper"><img alt="Voices: Piper and Kokoro" src="https://img.shields.io/badge/voices-Piper%20%C2%B7%20Kokoro-52613c?style=flat-square"></a>
  <img alt="AI: OpenAI-compatible APIs and GitHub Copilot" src="https://img.shields.io/badge/AI-OpenAI--compatible-52613c?style=flat-square&logo=ollama&logoColor=white">
  <img alt="Sign in: ChatGPT, Claude Code, GitHub Copilot" src="https://img.shields.io/badge/Sign%20in-ChatGPT%20%C2%B7%20Claude%20Code%20%C2%B7%20Copilot-52613c?style=flat-square&logo=openid&logoColor=white">
  <a href="https://github.com/ggml-org/llama.cpp"><img alt="Handwriting OCR: PaddleOCR-VL on llama.cpp" src="https://img.shields.io/badge/OCR-PaddleOCR--VL%20%C2%B7%20llama.cpp-52613c?style=flat-square"></a>
  <img alt="GPU acceleration: CUDA, Vulkan and Metal" src="https://img.shields.io/badge/GPU-CUDA%20%C2%B7%20Vulkan%20%C2%B7%20Metal-52613c?style=flat-square&logo=vulkan&logoColor=white">
  <img alt="Windows" src="https://img.shields.io/badge/-Windows-52613c?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0wIDBoMTEuNHYxMS40SDB6TTEyLjYgMEgyNHYxMS40SDEyLjZ6TTAgMTIuNmgxMS40VjI0SDB6TTEyLjYgMTIuNkgyNFYyNEgxMi42eiIvPjwvc3ZnPg%3D%3D&logoColor=white&labelColor=111111">
  <img alt="macOS" src="https://img.shields.io/badge/-macOS-52613c?style=flat-square&logo=apple&logoColor=white&labelColor=111111">
  <img alt="Linux" src="https://img.shields.io/badge/-Linux-52613c?style=flat-square&logo=linux&logoColor=white&labelColor=111111">
  <a href="#license"><img alt="License: MIT OR Apache-2.0" src="https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-52613c?style=flat-square&logo=opensourceinitiative&logoColor=white"></a>
  <img alt="Languages: Portuguese, English, Japanese, Simplified and Traditional Chinese" src="https://img.shields.io/badge/languages-pt--BR%20%C2%B7%20en%20%C2%B7%20ja%20%C2%B7%20zh--Hans%20%C2%B7%20zh--Hant-52613c?style=flat-square">
  <img alt="Local-first voice" src="https://img.shields.io/badge/voice-local--first-52613c?style=flat-square">
</p>

<br>

<p align="center">
  <img src="docs/images/pt-BR/lesson.png" alt="Uma aula por voz: o retrato do professor com legendas ao vivo, o quadro com os pontos-chave e o bloco do microfone do aluno" width="100%">
</p>

<p align="center">
  <a href="#do-programa-ao-plano">Programa → plano</a> ·
  <a href="#aulas-por-voz">Aulas por voz</a> ·
  <a href="#um-quadro-que-mostra-não-só-fala">Quadro</a> ·
  <a href="#professores-e-vozes">Professores</a> ·
  <a href="#leia-e-destaque-suas-apostilas">Leitor</a> ·
  <a href="#prática-revisão-e-apostilas">Prática</a> ·
  <a href="#discursivas">Discursivas</a> ·
  <a href="#primeiro-acesso">Primeiro acesso</a> ·
  <a href="#privado-por-padrão">Privacidade</a> ·
  <a href="#começo-rápido">Começo rápido</a> ·
  <a href="#desenvolvimento">Desenvolvimento</a>
</p>

<br>

## Do programa ao plano

O programa da prova é lido no seu computador; só o conteúdo programático vai para a IA.

- **Para qual prova.** Ao criar o plano, você escolhe a finalidade (ENEM, vestibular,
  concurso público, OAB ou certificação, outra) e o plano, as aulas, as apostilas e as
  questões se adaptam a ela. Cada tópico da apostila termina com referências bibliográficas.
- **Escolha o cargo.** Alguns editais têm vários cargos. O Caderna encontra todos e
  pergunta para qual você vai concorrer, então o plano traz as matérias comuns e só as
  específicas do *seu* cargo.
- **Sua rotina.** O número de semanas e de horas por semana define um plano por semana,
  matéria e tópico. Dá para manter várias provas lado a lado.
- **PDF escaneado.** Páginas sem texto podem ser transcritas por um modelo de visão que
  você configura.

<p align="center">
  <img src="docs/images/pt-BR/edital-roles.png" alt="Escolha do cargo num programa com vários cargos" width="80%">
</p>

## Aulas por voz

Você fala e o tutor responde em voz alta, como numa chamada com um professor paciente.

### 🎙️ Escuta
Reconhecimento de fala local: **Parakeet** para as legendas ao vivo enquanto você fala e
**Whisper** como segunda opinião em respostas curtas ou duvidosas. O microfone fica aberto
a aula toda, vozes baixas são amplificadas antes do reconhecimento, e a sua vez termina
depois de uma pausa que você escolhe nas Configurações, para dar tempo de pensar numa
palavra.

O **Nemotron 3.5** (NVIDIA) é o reconhecimento de voz padrão a partir de 8 GB de
memória; abaixo disso, o padrão continua sendo o Parakeet. Dá para trocar em
Configurações → Voz. O Nemotron recebe o idioma em vez de adivinhar e, nos primeiros
testes, errou cerca de metade do que o Parakeet erra. Roda com CUDA nas placas NVIDIA,
Vulkan nas AMD e Intel e, sem placa dedicada, no processador.

**Requisitos do sistema:** mínimo de 8 GB de memória. Recomendado: 16 GB e placa de
vídeo dedicada com 4 GB. A placa dedicada roda o Nemotron quando tem 2 GB ou mais;
abaixo de 8 GB de memória, quem reconhece a fala é o Parakeet. Cerca de 2 GB de disco
para os modelos de voz e de reconhecimento, baixados quando você precisa deles pela
primeira vez.

### 🗣️ Fala
O tutor começa a falar já na primeira frase da resposta, diz "Hum." enquanto pensa e
escuta quando você aperta o microfone (ou segura Espaço), ou sozinho quando termina com uma
pergunta. Apertar o microfone enquanto ele fala faz ele parar. As legendas acompanham a voz,
frase a frase, e a transcrição fica aberta ao lado da aula, onde você também pode digitar.
O botão de pausa (⏸) segura o tutor no meio da frase sem perder o resto da resposta, e o
play (▶), aceso só enquanto está pausado, continua de onde parou.

### 🧭 Uma aula com começo e fim
Cada aula segue um roteiro feito a partir da apostila do tópico (ou escrito pelo
professor): cada etapa traz os pontos-chave da apostila, o professor confere se você
entendeu antes de seguir, e tudo o que o quiz vai perguntar é visto no caminho. Você sempre
sabe onde está ("Etapa 2 de 5"), e a aula fecha com um resumo e o convite para o quiz.
Cada aula tem um tipo: **Direto ao ponto** (o que a prova cobra, regras e pegadinhas),
**Equilibrada** ou **Aprofundada** (porquês, exceções, questões de provas anteriores e uma
resposta escrita no fim). A setinha ▾ ao lado do botão da aula escolhe, com uma sugestão
tirada dos seus dados (aprofundada para tópico novo ou fraco, direto ao ponto para tópico
dominado ou prova perto); **Aprofundar** e **Encurtar**, ou pedir falando, mudam o resto da
aula sem recomeçar, e o quiz depois acompanha o tipo. Aulas feitas ganham
um visto no plano e guardam o roteiro, o quadro e o fechamento para rever depois. Saiu no
meio? **Continuar aula** retoma de onde parou. Palavras e frases em inglês podem ser lidas
por uma voz em inglês.

### 🧠 Ensino
Qualquer modelo compatível com a API da OpenAI (Ollama, LiteLLM, GLM, …) por trás de prompts
de tutor escritos para conversa falada: falas curtas, uma ideia por vez, perguntas de volta
para você. Os prompts seguem o idioma do app: português por padrão, inglês quando o app está
em inglês.

## Um quadro que mostra, não só fala

Além dos pontos-chave, o tutor escreve **fórmulas**, **diagramas**, **tabelas
comparativas**, **linhas do tempo**, **mapas mentais**, **dicas de prova** e **exemplos
resolvidos**, e mostra **imagens** da Wikipédia (só o termo de busca sai do seu
computador).

<p align="center">
  <img src="docs/images/pt-BR/whiteboard.png" alt="Itens do quadro: fórmula, diagrama, tabela, linha do tempo, mapa mental e dica de prova" width="80%">
</p>

## Professores e vozes

Escolha quem dá a aula: **Helena**, **Lia**, **Rafael** ou **Otávio**.
Retratos a nanquim que respiram, piscam, acenam com a cabeça enquanto você fala e mexem os
lábios com a voz: humanos o bastante para conversar, desenhados o bastante para não
causar estranheza.

Dez vozes, metade femininas, do **Piper** e do **Kokoro**, todas rodando no seu
computador, mais quatro vozes em inglês para trechos em inglês (sotaques americano e
britânico). No macOS só as vozes Kokoro estão disponíveis: o Piper não tem versão
oficial que funcione lá.

<p align="center">
  <img src="docs/images/teachers.png" alt="Os quatro professores nos seus estados: em repouso, ouvindo, pensando e falando" width="70%">
</p>

## Leia e destaque suas apostilas

As apostilas geradas abrem dentro do app, página por página, exatamente como o PDF.
Arraste sobre um trecho para destacar, clique nele para escrever uma nota e encontre todos
os destaques na lista lateral. Navegue pelo sumário, digite uma página, arraste a página
para movê-la ou clique com a rodinha do mouse para rolar sozinho. O Caderna lembra onde
você parou e quanto já leu de cada apostila, e salva um PDF com os seus destaques quando
você quiser. O **Resumo de uma página** mostra só as regras, um exemplo, as pegadinhas e o
resumo, para as aulas direto ao ponto; **Reportar** avisa o painel da escola quando uma
apostila da base comum está errada.

<p align="center">
  <img src="docs/images/pt-BR/reader.png" alt="Uma apostila aberta no leitor, com um trecho destacado, a nota na lista lateral e a barra de progresso da leitura" width="100%">
</p>

## Prática, revisão e apostilas

- **Quizzes** no estilo da banca, com explicações; questões reais de provas anteriores
  quando você as envia. Múltipla escolha ou itens de certo e errado no estilo Cebraspe,
  com a nota líquida da banca (cada erro anula um acerto).
- **Caderno de erros**: toda questão que você erra fica guardada até você acertar; ela abre
  o próximo quiz do tópico e o professor a retoma na aula.
- **Revisão espaçada (SM-2)**: os tópicos voltam pouco antes de você esquecer, como três
  perguntas lidas em voz alta que você pode responder falando.
- **Provas anteriores e material**: provas anteriores (com gabarito, no mesmo arquivo ou
  em outro) e apostilas da banca, filtradas pelo seu conteúdo programático, com o motivo
  de tudo o que fica de fora.
- **Apostilas** por tópico, matéria ou plano inteiro, com imagens, cartões de exercícios e
  gabarito, salvas em PDF.
- **Progresso** por matéria e **tempo de estudo diário**, que conta só o estudo ativo.

## Simulados

Uma prova inteira no formato da sua, com tempo marcado. **Ler do programa** encontra
quantas questões cada matéria tem, o tempo, se é múltipla escolha ou certo/errado, se uma
errada anula uma certa e se há redação; o app confere esses números no texto do programa e você
pode ajustar qualquer um. **Gerar simulado** escreve questões novas no estilo da banca para
cada matéria, distribuídas pelos tópicos do plano (as provas anteriores que você adicionou
guiam o estilo), e um tema de redação quando o programa prevê prova discursiva.

Faça **na tela**, com o relógio no canto, ou **imprima**: um PDF com o caderno de questões em
duas colunas, a folha de redação com linhas numeradas e o cartão-resposta com marcadores nos
cantos. Fazendo no papel, você fotografa o cartão preenchido e o app lê as marcações (sem IA;
o número do simulado vai impresso no cartão), ou as passa à mão; você confere e entrega. O
relógio continua se você sair da tela ou fechar o app, e só uma prova corre por vez. A nota é
conta simples sobre o gabarito salvo, por matéria e com os pesos do programa: certas, erradas,
em branco, tempo usado e se passou do tempo. As erradas vão para o caderno de erros, a redação
vai para as Discursivas para ser fotografada e corrigida, e o gabarito comentado abre logo
abaixo. Vêm junto dez desafios novos.

<table>
  <tr>
    <td><img src="docs/images/pt-BR/mock.png" alt="Simulados: o formato lido do programa, o botão para gerar e os resultados anteriores"></td>
    <td><img src="docs/images/pt-BR/mock-sitting.png" alt="Prova em andamento: o relógio no canto, as questões na tela e o cartão-resposta"></td>
    <td><img src="docs/images/pt-BR/mock-result.png" alt="Resultado: pontos por matéria, certas, erradas e em branco, e o tempo usado"></td>
  </tr>
</table>

## Desafios e conquistas

A tela **Conquistas** tem **164 desafios** em 36 famílias, e cada nível vale uma conquista
original (jade, lua crescente, gravura como a marca do app). Em cada plano: aulas, quizzes,
acertos e gabaritos perfeitos, questões erradas recuperadas, tópicos estudados e a parte do
programa coberta, semanas do plano em dia, tópicos e matérias dominados, revisões, provas
anteriores, apostilas e destaques, e discursivas quando o programa tem. Somando todos os planos:
horas e dias de estudo, planos criados e a própria coleção. Primeiro Passo, Volta por Cima,
Plano em Movimento e Semana em Dia têm nome próprio.

Cada família é uma linha: o próximo nível, quanto falta (2/3), "nível 3 de 11" e um botão
para a aula, o quiz ou a revisão. A tela Hoje mostra o próximo, com discrição. A vitrine tem
todas as conquistas, com filtro de obtidas e bloqueadas e os detalhes ao passar o mouse;
o nível aparece na cor do aro e em um a três pontos. As conquistas vêm só de regras no
código, a partir do seu estudo salvo, nunca da IA; cada plano tem o próprio progresso. O
estudo de antes deste recurso também conta; quando o histórico não diz o dia, o cartão avisa.
Um aviso curto aparece depois que a aula ou o quiz termina, nunca no meio, e uma vez só, com
um som baixo que dá para desligar. Algumas conquistas ficam secretas até serem ganhas.

A aba **Perfil** mostra seu nível, vindo do tempo de estudo e dos resultados (nunca de
cliques), até seis medalhas fixadas, um calendário dos dias de estudo e o histórico por
matéria. Defina suas metas da semana (horas, tópicos e uma meta de acertos até uma data); o
app sugere valores pela data da prova e pelo seu ritmo, o Hoje mostra a semana e uma semana
abaixo da meta ganha só um recado gentil. A sequência perdoa um dia de descanso por semana e
os dias marcados como folga (viagem, doença). Sem ranking e sem comparação com outros alunos.

<table>
  <tr>
    <td><img src="docs/images/pt-BR/challenges.png" alt="Conquistas: uma linha por família com o nível, o progresso e um botão para a próxima aula ou quiz"></td>
    <td><img src="docs/images/pt-BR/showcase.png" alt="A vitrine de conquistas: as obtidas em cores com a data; as bloqueadas em cinza com o progresso"></td>
  </tr>
</table>

**Sons e comemorações.** Sons de interface suaves e graves, um diferente para cada tipo de botão, um toque para acertos e uma pequena fanfarra com confete, nas cores da marca, ao terminar um quiz ou uma aula ou ganhar um desafio. Desligue todos, ou um grupo de cada vez (ao passar o mouse, botões, menu lateral…), em Configurações → Sons e animações; as animações também se desligam ali. Os sons ficam em silêncio enquanto o microfone ouve você.

## Discursivas

Quando o programa da prova tem redação ou prova discursiva, aparece a área **Discursivas**. Ela nunca
aparece para um programa sem essa prova. Um plano criado antes pode ter o programa lido de novo
(**Reler o programa**) sem perder tópicos, progresso ou apostilas.

- **Propostas a partir do seu plano**: redação dissertativa, questão discursiva técnica ou
  estudo de caso, sobre tópicos que você escolhe ou sobre o que você estudou e errou. Os
  critérios e a pontuação aparecem antes de você escrever: os do programa (com o trecho
  citado), os seus ou os genéricos do Caderna, sempre identificados. O padrão de
  resposta fica escondido até a entrega.
- **Escreva à mão e envie fotos**: páginas em JPEG ou PNG, que podem ser giradas,
  reordenadas, trocadas ou removidas antes do envio. Fotos escuras, borradas ou cortadas são
  sinalizadas, e o app pede uma nova em vez de dar nota.
- **Confira a leitura**: foto e transcrição lado a lado. Sua grafia e seus erros são
  mantidos; palavras incertas são marcadas e nunca tiram ponto. Corrigir a leitura fica
  separado da leitura original do modelo; reescrever a resposta vira uma nova versão.
- **Nota formativa**: uma estimativa por critério e no total (somada pelo app), com
  citações conferidas no seu texto, pontos fortes, problemas com sugestões, três
  prioridades e tópicos para revisar. Depois, o padrão de resposta.
- **Evolução**: notas por critério entre tentativas avaliadas com a mesma grade, problemas
  de leitura da foto separados dos de escrita e de conteúdo, e dificuldades recorrentes com
  exemplos das suas próprias tentativas.

Por padrão, as fotos são lidas localmente pelo PaddleOCR-VL 1.5 (0,9B), usando o runtime
`llama-server` v0.8.0 do [🦙 llama.cpp](https://github.com/ggml-org/llama.cpp); o primeiro
download do modelo é de cerca de 1,82 GB pelo Hugging Face. Em Configurações → IA, você
pode escolher explicitamente a API externa do modelo de visão configurado, que receberá
as fotos. O Copilot aceita apenas texto, então sempre usa o OCR local. **Testar leitura de
imagem** confere o backend selecionado. Ainda não medimos os requisitos mínimos de hardware
nem a precisão em manuscritos; confira toda transcrição antes da correção. Uma foto pode
ter uma página ou um caderno aberto com duas páginas lado a lado. O build segue a placa de
vídeo dedicada, como no reconhecimento de fala: CUDA nas placas NVIDIA (o build CUDA oficial
do llama.cpp, cerca de 590 MB, baixado com o modelo ou depois na mesma tela), 🔺
[Vulkan](https://www.vulkan.org/) nas placas AMD e Intel Arc (incluído nos pacotes de Windows e
Linux) e o processador sem placa dedicada. Um build de GPU que não inicia passa para o
próximo e, por fim, para o processador. No macOS, usa CPU.
O instalador do Windows inclui as bibliotecas C++ e o carregador Vulkan; para usar a GPU,
é necessário ter o driver compatível instalado.

<table>
  <tr>
    <td><img src="docs/images/pt-BR/writing-check.png" alt="Conferência da transcrição: a página fotografada ao lado do texto editável, com as palavras incertas listadas"></td>
    <td><img src="docs/images/pt-BR/writing.png" alt="Uma redação avaliada: critérios do programa, nota estimada por critério com citações, problemas e sugestões"></td>
  </tr>
</table>

<table>
  <tr>
    <td><img src="docs/images/pt-BR/today.png" alt="Hoje: sequência de dias, revisões pendentes e próximo passo"></td>
    <td><img src="docs/images/pt-BR/board.png" alt="Provas anteriores: questões ligadas ao plano, com as fora do escopo separadas"></td>
  </tr>
</table>

## Primeiro acesso

Cinco passos curtos antes de tudo: idioma, seu nome, um professor, o serviço de IA com sua
chave de API ou login da conta e os termos. Escolha entre 22 fornecedores com seus logos:
**Z.ai** é a recomendação de custo-benefício e **Claude** a de maior acerto, cada um com o
link para criar a chave. Carregue os modelos que a sua chave pode usar ou digite qualquer
nome de modelo. Depois vem um tour rápido pelas telas. Planos já criados são mantidos.

O GitHub Copilot pode ser conectado com sua conta GitHub pelo Copilot CLI oficial, sem
chave de API. O CLI normalmente guarda as credenciais no chaveiro do sistema operacional;
se ele estiver indisponível, pode recorrer a um arquivo de configuração sem criptografia
(`~/.copilot/config.json`). O Caderna não guarda as credenciais no banco. Esta
integração aceita texto, não imagens.

**Entre com uma conta que você já tem.** O passo da IA abre em *Entrar com conta*, para quem paga um plano de chat e nunca criou uma chave de API: **ChatGPT** (o *Sign in with ChatGPT* oficial da OpenAI: as aulas entram no limite do seu plano), **Claude** (pelo Claude Code, o programa oficial da Anthropic, com a sua conta Claude Pro ou Max; o Caderna pode instalá-lo para você) e **GitHub Copilot**. Cada um faz o login na página do próprio dono; o Caderna nunca vê a sua senha. O Caderna não é afiliado à OpenAI, à Anthropic nem ao GitHub.

<p align="center">
  <img src="docs/images/pt-BR/setup-ai-account.png" alt="Aba Entrar com conta do passo da IA: ChatGPT, Claude e GitHub Copilot, cada um com o seu botão de login" width="60%">
</p>

**Grátis ou pago.** Além de *Entrar com conta*, o passo da IA tem mais duas abas. *Pagos* mostra os serviços recomendados
(Z.ai pelo custo-benefício, Claude pela precisão). *Gratuitos* lista serviços com plano
grátis (Gemini, Mistral, OpenRouter, Groq, NVIDIA, GitHub Models, e Ollama ou LM Studio no
seu computador), cada um com o modelo coberto, o que faz com o que você envia (alguns planos
grátis treinam modelos com isso) e um link para os limites e as regras.

**O jeito de estudar da sua região.** Aulas, quizzes, apostilas e discursivas seguem como se
estuda para provas onde você mora: no Brasil, itens certo/errado do Cebraspe e questões de
cinco alternativas da FCC e da FGV, e redação contada em linhas; no Japão, cinco
alternativas e o 小論文 contado em caracteres; na China continental, o 行测 e o 申论; em
Taiwan e Hong Kong, os formatos dos concursos de lá; nos EUA e no Reino Unido, testes
padronizados, o bar exam e os mark schemes. O programa da prova e as provas anteriores sempre vêm
primeiro.

<p align="center">
  <img src="docs/images/pt-BR/setup-ai-free.png" alt="Aba Gratuitos do passo da IA: serviços com plano grátis, o modelo coberto e o que fazem com os seus dados" width="60%">
</p>

<table>
  <tr>
    <td><img src="docs/images/pt-BR/setup-ai.png" alt="Primeiro acesso, passo da IA: fornecedores recomendados, escolha do serviço, chave de API ou login da conta e modelo"></td>
    <td><img src="docs/images/pt-BR/setup-terms.png" alt="Primeiro acesso, passo dos termos: os pontos principais, os termos de uso completos e a caixa de aceite"></td>
  </tr>
</table>

<p align="center">
  <img src="docs/images/pt-BR/tour.png" alt="O tour guiado: o item Aula marcado na barra lateral com um cartão explicando a tela" width="80%">
</p>

**Trocando de computador.** Configurações → *Levar para outro computador* salva seus planos, desempenho, apostilas, discursivas e preferências num único arquivo `.kgbackup`. No computador novo, abra-o já na primeira tela da configuração (*Importar backup*) ou nas Configurações: só falta configurar a IA, porque o serviço de IA, a chave, os modelos e as contas conectadas nunca vão no arquivo. Importar substitui os estudos daquele computador, depois de guardar uma cópia deles na pasta `backups` dos dados do app. A licença, o acesso ao painel e o período de demonstração também ficam em cada computador; com painel, a IA vem dele e não há o que configurar. Um backup só abre na mesma marca, no mesmo canal e no mesmo ambiente, e a escola que bloqueia a exportação de apostilas também bloqueia a de backups.

**Durante a aula.** O botão de fones troca o microfone e o som (para um headset, por exemplo) sem parar a aula; Configurações → Microfone e som guarda a escolha. O quadro guarda tudo o que foi escrito na aula, com setas para voltar, e mostra código num painel escuro com números de linha e cores de sintaxe. Termos em inglês são ditos pela própria voz do tutor, com pronúncia brasileira, e aparecem como se escrevem. O chat aceita emojis coloridos, e você pode reagir ao que o tutor diz como no Teams (👍 ❤️ 😂 😮 😕 🙏): o tutor lê a reação e o seu humor, e 😕 traz outra explicação.

**Minhas preferências de estudo.** O tutor anota como você gosta de aprender (exemplos práticos, ritmo mais devagar, o que você acha difícil) e lê essas anotações no começo de cada aula. Elas são um arquivo de texto que você edita em Configurações → Minhas preferências de estudo ou em qualquer editor; o que você escreve vale mais. Ficam no seu computador, vão para a IA junto com a aula e acompanham o backup. Ligadas por padrão; desligue no mesmo lugar.

## Privado por padrão

- O reconhecimento de fala e as vozes rodam no seu computador. As gravações nunca saem
  dele.
- Seus dados (banco SQLite, modelos, log) ficam em `%LOCALAPPDATA%\<data_dir>` (`KnowGiver` no próprio Know Giver), ou em
  `KG_DATA_DIR` quando definido.
- Por padrão, as fotos manuscritas são lidas localmente e não saem deste computador. Se
  você escolher explicitamente a API externa de visão em Configurações → IA, as fotos serão
  enviadas ao fornecedor; no Copilot, o OCR é sempre local. Antes do envio, o app informa
  o destino. As fotos ficam na pasta de dados e são apagadas junto com a tentativa. Os logs
  nunca guardam imagens, respostas ou chaves. Páginas de PDFs escaneados só são enviadas ao
  modelo de visão configurado quando você pede a leitura. A instalação do OCR local baixa
  cerca de 1,82 GB do Hugging Face.
- Quando a marca indica um repositório de releases, o app pergunta ao GitHub qual é a
  versão mais recente ao abrir; só esse pedido sai, e Configurações → Sobre e atualizações
  desliga a busca. Marcas sem repositório nunca buscam.
- Sem conta, telemetria ou anúncios. Leia os [Termos de Uso](docs/legal/terms-of-use.pt-BR.md)
  e a [Política de Privacidade](docs/legal/privacy-policy.pt-BR.md) (LGPD), também
  mostrados no app.

## Versões com marca (white-label)

Este repositório é a **base white-label** do Know Giver: o mesmo app, gerado com nome,
cores e imagens de outra empresa e, se quiser, como **demonstração por tempo limitado**.
Aqui não há releases públicos; cada build é feito para um cliente.

**1. Crie a marca.** Copie `branding/example` para `branding/<cliente>` e edite o
`brand.toml`:

| Seção | O que define |
| --- | --- |
| `[app]` | nome do produto, `slug` (id da janela, nome do banco), `data_dir` (pasta de dados e de instalação), `executable` (nome do arquivo do programa), GUID do instalador |
| `[company]` | nome da empresa, site, crédito "Desenvolvido por …" ligado ou não, licença da marca |
| `[colors]` | destaque e realce (temas claro e escuro), cor do crédito nas apostilas |
| `[assets]` | ícone do app (PNG e ICO), arte de capa, arte do lembrete, marca (SVG) e marca d'água das apostilas (SVG) |
| `[updates]` | repositório GitHub com os releases do cliente, ou vazio para não buscar atualizações |
| `[demo]` | `enabled`, `days` desde o primeiro uso, `expires` (último dia), link de contato |
| extras de `[company]` | `support_url` (Configurações → Sobre), `teachers_dir` e `stickers_dir` para trocar a arte embutida |
| `[legal]` | pasta com os textos legais da marca (um por idioma oferecido), `version` do aceite, prestadora, licenciadora, contato, marcas de revisão |
| `[licensing]` | chave **pública** Ed25519 das licenças, e `required` para parar sem uma |
| `[server]` | o painel da marca: ativação online, download da marca e IA por ele, com os apelidos dos modelos |
| `[locale]` | idiomas e regiões que a marca oferece (vazio: todos) |

**2. Gere o build.** A marca é lida na compilação a partir de `KG_BRAND_DIR` (padrão
`branding/default`, que é o próprio Know Giver):

```powershell
powershell -ExecutionPolicy Bypass -File scripts\package.ps1 -Brand branding\<cliente>
```

Isso cria `dist\<data_dir>-<versão>-windows-x64.zip` e, com o
[Inno Setup 6](https://jrsoftware.org/isinfo.php), `dist\<data_dir>-<versão>-setup.exe`,
ambos com o nome e o ícone do cliente. Para testar rápido:
`$env:KG_BRAND_DIR = "branding/<cliente>"; cargo run --release`.

**Versão de demonstração.** Com `[demo] enabled = true`, o app conta `days` desde o
primeiro uso e/ou para depois de `expires`, o que vier antes. A barra lateral mostra os
dias que faltam; quando o prazo acaba, só abre a tela "A demonstração terminou", com um
botão para o contato do cliente. Planos e progresso continuam no computador. O primeiro
uso e o último dia usado ficam no banco e na pasta de configurações do sistema, então
apagar um deles ou atrasar o relógio não reinicia a demonstração. É uma barreira
comercial, não uma proteção contra cópia.

**Licenças e textos legais por marca:** a marca pode trazer uma chave pública Ed25519;
os alunos do cliente ativam então uma chave de licença (offline, presa à marca, ao
cliente, às vagas e às datas) nas Configurações ou na tela de "demonstração encerrada",
sem tocar nos dados de estudo. A marca também pode trazer seus próprios termos e
política de privacidade, link de suporte, retratos dos professores e figurinhas. O
empacotamento para venda não roda até a marca marcar a revisão jurídica e comercial.
Veja [branding/README.md](branding/README.md); o que falta está no
[ROADMAP](ROADMAP.md). Confira as licenças em [Créditos](#créditos) antes de vender um
build.

**Caderna.** `branding/caderna` é a primeira marca de cliente: papel, grafite e oliva,
ícone, capa e marcas próprios e chave pública Ed25519. É oferecida só no Brasil, em
português do Brasil (`[locale]`), e funciona com o seu painel: avaliações e licenças
vêm de lá. Os
textos legais são rascunhos (`[legal] reviewed = false`), então o empacotamento para
venda continua bloqueado até a revisão. Para rodar:
`$env:KG_BRAND_DIR = "branding/caderna"; cargo run` (fala com o painel em `[server] dev_url`, `http://localhost:8080`; um build de release
precisa do painel online em `[server] url` ou em `KG_SERVER_URL`); cada marca tem a sua pasta
de dados, então nunca se mistura com um Know Giver instalado. O Caderna tem três canais de
build, um por branch: `main` (produção, `https://caderna.ia.br`), `hom` (homologação,
`https://hom.caderna.ia.br`) e `dev` (desenvolvimento, `http://localhost:8080`). Cada um
instala como um programa separado (*Caderna*, *Caderna HOM*, *Caderna DEV*), com os seus
próprios dados, e os de homologação e desenvolvimento mostram *HOMOLOGAÇÃO* ou
*DESENVOLVIMENTO* no topo da janela. Rodar `.github/workflows/channels.yml` à mão num branch troca o download daquele canal (releases
`latest-prod`, `latest-hom`, `latest-dev`); veja `branding/README.md`.

**Emitir licenças.** As chaves são criadas uma vez por marca, e a chave privada nunca
entra no repositório:

```sh
cargo run -p kg-engine --example license_issue -- keygen private.pk8 public.txt
cargo run -p kg-engine --example license_issue -- sign private.pk8 claims.json license.txt
```

**CADERNA-DASHBOARD.** Um projeto separado, em Laravel e Filament, é o painel da Caderna:
lá os clientes são validados, as cores, imagens e textos de cada cliente são definidos, e
tokens de avaliação e licenças são emitidos no mesmo formato que o app verifica offline.
As escolas têm lá uma área do cliente para cadastrar os alunos e pagar as cobranças do
painel por Pix ou cartão de crédito (em até 3x sem juros, pela Asaas).
Ele também tem um gateway de IA compatível com a OpenAI, com as chaves dos provedores só
no servidor, e roda em Docker ou numa instalação PHP local
([czarist/caderna-dashboard](https://github.com/czarist/caderna-dashboard)). Com
`[server] url` definido, alunos e professores entram com o email que a escola
cadastrou e uma senha criada pelo link enviado por email (depois de duas tentativas
erradas o painel pede o código de uma imagem que ele mesmo desenha; digitar a chave de
licença fica só para o modo desenvolvedor e os builds de desenvolvimento). Então o app
ativa a licença no painel (uma vaga por computador, token
do aparelho de 7 dias no cofre de credenciais do sistema, renovado sozinho), confere a
licença a cada hora e continua funcionando por 14 dias sem o painel. Ele também baixa o
nome, as cores, os links, as imagens e os textos do cliente e manda as tarefas de IA pelo painel, então o aluno
não precisa de chave de IA. O painel recebe o email e a senha do login (guarda só um hash da
senha), a chave de licença, um hash do identificador
do computador, a versão do app, o sistema operacional e as tarefas de IA, nunca o nome do
computador; a política de privacidade da Caderna diz isso. Veja
[branding/README.md](branding/README.md).

**Turmas na nuvem.** Na área do cliente, a escola cadastra cada pessoa como professor ou
aluno e monta as turmas. O professor cria o plano no Caderna e o publica para as turmas na
tela Turmas, com as apostilas e as questões prontas; lá ele vê, por aluno, os tópicos
dominados, os acertos, as aulas, o tempo de estudo e a última atividade. O aluno só usa o
que a turma recebe (aulas, quizzes, apostilas e leituras) e não cria matérias. O progresso
do aluno fica no painel e volta num outro computador; quando dois computadores estudaram
sem internet, o app junta os dois sem duplicar. Antes de pedir à IA um plano, uma apostila
ou questões, o app procura numa **base comum** o mesmo pedido feito por qualquer escola e
compartilha o que a IA fizer, para gastar menos IA; só entra material feito pela IA, nunca
dados de alunos nem as provas que a escola enviou.

## Começo rápido

```bash
cargo run --release
```

O primeiro acesso pede cinco coisas antes de abrir o resto: idioma, seu nome, um
professor, o serviço de IA com a sua chave e o aceite dos termos. Escolha o fornecedor e o
modelo na lista (**Z.ai** é a recomendação de custo-benefício, **Claude** a de maior
acerto, cada um com o link para criar a chave) ou carregue os modelos que a sua chave pode
usar. Depois vem um tour rápido pelas telas. Planos já criados são mantidos.

Fechar a janela mantém o app na bandeja do sistema: dois cliques no ícone reabrem a janela, e um clique abre o menu (abrir ou sair). Abrir o Caderna de novo com ele já aberto traz de volta a mesma janela; nunca há duas cópias nem dois ícones na bandeja. Na instalação, você escolhe se ele inicia com o sistema e se quer receber lembretes de estudo (a cada 3 horas por padrão, de 30 minutos a 8 horas em Configurações); as duas opções começam desativadas. O lembrete é uma janelinha do Caderna no canto da tela, com as matérias mais atrasadas e um botão para começar a estudar. Os lembretes aparecem quando você está longe do app (na bandeja, minimizado ou atrás de outras janelas), nunca durante aula, quiz ou revisão, e só enquanto houver matérias pendentes no plano ativo.

Para desenvolvimento, o `.env` (copie o `.env.example`) ainda pode definir o endereço e os
modelos; ele tem prioridade sobre variáveis globais com o mesmo nome. Baixe os modelos de
fala nas Configurações. Rust 1.95 ou mais novo.

**Pacote para Windows:** veja [Versões com marca](#versões-com-marca-white-label)
(`scripts\package.ps1 -Brand branding\<cliente>`).

## Desenvolvimento

```
crates/
  app/      # binário know-giver (ponto de entrada, ícone e dados de versão da marca)
  brand/    # kg-brand: a marca do build, lida do brand.toml na compilação
  ui/       # interface egui (telas, tema, traduções)
  engine/   # estado do app, comandos, trabalho em segundo plano, ciclo de voz
  study/    # planos, revisões (SM-2), quizzes, armazenamento SQLite
  ai/       # cliente compatível com OpenAI + prompts (crates/ai/prompts/{pt,en})
  audio/    # captura do microfone, STT Parakeet/Nemotron/Whisper, TTS Piper/Kokoro, reprodução, downloads
  pdf/      # extração do texto do programa da prova, cargos
  handout/  # apostilas renderizadas em PDF com Typst
locales/    # traduções da interface (pt-BR, en, ja, zh-Hans, zh-Hant)
branding/   # pastas de marca: default (Know Giver), example (modelo), caderna (cliente)
tools/      # geradores de arte (ícone, retratos dos professores)
```

As dependências seguem um sentido só: `app → ui → engine → {study, ai, audio, pdf, handout}`.
Veja [docs/architecture.md](docs/architecture.md) (em inglês, como o resto da documentação
técnica).

```bash
cargo fmt
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

Os builds usam todos os núcleos da CPU (padrão do Cargo). Para limitar uma execução,
passe `-j N`. Um `.cargo/config.toml` local, ignorado pelo git, escolhe a marca do
`cargo run` simples: `[env] KG_BRAND_DIR = { value = "branding/caderna", relative = true }`.

Verificações manuais com os serviços reais (precisam do `.env` e de rede):

```bash
cargo run -p kg-ai --example live_check                          # todas as tarefas de IA (KG_PROMPT_LANG=en para prompts em inglês)
cargo run -p kg-engine --example e2e -- edital.pdf                # importar → plano → quiz → revisão → apostila
cargo run --release -p kg-audio --example parakeet_check -- <pasta-dos-modelos> fala.wav
cargo run --release -p kg-audio --example nemotron_check -- <pasta-dos-modelos> rec/   # Nemotron (pt-BR) × Parakeet, WAVs ou pastas
KG_SNAPSHOT_DIR=shots cargo test -p kg-ui snapshots -- --ignored  # gera um PNG de cada tela
KG_SNAPSHOT_SIZE=1920x1080 KG_SNAPSHOT_LOCALE=pt-BR KG_SNAPSHOT_BOARD_SCALE=1.92 KG_SNAPSHOT_DIR=shots \
  cargo test -p kg-ui snapshots -- --ignored --test-threads=1   # Full HD, um idioma (site)
```

Mais: [builds nativos/CUDA](docs/builds.md), [avaliação do Kokoro](docs/kokoro-evaluation.md),
[notas de validação](docs/validation-v0.15.md),
[conferência manual das discursivas](docs/validation-discursive.md).

## Créditos

- Ícone do app e arte da capa: Thoth como babuíno sob a lua crescente, num ladrilho de
  jade, por [Cezar Trentin](https://cezartrentin.dev) (`crates/ui/assets/art/thoth-tile.png`);
  `python tools/icon.py` gera os ícones do app e do Windows a partir dela.
- Ícone, capa, arte do lembrete e marcas da Caderna (`branding/caderna`): arte original
  feita para a marca Caderna, sob a licença do projeto.
- Fontes: [Inter](https://rsms.me/inter/) e [IBM Plex Mono](https://github.com/IBM/plex),
  SIL Open Font License (`crates/ui/assets/fonts`).
- Retratos dos professores (`crates/ui/assets/teachers`): "Lorelei", de Lisa Wischofsky,
  CC0 1.0, via [DiceBear](https://www.dicebear.com/styles/lorelei/); refeitos com
  `python tools/teachers.py`.
- As imagens do quadro e das apostilas vêm da [Wikipédia](https://pt.wikipedia.org); a
  legenda indica o artigo, onde estão o autor e a licença de cada imagem. Nas apostilas a
  legenda traz também o autor e a licença lidos na Wikimedia, e a bibliografia do tópico
  lista o artigo e o arquivo da imagem.
- Ícones: [Lucide](https://lucide.dev), licença ISC (`crates/ui/assets/icons`).
- Emojis coloridos: [Twemoji](https://github.com/jdecked/twemoji), gráficos sob CC-BY 4.0 (`crates/ui/assets/emoji`).
- Reconhecimento de fala Nemotron (baixado sob demanda): [nvidia/nemotron-3.5-asr-streaming-0.6b](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b),
  OpenMDW-1.1, executado pelo [NeMo-Speech.cpp](https://github.com/NVIDIA/NeMo-Speech.cpp) da NVIDIA, Apache-2.0.
- Ícones das conquistas (`crates/ui/assets/stickers`): SVGs originais feitos para o Know
  Giver, sob a licença do projeto.
- Logos dos fornecedores de IA: [Simple Icons](https://simpleicons.org), CC0
  (`crates/ui/assets/providers`); os logos são marcas dos seus donos, usados só para
  identificar cada serviço.

## Licença

Licenciado sob [MIT](LICENSE-MIT) ou [Apache License 2.0](LICENSE-APACHE), à sua escolha
(`MIT OR Apache-2.0`). Salvo indicação em contrário, qualquer contribuição enviada para
inclusão no projeto fica sob as duas licenças, sem termos adicionais.

Fontes, retratos e vozes de terceiros mantêm suas próprias licenças, listadas em
[Créditos](#créditos). Para relatar uma vulnerabilidade, veja [SECURITY.md](SECURITY.md).
