<div align="center">

![Gavvy — Seu desktop, do seu jeito. Duas gavetas sobre um fundo azul, uma aberta e outra recolhida.](imagens/banner.png)

# Gavvy

**Organizar atalhos, arquivos e pastas em gavetas na área de trabalho do Windows.**

![Versão 1.2.2](https://img.shields.io/badge/versão-1.2.2-829FFF?style=flat-square)
![Windows 10 e 11](https://img.shields.io/badge/Windows-10%20%7C%2011-4264B8?style=flat-square)
![Arquitetura x64](https://img.shields.io/badge/arquitetura-x64-474E63?style=flat-square)
![Gratuito](https://img.shields.io/badge/Gratuito-238566?style=flat-square)

**[Baixar o instalador para Windows x64](https://github.com/dev-davidandrade/gavvy/releases/download/v1.2.2/Gavvy-Setup-1.2.2.exe)** · [Manual](MANUAL.md) · [Histórico](CHANGELOG.md) · [Relatar um problema](https://github.com/dev-davidandrade/gavvy/issues/new)

</div>

## Conhecer o Gavvy

Deixe seus jogos em uma gaveta, as ferramentas de trabalho em outra e os projetos do dia sempre à vista. Quando uma gaveta se recolhe, só a barra de título ocupa espaço. Você escolhe a posição, a aparência e como abrir cada uma.

![Demonstração do Gavvy. O ponteiro abre a gaveta Ferramentas, arrasta Arquivos para a terceira posição e sai da gaveta, que se recolhe.](imagens/gavetas.gif)

| Modo de interação | Como funciona |
| --- | --- |
| **Ao passar o mouse** | A gaveta abre com a aproximação do ponteiro e fecha após o tempo de espera escolhido. |
| **Ao clicar no título** | Um clique abre e o próximo fecha. A gaveta permanece aberta quando o ponteiro sai. |
| **Manter aberta** | Os atalhos ficam sempre visíveis. |

## Instalar ou atualizar

Já usa o Gavvy 1.2.0 do GitHub? Na central, selecionar **Atualizações → Verificar agora** para instalar a correção.

1. Baixar **[Gavvy-Setup-1.2.2.exe](https://github.com/dev-davidandrade/gavvy/releases/download/v1.2.2/Gavvy-Setup-1.2.2.exe)** e [verificar o download](#verificar-o-download).
2. Fechar o Gavvy ou a versão anterior pelo ícone perto do relógio, se já estiver em execução.
3. Executar o instalador, escolher a pasta e definir as integrações com o Windows.
4. Abrir **Gavetas → Criar gaveta** e arrastar os atalhos para dentro dela.

> [!IMPORTANT]
> **Já usava o Nicho de David Daniel?** Fechar o aplicativo antigo e instalar o Gavvy em uma pasta nova. Na primeira abertura, o Gavvy importa as gavetas, as preferências e os atalhos disponíveis. Conferir tudo antes de desinstalar a versão antiga e escolher manter os dados. A troca de nome exige o instalador completo. [Ver instruções](MANUAL.md#instalar-ou-atualizar).

**Requisitos** — Windows 10 ou 11 x64 com .NET Framework 4.x compatível. O uso das gavetas funciona offline.

## Central do Gavvy

Um clique no ícone do Gavvy perto do relógio abre a central. Em **Gavetas**, clicar no nome para personalizar, no símbolo colorido para trocar o ícone, no olho para controlar a visibilidade e no cadeado para travar a posição e o tamanho.

![Central do Gavvy no tema escuro com três gavetas de exemplo, controles individuais e ações rápidas.](imagens/central.png)

| Seção | O que fazer |
| --- | --- |
| **Início** | Escolher o tema, definir um estilo para as próximas gavetas e configurar a verificação automática. |
| **Gavetas** | Criar, renomear, personalizar, localizar, ocultar e travar gavetas. |
| **Geral** | Configurar a inicialização com o Windows e a ação do clique na bandeja. |
| **Atualizações** | Verificar se há uma nova versão e consultar as novidades antes de instalar. |
| **Recuperação** | Consultar o histórico local e restaurar uma versão anterior. |
| **Sobre** | Abrir o manual, o repositório e os termos de uso. |

<details>
<summary>Ver a central no tema claro</summary>

![Gavetas da central no tema claro](imagens/central-claro.png)

</details>

<details>
<summary>Ver as preferências da tela Início</summary>

![Opções de tema, estilo das novas gavetas e verificação de atualizações](imagens/inicio.png)

</details>

## Personalizar as gavetas

- **Organização** — arrastar os ícones para mudar a ordem, ajustar as bordas e travar o tamanho e a posição.
- **Aparência** — escolher a cor, arredondar os cantos e ajustar separadamente a transparência do título e do fundo.
- **Movimento** — posicionar o título no topo ou na lateral, escolher a direção de abertura e controlar a duração da animação.
- **Estilos** — copiar as preferências para todas as gavetas ou usar uma delas como modelo para as próximas.
- **Monitores** — manter as posições salvas ao desconectar uma tela ou mudar a resolução. Quando o espaço volta a ficar disponível, as gavetas retornam ao lugar.

<details>
<summary>Ver o painel de personalização</summary>

![Controles de aparência, abertura e interação de uma gaveta](imagens/personalizar.png)

</details>

## Atualizações e recuperação

Por padrão, o Gavvy consulta o GitHub a cada 30 dias. É possível desativar a consulta em **Início** ou escolher **Verificar agora** em **Atualizações**. Quando há uma nova versão, as opções são **Atualizar agora**, **Lembrar depois** ou **Ignorar versão**.

Antes da troca, o Gavvy guarda uma cópia local do aplicativo, das configurações e dos atalhos internos. O histórico mantém até três versões anteriores. Se a nova versão falhar ao iniciar, o recuperador tenta voltar à anterior.

Se o aplicativo não abrir, procurar **Recuperar Gavvy** no menu Iniciar. O [manual de recuperação](MANUAL.md#atualizações-e-recuperação) explica como manter as gavetas atuais ou recuperar o layout da época do backup.

## Segurança e privacidade

O Gavvy funciona sem cadastro, anúncios ou telemetria. As gavetas e os atalhos ficam no computador. A consulta de atualizações se conecta ao GitHub sem enviar o perfil do usuário ou a lista de atalhos.

O atualizador verifica a assinatura **RSA de 3072 bits** do manifesto e compara o **SHA-256** do executável com o valor assinado antes de instalar.

### Verificar o download

O instalador inicial ainda não tem assinatura Authenticode. O Windows pode exibir um aviso. Para conferir a integridade do arquivo, abrir o PowerShell na pasta do download e executar o comando abaixo.

```powershell
Get-FileHash .\Gavvy-Setup-1.2.2.exe -Algorithm SHA256
```

Comparar o resultado com a linha de `Gavvy-Setup-1.2.2.exe` no [SHA256SUMS.txt da versão 1.2.2](https://github.com/dev-davidandrade/gavvy/releases/download/v1.2.2/SHA256SUMS.txt). Se os valores forem diferentes, não executar o arquivo.

## Armazenamento local

| Pasta padrão | Conteúdo |
| --- | --- |
| `%PROGRAMDATA%\Gavvy` | Aplicativo e recuperador. |
| `%LOCALAPPDATA%\Gavvy` | Gavetas e preferências da central. |
| `%LOCALAPPDATA%\Gavvy\Atalhos` | Cópias internas dos atalhos. |
| `%LOCALAPPDATA%\Gavvy\Backups` | Cópias de segurança de configurações. |
| `%LOCALAPPDATA%\Gavvy\Atualizacoes` | Histórico local e dados de recuperação. |

O Gavvy copia os atalhos `.lnk` e `.url`. Depois de confirmar que eles abrem pela gaveta, é possível remover os atalhos originais do desktop. Os programas, arquivos e pastas de destino precisam permanecer acessíveis.

## Novidades da 1.2.2

Corrigimos um problema que fazia as gavetas aparecerem sobre outros aplicativos ao alternar ou redimensionar janelas. Agora elas voltam para junto da área de trabalho sem tirar o foco da janela em uso. [Consultar o histórico completo](CHANGELOG.md).

## Suporte e licença

Para [relatar um problema](https://github.com/dev-davidandrade/gavvy/issues/new), incluir as versões do Gavvy e do Windows e os passos para reproduzir o erro. Ocultar dados pessoais e caminhos privados nas capturas de tela.

O Gavvy é gratuito para uso pessoal e profissional e tem código fechado. A revenda, o sublicenciamento e a distribuição de versões modificadas sem autorização são proibidos. [Ler os termos de uso](LICENSE.txt).

---

<div align="center">

Desenvolvido por **[David Daniel](https://www.linkedin.com/in/daviddaniel-andrade/)**

[GitHub de David Daniel](https://github.com/dev-davidandrade)

Se o Gavvy ajudou a organizar seu desktop, considere deixar uma estrela no repositório. ⭐

© 2026 David Daniel. Todos os direitos reservados.

</div>
