# Niri

O Niri é o gerenciador de janelas do sistema. Tecnicamente você conseguiria sobreviver só com ele, mas deixa a vida mais inconveniente, por isso usamos o [[Noctalia]] para conectar todo o resto dos componentes necessários para ter um sistema funcional.

O Niri é bem menos amigável que o Noctalia para fazer edições, já que elas têm que ser feitas nos arquivos de configuração em:

```
/home/{usuário}/.config/niri/cfg
```

Mas ele conta com uma ótima introdução sobre como mexer nele: [[Introduction - niri](https://niri-wm.github.io/niri/Configuration%3A-Introduction.html)](https://niri-wm.github.io/niri/Configuration%3A-Introduction.html).

No geral, ele controla:

- Como o aplicativo abre
- Onde ele abre
- Animações de abertura/fechamento do aplicativo
- Outras animações de movimentação
- Como a movimentação é feita
- Regras específicas de aplicativos (como abrir em tela cheia)
- Tamanho, forma e velocidade do mouse
- Teclas de atalho do sistema

Okk, muita coisa, mas cada uma dessas está mais ou menos organizada em um arquivo diferente dentro da pasta citada acima, então se quiser editar algo fique à vontade para experimentar.

## O que cada arquivo faz?

> [!WARNING]
> ⚠️ = não mexa se não souber o que está fazendo

1. **animations** ⚠️: controla as animações do sistema
2. **animations_old**: backup das animações para caso algo quebre
3. **autostart** ⚠️: o que inicia junto com o sistema
4. **display**: configuração do tamanho da sua tela (só precisa mexer uma vez)
5. **input**: controle do funcionamento do touchpad e mouse
6. **keybinds**: atalhos de teclado para todas as coisas do sistema
7. **layout**: configurações do tamanho dos vãos entre janelas e sombras
8. **misc** ⚠️: tipo do cursor e blur (não mexa em "environment")
9. **rules**: regras definidas por aplicativo, como quais são bloqueados de gravação
10. **transparency**: regras definidas por aplicativo para controle da transparência

> [!CAUTION]
> É altamente indicável que você esteja com a documentação do lado se quiser mexer em algo dessas categorias, mas tecnicamente tudo pode ser alterado.