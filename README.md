<div align="center">

<img src="images/mellow.png" alt="" width="88">

# Mellow

Player leve para ouvir o Spotify Premium no Windows.<br>
A janela muda de cor com a capa da música.

[**Baixar o Mellow**](https://github.com/nuno1227/mellow/releases/latest/download/Mellow-Setup-x64.exe) · [Versões e SHA-256](https://github.com/nuno1227/mellow/releases) · [Como configurar](#primeira-vez)

</div>

![Início do Mellow: a biblioteca na lateral, a busca no alto, um disco de vinil com a capa que está tocando, atalhos e músicas recentes, tudo num roxo tirado da capa de Currents, do Tame Impala](images/mellow-tocando.png)

Antes, este app se chamava Vitrola. O Mellow aproveita o login e as preferências dela na primeira abertura.

## Muda com a música

A janela inteira, até a barra de título, pega a cor mais forte da capa, e os botões usam a segunda. O texto continua legível em qualquer uma.

| ![Espresso, de Sabrina Carpenter, com a janela em azul](images/mellow-cor-1.png) | ![Homem com H, de Ney Matogrosso, com a janela em verde-azulado](images/mellow-cor-2.png) | ![Save Your Tears, de The Weeknd, com a janela em marrom](images/mellow-cor-3.png) |
|---|---|---|

## Encolhe quando atrapalha

<img align="right" width="250" src="images/mellow-janelinha.png" alt="Janelinha tocando Midnight City, do M83: a capa ocupa o alto, com os controles e a fileira de playlists embaixo">

Um botão transforma a janela na **Janelinha**: a capa, os controles e as suas playlists num canto da tela. Outro clique traz a janela grande de volta.

Nem precisa abrir: passe o mouse no ícone da barra de tarefas e **volte, pause ou avance** pela miniatura.

**Também tem**

- **Clique no nome da música** para pôr numa playlist, curtir, ver a letra ou ir para o artista.
- Crie, renomeie e apague playlists, e tire músicas delas.
- **Letra sincronizada**, verso a verso. Clique num verso e a música vai até ele.
- Playlists, álbuns e artistas na lateral, com filtro.
- Busca e ordenação dentro de qualquer lista.
- **Timer para dormir**, até no fim da música.
- Início com as tocadas há pouco, as mais ouvidas e os seus artistas.
- **Me surpreenda** sorteia algo da sua biblioteca.
- Busca no catálogo inteiro enquanto você digita.
- Fila, aleatório, repetição e volume.
- Um clique toca. O botão direito abre o menu.
- Ao abrir, a última música que você ouviu já está lá.

<br clear="right">

## Pesa pouco

É um programa nativo, escrito em Rust, sem navegador embutido.

Tocando com a janela aberta, o Mellow usa 12 MB de memória e menos de 1% de um núcleo do processador.

O som sai pelo Soloist, o player oficial do Spotify para outros apps. Ele roda à parte e usa de 40 a 90 MB. Medidas em memória privada, no Windows.

## Primeira vez

Você precisa do **Windows 10 ou 11 (x64)** e de uma conta **Spotify Premium**. Na primeira abertura, você conecta sua conta à biblioteca e configura o Soloist para tocar no PC.

1. **Instale o Mellow.** Abra o [instalador](https://github.com/nuno1227/mellow/releases/latest/download/Mellow-Setup-x64.exe). Ele roda sem administrador. O Windows pode mostrar um aviso de segurança porque o instalador não tem assinatura digital. Você pode conferir o SHA-256 antes de executar.
2. **Conecte sua conta.** No [painel de desenvolvedor do Spotify](https://developer.spotify.com/dashboard), crie um app com **Web API** marcada. Em **Redirect URIs**, salve `http://127.0.0.1:8888/callback` exatamente como está. Copie o **Client ID** para o Mellow e autorize no navegador.
3. **Configure o som.** No Mellow, clique em **Resolver → Baixar**. Gere sua chave pessoal no [painel do Soloist](https://developer.spotify.com/dashboard/soloist) e cole no Mellow.
4. **Pareie pelo Spotify.** Deixe o Mellow aberto. No app oficial do Spotify, em um celular ou PC na mesma rede, abra a lista de dispositivos e escolha **Mellow**. Dê play para concluir.

Cada versão do Soloist vale por 90 dias a partir da compilação, e o Mellow baixa a atualização automaticamente. O acesso à conta vale 6 meses. Se a autorização expirar, entre de novo pelo Mellow.

<details>
<summary><strong>Como conferir o SHA-256 do instalador</strong></summary>

Abra o PowerShell na pasta onde baixou o instalador e execute:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Mellow-Setup-x64.exe
```

Compare o valor de **Hash** com o SHA-256 na página da [versão que você baixou](https://github.com/nuno1227/mellow/releases). Se o valor corresponder e o Windows mostrar o aviso, selecione **Mais informações → Executar assim mesmo** para continuar.

</details>

<details>
<summary><strong>Atalhos</strong></summary>

| Tecla | O que faz |
|---|---|
| Espaço | Tocar ou pausar |
| Ctrl + ← ou → | Música anterior ou próxima |
| Ctrl + ↑ ou ↓ | Volume |
| Ctrl + F | Buscar |
| Ctrl + L | Curtir a música atual |
| Ctrl + P | Pôr a música atual numa playlist |
| Ctrl + N | Nova playlist |
| Ctrl + S ou R | Aleatório ou repetir |
| Esc | Voltar |

</details>

<details>
<summary><strong>O que o Spotify não deixa fazer</strong></summary>

- Playlists feitas pelo próprio Spotify tocam, mas a lista de músicas delas não aparece.
- Curtidas e resultados de busca tocam até 100 músicas por vez.
- Dá para pôr músicas na fila, mas não para mudar a ordem.

</details>

<details>
<summary><strong>Privacidade</strong></summary>

- Sua senha é digitada só na página do Spotify.
- O acesso à conta fica no Gerenciador de Credenciais do Windows, e a chave do Soloist vai direto para o Soloist.
- Preferências e capas ficam em `%LOCALAPPDATA%\Mellow`. O desinstalador pergunta se você quer apagar.
- O Mellow não coleta dados de uso. Ele conversa com o Spotify e, só quando você abre uma letra, com o [LRCLIB](https://lrclib.net), que recebe o nome da música, o artista, o álbum e a duração.

</details>

---

As capas nas imagens pertencem aos seus artistas e gravadoras e aparecem só para mostrar o app em uso.

App independente, sem vínculo com o Spotify. Spotify é marca da Spotify AB. O código-fonte não é público. Os avisos dos projetos usados vão junto com o instalador.

<a href="https://slint.dev"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-whitebg.png" alt="Feito com Slint" height="48"></a>
