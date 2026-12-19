# Histórico de versões

## [1.2.2](https://github.com/dev-davidandrade/gavvy/releases/tag/v1.2.2) — Gavetas atrás das janelas

- Corrigimos um problema que fazia as gavetas aparecerem sobre outros aplicativos ao alternar ou redimensionar janelas. Agora elas voltam para junto da área de trabalho sem tirar o foco da janela em uso.

## [1.2.1](https://github.com/dev-davidandrade/gavvy/releases/tag/v1.2.1) — Correções nos menus e nas animações

- Remover a faixa branca atrás dos ícones no tema escuro.
- Ajustar o contraste do item destacado nos menus de ícones e de ações da central.
- Corrigir uma diferença ocasional de um pixel no tamanho da gaveta ao terminar a animação.

## [1.2.0](https://github.com/dev-davidandrade/gavvy/releases/tag/v1.2.0)

O organizador de David Daniel passa a se chamar **Gavvy**. O aplicativo, a central, o instalador, o menu de contexto e o recuperador receberam o novo nome e ícone.

- Instalar com o pacote completo para importar as gavetas, preferências e atalhos disponíveis do perfil antigo.
- Manter os dados anteriores e usar um perfil independente para as próximas atualizações.

[Consultar o guia de migração](MANUAL.md#instalar-ou-atualizar).

## [1.1.0](https://github.com/dev-davidandrade/gavvy/releases/tag/v1.1.0)

A central do Nicho reúne as gavetas, os temas claro e escuro, a inicialização com o Windows e as preferências de atualização. Por padrão, um clique no ícone da bandeja abre a central. Para criar uma gaveta, usar **Gavetas → Criar gaveta** ou o menu de contexto da área de trabalho.

- Escolher um estilo padrão para novas gavetas e um ícone colorido para cada uma.
- Ocultar, localizar e travar gavetas pela central.
- Procurar atualizações a cada 30 dias ou verificar manualmente. O usuário decide quando instalar.
- Verificar a assinatura do manifesto e a integridade do executável antes da atualização.
- Restaurar até três versões anteriores pelo histórico local. Se o aplicativo não abrir, usar **Recuperar Nicho** no menu Iniciar.

Para migrar da versão 1.0.3 ou anterior, instalar a 1.1.0 manualmente na mesma pasta. [Consultar o manual](MANUAL.md).

## [1.0.3](https://github.com/dev-davidandrade/gavvy/releases/tag/v1.0.3)

Corrige a perda das posições salvas ao iniciar o Windows com um monitor desconectado ou mudar a resolução. O Nicho reposiciona temporariamente as gavetas que ficam fora da tela e as restaura quando a área de trabalho original volta.

## [1.0.2](https://github.com/dev-davidandrade/gavvy/releases/tag/v1.0.2)

**Novo recurso — abertura por clique.** Em **Personalizar → Interação**, escolha **Somente clique no título**. Clique uma vez para abrir e outra para fechar. A gaveta permanece aberta enquanto você usa outros aplicativos.

A atualização preserva as preferências existentes. O seletor reúne também as opções **Ao passar o mouse** e **Sempre aberta**.

## [1.0.1](https://github.com/dev-davidandrade/gavvy/releases/tag/v1.0.1)

Corrige o globo genérico que podia aparecer no lugar do ícone de atalhos `.url` de sites, aplicativos e jogos.

- O Nicho lê o ícone local indicado no atalho `.url`.
- Se a unidade ainda estiver indisponível, o Nicho tenta novamente quando o Windows anuncia a chegada de um dispositivo ou após 30 segundos.
- As tentativas em segundo plano se limitam aos ícones pendentes e param assim que todos são carregados.

## [1.0.0](https://github.com/dev-davidandrade/gavvy/releases/tag/v1.0.0)

Primeira distribuição pública do Nicho para Windows x64.

- Gavetas com expansão em uma ou duas etapas, tamanho ajustável e título vertical ou horizontal.
- Cópia local de atalhos, ordenação por arraste e recuperação de caixas no monitor principal.
- Controle de transparência, animação e personalização em lote.
- Instalador em português com integração opcional ao desktop e início com o Windows.
