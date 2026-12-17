# Histórico de versões

## [1.0.3](https://github.com/dev-davidandrade/nicho/releases/tag/v1.0.3)

Corrige a perda das posições salvas ao iniciar o Windows com um monitor desconectado ou mudar a resolução. O Nicho reposiciona temporariamente as gavetas que ficam fora da tela e as restaura quando a área de trabalho original volta.

## [1.0.2](https://github.com/dev-davidandrade/nicho/releases/tag/v1.0.2)

**Novo recurso — abertura por clique.** Em **Personalizar → Interação**, escolha **Somente clique no título**. Clique uma vez para abrir e outra para fechar. A gaveta permanece aberta enquanto você usa outros aplicativos.

A atualização preserva as preferências existentes. O seletor reúne também as opções **Ao passar o mouse** e **Sempre aberta**.

## [1.0.1](https://github.com/dev-davidandrade/nicho/releases/tag/v1.0.1)

Corrige o globo genérico que podia aparecer no lugar do ícone de atalhos `.url` de sites, aplicativos e jogos.

- O Nicho lê o ícone local indicado no atalho `.url`.
- Se a unidade ainda estiver indisponível, o Nicho tenta novamente quando o Windows anuncia a chegada de um dispositivo ou após 30 segundos.
- As tentativas em segundo plano se limitam aos ícones pendentes e param assim que todos são carregados.

## [1.0.0](https://github.com/dev-davidandrade/nicho/releases/tag/v1.0.0)

Primeira distribuição pública do Nicho para Windows x64.

- Gavetas com expansão em uma ou duas etapas, tamanho ajustável e título vertical ou horizontal.
- Cópia local de atalhos, ordenação por arraste e recuperação de caixas no monitor principal.
- Controle de transparência, animação e personalização em lote.
- Instalador em português com integração opcional ao desktop e início com o Windows.
