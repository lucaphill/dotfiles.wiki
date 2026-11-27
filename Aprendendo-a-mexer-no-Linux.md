# Aprendendo a mexer no Linux

Aqui veremos os principais conceitos, comandos e recursos para conseguir usar Linux por conta própria.

Para instruções mais complexas você vai ver um símbolo **[1]** durante o texto, ele indica que mais embaixo tem uma explicação mais detalhada sobre o assunto.

<details>
<summary><b>Dicionário</b></summary>

- **diretório**: uma pasta do seu sistema
- **{algo}**: um nome generalizado. O que está dentro das chaves vai ser substituído pelo que você quer (não coloque as chaves nos comandos)
- **Mod**: tecla do Windows

</details>

## Entendendo comandos

A maior parte dos comandos segue a seguinte estrutura:

```bash
{permissão} {aplicativo} {flags} {caminho}
```

1. **permissão**: nível de permissão para executar o comando {sudo/normal}. O nível normal não precisa de nada, pois é o padrão
2. **aplicativo**: quem vai executar o comando, as próximas partes dependem dele
3. **flags**: definem de forma mais precisa o que vai ser feito **[1]**
4. **caminho**: varia por comando, mas pode ser o caminho de um arquivo, um nome, etc.

**[1]** Esse campo é opcional porque alguns comandos por padrão **já fazem apenas uma ação**. Por exemplo, `cd` é um comando para transitar entre as pastas do sistema, essa é a única função dele, então não precisa de flags.

Para os que precisam, as flags servem para especificar exatamente **o que você quer fazer**. Um único comando pode ter várias flags e você pode usar mais de uma ao mesmo tempo se quiser.

> [!TIP]
> Em alguns comandos, usar `tab` te dá uma lista de ações.

> [!TIP]
> Quase sempre a flag `-h` (help) te dá uma lista do que pode ser feito.

<details>
<summary><b>Alguns comandos de terminal úteis</b></summary>

- **`sudo pacman -Sl | grep {nome}`** ou **`sudo pacman -Ss {nome}`**: procura pelo aplicativo {nome}
- **`sudo pacman -S {nome}`**: instala o aplicativo {nome}
- **`niri msg windows`**: mostra os aplicativos abertos, útil para configurações do [[Niri]]
- **`ls`**: lista o conteúdo de um diretório
- **`pwd`**: mostra o caminho do diretório atual
- **`cd {pra onde você quer ir}`**: troca de diretório
- **`mkdir {nome do novo diretório}`**: cria um diretório
- **`rmdir {nome do diretório que vai ser deletado}`**: remove um diretório
- **`rm {o que você quer remover}`**: remove um arquivo
- **`nano {nome}`**: abre o arquivo {nome} no nano
- **`grep {palavra}`**: encontra todas as aparições da {palavra} em uma lista, normalmente usado depois de gerar a lista em si com `{comando} | grep {palavra}`
- **`pkill {nome}`**: para a execução do aplicativo {nome}, fechando ele
- **`reboot`**: reinicia o sistema

Além disso, você pode colocar o nome de um aplicativo no terminal que ele vai ser aberto.

Exemplo: se você abrir o terminal, digitar `firefox` e apertar enter, o Firefox vai abrir ao lado. Fechando o terminal ele também vai fechar. Isso é útil caso o [[Noctalia]] pare de funcionar e você precise fazer algo antes de reiniciar o PC.

</details>

## Entendendo arquivos

Para isso recomendo ver este vídeo:

[Cadê o Disco "C:\" do Linux? Entenda a estrutura de pastas do Sistema](https://www.youtube.com/watch?v=CZKdJzUQ1zQ)

Além dele, temos coisas importantes na pasta pessoal (home). Ativando os arquivos ocultos (`ctrl+h`) temos acesso a algumas pastas extras, e as principais são:

- **.config**: onde fica a maior parte dos arquivos de configuração dos aplicativos **[1]**
- **.local**: usada em casos bem específicos para alterar coisas

**[1]** Artigo indicado sobre arquivos de configuração (ignore a partir de API): [[O que é um arquivo de configuração?](https://www.redhat.com/pt-br/topics/linux/what-configuration-file)](https://www.redhat.com/pt-br/topics/linux/what-configuration-file)

Em resumo, são poucos os casos além do [[Niri]] que vão te fazer ir para esses arquivos depois de fazer as configurações iniciais do sistema, a não ser que você queira editar algo específico e saiba o que está fazendo.

<details>
<summary><b>Atalhos úteis com o teclado</b></summary>

A maior parte dos atalhos relacionados ao sistema vai começar com a tecla Mod. `Mod+{algo}` significa que você tem que apertar a tecla Mod e em seguida apertar {algo}.

- **`Mod+e`**: abre o gerenciador de arquivos
- **`Mod+enter`**: abre o terminal
- **`Mod+espaço`**: abre o launcher de aplicativos (a mais importante de saber)
- **`Mod+f`**: maximiza o aplicativo em foco
- **`Mod+{setinhas}`**: move entre as janelas
- **`Mod+ctrl+f`**: coloca em tela cheia sem bordas
- **`Mod+v`**: área de transferência
- **`Mod+ctrl+{setinhas}`**: troca as abas de posição entre si
- **`Alt+tab`** ou ir com o mouse para o canto superior esquerdo: ver todas as abas **[1]**
- **`Mod+d`**: dá a descrição de uma palavra sublinhada em inglês

**[1]** Quando você está no modo de ver todas as abas, consegue mover livremente as abas entre espaços de trabalho e alterar a posição e a ordem delas.

</details>

<details>
<summary><b>Atalhos úteis com o trackpad/mouse</b></summary>

- Mover para a direita/esquerda com 3 dedos desliza entre as abas abertas no momento
- Mover para cima/baixo com 3 dedos muda de espaço de trabalho
- Mover para cima com 4 dedos vai para a visualização de aplicativos
- **`Mod+botão direito do mouse na borda de uma janela`**: permite redimensionar uma janela à vontade
- **`Mod+botão esquerdo`**: você pode mover a aba para outra posição seguindo o guia que vai aparecer (quadradinho verde)

</details>