# Manual do Nicho 1.0.3

[Voltar ao início](README.md) · [Baixar o instalador](https://github.com/dev-davidandrade/nicho/releases/tag/v1.0.3)

## Instalar ou atualizar

Feche o Nicho pelo ícone ao lado do relógio antes de instalar. Escolha uma pasta nova na primeira instalação. O instalador oferece integração com o menu do desktop e inicialização automática. As preferências são individuais por usuário do Windows.

Para atualizar, instale sobre a versão anterior na mesma pasta. Para mudar o destino, desinstale mantendo os dados e escolha a nova pasta na reinstalação. Se estiver migrando da versão avulsa, mantenha os atalhos antigos acessíveis até verificar as gavetas na primeira abertura.

## Usar as gavetas

| Ação | Como fazer |
| --- | --- |
| Criar uma gaveta | Dê dois cliques no ícone do Nicho perto do relógio ou escolha **Nova caixa** em uma gaveta. |
| Adicionar itens | Arraste pastas, arquivos e atalhos para dentro ou use **+**. |
| Abrir um item | Dê dois cliques no ícone. |
| Mudar a ordem | Arraste um ícone dentro da gaveta e solte na marca de inserção. |
| Ver itens que não cabem | Use a roda do mouse sobre os ícones. |
| Mover ou redimensionar | Destrave a posição no menu. Arraste o título para mover ou uma borda para redimensionar. |
| Retirar um item | Clique com o botão direito no ícone e escolha **Remover da caixa**. O arquivo de origem é mantido. |
| Recuperar gavetas fora da tela | Clique com o botão direito no ícone perto do relógio e selecione **Trazer caixas ao monitor principal**. |

## Trocar de monitor ou resolução

Se uma gaveta ficar fora da tela, o Nicho ajusta a posição temporariamente. Quando a área de trabalho original volta, a gaveta retorna ao lugar salvo. Isso também funciona se você iniciar o Windows com apenas um dos monitores conectados.

Para manter o layout anterior, aguarde o ajuste automático. Arrastar uma gaveta salva a nova posição. O comando **Trazer caixas ao monitor principal** substitui as posições salvas de todas as gavetas.

## Abrir e fechar

Em **… → Personalizar → Interação**, escolha uma opção e clique em **Salvar alterações**.

| Modo | Comportamento |
| --- | --- |
| Ao passar o mouse | A gaveta abre quando o ponteiro entra e se recolhe após a espera definida em **Tempo para fechar**. |
| Somente clique no título | Um clique abre e o próximo fecha. Sair com o mouse ou clicar em outro lugar mantém a gaveta aberta. |
| Sempre aberta | Os atalhos continuam à vista. |

No modo por clique, a gaveta inicia recolhida. Mantenha o título ou o fundo visível em repouso para localizar a barra. Você pode clicar no título mesmo com a posição travada. Se a gaveta estiver destravada, arrastar o título move a caixa sem abrir ou fechar.

## Personalizar

Em **… → Personalizar**, escolha o título e a cor. A opção **Abertura** controla a ordem da expansão. **Título** controla se o texto fica no topo ou na lateral. Use **Abrir à esquerda** e **Abrir para cima** perto das bordas da tela.

O tempo para fechar é a espera depois que o mouse sai da gaveta. A duração da animação é o tempo que ela leva para abrir ou fechar. Os botões aparecem depois da abertura. No modo **Ao passar o mouse**, se o fundo e o título ficarem invisíveis, use **Mostrar caixas por 5 segundos** no menu perto do relógio.

**Salvar alterações** afeta a gaveta atual. **Aplicar a todas as caixas** pede confirmação e também copia a trava de posição e tamanho. Nomes, atalhos e ordem são mantidos. Uma gaveta muito estreita pode ser alargada para acomodar os ícones.

## Dados e desinstalação

O Nicho armazena as configurações em `%LOCALAPPDATA%\Nicho\caixas.xml`. Os atalhos `.lnk` e `.url` são copiados para a subpasta `Atalhos`. Outros arquivos e pastas continuam vinculados ao caminho original. Mover ou remover um programa de destino pode invalidar o atalho.

Para fazer backup, feche o aplicativo e copie toda a pasta `%LOCALAPPDATA%\Nicho`. Não publique esse backup, pois ele pode conter caminhos pessoais.

Para remover o aplicativo, use **Configurações → Aplicativos → Aplicativos instalados → Nicho → Desinstalar**. Escolha manter os dados se pretende reinstalar.
