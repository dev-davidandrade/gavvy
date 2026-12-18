# Manual do Gavvy 1.2.1

[Voltar ao início](README.md) · [Baixar o instalador](https://github.com/dev-davidandrade/gavvy/releases/download/v1.2.1/Gavvy-Setup-1.2.1.exe)

## Instalar ou atualizar

1. Baixar o arquivo **Gavvy-Setup-1.2.1.exe** e [verificar o SHA-256](README.md#verificar-o-download).
2. Se o Gavvy estiver aberto, clicar com o botão direito no ícone perto do relógio e selecionar **Sair**.
3. Executar o instalador. Na primeira instalação, escolher uma pasta nova. Para atualizar uma instalação anterior, manter a mesma pasta.
4. Escolher se deseja inicializar com o Windows e adicionar **Criar gaveta do Gavvy** ao menu da área de trabalho.

### Migrar do Nicho de David Daniel

1. Fechar o Nicho e guardar uma cópia de %LOCALAPPDATA%\Nicho em local privado.
2. Executar o instalador completo do Gavvy em uma pasta nova. O atualizador da versão 1.1.0 usa outros nomes de arquivos e não faz essa troca.
3. Na primeira abertura, o Gavvy copia as gavetas, as preferências e os atalhos disponíveis. O histórico de versões antigas permanece no perfil anterior.
4. Conferir as gavetas e abrir alguns atalhos. Desinstalar o aplicativo antigo escolhendo manter os dados para evitar que os dois aplicativos iniciem juntos.

Se já existir um perfil do Gavvy com gavetas salvas, ele será preservado. Manter a pasta antiga até confirmar que todos os destinos estão acessíveis.

## Abrir a central

Por padrão, clicar no ícone do Gavvy na bandeja do Windows abre a central. Fechar a janela mantém as gavetas disponíveis. Para mudar a ação do clique, abrir **Geral → Ao clicar no item da bandeja** e escolher **Abrir central**, **Mostrar todas** ou **Criar gaveta**. O botão direito sempre oferece **Abrir Gavvy**.

Em **Início**, escolher entre os temas **Escuro**, **Claro** e **Sistema**. Em **Estilo das novas gavetas**, selecionar uma gaveta para copiar sua aparência e seu comportamento. A marca de seleção identifica o modelo. Para voltar à configuração inicial, selecionar **Padrão do Gavvy**.

## Usar as gavetas

| Ação | Como fazer |
| --- | --- |
| Criar uma gaveta | Abrir **Gavetas → Criar gaveta** ou escolher **Criar gaveta do Gavvy** no menu de contexto do desktop. No Windows 11, procurar também em **Mostrar mais opções**. |
| Personalizar e renomear | Clicar no nome na central ou escolher **… → Personalizar** na gaveta. |
| Trocar o ícone na central | Clicar no símbolo colorido ao lado do nome da gaveta. |
| Ocultar ou mostrar | Usar o olho na central. Para exibir todas de uma vez, escolher **Mostrar todas**. |
| Localizar | Na central, abrir o menu **…** da gaveta e escolher **Localizar na área de trabalho**. |
| Adicionar itens | Arrastar pastas, arquivos e atalhos para dentro da gaveta ou usar **+**. |
| Abrir um item | Clicar duas vezes no ícone do atalho. |
| Mudar a ordem | Arrastar um ícone e soltar na marca de inserção. |
| Ver itens que não cabem | Usar a roda do mouse sobre os ícones. |
| Mover ou redimensionar | Destravar no cadeado, arrastar o título para mover ou uma borda para redimensionar. |
| Retirar um item | Clicar com o botão direito no ícone e escolher **Remover da caixa**. O arquivo de origem é mantido. |
| Recuperar gavetas fora da tela | Clicar com o botão direito no ícone da bandeja e selecionar **Trazer caixas ao monitor principal**. Essa ação salva novas posições. |

## Trocar de monitor ou resolução

Se uma gaveta ficar fora da tela, o Gavvy ajusta a posição temporariamente. Quando a área de trabalho original volta, a gaveta retorna ao lugar salvo. Isso também funciona ao iniciar o Windows com apenas um dos monitores conectados.

Para manter o layout anterior, aguardar o ajuste automático. Arrastar uma gaveta salva a nova posição. O comando **Trazer caixas ao monitor principal** substitui as posições salvas de todas as gavetas.

## Abrir e fechar

Em **… → Personalizar → Interação**, escolher uma opção e clicar em **Salvar alterações**.

| Modo | Comportamento |
| --- | --- |
| Ao passar o mouse | A gaveta abre quando o ponteiro entra e se recolhe após a espera definida em **Tempo para fechar**. |
| Ao clicar no título | Um clique abre e o próximo fecha. Sair com o mouse ou clicar em outro lugar mantém a gaveta aberta. |
| Manter aberta | Os atalhos continuam à vista. |

No modo por clique, a gaveta inicia recolhida. Manter o título ou o fundo visível em repouso ajuda a localizar a barra. A trava de posição permite clicar no título. Quando a gaveta está destravada, arrastar o título move a caixa sem alterar a abertura.

## Personalizar

Em **… → Personalizar**, escolher o título, a cor e a direção de abertura. A opção **Abertura** controla a ordem da expansão. **Título** define a posição no topo ou na lateral. Usar **Abrir à esquerda** e **Abrir para cima** perto das bordas da tela.

O tempo para fechar é a espera depois que o mouse sai da gaveta. A duração da animação controla a velocidade de abertura e fechamento. Os botões aparecem depois da abertura. Se o fundo e o título estiverem transparentes, abrir a central e clicar no nome da gaveta para ajustar a opacidade.

**Salvar alterações** afeta a gaveta atual. **Aplicar a todas as caixas** pede confirmação e também copia a trava de posição e tamanho. Nomes, atalhos e ordem são mantidos. Uma gaveta muito estreita pode ser alargada para acomodar os ícones.

## Atualizações e recuperação

- **Início → Verificar a cada 30 dias** começa ativado. Se o Gavvy estiver fechado no dia previsto, a consulta fica para a próxima abertura.
- **Atualizações → Verificar agora** consulta o GitHub mesmo quando a verificação automática está desligada. O Gavvy não envia as gavetas ou a lista de atalhos.
- **Lembrar depois** adia o aviso por sete dias. **Ignorar versão** suspende o aviso até sair uma versão mais recente. A verificação manual continua disponível.
- **Atualizar agora** baixa o executável, confere o conteúdo com o manifesto assinado e reinicia o aplicativo. O instalador inicial continua sem assinatura Authenticode.
- **Recuperação → Ver histórico e restaurar** oferece até três versões anteriores guardadas pelas atualizações internas. Escolher **Manter gavetas** para conservar o layout atual ou **Usar backup** para recuperar também o perfil da época e repor cópias de atalhos ausentes.

Se a atualização for interrompida, abrir o Gavvy novamente. Caso ele não abra, procurar **Recuperar Gavvy** no menu Iniciar. Uma restauração para uma versão anterior suspende o aviso automático da versão descartada. Após fechamentos inesperados repetidos, o aplicativo oferece acesso à recuperação.

As cópias ficam em `%LOCALAPPDATA%\Gavvy\Atualizacoes`. A primeira cópia é criada na primeira atualização pelo aplicativo. O histórico começa com as atualizações do Gavvy. Os arquivos e programas de destino dos atalhos não fazem parte do backup.

## Dados e desinstalação

O Gavvy armazena as gavetas em `%LOCALAPPDATA%\Gavvy\caixas.xml` e as preferências da central em `central.xml` na mesma pasta. Os atalhos `.lnk` e `.url` são copiados para a subpasta `Atalhos`. Outros arquivos e pastas continuam vinculados ao caminho original. Mover ou remover um programa de destino pode invalidar o atalho.

Para fazer backup, fechar o aplicativo e copiar toda a pasta `%LOCALAPPDATA%\Gavvy`. Guardar essa pasta em local privado, pois ela pode conter dados pessoais.

Para remover o aplicativo, usar **Configurações → Aplicativos → Aplicativos instalados → Gavvy → Desinstalar**. Para reinstalar depois, escolher manter os dados.
