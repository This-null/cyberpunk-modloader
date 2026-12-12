# Mod Loader

[English](README.md) | [Türkçe](README.tr.md) | [Русский](README.ru.md) | [Español](README.es.md) | [Português (BR)](README.pt-BR.md) | [Français](README.fr.md) | [Polski](README.pl.md) | [Deutsch](README.de.md)

Um gerenciador de mods não oficial, feito pela comunidade, para Cyberpunk 2077 no Windows. Versão 0.1.9 beta.

Ele não é feito por nem tem ligação com a CD PROJEKT RED, a Nexus Mods ou a equipe do NightCoop.

## O que ele faz

- Instala mods a partir de arquivos .zip, .rar e .7z. Solte o arquivo na janela ou clique em Instalar mod.
- Ativa um mod copiando os arquivos dele para a pasta do jogo e desativa apagando exatamente esses arquivos. Arquivos sobrescritos são salvos e devolvidos.
- Avisa antes de um mod sobrescrever um arquivo de outro mod.
- Encontra mods que você instalou à mão e deixa você importá-los.
- Junta várias versões de um mesmo mod em um único cartão, assim dá para ver qual é a atual.
- Verifica e instala versões do NightCoop pelo site oficial e confere cada download com SHA-256.
- Navega e busca na Nexus Mods com filtros, tags e rolagem infinita. Contas gratuitas podem instalar por links nxm ou pela pasta de downloads.
- Mostra o que cada mod da Nexus exige e compartilha sua lista de mods como perfil (um código ou um arquivo) para que outros instalem o que falta.
- Mostra os logs do jogo, dos mods e do launcher, e apaga quando você pedir.
- Fala inglês, turco, russo, espanhol, português do Brasil, francês, polonês e alemão.
- Tem temas do sistema, escuro e claro.
- Instala mods FOMOD com a janela de opções, verifica CET, RED4ext, ArchiveXL e outros frameworks e atualiza mods com Premium. Dúvidas ou ideias? Entre no nosso [Discord](https://discord.gg/EaNcFyCEqP).
- Mostra qual mod substituiu os arquivos de qual mod, guarda uma versão anterior de um mod atualizado para reverter, filtra a lista de mods, agrupa mods sob seus próprios títulos e inicia o jogo pela barra lateral.
- Abre as páginas de download da Nexus dentro do aplicativo e instala o arquivo com barra de progresso, guarda as capas dos mods como miniaturas para a lista abrir rápido e deixa você arrastar os mods para a ordem que quiser.
- Adiciona uma página de gerenciador de downloads, perfis entre os quais você pode alternar, um tour guiado na primeira abertura, uma janela da Nexus com botões de voltar e avançar que leva você pelos requisitos que faltam e uma nova tela de abertura.
- Downloads mais estáveis, remoção de mods mais segura, capas maiores e alguns novos auxiliares.
- Compartilhe seus mods por um link privado, controle a ordem de carga do jogo e veja as novidades após cada atualização.
- Uma barra de ferramentas de mods mais organizada.
- Grupos de mods podem ser excluídos, mantêm seus mods quando a versão muda, e os botões têm ícones.
- Mods com atualização agora ficam no seu grupo.
- O launcher agora se chama Mod Loader, e escolher um mod de outro grupo limpa a seleção anterior.
- Arquivos separados de uma página da Nexus ficam separados, mods podem ser renomeados e há um botão Mostrar na pasta.
- Mods com um arquivo de programa (.exe) são instalados após sua aprovação, a página de Downloads está de cara nova e os avisos de atualização estão mais precisos.
- Os temas Night City, Crimson, Arctic, Rose e Matrix agora são salvos, e a tradução automática envia os pedidos mais devagar para ser bloqueada menos vezes. Compartilhar por link também tenta de novo se o túnel não abrir. Mods com nomes de arquivo incomuns agora baixam, e os requisitos de cada arquivo aparecem.
- Compartilhar um perfil de mods com um código de 12 horas voltou a funcionar.
- Trocar de perfil não trava mais a janela e mostra o progresso.

## Instalação

1. Baixe o zip em [Releases](https://github.com/This-null/cyberpunk-modloader/releases).
2. Descompacte e execute o instalador.
3. O Windows pode mostrar um aviso do SmartScreen porque o instalador não é assinado. Escolha Mais informações e depois Executar assim mesmo.

## Privacidade

Nada é enviado automaticamente. Os relatórios de erro só ficam salvos no seu computador. O launcher conversa com o site do NightCoop e com a Nexus Mods para listar e baixar mods. Ele também lê o número da versão mais recente no GitHub para avisar sobre atualizações. Dá para desligar em Configurações. As notas da versão e as descrições dos mods vão ao Google Tradutor só se você permitir em Configurações. Compartilhar um perfil online envia ao nosso servidor só a sua lista de mods (fontes e versões, sem arquivos) e um ID aleatório criado no seu computador, só quando você clica no botão, e o código expira em 12 horas. Sua chave de API da Nexus fica no Gerenciador de Credenciais do Windows do seu computador.

## Compilar a partir do código

Você precisa do Node 20 ou mais novo, pnpm e Rust estável.

```
pnpm install
pnpm tauri dev
pnpm tauri build
```

## Licença

MIT, veja [LICENSE](LICENSE). Arquivos RAR são descompactados com o código do UnRAR por meio do pacote unrar, que tem licença própria.

Use os mods por sua conta e risco e faça backup dos seus saves antes.
