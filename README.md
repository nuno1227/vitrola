<div align="center">

<img src="images/vitrola.png" alt="" width="88">

# Vitrola

Um player leve para a sua conta Spotify Premium, no Windows.<br>
A janela inteira na cor da capa que está tocando.

[**Baixar a Vitrola**](https://github.com/nuno1227/vitrola/releases/latest/download/Vitrola-Setup-x64.exe) · [Versões e SHA-256](https://github.com/nuno1227/vitrola/releases) · [Como configurar](#primeira-vez)

</div>

![Início da Vitrola: a biblioteca na lateral, a busca no alto, um disco de vinil com a capa que está tocando, atalhos e músicas recentes, tudo num roxo tirado da capa de Currents, do Tame Impala](images/vitrola-tocando.png)

## Muda com a música

A janela inteira, até a barra de título, pega a cor mais forte da capa, e os botões usam a segunda. O texto continua legível em qualquer uma.

| ![Espresso, de Sabrina Carpenter, com a janela em azul](images/vitrola-cor-1.png) | ![Homem com H, de Ney Matogrosso, com a janela em verde-azulado](images/vitrola-cor-2.png) | ![Save Your Tears, de The Weeknd, com a janela em marrom](images/vitrola-cor-3.png) |
|---|---|---|

## Encolhe quando atrapalha

<img align="right" width="250" src="images/vitrola-janelinha.png" alt="Janelinha tocando Midnight City, do M83: a capa ocupa o alto, com os controles e a fileira de playlists embaixo">

Um botão transforma a janela na **Janelinha**: a capa, os controles e as suas playlists num canto da tela. Outro clique traz a janela grande de volta.

Nem precisa abrir: passe o mouse no ícone da barra de tarefas e **volte, pause ou avance** pela miniatura.

**Também tem**

- Playlists e álbuns salvos na lateral, com filtro.
- Início com as tocadas há pouco e as mais ouvidas do mês.
- **Me surpreenda** sorteia algo da sua biblioteca.
- Busca no catálogo inteiro enquanto você digita.
- Fila, aleatório, repetição e volume.
- Um clique toca. O **+** põe na fila.
- Ao abrir, a última música que você ouviu já está lá.

<br clear="right">

## Pesa pouco

É um programa nativo, escrito em Rust, sem navegador embutido.

Tocando com a janela aberta, a Vitrola usa 12 MB de memória e menos de 1% de um núcleo do processador.

O som sai pelo Soloist, o player oficial do Spotify para outros apps. Ele roda à parte e usa de 40 a 90 MB. Medidas em memória privada, no Windows.

## Primeira vez

Você precisa do **Windows 10 ou 11 de 64 bits** e de uma conta **Spotify Premium**. O Spotify exige os passos abaixo de qualquer app que não seja o dele; é uma vez só.

1. **Instale.** Baixe e abra o [instalador](https://github.com/nuno1227/vitrola/releases/latest/download/Vitrola-Setup-x64.exe). Ele não pede administrador. Como não tem assinatura digital paga, o Windows pode mostrar um aviso azul: clique em **Mais informações → Executar assim mesmo**.
2. **Entre na conta.** No [painel de desenvolvedor do Spotify](https://developer.spotify.com/dashboard), crie um app com **Web API** marcado e cadastre `http://127.0.0.1:8888/callback` em *Redirect URIs*. Cole o **Client ID** na Vitrola e autorize no navegador.
3. **Ligue o som.** Clique em **Resolver → Baixar**. Depois crie uma chave no [painel do Soloist](https://developer.spotify.com/dashboard/soloist) e cole na Vitrola.
4. **Pareie.** No Spotify do celular ou do PC, na mesma rede, toque no ícone de dispositivos e escolha **Vitrola**.

Daí em diante é só abrir. O Soloist vence a cada 90 dias, e a Vitrola busca a versão nova sozinha. O acesso à conta vale 6 meses; depois, é só entrar de novo.

<details>
<summary><strong>Atalhos</strong></summary>

| Tecla | O que faz |
|---|---|
| Espaço | Tocar ou pausar |
| Ctrl + ← ou → | Música anterior ou próxima |
| Ctrl + ↑ ou ↓ | Volume |
| Ctrl + F | Buscar |
| Esc | Voltar |

</details>

<details>
<summary><strong>O que o Spotify não deixa fazer</strong></summary>

- Playlists de outras pessoas tocam, mas a lista de músicas delas não aparece.
- Curtidas e resultados de busca tocam até 100 músicas por vez.
- Dá para pôr músicas na fila, mas não para mudar a ordem.

</details>

<details>
<summary><strong>Privacidade</strong></summary>

- Sua senha é digitada só na página do Spotify.
- O acesso à conta fica no Gerenciador de Credenciais do Windows, e a chave do Soloist vai direto para o Soloist.
- Preferências e capas ficam em `%LOCALAPPDATA%\Vitrola`. O desinstalador pergunta se você quer apagar.
- A Vitrola não coleta dados de uso. Ela conversa só com o Spotify.

</details>

---

As capas nas imagens pertencem aos seus artistas e gravadoras e aparecem só para mostrar o app em uso.

App independente, sem vínculo com o Spotify. Spotify é marca da Spotify AB. O código-fonte não é público. Os avisos dos projetos usados vão junto com o instalador.

<a href="https://slint.dev"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-whitebg.png" alt="Feito com Slint" height="48"></a>
