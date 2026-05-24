# 🐳 Manual Prático e Humanizado - Servidor Web Docker da Biblioteca Digital

Olá! Este guia foi feito para explicar de forma simples, direta e sem complicações como colocar o nosso **Sistema de Biblioteca Universitária Digital (Módulo Brasil)** para rodar usando o Docker, além de como gerenciá-lo e pará-lo quando terminar.

Imagine o Docker como uma fábrica de "mini-computadores virtuais" (chamados contêineres) que já vêm com tudo instalado dentro, sem bagunçar a sua máquina real.

---

## 🛠️ Passo 1: Como Construir a Imagem (A Receita do Bolo)

Antes de ligar o nosso servidor, precisamos juntar os ingredientes (Linux + Apache + PHP) que listamos no arquivo `Dockerfile`. Esse processo cria o instalador do nosso sistema.

Abra o seu terminal e digite (ou copie e cole) o comando abaixo, apertando **Enter**:

```bash
docker build -t biblioteca-brasil-web .
O que o comando faz: O docker build lê o arquivo Dockerfile na pasta atual (indicada pelo ponto .) e monta um pacote customizado com o apelido (-t) de biblioteca-brasil-web.

O que você vai ver na tela: Várias linhas de texto branco subindo enquanto ele baixa os arquivos oficiais e instala o tradutor do banco de dados (mysqli). Aguarde até a linha verde do terminal aparecer livre novamente.

🚀 Passo 2: Como Executar o Contêiner (Ligando o Servidor)
Agora que o nosso pacote está pronto, vamos criar e ligar a nossa "máquina virtual" para que o site fique ativo na internet.

Copie o comando abaixo, cole no seu terminal e aprete Enter:

Bash
docker run -d -p 80:80 -v $(pwd):/var/www/html --name servidor_biblioteca_br biblioteca-brasil-web
💡 Entendendo o comando de forma humanizada:
docker run: Diz ao Docker para tirar o sistema da caixa e ligá-lo.

-d: Abre o servidor em "segundo plano" (modo silencioso). Ele fica rodando quietinho sem travar o seu terminal.

-p 80:80: Cria uma ponte de rede. A porta 80 do seu navegador conversa direto com a porta 80 do servidor dentro do Docker.

-v $(pwd):/var/www/html: Este é o Volume. Ele faz uma ligação direta entre a pasta onde você está e a pasta interna do servidor. Se você editar o arquivo index.php no seu computador, a mudança aparece na internet na mesma hora, sem precisar refazer nada!

--name servidor_biblioteca_br: Dá um nome amigável para a nossa máquina virtual para sabermos exatamente quem ela é.

🌐 Passo 3: Como Acessar a Aplicação no Navegador
Com o servidor ligado, o sistema da biblioteca já está respondendo requisições.

Se você estiver usando o computador local, abra o seu navegador de internet.

Na barra de endereços lá em cima, digite apenas: http://localhost:80 e aperte Enter.

Caso esteja usando o ambiente de nuvem do Killercoda: Clique no ícone de Tomada / Plugue Elétrico (Ports) no canto superior direito da tela, digite 80 e clique em Access.

📸 O que deve aparecer na sua tela:
Uma página branca muito elegante com o texto em destaque:

Sistema de Biblioteca Universitaria Digital - Modulo Brasil
Data e Hora de Operacao do Servidor Apache: [Mostrando o dia e o horário exato de agora]

🛑 Passo 4: Como Parar e Limpar o Contêiner (Fechando o Sistema)
Quando você terminar de usar o sistema ou precisar encerrar o trabalho, é uma ótima prática de DevOps desligar o servidor e limpar o ambiente para não gastar a memória do computador.

Execute estes comandos no terminal, um por um:

1. Desligar o servidor (Stop)
Bash
docker stop servidor_biblioteca_br
2. Apagar a máquina virtual usada (Remove)
Bash
docker rm servidor_biblioteca_br
3. Deletar o pacote de instalação (Opcional)
Bash
docker rmi biblioteca-brasil-web
Prontinho! Seguindo este manual passo a passo, você domina o ciclo completo de vida de uma aplicação moderna dentro de contêineres Docker! 🎓🚀


---

### 💾 Passo 3: Salvar (Commit)

1. Depois de colar o texto, olhe para o canto superior direito da página do GitHub e clique no botão verde **`Commit changes...`** (Salvar alterações).
2. Uma caixinha vai abrir perguntando se quer confirmar. Clique no botão verde **`Commit changes`** de novo.

---

### ✨ O Gran Finale

Pronto! A página vai atualizar e você verá o seu repositório com o manual formatado de maneira super profissional, com títulos grandes, ícones e os blocos de código destacados. 

O link dele será `https://github.com/welvessantos610-arch/biblioteca-docker`. Coloque este l
